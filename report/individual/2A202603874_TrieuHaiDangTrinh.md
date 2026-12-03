# Báo cáo cá nhân — Lab 19

> Đây là bản tổng hợp bằng chứng kỹ thuật từ repository và các log đã tạo. Phần nhận xét cá nhân cuối báo cáo cần sinh viên đọc, bổ sung và chịu trách nhiệm xác nhận trước khi nộp.

## 1. Thông tin sinh viên và môi trường

- Họ và tên: Triệu Hải Đăng Trình
- MSSV: 2A202603874
- Repository: <https://github.com/DangTrinhdzZz/K5-L3L4-Track2-DAY19-TrieuHaiDangTrinh-2A202603874-Lakehouse-AI-Data>
- Nhánh mục tiêu: `main`
- Commit nền trước closure: `928a42e`; commit nộp cuối sẽ được cập nhật sau khi commit.
- Python: 3.12.10; hệ điều hành: Windows (`win32`); NumPy 2.0.2; pytest 8.4.2.
- Các log dùng Python trong `.venv`; báo cáo không giả định pandas vì package này không có trong venv hiện tại.

## 2. Tóm tắt implementation

Implementation nằm trong [`lab/src/template.py`](../../lab/src/template.py) và sử dụng engine mô phỏng trong `lab/src/lakehouse_engine.py`.

- `build_run_manifest` (dòng 35) ghi `run_id`, table, `snapshot_id`, model, dimension, prompt và index; `run_time_travel_proof` (dòng 58) đọc lại manifest rồi đọc snapshot lịch sử mà không đổi current pointer.
- `DirectPathTableReader` là reader chỉ đọc; catalog mới thực hiện append và commit snapshot. `run_direct_vs_catalog_drill` (dòng 128) kiểm chứng khác biệt này.
- `run_delete_but_still_there_drill` (dòng 163) dùng logical delete để ẩn row ở snapshot mới, giữ snapshot/file cũ; `expire_snapshots` và `remove_orphan_files` quản lý vòng đời vật lý.
- `reembed_incremental` (dòng 214) khóa nhận diện bằng `(chunk_hash, model_id, dimension)`, giữ vector cũ và chỉ embed key chưa có. `run_hash_keyed_reembed_drill` (dòng 248) kiểm chứng cutover 64d→128d.
- `run_partition_pruning_drill` (dòng 291) khai báo `bucket(4, depot_id)` và `truncate(2, region)`, prune manifest trước khi lọc row.
- `run_v2_to_v3_upgrade_drill` (dòng 317) nâng format từ 2 lên 3, tạo sidecar deletion-vector JSON và giữ row lineage.

Đây là engine JSON/JSONL mô phỏng: không phải triển khai Iceberg production; vector là hash-derived test double, locking là local filesystem, bucketing MD5 là mô phỏng và sidecar JSON không phải Puffin binary chuẩn.

## 3. Kết quả và bằng chứng

Các log gốc nằm trong [`lab/results`](../../lab/results). Kết quả được đối chiếu với code và chạy drill nhẹ trực tiếp trong venv.

### M1 — Time Travel và Run Manifest

`run_time_travel_proof` tạo snapshot 1001 rồi 1002. Manifest [`run_manifest.json`](../../lab/results/run_manifest.json) ghim snapshot 1001, model `Qwen3-Embedding-0.6B-LocalZeroKey`, dimension 64, prompt `ops-assistant-v2.3` và index `cosine-mrl64-v1`. Đọc snapshot 1001 cho COD 1.5%; đọc latest cho 2.0%; current snapshot sau historical read vẫn là 1002 (`read_did_not_rollback=True`).

### M2 — Direct Path và Catalog

`run_direct_vs_catalog_drill` đọc direct được 8 rows, từ chối direct write, catalog append tạo row thứ 9 và snapshot tiến lên. Bằng chứng triển khai ở `template.py:128–160`; core log là [`pytest-core.txt`](../../lab/results/pytest-core.txt).

### M3 — Delete-but-Still-There

Sau logical delete, chunk recalled không còn ở latest nhưng còn trong prior snapshot; file vật lý vẫn tồn tại. Sau expire, prior snapshot không còn đọc được nhưng file vẫn còn. Chỉ sau `remove_orphan_files` file mới bị xóa. Drill trả về lần lượt `False`, `True`, `True`, `False`, `False` cho latest/prior/file-after-delete/prior-after-expire/file-after-cleanup.

### M4 — Hash-Keyed Incremental Re-Embed

Số lần gọi embed là 8 lần ban đầu, 2 lần incremental cho nội dung thay đổi và 8 lần khi chuyển dimension. Tổng retained rows là 18; vector 64d và 128d cùng tồn tại. Identity composite là `(chunk_hash, model_id, dimension)`.

