# Báo cáo cá nhân — Lab 19

*Bản nháp để đối chiếu với phần trình bày của học viên.*

## 1. Thông tin

- **Họ và tên** — Lưu Văn Việt Đức
- **MSSV** — 2A202603445
- **Lớp** — L3L4
- **Repo bài nộp** — [Day 19](https://github.com/IVietDucI/K5-L3L4-Track2-DAY19-LuuVanVietDuc-2A202603445-Lakehouse-AI-Data)
- **Commit code đã kiểm thử** — `a023ca4`
- **Môi trường** — Windows, Python 3.12.10, NumPy 2.0.2 và pytest 8.4.2

## 2. Tóm tắt cách làm

Corpus LogiX-VN được nạp theo hai phiên bản. Run manifest ghi ID của snapshot v1 trước khi bảng được cập nhật lên v2. Khi cần truy lại dữ liệu cũ, chương trình đọc snapshot ID từ manifest. Khả năng ghi được kiểm tra qua đường dẫn metadata và qua catalog.

Với tài liệu thu hồi, bài thực hành theo dõi khả năng đọc bản ghi và sự tồn tại của tệp qua ba thao tác: xóa logic, hết hạn snapshot và dọn tệp không còn được tham chiếu. Khóa `(chunk_hash, model_id, dimension)` xác định vector có thể tái sử dụng. Kế hoạch truy vấn theo bưu cục và vùng cho biết số tệp cần quét và số tệp được bỏ qua.

Bài thực hành gồm M1–M5 và S1, chạy trên engine mô phỏng dùng JSON/JSONL. Embedder dựa trên hash để kiểm tra việc tái sử dụng vector và đếm số lần gọi.

## 3. Kết quả và bằng chứng

Trên commit code `a023ca4`, FROZEN khớp 17/17 tệp. Ba lần chạy pytest lần lượt đạt 8 test core, 20 test edge/FROZEN và 2 test stretch. Cả ba lần chạy có mã thoát 0. Các giá trị chi tiết bên dưới đến từ lần gọi trực tiếp các hàm thực hành trên PowerShell. [Mã triển khai](../../lab/src/template.py) · [Log core](../../lab/results/pytest-core.txt) · [Log edge/FROZEN](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt)

### M1 — Time Travel và Run Manifest

Manifest ghim snapshot `1001` của bảng `logix.policy_chunks`. Sau khi cập nhật lên v2, chương trình đọc lại manifest từ đĩa để tra snapshot cũ. Cùng chunk `CHUNK-COD-01A` cho mức phí 1.5% ở snapshot lịch sử và 2.0% ở bản mới nhất. Bản lịch sử có 8 hash. Sau lần đọc lịch sử, snapshot hiện tại vẫn là `1002`.

Commit triển khai `331a276`. [Run manifest](../../lab/results/run_manifest.json) · [Log core](../../lab/results/pytest-core.txt)

### M2 — Direct Path và Catalog

Đọc trực tiếp qua đường dẫn metadata trả về 8 dòng. Lần thử ghi qua direct reader gặp `PermissionError`. Sau khi mở bảng qua catalog và ghi thêm một chunk, bảng có 9 dòng và snapshot tiến lên.

Commit triển khai `1c52ee4`. [Log core](../../lab/results/pytest-core.txt)

### M3 — Delete-But-Still-There

Chunk `CHUNK-RECALL-01` được ghi vào một tệp riêng để theo dõi trạng thái tệp sau mỗi thao tác.

| Sau thao tác | Kết quả kiểm tra | Tệp thu hồi |
|---|---|---|
| Xóa logic | Latest không còn chunk. Snapshot trước khi xóa vẫn trả chunk. | Còn |
| Hết hạn snapshot | Đọc snapshot trước khi xóa qua catalog gặp `KeyError`. | Còn |
| Dọn tệp không còn tham chiếu | Danh sách tệp được dọn có 1 phần tử. | Đã biến mất |

Commit triển khai `d8ec111`. [Log core](../../lab/results/pytest-core.txt)

### M4 — Hash-Keyed Incremental Re-Embed

| Lượt | Cấu hình | Số lần gọi embedder |
|---|---|---:|
| Nạp ban đầu | V1, 64 chiều | 8 |
| Cập nhật corpus | V2, 64 chiều | 2 |
| Đổi chiều vector | V2, 128 chiều | 8 |

Ở lượt hai, hai chunk đổi nội dung có hash mới. Ở lượt ba, dimension đổi nên cả 8 chunk cần vector cho cấu hình mới. Sau ba lượt có 18 hàng vector, gồm cả 64 và 128 chiều.

Commit triển khai `883b596`. [Log core](../../lab/results/pytest-core.txt)

### M5 — Partition Pruning

Corpus v1 được gom theo bưu cục thành 4 tệp. Lọc bưu cục `HN-CG` và vùng có tiền tố `HN` khiến kế hoạch đọc quét 1 tệp và bỏ qua 3 tệp. Kết quả gồm `CHUNK-COD-01A` và `CHUNK-COD-01B`.

Commit triển khai `dae21bd`. [Log core](../../lab/results/pytest-core.txt)

### Stretch S1 — Nâng bảng từ v2 lên v3

Sau khi nâng lên format version 3, chương trình xóa logic `CHUNK-SLA-04B`. Snapshot v2 vẫn đọc được 8 dòng, còn snapshot v3 sau khi xóa đọc được 7 dòng. Các dòng v3 có `_row_id` và engine tạo tệp JSON sidecar mô phỏng deletion vector. Hai test stretch đều đạt.

Commit triển khai `a023ca4`. [Log stretch](../../lab/results/pytest-stretch.txt)

## 4. Quyết định kỹ thuật

Khóa embedding gồm hash nội dung, model và dimension. Nếu cả ba thành phần giữ nguyên, chương trình có thể dùng lại vector đã có. Khi chuyển sang 128 chiều, chương trình tạo hàng mới và giữ các hàng 64 chiều. Cách làm này giảm số lần tính lại khi chỉ một phần corpus thay đổi, với chi phí lưu thêm các vector khi giữ nhiều cấu hình. Bộ đếm trong lab đo số lần gọi embedder mô phỏng. Chi phí và chất lượng truy xuất của model thực tế cần phép đo riêng.

## 5. Khó khăn và cách xử lý

Ở bản starter, smoke chạy hết nhưng bộ core báo `8 failed`. Hai lỗi đầu của M1 đến từ các giá trị khung: manifest còn là từ điển rỗng và đường dẫn trả về chưa trỏ tới tệp manifest. Sau khi triển khai M1, chạy riêng `-k m1` đạt hai test. Khi hoàn thành các milestone còn lại, chạy lại bộ core trên bản code đã chốt đạt `8 passed`.

## 6. Tự đánh giá và sử dụng AI

| Checkpoint | Kết quả tự kiểm |
|---|---|
| CP0 | Python và dependencies đúng phiên bản, FROZEN khớp 17/17. |
| CP1 / M1 | 2 test đạt, manifest ghim snapshot cũ và snapshot hiện tại vẫn ở v2. |
| CP2 / M2 | 1 test đạt, direct path chặn ghi và catalog ghi được dòng thứ 9. |
| CP3 / M3 | 2 test đạt, quan sát được trạng thái tệp ở cả ba bước. |
| CP4 / M4 | 2 test đạt, số lần gọi là 8, 2 và 8. |
| CP5 / M5 | 1 test đạt, quét 1 trong 4 tệp và trả đúng hai chunk. |
| S1 | 2 test stretch đạt, phần cộng điểm được xét theo rubric. |

VS Code Agent hỗ trợ chỉnh `lab/src/template.py`. ChatGPT hỗ trợ lập kế hoạch, hướng dẫn lệnh kiểm tra và soạn bản nháp đối chiếu. Học viên tự kiểm bằng FROZEN, pytest và các phép đo trực tiếp trên PowerShell. Các log và manifest đến từ những lần chạy đó.

## 7. Tài liệu tham khảo

- Quy trình và phép đo từng milestone theo [hướng dẫn Lab 19](../../docs/student_guide.md).
- Tiêu chí checkpoint và mức điểm phần mở rộng theo [rubric Lab 19](../../docs/RUBRIC.md).
- API đọc, ghi và phạm vi mô phỏng theo [mã lakehouse engine](../../lab/src/lakehouse_engine.py).
