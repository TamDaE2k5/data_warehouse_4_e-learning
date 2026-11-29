# Xây dựng Kho dữ liệu Hệ thống Học trực tuyến (Online Learning Data Warehouse)

[![Warehouse checks](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml/badge.svg)](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml)

**Project môn Kho dữ liệu (`DAE1408`)** — Xây dựng hệ thống kho dữ liệu phân tích cho nền tảng học trực tuyến (*E-Learning*) theo kiến trúc phân tầng **PostgreSQL (OLTP & Staging/Silver/Quarantine) → ClickHouse (Gold OLAP) → Streamlit Dashboard**.

---

## Mục lục

1. [Thông tin Project](#1-thông-tin-project)
2. [Danh sách thành viên và phân công nhiệm vụ](#2-danh-sách-thành-viên-và-phân-công-nhiệm-vụ)
3. [Định hướng & Trọng tâm kỹ thuật của Project](#3-định-hướng--trọng-tâm-kỹ-thuật-của-project)
4. [Kiến trúc hệ thống & Dòng chảy dữ liệu](#4-kiến-trúc-hệ-thống--dòng-chảy-dữ-liệu)
5. [Mô hình hóa dữ liệu đa chiều (Galaxy Schema & SCD Type 2)](#5-mô-hình-hóa-dữ-liệu-đa-chiều-galaxy-schema--scd-type-2)
6. [Cơ chế chịu lỗi, bảo toàn chất lượng & tính bất biến của Pipeline](#6-cơ-chế-chịu-lỗi-bảo-toàn-chất-lượng--tính-bất-biến-của-pipeline)
7. [Khai thác phân tích (7 truy vấn Q1–Q7, 10 báo cáo R01–R10 & Dashboard)](#7-khai-thác-phân-tích-7-truy-vấn-q1q7-10-báo-cáo-r01r10--dashboard)
8. [Thực nghiệm kiểm thử Pipeline & Benchmark hiệu năng (ClickHouse vs PostgreSQL)](#8-thực-nghiệm-kiểm-thử-pipeline--benchmark-hiệu-năng-clickhouse-vs-postgresql)
9. [Hướng dẫn cài đặt và chạy](#9-hướng-dẫn-cài-đặt-và-chạy)
10. [Cấu trúc mã nguồn](#10-cấu-trúc-mã-nguồn)
11. [Tài liệu tham khảo & Kiểm chứng](#11-tài-liệu-tham-khảo--kiểm-chứng)

---

## 1. Thông tin Project

| Hạng mục | Thông tin |
|---|---|
| **Trường** | Học viện Công nghệ Bưu chính Viễn thông (PTIT) |
| **Khoa / Bộ môn** | Khoa Viễn thông 1 — Bộ môn Kỹ thuật dữ liệu |
| **Học phần** | Kho dữ liệu (`DAE1408`) |
| **Tên đề tài** | Xây dựng kho dữ liệu hệ thống học trực tuyến (*Online Learning Data Warehouse*) |
| **Giảng viên hướng dẫn** | TS. Nguyễn Thị Thu Hiên |
| **Nhóm thực hiện** | Nhóm 8 |
| **Kho lưu trữ GitHub** | [TamDaE2k5/data_warehouse_4_e-learning](https://github.com/TamDaE2k5/data_warehouse_4_e-learning) |

---

## 2. Danh sách thành viên và phân công nhiệm vụ

| STT | Họ và tên | Mã sinh viên | Nhiệm vụ đảm nhiệm | Mức độ đóng góp |
| :---: | :--- | :---: | :--- | :---: |
| 1 | **Chu Minh Đạt** | `B23DCKD011` | Thực hiện mô hình hóa dữ liệu đa chiều (Galaxy Schema, SCD Type 2) | 100% |
| 2 | **Nguyễn Hoàng Long** | `B23DCKD039` | Xây dựng nền tảng hạ tầng (Infra Docker, PostgreSQL, ClickHouse) | 100% |
| 3 | **Nghiêm Đình Tâm** | `B23DCKD059` | Phát triển đường ống dữ liệu (Pipeline ETL, Watermark, Quarantine) | 100% |
| 4 | **Nguyễn Đình Ước** | `B23DCKD079` | Kiểm thử vận hành hệ thống và thực hiện đo kiểm benchmark hiệu năng | 100% |

---

## 3. Định hướng & Trọng tâm kỹ thuật của Project

Project được nhóm thiết kế và triển khai theo định hướng **Data Engineering & Dimensional Modeling**:

- **Trọng tâm kỹ thuật đường ống dữ liệu (Pipeline-First):** Thay vì chỉ dừng ở mức nạp dữ liệu một lần rồi vẽ biểu đồ, nhóm tập trung giải quyết bài toán xây dựng một **đường ống ETL có độ chịu lỗi cao, bất biến (*idempotent*), phân tách quyền nghiêm ngặt và đáng tin cậy**:
  - Cách ly quyền truy cập nguồn tác nghiệp (`learning_reader` chỉ đọc `READ ONLY`) với tầng xử lý (`learning_stage`).
  - Theo dõi thay đổi an toàn bằng *Transactional Change Journal* và cặp mốc *Watermark* kết hợp ngưỡng giao dịch an toàn (`safe_xid`) để xử lý *late commit* (giao dịch mở lâu hoàn tất trễ).
  - Phòng thủ sai lệch cấu trúc (*Schema Drift*) bằng hợp đồng cột tường minh và ép kiểu an toàn.
  - Cách ly dữ liệu bẩn vào vùng **Quarantine** dưới dạng JSON nguyên bản (không làm sập pipeline, giữ lại bản sạch gần nhất nếu cập nhật lỗi).
  - Khóa phân tán **PostgreSQL Advisory Lock** chống chạy chồng chéo, dựng kho bóng **Shadow Build (`gold_build`)**, kiểm soát đầu ra bằng **123 kiểm tra Fail-Closed** (đối soát doanh thu sai lệch 0 VND, toàn vẹn SCD Type 2, fingerprint toàn cột), và cơ chế **Recoverable Publication** khôi phục trạng thái nếu quá trình hoán đổi bảng bị ngắt đột ngột.
- **Vận dụng bài bản kiến thức mô hình hóa dữ liệu của môn học:** Thiết kế **Galaxy Schema** gồm 4 bảng sự kiện giữ đúng độ mịn (*grain*) độc lập kết nối qua 7 bảng chiều dùng chung (*Conformed Dimensions*), kỹ thuật khoan chéo **Fact-to-Fact Drill Across** chống nhân bản doanh thu, **SCD Type 2** cho chiều học viên kết hợp tìm kiếm nhị phân **`ASOF JOIN`**, và xử lý cập nhật tiến trình học tập trên kho cột bằng **`ReplacingMergeTree`**.
- **Góc nhìn khai thác & trả lời câu hỏi dữ liệu:** Vì toàn bộ dữ liệu thực nghiệm (~5,72 triệu dòng giai đoạn 2022–2024) được nhóm tự sinh tổng hợp (*synthetic data*) để kiểm chứng kỹ thuật quy mô lớn, các kết luận mang tính "insight kinh doanh" rút ra từ dữ liệu giả lập sẽ ít mang giá trị thực tế bằng dữ liệu doanh nghiệp thật. Tuy nhiên, nhóm **không bỏ qua phần khai thác dữ liệu**: hệ thống vẫn triển khai và giải quyết trọn vẹn **7 câu truy vấn chiến lược từ `Q1` đến `Q7`** như đã trình bày ở Chương 3 của báo cáo, cùng bộ **10 báo cáo SQL (`R01–R10`)** và **Streamlit Dashboard 6 trang** để kiểm chứng tính chính xác của mô hình đa chiều và đối chuẩn hiệu năng giữa ClickHouse và PostgreSQL.

---

## 4. Kiến trúc hệ thống & Dòng chảy dữ liệu

Hệ thống đóng gói hoàn toàn trên Docker Compose với 2 máy chủ cơ sở dữ liệu (**PostgreSQL 16.6** và **ClickHouse 24.8.14.39**), bộ điều phối **Python 3.12 Runner** và giao diện **Streamlit Dashboard**.

| Tầng dữ liệu | Vị trí lưu trữ | Vai trò kỹ thuật |
|---|---|---|
| **Nguồn tác nghiệp (OLTP)** | PostgreSQL `learning_oltp.oltp` | 11 bảng chuẩn hóa 3NF, lưu giao dịch gốc & bảng nhật ký thay đổi `oltp.change_journal` |
| **Tầng kiểm dịch (Quarantine)** | PostgreSQL `dwh_staging.quarantine` | Lưu bản ghi vi phạm hợp đồng dữ liệu kèm mã lỗi, lý do và `raw_payload` JSON |
| **Tầng làm sạch (Silver)** | PostgreSQL `dwh_staging.silver` | Dữ liệu đã ép kiểu, chuẩn hóa, khử trùng lặp theo khóa nguồn |
| **Tầng điều phối (Control)** | PostgreSQL `dwh_staging.staging` | Quản lý `etl_watermarks`, `source_revisions`, `pending_changes`, `tombstones`, `publication_plan` |
| **Kho ứng viên (Shadow Build)** | ClickHouse `gold_build` | Dựng mô hình Galaxy Schema và chạy 123 kiểm tra Fail-Closed trước khi công bố |
| **Kho phục vụ (Gold DW)** | ClickHouse `gold` | 4 Fact + 7 Dimension + 2 Materialized Views phục vụ OLAP, SQL Reports & Dashboard |
| **Bản sao đối chứng (Mirror)** | PostgreSQL `dwh_staging.benchmark` | Chứa đúng 11 bảng Gold để kiểm tra parity và benchmark công bằng PG vs CH |

### Sơ đồ dòng chảy dữ liệu xuyên suốt (End-to-End Lineage)

![Luồng dữ liệu phần 1: OLTP, Watermark và Staging/Quarantine](docs/images/pipeline-flow-1.png)

![Luồng dữ liệu phần 2: ClickHouse Shadow Build, Gatekeeper 100% và Kho Gold](docs/images/pipeline-flow-2.png)

---

## 5. Mô hình hóa dữ liệu đa chiều (Galaxy Schema & SCD Type 2)

### 5.1. Ánh xạ từ 11 bảng OLTP sang Galaxy Schema

Từ 11 bảng giao dịch chuẩn 3NF trong OLTP, dữ liệu được ánh xạ sang **4 bảng Fact** (tương ứng 4 quy trình nghiệp vụ có độ mịn khác nhau) và **7 bảng Dimension dùng chung**:

![Sơ đồ ánh xạ dữ liệu từ OLTP sang Galaxy Schema](docs/images/data-modeling.png)

![Kiến trúc tổng thể Galaxy Schema gồm 4 Fact và 7 Conformed Dimensions](docs/images/galaxy-schema.png)

| Bảng Fact (ClickHouse Engine) | Độ mịn (*Grain*) | Các chiều liên kết (*Conformed Dimensions*) | Chỉ số chính |
|---|---|---|---|
| `fact_enrollments` (`ReplacingMergeTree`) | 1 lượt ghi danh (trạng thái mới nhất) | `dim_user`, `dim_course`, `dim_instructor`, `dim_date` (*enrolled* & *completed* — role-playing) | `lessons_completed`, `is_completed` |
| `fact_payments` (`MergeTree`) | 1 giao dịch thanh toán học phí | `dim_user`, `dim_course`, `dim_instructor`, `dim_payment_method`, `dim_date` | `original_vnd`, `discount_vnd`, `charged_vnd`, `refunded`, `net_vnd` |
| `fact_lesson_completions` (`MergeTree`) | 1 bài học đã hoàn thành | `dim_user`, `dim_course`, `dim_lesson`, `dim_date` | `time_spent_seconds` |
| `fact_quiz_attempts` (`MergeTree`) | 1 lần nộp bài kiểm tra | `dim_user`, `dim_course`, `dim_quiz`, `dim_date` | `attempt_number`, `correct_count`, `total_questions`, `is_passed` (≥70%) |

### 5.2. Kỹ thuật Fact-to-Fact Drill Across

Để tổng hợp đồng thời chỉ số từ nhiều bảng sự kiện khác độ mịn (ví dụ: doanh thu từ `fact_payments` và số lượt ghi danh từ `fact_enrollments`) mà không gây bùng nổ tổ hợp dòng (*fan-out*), các truy vấn gom nhóm độc lập trên từng Fact theo khóa chung (`course_sk`, `date_sk`) rồi hợp nhất bằng `UNION DISTINCT` và ghép nối ngoài:

![Kỹ thuật khoan chéo Fact-to-Fact Drill Across](docs/images/drill-across.png)

### 5.3. SCD Type 2 với `ASOF JOIN` và `ReplacingMergeTree`

- **Lịch sử học viên (SCD Type 2):** `dim_user` lưu vết biến động hạng gói (*Free* → *Premium*) và thành phố cư trú theo khoảng thời gian nửa mở `[valid_from, valid_to)` (mốc hiện hành `2100-01-01`). Khi nạp Fact vào ClickHouse, `ASOF LEFT JOIN` định vị chính xác phiên bản `user_sk` có hiệu lực ngay tại thời điểm phát sinh sự kiện với độ phức tạp $O(\log M)$:

![Cơ chế SCD Type 2 và ASOF JOIN theo mốc thời gian sự kiện](docs/images/scd2-asof-join.png)

- **Cập nhật trạng thái ghi danh (`ReplacingMergeTree`):** Do ghi danh thay đổi trạng thái theo tiến trình học, `fact_enrollments` sử dụng `ReplacingMergeTree(updated_at)` giúp chèn phiên bản mới theo lô thay vì `UPDATE` từng dòng đắt đỏ trên kho cột, kết hợp `OPTIMIZE ... FINAL` / dedup trước khi phục vụ:

![Cơ chế gộp phiên bản và khử trùng lặp bằng ReplacingMergeTree](docs/images/replacing-mergetree.png)

---

## 6. Cơ chế chịu lỗi, bảo toàn chất lượng & tính bất biến của Pipeline

Toàn bộ thiết kế đường ống tập trung đảm bảo **không mất dữ liệu, không trùng lặp số liệu, không ô nhiễm kho Gold và phục hồi được sau sự cố**:

1. **Khóa phân tán PostgreSQL Advisory Lock (`etl/common.py`):**
   Ngăn chặn triệt để xung đột ghi đồng thời (*writer/writer*) và bảo vệ phiên đọc (*shared lock* cho báo cáo/dashboard vs *exclusive lock* cho pipeline công bố). Nếu tiến trình bị ngắt kết nối, PostgreSQL tự động giải phóng khóa an toàn.

   ![Cơ chế khóa phân tán PostgreSQL Advisory Lock](docs/images/advisory-lock.png)

2. **Transactional Change Journal & Safe Watermark (`oltp/change_journal.sql`, `etl/watermark.py`):**
   Mọi thay đổi `INSERT`/`UPDATE`/`DELETE` trên OLTP được trigger ghi vào `oltp.change_journal` cùng `txid_current()` và `clock_timestamp()`. ETL chỉ trích xuất các giao dịch có ID nhỏ hơn ngưỡng giao dịch đang mở nhỏ nhất (`safe_xid`), nhờ đó một giao dịch mở lâu (*long-running transaction*) sẽ không làm bỏ sót các bản ghi commit muộn khi một giao dịch sau commit trước:

   ![Xử lý giao dịch hoàn tất chậm với Safe Watermark](docs/images/watermark-delayed-commit.png)

3. **Schema Guard & Khu cách ly Quarantine (`etl/schema_guard.py`, `etl/validator.py`, `etl/stage.py`):**
   - Kiểm tra hợp đồng cột trước khi trích xuất (*Pre-flight Contract Gate*): thiếu cột bắt buộc hoặc sai kiểu dữ liệu làm pipeline dừng an toàn; cột mới ngoài hợp đồng được bỏ qua không gây vỡ luồng.
   - Bản ghi mới vi phạm quy tắc (sai định dạng email, số tiền âm, thời gian hoàn thành trước ghi danh...) bị đẩy vào `quarantine.quarantine_records` kèm JSON gốc (**Zero-Crash ETL**). Nếu là bản cập nhật lỗi cho bản ghi đã sạch trước đó, hệ thống **giữ nguyên bản sạch gần nhất trong Silver**. Khi nguồn sửa lại đúng, bản ghi được tiếp nhận lại và đánh dấu đã giải quyết lỗi.

   ![Cơ chế cách ly dữ liệu lỗi Quarantine](docs/images/quarantine-flow.png)

4. **Cổng kiểm toán Fail-Closed (123 kiểm tra trong `etl/validate.py`) & Recoverable Shadow Publication (`etl/load_clickhouse.py`):**
   Toàn bộ dữ liệu mới được dựng trên database bóng `gold_build`. Hệ thống chỉ hoán đổi nguyên tử sang `gold` sau khi vượt qua **123/123 kiểm tra** (số dòng Silver–Gold, tính duy nhất khóa chính/SK, khóa ngoại không mồ côi, liên tục không chồng lấn SCD Type 2, đối soát tiền thực thu/chiết khấu lệch đúng 0 VND, kiểm tra materialized views và content fingerprint toàn cột). Trước khi hoán đổi bảng, kế hoạch công bố (UUID cũ và mới) được lưu bền vững vào PostgreSQL để có thể hoàn tác hoặc phục hồi an toàn nếu tiến trình bị dừng giữa chừng.

---

## 7. Khai thác phân tích (7 truy vấn Q1–Q7, 10 báo cáo R01–R10 & Dashboard)

Mặc dù dữ liệu được sinh tổng hợp, Project vẫn kiểm chứng đầy đủ khả năng phân tích đa chiều thông qua:

### 7.1. Bộ 7 truy vấn chiến lược Q1–Q7 (Chương 3 trong báo cáo)
Được cài đặt song song cho cả ClickHouse và PostgreSQL tại `benchmark/sql/`:

| Mã | Tên truy vấn | Kỹ thuật OLAP áp dụng | Nội dung trả lời |
| :---: | :--- | :--- | :--- |
| **Q1** | `Q1_monthly_revenue` | Aggregation & Time Rollup | Tổng số giao dịch thanh toán và doanh thu thuần (`net_vnd`) theo năm, tháng |
| **Q2** | `Q2_slice_category` | Slicing & Dicing | Doanh thu thuần và số lượt hoàn tiền Quý 1/2024 cho khóa học mức `beginner`/`intermediate` |
| **Q3** | `Q3_four_dimensions` | 4-Way Star Schema Join | Phân tích doanh thu đa chiều đồng thời theo năm, danh mục, chuyên môn giảng viên và phương thức thanh toán |
| **Q4** | `Q4_window_running_total` | Window Function | Doanh thu lũy kế cộng dồn từ đầu năm đến từng tháng (`ROWS UNBOUNDED PRECEDING`) |
| **Q5** | `Q5_cube` | Multi-dimensional `CUBE` | Khối lập phương đa chiều doanh thu và giao dịch theo toàn bộ tổ hợp (Năm × Danh mục) |
| **Q6** | `Q6_drill_across` | Fact-to-Fact Drill Across | Đặt cạnh nhau doanh thu (`fact_payments`) và lượt ghi danh/hoàn thành (`fact_enrollments`) theo khóa học |
| **Q7** | `Q7_learning_full_scan` | Full Scan + `COUNT(DISTINCT)` | Quét toàn bộ bảng hoàn thành bài học (3,6 triệu dòng ở bản đầy đủ), tổng thời lượng học và số học viên duy nhất theo danh mục |

### 7.2. Bộ 10 báo cáo tự động R01–R10 (`analytics/queries.sql`)
Xuất ra bộ CSV hoàn chỉnh kèm `manifest.json` và mã băm SHA-256 thông qua `cli.py reports`: `R01_revenue_rollup`, `R02_completion_rate`, `R03_quiz_performance`, `R04_role_playing_dates`, `R05_historical_city`, `R06_top_courses_rank`, `R07_revenue_enrollment_drill_across`, `R08_slice_dice`, `R09_cube`, `R10_learning_time`.

### 7.3. Streamlit Dashboard 6 trang (`demo/app.py`)
Giao diện trực quan hóa chạy tại `http://localhost:8501` gồm 6 trang (*Overview*, *Finance*, *Learning*, *Quizzes*, *Markets*, *Quality & operations*) với bộ lọc thời gian/danh mục, đối chiếu kỳ trước, tìm kiếm đề kiểm tra, xuất CSV an toàn và màn hình theo dõi trạng thái vận hành/Quarantine.

![Tổng quan doanh thu và ghi danh trên Streamlit Dashboard](docs/images/dashboard-overview.jpg)

![Phân tích bài kiểm tra và tìm kiếm quiz trên Streamlit Dashboard](docs/images/dashboard-quizzes.jpg)

---

## 8. Thực nghiệm kiểm thử Pipeline & Benchmark hiệu năng (ClickHouse vs PostgreSQL)

### 8.1. Kiểm chứng thực nghiệm Pipeline qua 3 đợt CSV (Chương 3)

- **Thiết lập nền tảng (~5,72 triệu dòng nguồn):** Khởi tạo `staging.etl_watermarks` cho toàn bộ 11 bảng với cặp mốc `(last_processed_time, last_processed_id)`:

  ![Trạng thái bảng etl_watermarks sau Full Load](docs/images/exp-watermarks.png)

- **Đợt 1 & Đợt 2 (Nạp tăng dần & khử trùng lặp `ReplacingMergeTree`):** Đợt 1 nạp 100 dòng hợp lệ; Đợt 2 nạp 50 dòng mới + 50 dòng trùng ID cập nhật điểm/hoàn tiền. Truy vấn `fact_quiz_attempts FINAL` tăng chính xác lên `1.000.150` dòng (không nhân đôi dữ liệu):

  ![Kết quả khử trùng lặp Đợt 2 trên ClickHouse Gold](docs/images/exp-batch2-dedup.png)

- **Đợt 3 (Tiêm dữ liệu lỗi & cách ly Quarantine):** Tiêm 5 học viên sai định dạng email cùng 50 học viên sạch và 50 lượt thi sạch. Pipeline hoàn tất **Zero-Crash**, 5 bản ghi lỗi bị cô lập nguyên vẹn vào `quarantine.quarantine_records`, 0 bản ghi lỗi lọt vào `gold.dim_user`:

  ![5 bản ghi lỗi bị bắt giữ tại quarantine.quarantine_records](docs/images/exp-batch3-quarantine.png)

### 8.2. Kết quả chạy 7 truy vấn Q1–Q7 và Benchmark hiệu năng quy mô lớn

Minh họa kết quả thực thi trực tiếp truy vấn **Q5 (`CUBE`)** và **Q7 (`Full Scan 3,6M dòng`)** trên ClickHouse:

![Kết quả truy vấn Q5 CUBE trên ClickHouse](docs/images/exp-q5-cube.png)

![Kết quả truy vấn Q7 quét 3,6 triệu dòng bài học trên ClickHouse](docs/images/exp-q7-scan.png)

Kết quả đo kiểm hiệu năng lịch sử trên tập dữ liệu lớn (~5,72–5,76 triệu dòng nguồn, trung vị 5 lượt đo sau 2 lượt warm-up trên cùng 11 bảng Gold có đối chiếu mã băm SHA-256 khớp 100%, chi tiết tại [docs/verification/benchmark.md](docs/verification/benchmark.md)):

| Truy vấn | PostgreSQL (median ms) | ClickHouse (median ms) | Tỷ số tăng tốc (PG / CH) |
|---|---:|---:|---:|
| `Q1_monthly_revenue` | 56.712 | 15.321 | **3.702x** |
| `Q2_slice_category` | 12.355 | 9.926 | **1.245x** |
| `Q3_four_dimensions` | 141.474 | 56.871 | **2.488x** |
| `Q4_window_running_total` | 57.772 | 15.503 | **3.726x** |
| `Q5_cube` | 281.256 | 24.086 | **11.677x** |
| `Q6_drill_across` | 80.165 | 18.045 | **4.442x** |
| `Q7_learning_full_scan` | 7111.603 | 223.077 | **31.88x** |

![Biểu đồ so sánh thời gian đáp ứng Q1 đến Q6](docs/images/bench-q1-q6.png)

![Biểu đồ so sánh thời gian quét toàn bảng Q7](docs/images/bench-q7.png)

![Biểu đồ tỷ số tăng tốc thực thi PostgreSQL trên ClickHouse](docs/images/bench-speedup.png)

> **Lưu ý về phương pháp đo & phạm vi kiểm chứng:** Benchmark thực hiện trên một máy chủ Docker cục bộ (không cách ly cold-cache, giới hạn RAM của PostgreSQL 2 GiB và ClickHouse 3 GiB khác nhau). Xem thêm [docs/benchmark.md](docs/benchmark.md) và [docs/verification/README.md](docs/verification/README.md) để phân biệt giữa bản đo quy mô lớn lịch sử và bài kiểm chứng nâng cấp ở quy mô nhỏ (`5.000 enrollments`).

---

## 9. Hướng dẫn cài đặt và chạy

### Yêu cầu môi trường
- Linux, macOS hoặc Windows (WSL2 / Docker Desktop chạy Linux containers).
- **Docker Engine** và **Docker Compose v2** (`docker compose`).
- Không cần cài đặt PostgreSQL hay ClickHouse trên máy host. (Chỉ cần Python 3 trên host nếu chạy bộ kiểm thử tự động `scripts/verify.py`.)

### 9.1. Khởi chạy toàn bộ hệ thống (Dữ liệu chuẩn ~5,72 triệu dòng)

Chạy từ thư mục gốc của repository:

```sh
# 1. (Tùy chọn) Sao chép cấu hình mẫu để tùy chỉnh cổng, mật khẩu hoặc giới hạn tài nguyên
cp .env.example .env

# 2. Khởi động PostgreSQL và ClickHouse
docker compose up -d --wait postgres clickhouse

# 3. Build image Python runner và Streamlit dashboard
docker compose build runner dashboard

# 4. Chạy toàn trình: setup schema/roles -> sinh 500.000 enrollments (5.722.103 dòng nguồn)
#    -> Full ETL -> kiểm toán 123 tiêu chí -> xuất 10 báo cáo CSV -> Benchmark PG vs CH
docker compose run --rm runner python cli.py all

# 5. Khởi động Streamlit Dashboard tại http://localhost:8501
docker compose --profile demo up -d --wait dashboard
```

### 9.2. Chạy thử nhanh với tập dữ liệu nhỏ (Khuyên dùng khi chấm/kiểm thử nhanh)

Trên môi trường mới chưa sinh dữ liệu, chạy lệnh sau **thay cho** `cli.py all` mặc định:

```sh
docker compose up -d --wait postgres clickhouse
docker compose build runner dashboard
docker compose run --rm -e DW_MIN_SOURCE_ROWS=0 runner python cli.py all --enrollments 5000 --runs 3
docker compose --profile demo up -d --wait dashboard
```

> Nếu tiếp tục chạy `pipeline` về sau trên tập dữ liệu nhỏ này, hãy đặt `DW_MIN_SOURCE_ROWS=0` trong file `.env` (mặc định ngưỡng bảo vệ là `5000000` dòng cho tập dữ liệu chuẩn).

### 9.3. Nạp tăng dần, kiểm thử lỗi và chẩn đoán vận hành

```sh
# Cách A: Tự động sinh thay đổi tổng hợp (insert/update/delete/late commit) vào OLTP
docker compose run --rm runner python -m demo.seed_incremental

# Cách B: Nạp 3 đợt CSV kịch bản Chương 3 (Batch 1: sạch, Batch 2: trùng lặp, Batch 3: lỗi email)
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 1
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 2
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 3

# Xử lý nạp tăng dần sang ClickHouse Gold
docker compose run --rm runner python cli.py pipeline --mode incremental

# Kiểm tra sức khỏe toàn diện: kết nối, ranh giới phân quyền, publication và open quarantine
docker compose run --rm runner python cli.py doctor

# Xuất lại 10 báo cáo CSV (R01–R10) vào artifacts/reports/
docker compose run --rm runner python cli.py reports

# Chạy lại benchmark đối chứng 7 truy vấn (Q1–Q7)
docker compose run --rm runner python cli.py benchmark --runs 5 --warmups 2
```

### 9.4. Chạy bộ kiểm thử tự động toàn diện (Automated Verification & CI)

1. **Kiểm chứng End-to-End 12 bước trong môi trường Docker cô lập hoàn toàn** (tự cấp phát cổng trống, tạo volume mới, chạy `cli.py all --enrollments 5000 --runs 3`, unit & integration tests, 14 dashboard unit tests, kịch bản hỏng/khôi phục `tests.scenarios`, 15 kiểm tra live UI/Silver reconciliation và `cli.py doctor`, sau đó tự dừng cụm container):
   ```sh
   python3 scripts/verify.py
   ```
   *(Trên Windows PowerShell: `scripts/verify.ps1`.)*

2. **Kiểm tra Lint/Format (Ruff) và Unit Tests offline (69 tests):**
   ```sh
   python -m pip install -r requirements.lock.txt -r demo/requirements.lock.txt -r requirements-dev.txt
   python scripts/check.py --fail-on-skip
   ```

3. **Dừng hệ thống (giữ nguyên dữ liệu volume):**
   ```sh
   docker compose --profile demo stop
   ```

---

## 10. Cấu trúc mã nguồn

```text
.
├── cli.py                       # Điểm vào CLI thống nhất: setup, generate, pipeline, validate, reports, benchmark, doctor, all
├── docker-compose.yml           # Định nghĩa 4 service: postgres, clickhouse, runner, dashboard
├── Dockerfile                   # Multi-stage Docker build (Python 3.12) cho runner và dashboard
├── .env.example                 # Cấu hình mẫu (cổng loopback, mật khẩu demo, giới hạn RAM/CPU)
├── pyproject.toml               # Cấu hình Ruff lint/format
├── requirements.txt             # Thư viện Python cho ETL & Benchmark
├── requirements.lock.txt        # Phiên bản ghim cho runner
├── requirements-dev.txt         # Công cụ kiểm tra tĩnh (ruff)
├── SECURITY.md                  # Phạm vi bảo mật và giới hạn triển khai cục bộ
├── .github/workflows/smoke.yml  # GitHub Actions CI: static checks + fresh-volume verification
├── .streamlit/config.toml       # Cấu hình giao diện Streamlit
│
├── oltp/                        # Nguồn tác nghiệp OLTP (PostgreSQL learning_oltp)
│   ├── schema.sql               # DDL 11 bảng chuẩn hóa 3NF trong schema oltp
│   ├── change_journal.sql       # Bảng nhật ký thay đổi và trigger ghi nhận giao dịch OLTP
│   └── generate_data.py         # Bộ sinh dữ liệu tổng hợp (mặc định 500.000 enrollments / 5.72M dòng)
│
├── etl/                         # Đường ống ETL, kiểm soát chất lượng & điều phối
│   ├── config.py                # Đọc cấu hình kết nối, giới hạn CPU/bộ nhớ và ngưỡng kiểm soát
│   ├── common.py                # Kết nối DB, PostgreSQL Advisory Lock, ghi JSON manifest nguyên tử
│   ├── bootstrap.py             # Khởi tạo database, 3 roles phân quyền tối thiểu, triggers và DDL
│   ├── schema_guard.py          # Kiểm soát hợp đồng schema và ép kiểu an toàn
│   ├── validator.py             # Kiểm tra quy tắc nghiệp vụ cấp bản ghi
│   ├── watermark.py             # Quản lý checkpoint & safe_xid cho nạp tăng dần
│   ├── extract.py               # Trích xuất theo lô và đọc change journal
│   ├── stage.py                 # Điều phối nạp Silver và cách ly bản ghi lỗi sang Quarantine
│   ├── transform_gold.py        # Chuyển đổi Silver → ClickHouse Gold (SCD2, ASOF JOIN, ReplacingMergeTree)
│   ├── load_clickhouse.py       # Dựng kho bóng gold_build và công bố nguyên tử sang gold
│   ├── validate.py              # Cổng kiểm toán Fail-Closed (123 kiểm tra + content fingerprints)
│   ├── integrity.py             # Kiểm tra toàn vẹn UUID và nội dung các bảng Gold
│   ├── pipeline.py              # Điều phối toàn trình Full / Incremental Load và phục hồi sau lỗi
│   └── doctor.py                # Chẩn đoán sức khỏe kết nối, phân quyền, quarantine và publication
│
├── dw/ddl/                      # DDL tầng Staging, Control và Gold Warehouse
│   ├── staging_schema.sql       # DDL các schema staging, silver, quarantine
│   ├── control_schema.sql       # Bảng trạng thái run, pending changes, tombstones và publication plan
│   ├── gold_schema.sql          # DDL 7 bảng Dimension và 4 bảng Fact trong ClickHouse
│   ├── load_gold.sql            # Truy vấn ánh xạ và nạp dữ liệu từ Silver sang Gold
│   ├── materialized_views.sql   # Bảng tổng hợp và Materialized Views trên ClickHouse
│   └── aggregate_feeds.sql      # Quản lý feed tổng hợp khi hoán đổi bảng công bố
│
├── analytics/                   # Khai thác báo cáo phân tích kinh doanh
│   ├── queries.sql              # 10 câu truy vấn phân tích R01–R10
│   └── reports.py               # Xuất trọn bộ 10 báo cáo CSV kèm manifest và mã băm SHA-256
│
├── benchmark/                   # Đo kiểm hiệu năng đối chứng ClickHouse vs PostgreSQL
│   ├── postgres_schema.sql      # Lược đồ bản sao đối chứng 11 bảng Gold trên PostgreSQL
│   ├── queries.py               # Thực thi & chuẩn hóa đối chiếu kết quả đa tập (multiset parity)
│   ├── run_benchmark.py         # Chạy benchmark luân phiên Q1–Q7, đối chiếu SHA-256 11 bảng
│   ├── evidence.py              # Xuất gói bằng chứng benchmark bất biến (JSON/CSV/Markdown)
│   └── sql/                     # 14 file SQL tương đương cho 7 truy vấn Q1–Q7 trên PG và CH
│
├── demo/                        # Giao diện Streamlit Dashboard & Công cụ tạo/nạp dữ liệu mẫu
│   ├── app.py                   # Ứng dụng Streamlit 6 trang phân tích & vận hành
│   ├── data.py                  # Truy vấn đọc Gold an toàn theo khóa chia sẻ & đối soát
│   ├── charts.py                # Biểu đồ trực quan hóa chỉ số
│   ├── presentation.py          # Định dạng nhãn, tiền tệ VND và xuất CSV an toàn
│   ├── styles.css               # Tùy chỉnh giao diện Dashboard
│   ├── requirements*.txt        # Thư viện Python cho container dashboard
│   ├── seed_incremental.py      # Sinh biến động tăng dần vào OLTP
│   ├── generate_csv_datasets.py # Sinh bộ dữ liệu kiểm thử 3 đợt (data/batch_1..3)
│   └── load_dataset_to_oltp.py  # Nạp dữ liệu CSV từ data/batch_X vào OLTP
│
├── data/                        # 3 bộ CSV mẫu (batch_1, batch_2, batch_3) phục vụ kiểm thử nạp & lỗi
├── docker/                      # Script khởi tạo PostgreSQL (init-databases.sql) và cấu hình ClickHouse (clickhouse.xml)
│
├── scripts/                     # Công cụ kiểm tra chất lượng & kiểm thử tự động
│   ├── check.py                 # Chạy Ruff lint/format và bộ unittest (offline / integration)
│   ├── verify.py                # Tự động dựng cụm Docker cô lập và chạy kiểm thử 12 bước
│   └── verify.ps1               # Wrapper chạy verify.py trên Windows PowerShell
│
├── tests/                       # Bộ kiểm thử tự động toàn diện
│   ├── test_*.py                # Unit tests (CLI, config, domains, schema guard, pipeline, reliability, evidence, dashboard)
│   ├── scenarios.py             # Kịch bản kiểm thử chịu lỗi, late commits, schema drift, deletes & crash recovery
│   ├── dashboard_check.py       # Kiểm tra live dashboard 6 trang & đối soát số liệu với PostgreSQL Silver
│   └── check_cube_parity.py     # Kiểm tra đối khớp kết quả CUBE giữa ClickHouse và PostgreSQL
│
└── docs/                        # Tài liệu thiết kế, vận hành, hướng dẫn thực nghiệm & bằng chứng kiểm thử
    ├── architecture.md          # Kiến trúc phân tầng và ranh giới dữ liệu
    ├── mapping.md               # Bảng ánh xạ nguồn OLTP → đích Gold
    ├── data_dictionary.md       # Từ điển dữ liệu đầy đủ
    ├── data_contract.md         # Hợp đồng dữ liệu và 3 khiên phòng thủ Schema Drift
    ├── data_lineage.md          # Bản đồ dòng chảy dữ liệu
    ├── data_quality.md          # Đặc tả quy tắc chất lượng và Quarantine
    ├── data_catalog.md          # Danh mục dữ liệu
    ├── oltp_schema.md           # Mô tả chi tiết 11 bảng OLTP
    ├── quy_trinh_mo_hinh_hoa_silver_sang_gold.md # Luồng biến đổi Silver → Gold bằng Mermaid
    ├── kiem_thu_chiu_loi_va_tang_dan.md          # Hướng dẫn kiểm thử 3 batch CSV
    ├── huong_dan_thuc_thi_chuong_3.md            # Hướng dẫn thực thi bạch hóa Chương 3
    ├── commands_chuong_3.md                      # Tập lệnh copy-paste thực thi Chương 3
    ├── benchmark.md             # Phương pháp luận & giới hạn benchmark
    ├── operations.md            # Hướng dẫn vận hành
    ├── runbook.md               # Sổ tay xử lý sự cố và khôi phục
    ├── images/                  # Sơ đồ kiến trúc, ảnh thực nghiệm Chương 3 và ảnh Dashboard
    └── verification/            # Kết quả nghiệm thu và bằng chứng benchmark đã kiểm chứng
```

---

## 11. Tài liệu tham khảo & Kiểm chứng

- **Hồ sơ thiết kế & từ điển:** [Kiến trúc](docs/architecture.md) · [Ánh xạ nguồn–đích](docs/mapping.md) · [Từ điển dữ liệu](docs/data_dictionary.md) · [Hợp đồng dữ liệu](docs/data_contract.md) · [Chất lượng dữ liệu](docs/data_quality.md) · [Runbook vận hành](docs/runbook.md) · [Bảo mật](SECURITY.md)
- **Hướng dẫn thực hành chi tiết:** [Thực thi bạch hóa Chương 3](docs/huong_dan_thuc_thi_chuong_3.md) · [Tập lệnh Chương 3](docs/commands_chuong_3.md) · [Kiểm thử 3 batch CSV](docs/kiem_thu_chiu_loi_va_tang_dan.md)
- **Bằng chứng kiểm thử:** [docs/verification/README.md](docs/verification/README.md) và [docs/verification/benchmark.md](docs/verification/benchmark.md)