### M5 — Partition Pruning

Plan có 4 data files, scan 1 file và prune 3 files (75%). Kết quả đúng là `CHUNK-COD-01A` và `CHUNK-COD-01B`.

### Stretch S1 — v2→v3

Format nâng từ 2 lên 3; snapshot cũ có 8 rows, snapshot mới có 7 rows; row IDs hiện diện và deletion-vector JSON sidecar được tạo. Hai test stretch đều pass trong [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt).

## 4. Phân tích số liệu

- COD tăng tuyệt đối `2.0% - 1.5% = 0.5` điểm phần trăm; tăng tương đối `0.5 / 1.5 × 100 ≈ 33.33%`.
- Tránh được `8 - 2 = 6` embedding calls; giảm calls incremental `6 / 8 = 75%`.
- Partition pruning ratio `3 / 4 = 75%`.
- Chênh lệch snapshot stretch `8 - 7 = 1 row`.

Đây là các phép tính suy ra từ số đo test. Không có bằng chứng đo latency, throughput, cost hoặc energy nên không kết luận cải thiện các chỉ số đó.

## 5. Quyết định kỹ thuật và giới hạn

Manifest ghim snapshot và model configuration để một run tái lập đúng dữ liệu, prompt và vector index. Historical read nhận snapshot tường minh và không được đổi current pointer; muốn đổi pointer phải có commit rollback riêng. Logical delete tách việc ẩn dữ liệu khỏi xóa vật lý, nên cần expire snapshot trước rồi mới orphan cleanup. Composite embedding key ngăn trộn vector khác model/dimension và cho phép old/new vector cùng tồn tại trong dimension cutover. Partition pruning thực hiện ở manifest trước row filtering để bỏ qua file không thể khớp.

Giới hạn cần nêu rõ: JSON/JSONL không phải Iceberg production; embedder không phải Qwen semantic embedding thật; local lock không thay distributed transaction; MD5 bucketing chỉ là mô phỏng; deletion-vector JSON không phải Puffin binary.

## 6. Khó khăn và cách xử lý

Các vấn đề có bằng chứng trong execution history gồm: Python 3.14 không tương thích dependency; xung đột NumPy/Pandas trong Conda base; chuyển sang Python 3.12 virtual environment; lỗi quyền thư mục temporary của pytest trên Windows; cảnh báo quyền ghi pytest cache; và lỗi quyền ghi `.git/FETCH_HEAD` khi `git fetch origin`. Không chỉnh ACL Windows, không xóa Git metadata và không reset working tree.

## 7. Tự đánh giá, rubric và AI assistance

### Ma trận coverage

| Phạm vi | Bằng chứng | Trạng thái |
|---|---|---|
| Core M1 | manifest + time travel, 2 core tests | Đạt |
| Core M2 | direct read-only/catalog commit, 1 core test | Đạt |
| Core M3 | logical delete, expiration, orphan cleanup, 2 core tests | Đạt |
| Core M4 | incremental hash key + vector coexistence, 2 core tests | Đạt |
| Core M5 | partition pruning, 1 core test | Đạt |
| Stretch S1 | v2→v3, deletion-vector sidecar, 2 stretch tests | Đạt, tối đa +5 |

Core technical coverage theo rubric: tối đa 100 điểm; stretch: tối đa +5 điểm; điểm chính thức chưa được xác định bởi LMS/giảng viên.

### Phần sinh viên cần tự xác nhận

Sinh viên cần tự đọc code, test logs và rubric; bổ sung nhận xét cá nhân về mức độ hiểu từng milestone, các trade-off và phần còn hạn chế. Không nên coi bản tổng hợp bằng chứng này là thay thế cho phản ánh cá nhân hoặc xác nhận nộp LMS.

Trong closure này, AI được dùng để đọc repository/prompt, đối chiếu code với logs, tính các số liệu dẫn xuất, soạn cấu trúc và kiểm tra Git. Sinh viên cần rà soát nội dung, xác nhận các trải nghiệm cá nhân và chịu trách nhiệm về bản báo cáo cuối.

## 8. Tài liệu tham khảo

- [`lab/src/template.py`](../../lab/src/template.py)
- [`lab/src/lakehouse_engine.py`](../../lab/src/lakehouse_engine.py)
- [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
- [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt)
- [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)
- [`lab/results/pytest-content-scope.txt`](../../lab/results/pytest-content-scope.txt)
- [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)
- [`lab/results/frozen-check.txt`](../../lab/results/frozen-check.txt)

Không sử dụng nguồn ngoài trong closure này.
