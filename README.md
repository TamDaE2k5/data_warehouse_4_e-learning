# Xây dựng Kho dữ liệu Hệ thống Học trực tuyến (Online Learning Data Warehouse)

[![Warehouse checks](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml/badge.svg)](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml)

> [English version (README.en.md)](README.en.md)

**Project môn Kho dữ liệu (`DAE1408`)** — Xây dựng hệ thống kho dữ liệu phân tích cho nền tảng học trực tuyến (*E-Learning*) theo mô hình phân tầng từ **PostgreSQL (OLTP và vùng đệm Staging/Silver/Quarantine)** sang **ClickHouse (Kho phân tích Gold)** và hiển thị qua **Streamlit Dashboard**.

---

## Mục lục

1. [Thông tin Project](#1-thông-tin-project)
2. [Danh sách thành viên và phân công nhiệm vụ](#2-danh-sách-thành-viên-và-phân-công-nhiệm-vụ)
3. [Định hướng & Trọng tâm kỹ thuật của Project](#3-định-hướng--trọng-tâm-kỹ-thuật-của-project)
4. [Kiến trúc hệ thống & Dòng chảy dữ liệu](#4-kiến-trúc-hệ-thống--dòng-chảy-dữ-liệu)
5. [Mô hình hóa dữ liệu đa chiều (Galaxy Schema & SCD Type 2)](#5-mô-hình-hóa-dữ-liệu-đa-chiều-galaxy-schema--scd-type-2)
6. [Cơ chế chịu lỗi & Đảm bảo độ tin cậy của Pipeline](#6-cơ-chế-chịu-lỗi--đảm-bảo-độ-tin-cậy-của-pipeline)
7. [Khai thác phân tích (7 truy vấn Q1–Q7, 10 báo cáo R01–R10 & Dashboard)](#7-khai-thác-phân-tích-7-truy-vấn-q1q7-10-báo-cáo-r01r10--dashboard)
8. [Thực nghiệm kiểm thử Pipeline & Đo kiểm hiệu năng (ClickHouse vs PostgreSQL)](#8-thực-nghiệm-kiểm-thử-pipeline--đo-kiểm-hiệu-năng-clickhouse-vs-postgresql)
9. [Hướng dẫn cài đặt và chạy](#9-hướng-dẫn-cài-đặt-và-chạy)
10. [Cấu trúc mã nguồn](#10-cấu-trúc-mã-nguồn)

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
| 3 | **Nghiêm Đình Tâm** | `B23DCKD059` | Phát triển pipeline ETL (Watermark, Quarantine) | 100% |
| 4 | **Nguyễn Đình Ước** | `B23DCKD079` | Kiểm thử vận hành hệ thống và thực hiện đo kiểm benchmark hiệu năng | 100% |

---

## 3. Định hướng & Trọng tâm kỹ thuật của Project

Khi xây dựng Project này, nhóm chọn đi sâu vào **góc nhìn kỹ thuật xây dựng pipeline** kết hợp với **kiến thức mô hình hóa dữ liệu của môn học**, thay vì đặt trọng tâm vào việc phân tích dữ liệu trả lời thật nhiều câu hỏi kinh doanh:

- **Vì sao nhóm ưu tiên độ chịu lỗi và độ tin cậy của pipeline?**  
  Trong thực tế vận hành kho dữ liệu, việc kéo được dữ liệu sang bảng phân tích chỉ mới là bước đầu; phần khó và dễ gây sai sót nhất là làm sao để pipeline chạy lại nhiều lần vẫn ra đúng một kết quả duy nhất, không bị sập khi dữ liệu đầu vào có lỗi, không bị kẹt khi hai tiến trình chạy trùng nhau và không làm lệch số liệu tài chính. Vì vậy, nhóm tập trung cài đặt các cơ chế bảo vệ xuyên suốt pipeline:
  - Dùng **Watermark** để chỉ trích xuất phần dữ liệu mới phát sinh hoặc mới cập nhật, đồng thời xử lý được các giao dịch mở lâu nhưng hoàn tất muộn mà không làm sót bản ghi.
  - Dùng **Schema Guard** để kiểm tra cấu trúc cột và ép kiểu an toàn ngay từ đầu vào, tránh trường hợp nguồn đổi cột hoặc nhập sai kiểu dữ liệu làm hỏng cả mẻ nạp.
  - Dùng vùng **Quarantine** để tách riêng các bản ghi lỗi (kèm dữ liệu gốc và lý do lỗi) cho người vận hành kiểm tra lại, giúp các bản ghi sạch còn lại vẫn đi vào kho bình thường; nếu một bản ghi sạch trước đó bị sửa thành lỗi thì hệ thống vẫn giữ lại bản sạch gần nhất.
  - Dùng khóa **Advisory Lock** để chặn hai tiến trình nạp chạy chồng chéo lên nhau, dựng dữ liệu mới trên một vùng tạm trước khi hoán đổi sang kho chính thức, bắt buộc vượt qua **123 bước kiểm tra tự động** (từ số dòng, khóa ngoại, lịch sử học viên đến đối soát doanh thu lệch 0 đồng) và hỗ trợ khôi phục lại trạng thái an toàn nếu bị ngắt điện hoặc dừng ngang giữa chừng.
- **Kết hợp với kiến thức mô hình hóa dữ liệu đa chiều:**  
  Dữ liệu từ 11 bảng giao dịch chuẩn hóa được tổ chức lại theo mô hình **Galaxy Schema** (4 bảng sự kiện tách riêng theo từng mức chi tiết và 7 bảng chiều dùng chung), tránh việc nối trực tiếp nhiều bảng sự kiện gây nhân bản số liệu doanh thu. Lịch sử thay đổi hạng gói và nơi ở của học viên được lưu theo **SCD Type 2** và ghép nối đúng mốc thời gian bằng `ASOF JOIN`, còn tiến trình ghi danh thay đổi theo thời gian được xử lý gọn trên ClickHouse nhờ `ReplacingMergeTree`.
- **Về góc nhìn khai thác dữ liệu và trả lời câu hỏi nghiệp vụ:**  
  Do toàn bộ tập dữ liệu (~5,72 triệu dòng giai đoạn 2022–2024) là do nhóm tự sinh giả lập để phục vụ việc dựng pipeline và kiểm tra hiệu năng ở quy mô lớn, nên các nhận xét rút ra từ dữ liệu giả lập sẽ ít có giá trị kinh doanh thực tế bằng dữ liệu thật của doanh nghiệp. Dù vậy, nhóm vẫn không bỏ qua phần khai thác: hệ thống vẫn trả lời đầy đủ **7 câu hỏi phân tích từ `Q1` đến `Q7` ở Chương 3 trong báo cáo**, đi kèm **10 báo cáo SQL (`R01–R10`)** và **Streamlit Dashboard 6 trang** để kiểm chứng mô hình dữ liệu hoạt động đúng và đo tốc độ truy vấn giữa ClickHouse với PostgreSQL.

---

## 4. Kiến trúc hệ thống & Dòng chảy dữ liệu

Toàn bộ hệ thống chạy cục bộ bằng Docker Compose với hai hệ quản trị cơ sở dữ liệu (**PostgreSQL 16.6** và **ClickHouse 24.8.14.39**), một container Python để chạy pipeline/kiểm thử và một container Streamlit để hiển thị giao diện phân tích.

| Tầng dữ liệu | Nơi lưu trữ | Nhiệm vụ chính |
|---|---|---|
| **Nguồn tác nghiệp (OLTP)** | PostgreSQL `learning_oltp.oltp` | Chứa 11 bảng nghiệp vụ gốc (học viên, khóa học, ghi danh, thanh toán, học bài, làm bài thi...) |
| **Khu cách ly lỗi (Quarantine)** | PostgreSQL `dwh_staging.quarantine` | Lưu các dòng dữ liệu bị lỗi kèm mã lỗi, lý do và nội dung gốc dạng JSON để đối soát |
| **Tầng làm sạch (Silver)** | PostgreSQL `dwh_staging.silver` | Lưu dữ liệu đã kiểm tra hợp lệ, chuẩn hóa kiểu dữ liệu và loại bỏ trùng lặp |
| **Tầng theo dõi trạng thái (Control)** | PostgreSQL `dwh_staging.staging` | Lưu mốc `etl_watermarks`, trạng thái các lần chạy, danh sách thay đổi chờ xử lý và kế hoạch hoán đổi bảng |
| **Kho tạm kiểm tra (Shadow Build)** | ClickHouse `gold_build` | Dựng toàn bộ bảng Fact/Dimension mới và chạy 123 bước kiểm tra trước khi đưa vào sử dụng |
| **Kho phân tích chính (Gold)** | ClickHouse `gold` | Lưu 4 bảng Fact, 7 bảng Dimension và 2 bảng tổng hợp sẵn phục vụ báo cáo và Dashboard |
| **Bản sao đối chứng (Benchmark)** | PostgreSQL `dwh_staging.benchmark` | Chứa cùng 11 bảng giống hệt bên Gold để so sánh tốc độ truy vấn giữa PostgreSQL và ClickHouse |

### Dòng chảy dữ liệu từ nguồn đến kho phân tích

![Luồng dữ liệu phần 1: từ OLTP qua kiểm tra Watermark đến Staging và Quarantine](docs/images/pipeline-flow-1.png)

![Luồng dữ liệu phần 2: chuyển sang ClickHouse, kiểm tra 100% tiêu chí và đưa ra Gold](docs/images/pipeline-flow-2.png)

---

## 5. Mô hình hóa dữ liệu đa chiều (Galaxy Schema & SCD Type 2)

### 5.1. Tổ chức 4 bảng sự kiện và 7 bảng chiều dùng chung

Bốn hoạt động chính của hệ thống học trực tuyến (ghi danh, thanh toán, hoàn thành bài giảng và làm bài kiểm tra) có mức độ chi tiết khác nhau: một lượt ghi danh có một giao dịch thanh toán, nhưng có thể gắn với hàng chục bài học và nhiều lần thi. Nếu gộp tất cả vào một bảng sự kiện duy nhất thì số tiền thanh toán sẽ bị cộng lặp lại nhiều lần. Vì thế nhóm tách thành **4 bảng Fact độc lập** và liên kết chung qua **7 bảng Dimension**:

![Sơ đồ ánh xạ dữ liệu từ 11 bảng OLTP sang Galaxy Schema](docs/images/data-modeling.png)

![Kiến trúc tổng thể Galaxy Schema gồm 4 Fact và 7 bảng chiều dùng chung](docs/images/galaxy-schema.png)

| Bảng Fact (ClickHouse) | Một dòng đại diện cho | Các chiều liên kết | Chỉ số đo lường chính |
|---|---|---|---|
| `fact_enrollments` (`ReplacingMergeTree`) | 1 lượt ghi danh (luôn giữ trạng thái mới nhất) | Học viên, Khóa học, Giảng viên, Ngày ghi danh & Ngày hoàn thành | Số bài đã học, cờ hoàn thành khóa học |
| `fact_payments` (`MergeTree`) | 1 giao dịch thanh toán học phí | Học viên, Khóa học, Giảng viên, Phương thức thanh toán, Ngày thanh toán | Giá gốc, giảm giá, thực thu, hoàn tiền, doanh thu thuần |
| `fact_lesson_completions` (`MergeTree`) | 1 bài giảng đã học xong | Học viên, Khóa học, Bài giảng, Ngày hoàn thành | Thời gian học thực tế (giây) |
| `fact_quiz_attempts` (`MergeTree`) | 1 lần nộp bài kiểm tra | Học viên, Khóa học, Đề kiểm tra, Ngày làm bài | Lần thử thứ mấy, số câu đúng, tổng câu hỏi, cờ đạt (≥70%) |

### 5.2. Ghép nhiều bảng sự kiện bằng kỹ thuật Drill-Across

Khi cần xem doanh thu đi kèm với số lượt ghi danh của từng khóa học theo từng tháng, truy vấn sẽ gom nhóm riêng ở bảng thanh toán và gom nhóm riêng ở bảng ghi danh theo cặp `(course_sk, date_sk)` trước, sau đó mới hợp nhất khóa và ghép lại với nhau để số liệu không bị nhân bản:

![Kỹ thuật khoan chéo Fact-to-Fact Drill Across](docs/images/drill-across.png)

### 5.3. Lưu lịch sử học viên (SCD Type 2) với `ASOF JOIN` và cập nhật trạng thái bằng `ReplacingMergeTree`

- **Theo dõi thay đổi của học viên (SCD Type 2):** Trong quá trình học, học viên có thể chuyển nơi ở hoặc nâng cấp tài khoản từ `Free` lên `Premium`. Bảng `dim_user` lưu mỗi giai đoạn thành một dòng riêng với khóa đại diện `user_sk` và khoảng thời gian hiệu lực `[valid_from, valid_to)` (mốc kết thúc hiện hành quy ước là `2100-01-01`). Khi nạp dữ liệu vào ClickHouse, hệ thống dùng `ASOF LEFT JOIN` để tra đúng phiên bản học viên đang có hiệu lực ngay tại thời điểm phát sinh giao dịch hoặc bài học, giúp số liệu quá khứ không bị gán nhầm theo thông tin hiện tại:

![Cơ chế SCD Type 2 và ASOF JOIN theo mốc thời gian sự kiện](docs/images/scd2-asof-join.png)

- **Cập nhật tiến độ ghi danh bằng `ReplacingMergeTree`:** Một lượt ghi danh sẽ thay đổi trạng thái từ lúc đang học sang lúc hoàn thành. Thay vì chạy lệnh sửa trực tiếp từng dòng vốn rất chậm trên cơ sở dữ liệu lưu theo cột, hệ thống chèn thêm bản ghi mới kèm thời điểm cập nhật mới hơn vào `fact_enrollments` (`ReplacingMergeTree`), sau đó ClickHouse sẽ gộp và chỉ giữ lại phiên bản mới nhất:

![Cơ chế gộp phiên bản và khử trùng lặp bằng ReplacingMergeTree](docs/images/replacing-mergetree.png)

---

## 6. Cơ chế chịu lỗi & Đảm bảo độ tin cậy của Pipeline

Nhóm thiết kế pipeline theo hướng phòng vệ chặt chẽ để đảm bảo khi gặp dữ liệu xấu, chạy trùng lịch hoặc bị ngắt đột ngột thì kho phân tích vẫn an toàn:

1. **Chống chạy chồng chéo bằng khóa Advisory Lock (`etl/common.py`):**  
   Mỗi khi chạy nạp dữ liệu, pipeline sẽ xin một khóa trên PostgreSQL. Nếu đang có một tiến trình khác chạy dở thì tiến trình đến sau sẽ dừng lại an toàn ngay lập tức. Các lệnh đọc báo cáo hoặc Dashboard dùng khóa chia sẻ để không đọc phải dữ liệu lúc đang hoán đổi bảng. Nếu tiến trình bị tắt đột ngột, kết nối ngắt đi thì khóa cũng tự động được giải phóng.

   ![Cơ chế khóa phân tán PostgreSQL Advisory Lock](docs/images/advisory-lock.png)

2. **Nạp tăng dần an toàn bằng kỹ thuật Watermark (`etl/watermark.py`):**  
   Mỗi bảng trong `staging.etl_watermarks` ghi lại mốc thời gian và mã bản ghi cuối cùng đã nạp thành công ở lần chạy trước. Ở lần chạy tiếp theo, pipeline chỉ lấy các bản ghi mới hơn mốc này; đồng thời hệ thống kiểm tra ranh giới giao dịch đang mở trên PostgreSQL để tránh trường hợp một giao dịch mở từ trước nhưng commit chậm bị bỏ sót nếu một giao dịch đến sau commit xong trước.

   ![Xử lý giao dịch hoàn tất chậm với kỹ thuật Watermark](docs/images/watermark-delayed-commit.png)

3. **Kiểm tra hợp đồng dữ liệu và cách ly lỗi vào Quarantine (`etl/schema_guard.py`, `etl/validator.py`, `etl/stage.py`):**  
   - Trước khi trích xuất, pipeline đối chiếu danh sách cột và kiểu dữ liệu bắt buộc. Nếu nguồn tự ý xóa hoặc đổi kiểu cột quan trọng thì pipeline dừng ngay để bảo vệ kho. Nếu nguồn chỉ thêm cột mới ngoài phạm vi sử dụng thì pipeline bỏ qua và tiếp tục chạy bình thường.
   - Khi gặp bản ghi vi phạm quy tắc (ví dụ email sai định dạng, số tiền âm, ngày hoàn thành trước ngày ghi danh), hệ thống đẩy riêng dòng lỗi đó vào bảng `quarantine.quarantine_records` kèm nguyên bản JSON và lý do lỗi, trong khi các dòng hợp lệ khác vẫn đi vào kho bình thường. Nếu nguồn sửa lại cho đúng ở lần chạy sau, hệ thống tự nhận lại và đánh dấu lỗi đã được xử lý.

   ![Cơ chế cách ly dữ liệu lỗi vào Quarantine](docs/images/quarantine-flow.png)

4. **Dựng kho tạm, kiểm tra 123 tiêu chí và khôi phục khi gặp sự cố (`etl/validate.py`, `etl/load_clickhouse.py`):**  
   Dữ liệu mới được dựng hoàn chỉnh trong database tạm `gold_build`, chỉ khi vượt qua toàn bộ **123 phép kiểm tra tự động** (khớp số dòng Silver–Gold, không trùng khóa, không có khóa ngoại mồ côi, lịch sử SCD2 liên tục không chồng lấn, tổng doanh thu khớp tuyệt đối 0 đồng sai lệch và khớp mã băm toàn cột) thì mới tiến hành hoán đổi sang `gold`. Kế hoạch hoán đổi được lưu trước xuống PostgreSQL nên nếu quá trình đổi bảng bị dừng giữa chừng, lần chạy sau sẽ tự động kiểm tra và khôi phục về trạng thái nhất quán.

---

## 7. Khai thác phân tích (7 truy vấn Q1–Q7, 10 báo cáo R01–R10 & Dashboard)

### 7.1. Bảy câu truy vấn phân tích Q1–Q7 (Chương 3 trong báo cáo)

Nhóm viết 7 cặp truy vấn SQL giống nhau về mặt kết quả cho cả ClickHouse và PostgreSQL (nằm trong `benchmark/sql/`) để kiểm chứng mô hình đa chiều và đo tốc độ xử lý:

| Mã | Tên truy vấn | Mục đích kiểm chứng | Nội dung trả lời |
| :---: | :--- | :--- | :--- |
| **Q1** | `Q1_monthly_revenue` | Gom nhóm theo thời gian | Tổng số lượt thanh toán và doanh thu thuần theo từng năm, tháng |
| **Q2** | `Q2_slice_category` | Lọc cắt lát theo chiều thời gian & khóa học | Doanh thu thuần và số lượt hoàn tiền trong Quý 1/2024 cho các khóa học cơ bản và trung cấp |
| **Q3** | `Q3_four_dimensions` | Nối đồng thời 4 bảng chiều | Phân tích doanh thu theo năm, danh mục khóa học, chuyên môn giảng viên và phương thức thanh toán |
| **Q4** | `Q4_window_running_total` | Hàm cửa sổ (Window Function) | Tính doanh thu cộng dồn qua từng tháng trong năm |
| **Q5** | `Q5_cube` | Tổng hợp đa chiều `CUBE` | Thống kê doanh thu và số giao dịch theo mọi tổ hợp của Năm và Danh mục khóa học (kèm tổng con và tổng chung) |
| **Q6** | `Q6_drill_across` | Khoan chéo 2 bảng Fact | Đặt cạnh nhau doanh thu (`fact_payments`) và số lượt ghi danh/hoàn thành (`fact_enrollments`) của từng khóa học |
| **Q7** | `Q7_learning_full_scan` | Quét toàn bộ bảng lớn + đếm duy nhất | Quét toàn bộ bảng hoàn thành bài học (3,6 triệu dòng ở bộ đầy đủ), tính tổng giờ học và đếm số học viên duy nhất theo từng danh mục |

### 7.2. Mười báo cáo xuất file CSV tự động (`analytics/queries.sql`)

Khi chạy `cli.py reports`, hệ thống xuất đủ 10 file CSV kèm file `manifest.json` kiểm tra số dòng và mã băm SHA-256: `R01_revenue_rollup`, `R02_completion_rate`, `R03_quiz_performance`, `R04_role_playing_dates`, `R05_historical_city`, `R06_top_courses_rank`, `R07_revenue_enrollment_drill_across`, `R08_slice_dice`, `R09_cube`, `R10_learning_time`.

### 7.3. Giao diện Streamlit Dashboard 6 trang (`demo/app.py`)

Dashboard chạy tại `http://localhost:8501` gồm 6 trang (*Overview*, *Finance*, *Learning*, *Quizzes*, *Markets*, *Quality & operations*) cho phép lọc theo thời gian, danh mục, xem biểu đồ doanh thu/học tập/thi cử, tìm kiếm bài kiểm tra, tải CSV an toàn và theo dõi trạng thái dữ liệu lỗi trong Quarantine.

![Tổng quan doanh thu và ghi danh trên Streamlit Dashboard](docs/images/dashboard-overview.jpg)

![Phân tích bài kiểm tra và tìm kiếm quiz trên Streamlit Dashboard](docs/images/dashboard-quizzes.jpg)

---

## 8. Thực nghiệm kiểm thử Pipeline & Đo kiểm hiệu năng (ClickHouse vs PostgreSQL)

### 8.1. Kiểm thử vận hành Pipeline qua các đợt dữ liệu (Chương 3)

- **Khởi tạo bộ dữ liệu nền (~5,72 triệu dòng) và lưu mốc Watermark:** Sau khi chạy nạp toàn phần, bảng `staging.etl_watermarks` ghi nhận đầy đủ mốc thời gian và ID lớn nhất cho 11 bảng nguồn:

  ![Trạng thái bảng etl_watermarks sau Full Load](docs/images/exp-watermarks.png)

- **Kiểm thử Đợt 1 & Đợt 2 (Nạp tăng dần và tự khử trùng lặp):** Đợt 1 nạp thêm 100 bản ghi hợp lệ cho mỗi bảng; Đợt 2 gửi thêm 50 bản ghi mới kèm 50 bản ghi cũ đã nạp ở Đợt 1 nhưng sửa lại điểm số và trạng thái hoàn tiền. Khi truy vấn `fact_quiz_attempts FINAL`, tổng số dòng tăng đúng 50 dòng (từ `1.000.100` lên `1.000.150`), không bị lặp bản ghi:

  ![Kết quả khử trùng lặp Đợt 2 trên ClickHouse Gold](docs/images/exp-batch2-dedup.png)

- **Kiểm thử Đợt 3 (Tiêm dữ liệu bẩn để kiểm tra Quarantine):** Đưa vào 50 học viên hợp lệ, 5 học viên cố ý sai định dạng email và 50 lượt thi hợp lệ. Pipeline vẫn chạy hết bình thường, 5 học viên lỗi bị giữ lại trong `quarantine.quarantine_records` kèm lý do và JSON gốc, còn bảng `gold.dim_user` hoàn toàn không bị lọt bản ghi lỗi nào:

  ![5 bản ghi lỗi bị giữ lại trong quarantine.quarantine_records](docs/images/exp-batch3-quarantine.png)

### 8.2. Kết quả truy vấn Q1–Q7 và so sánh hiệu năng ClickHouse vs PostgreSQL

Hình ảnh kết quả thực tế khi chạy truy vấn **Q5 (`CUBE`)** và **Q7 (quét 3,6 triệu dòng hoàn thành bài học)** trên ClickHouse:

![Kết quả truy vấn Q5 CUBE trên ClickHouse](docs/images/exp-q5-cube.png)

![Kết quả truy vấn Q7 quét 3,6 triệu dòng bài học trên ClickHouse](docs/images/exp-q7-scan.png)

Bảng tổng hợp thời gian chạy trung vị (qua 5 lượt đo sau 2 lượt chạy làm nóng trên cùng dữ liệu 11 bảng Gold có mã băm SHA-256 trùng khớp 100%, chi tiết trong [docs/verification/benchmark.md](docs/verification/benchmark.md)):

| Truy vấn | PostgreSQL (ms) | ClickHouse (ms) | ClickHouse nhanh hơn |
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

> **Ghi chú về phép đo:** Bài đo thực hiện trên cùng một máy chạy Docker (PostgreSQL giới hạn 2 GiB RAM, ClickHouse giới hạn 3 GiB RAM, không xả cache hệ điều hành). Xem thêm giải thích giới hạn tại [docs/benchmark.md](docs/benchmark.md) và các biên nhận kiểm chứng ở [docs/verification/README.md](docs/verification/README.md).

---

## 9. Hướng dẫn cài đặt và chạy

### Yêu cầu môi trường
- Máy Linux, macOS hoặc Windows (WSL2 / Docker Desktop hỗ trợ Linux containers).
- Đã cài **Docker Engine** và **Docker Compose v2** (`docker compose`).
- Không cần cài PostgreSQL hay ClickHouse trên máy cá nhân. (Chỉ cần Python 3 trên máy nếu muốn chạy script kiểm thử tổng thể `scripts/verify.py`.)

### 9.1. Chạy thử nhanh với bộ dữ liệu nhỏ (khuyên dùng khi test nhanh)

Trên môi trường mới chưa có dữ liệu, dùng lệnh sau **thay cho** `cli.py all` mặc định ở bước 4:

```sh
docker compose up -d --wait postgres clickhouse
docker compose build runner dashboard
docker compose run --rm -e DW_MIN_SOURCE_ROWS=0 runner python cli.py all --enrollments 5000 --runs 3
docker compose --profile demo up -d --wait dashboard
```

> Nếu sau đó chạy thêm `pipeline` trên bộ dữ liệu nhỏ này, nhớ đặt `DW_MIN_SOURCE_ROWS=0` trong file `.env` (mặc định hệ thống kiểm tra tối thiểu `5000000` dòng để bảo vệ bộ dữ liệu đầy đủ).


### 9.2. Chạy toàn bộ hệ thống với dữ liệu đầy đủ (~5,72 triệu dòng)

Mở terminal tại thư mục gốc của repository và chạy lần lượt:

```sh
# 1. (Tùy chọn) Tạo file .env nếu muốn đổi cổng, mật khẩu hoặc giới hạn RAM/CPU
cp .env.example .env

# 2. Khởi động container PostgreSQL và ClickHouse
docker compose up -d --wait postgres clickhouse

# 3. Build image Python runner và Streamlit dashboard
docker compose build runner dashboard

# 4. Khởi tạo DB, sinh 500.000 lượt ghi danh (5.722.103 dòng nguồn),
#    chạy Full ETL, kiểm tra 123 tiêu chí, xuất 10 báo cáo CSV và chạy benchmark PG vs CH
docker compose run --rm runner python cli.py all

# 5. Bật giao diện Dashboard tại http://localhost:8501
docker compose --profile demo up -d --wait dashboard
```

### 9.3. Thử nghiệm nạp tăng dần, kiểm tra lỗi và xem tình trạng hệ thống

```sh
# Cách 1: Tự động sinh thêm các thay đổi (thêm/sửa/xóa) vào nguồn OLTP
docker compose run --rm runner python -m demo.seed_incremental

# Cách 2: Nạp lần lượt 3 đợt file CSV mẫu trong data/ (Đợt 1 sạch, Đợt 2 trùng ID, Đợt 3 có email lỗi)
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 1
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 2
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 3

# Chạy pipeline ở chế độ nạp tăng dần
docker compose run --rm runner python cli.py pipeline --mode incremental

# Kiểm tra tình trạng kết nối, phân quyền, bản công bố Gold và các bản ghi đang nằm trong Quarantine
docker compose run --rm runner python cli.py doctor

# Xuất lại 10 báo cáo CSV vào artifacts/reports/
docker compose run --rm runner python cli.py reports

# Chạy lại phần đo benchmark giữa PostgreSQL và ClickHouse
docker compose run --rm runner python cli.py benchmark --runs 5 --warmups 2
```

### 9.4. Chạy bộ kiểm thử tự động toàn diện

1. **Chạy kiểm thử End-to-End 12 bước trên cụm Docker tạo mới hoàn toàn** (tự chọn port trống, tự dựng dữ liệu 5.000 enrollments, chạy ETL, xuất báo cáo, benchmark parity, unit/integration tests, các kịch bản hỏng/khôi phục, kiểm tra dashboard và `doctor`, rồi tự dừng cụm container):
   ```sh
   python3 scripts/verify.py
   ```
   *(Trên Windows PowerShell dùng `scripts/verify.ps1`.)*

2. **Chạy kiểm tra chuẩn code (Ruff) và 69 unit tests offline:**
   ```sh
   python -m pip install -r requirements.lock.txt -r demo/requirements.lock.txt -r requirements-dev.txt
   python scripts/check.py --fail-on-skip
   ```

3. **Dừng các container khi không dùng nữa (vẫn giữ dữ liệu trong volume):**
   ```sh
   docker compose --profile demo stop
   ```

### 9.5. Truy cập trực tiếp PostgreSQL & ClickHouse để tự kiểm tra dữ liệu và chạy truy vấn

Khi container `postgres` và `clickhouse` đang chạy, người dùng có thể vào trực tiếp từng cơ sở dữ liệu để tự khám phá bảng và chạy thử các câu truy vấn SQL:

#### A. Truy cập PostgreSQL (chưa có giao diện web mặc định, thao tác qua `psql` trong container)

```sh
# 1. Vào database nguồn OLTP (learning_oltp)
docker compose exec -it postgres psql -U learning -d learning_oltp
```
Một số lệnh/truy vấn mẫu bên trong `learning_oltp`:
```sql
\dt oltp.*                                           -- Liệt kê 11 bảng nguồn
SELECT count(*) FROM oltp.enrollments;               -- Đếm số lượt ghi danh
SELECT count(*) FROM oltp.lesson_completions;        -- Đếm số lượt hoàn thành bài học
\q                                                   -- Thoát psql
```

```sh
# 2. Vào database trung chuyển (dwh_staging: staging, silver, quarantine)
docker compose exec -it postgres psql -U learning_stage -d dwh_staging
```
Một số lệnh/truy vấn mẫu bên trong `dwh_staging`:
```sql
\dt staging.*                                        -- Xem các bảng điều phối & watermark
\dt silver.*                                         -- Xem 11 bảng dữ liệu đã làm sạch
SELECT table_name, last_processed_time, last_processed_id
FROM staging.etl_watermarks ORDER BY table_name;     -- Kiểm tra mốc Watermark
SELECT table_name, source_id, error_code, rejection_reason
FROM quarantine.quarantine_records LIMIT 10;         -- Xem các bản ghi lỗi bị cách ly
\q
```

#### B. Truy cập ClickHouse Gold (`clickhouse-client` và giao diện Web UI)

- **Giao diện Web (ClickHouse Play):** Mở trình duyệt tại **`http://localhost:58123/play`** (cổng `58123` trên máy host ánh xạ tới cổng `8123` trong container; đăng nhập với user `learning`, password `local_learning_demo`).
- **Truy cập dòng lệnh trong container:**
```sh
docker compose exec -it clickhouse clickhouse-client -u learning --password local_learning_demo -d gold
```
Một số câu truy vấn mẫu để tự kiểm chứng trong ClickHouse (`gold`):
```sql
SHOW TABLES;                                         -- Xem 4 Fact, 7 Dimension và các bảng tổng hợp

-- Kiểm tra lịch sử SCD Type 2 của học viên user_id = 5 (chuyển thành phố)
SELECT user_sk, user_id, city, valid_from, valid_to, is_current
FROM dim_user WHERE user_id = 5 ORDER BY valid_from;

-- Thử chạy Q1: Doanh thu thuần theo năm, tháng
SELECT d.year, d.month, count(*) AS payments, sum(f.net_vnd) AS net_vnd
FROM fact_payments f JOIN dim_date d ON f.date_sk = d.date_sk
GROUP BY d.year, d.month ORDER BY d.year, d.month;

-- Thử chạy Q5: Khối lập phương CUBE Năm × Danh mục
SELECT d.year, CAST(c.category AS String) AS category, sum(f.net_vnd) AS net_vnd, count(*) AS transactions
FROM fact_payments f
JOIN dim_date d ON f.date_sk = d.date_sk
JOIN dim_course c ON f.course_sk = c.course_sk
GROUP BY CUBE(d.year, CAST(c.category AS String))
ORDER BY d.year, category;

-- Thử chạy Q7: Quét bảng hoàn thành bài học & đếm học viên duy nhất
SELECT c.category, count(*) AS completed_lessons,
       round(sum(f.time_spent_seconds) / 3600.0, 1) AS total_study_hours,
       count(DISTINCT u.user_id) AS distinct_learners
FROM fact_lesson_completions f
JOIN dim_course c ON f.course_sk = c.course_sk
JOIN dim_user u ON f.user_sk = u.user_sk
GROUP BY c.category ORDER BY c.category;

exit;
```

---

## 10. Cấu trúc mã nguồn

```text
.
├── cli.py                       # Cổng chạy lệnh chính: setup, generate, pipeline, validate, reports, benchmark, doctor, all
├── docker-compose.yml           # Cấu hình 4 dịch vụ: postgres, clickhouse, runner, dashboard
├── Dockerfile                   # Đóng gói image Python 3.12 cho runner và dashboard
├── .env.example                 # File mẫu các biến môi trường (cổng, mật khẩu, RAM/CPU)
├── pyproject.toml               # Cấu hình kiểm tra code (Ruff)
├── requirements.txt             # Danh sách thư viện Python cho ETL & Benchmark
├── requirements.lock.txt        # Phiên bản thư viện đã khóa cho runner
├── requirements-dev.txt         # Công cụ kiểm tra code (ruff)
├── SECURITY.md                  # Lưu ý bảo mật khi chạy cục bộ
├── .github/workflows/smoke.yml  # Cấu hình GitHub Actions chạy kiểm thử tự động
├── .streamlit/config.toml       # Cấu hình giao diện Streamlit
│
├── oltp/                        # Cơ sở dữ liệu nguồn OLTP (PostgreSQL learning_oltp)
│   ├── schema.sql               # Tạo 11 bảng chuẩn hóa 3NF trong schema oltp
│   ├── change_journal.sql       # Trigger ghi nhận thay đổi phát sinh trên OLTP
│   └── generate_data.py         # Script sinh dữ liệu mẫu (mặc định 500.000 enrollments / 5.72M dòng)
│
├── etl/                         # Mã nguồn pipeline ETL & kiểm soát chất lượng
│   ├── config.py                # Đọc cấu hình kết nối và tham số chạy
│   ├── common.py                # Kết nối DB, khóa Advisory Lock, ghi file trạng thái an toàn
│   ├── bootstrap.py             # Tạo database, phân quyền role, gắn trigger và dựng bảng ban đầu
│   ├── schema_guard.py          # Kiểm tra cấu trúc cột và ép kiểu dữ liệu an toàn
│   ├── validator.py             # Kiểm tra quy tắc hợp lệ trên từng bản ghi
│   ├── watermark.py             # Đọc và cập nhật mốc Watermark cho nạp tăng dần
│   ├── extract.py               # Đọc dữ liệu mới từ OLTP theo từng lô
│   ├── stage.py                 # Nạp dữ liệu sạch vào Silver và tách dòng lỗi sang Quarantine
│   ├── transform_gold.py        # Biến đổi từ Silver sang mô hình Gold (SCD2, ASOF JOIN, ReplacingMergeTree)
│   ├── load_clickhouse.py       # Dựng kho tạm gold_build và hoán đổi sang gold
│   ├── validate.py              # Chạy 123 kiểm tra tự động trước khi công bố dữ liệu
│   ├── integrity.py             # Kiểm tra UUID và mã băm nội dung các bảng Gold
│   ├── pipeline.py              # Điều phối chạy Full / Incremental Load và khôi phục khi gặp lỗi
│   └── doctor.py                # Kiểm tra nhanh sức khỏe toàn hệ thống
│
├── dw/ddl/                      # Các file SQL định nghĩa bảng Staging, Control và Gold
│   ├── staging_schema.sql       # Tạo các bảng cho schema staging, silver và quarantine
│   ├── control_schema.sql       # Bảng lưu lịch sử chạy, bản ghi chờ và kế hoạch hoán đổi
│   ├── gold_schema.sql          # Tạo 7 bảng Dimension và 4 bảng Fact trên ClickHouse
│   ├── load_gold.sql            # Các câu SQL ánh xạ dữ liệu từ Silver sang Gold
│   ├── materialized_views.sql   # Bảng tổng hợp tính sẵn trên ClickHouse
│   └── aggregate_feeds.sql      # Quản lý luồng cập nhật bảng tổng hợp khi đổi bảng Gold
│
├── analytics/                   # Bộ báo cáo phân tích
│   ├── queries.sql              # 10 câu truy vấn báo cáo R01–R10
│   └── reports.py               # Xuất 10 file CSV kèm manifest và mã băm SHA-256
│
├── benchmark/                   # Bộ đo kiểm hiệu năng ClickHouse vs PostgreSQL
│   ├── postgres_schema.sql      # Tạo 11 bảng đối chứng bên PostgreSQL
│   ├── queries.py               # Chạy và đối chiếu kết quả giữa 2 hệ quản trị
│   ├── run_benchmark.py         # Thực thi luân phiên Q1–Q7, so sánh mã băm SHA-256 từng bảng
│   ├── evidence.py              # Xuất kết quả đo dưới dạng JSON, CSV và Markdown
│   └── sql/                     # 14 file SQL cho 7 truy vấn Q1–Q7 (bản PostgreSQL và ClickHouse)
│
├── demo/                        # Dashboard Streamlit và các script nạp dữ liệu thử nghiệm
│   ├── app.py                   # Ứng dụng Streamlit gồm 6 trang phân tích và vận hành
│   ├── data.py                  # Các hàm truy vấn Gold phục vụ Dashboard
│   ├── charts.py                # Vẽ biểu đồ trực quan hóa
│   ├── presentation.py          # Định dạng số liệu, tiền tệ VND và xuất CSV an toàn
│   ├── styles.css               # File CSS tùy chỉnh giao diện Dashboard
│   ├── requirements*.txt        # Thư viện Python cho container dashboard
│   ├── seed_incremental.py      # Sinh thêm dữ liệu thay đổi để test nạp tăng dần
│   ├── generate_csv_datasets.py # Sinh sẵn 3 bộ CSV mẫu trong thư mục data/
│   └── load_dataset_to_oltp.py  # Nạp từng đợt CSV từ data/batch_1..3 vào OLTP
│
├── data/                        # 3 bộ CSV mẫu (batch_1, batch_2, batch_3) dùng cho kiểm thử Chương 3
├── docker/                      # File cấu hình khởi tạo PostgreSQL và ClickHouse
│
├── scripts/                     # Script chạy kiểm tra tự động
│   ├── check.py                 # Chạy Ruff kiểm tra code và bộ unittest
│   ├── verify.py                # Chạy kiểm thử toàn hệ thống 12 bước trong môi trường Docker riêng
│   └── verify.ps1               # Script gọi verify.py trên Windows PowerShell
│
├── tests/                       # Bộ test tự động
│   ├── test_*.py                # Các bài unit test kiểm tra từng module
│   ├── scenarios.py             # Các kịch bản giả lập lỗi (ngắt giữa chừng, sai schema, xóa dữ liệu, late commit...)
│   ├── dashboard_check.py       # Kiểm tra Dashboard chạy thực tế và đối khớp số liệu với Silver
│   └── check_cube_parity.py     # Kiểm tra đối khớp kết quả CUBE giữa ClickHouse và PostgreSQL
│
└── docs/                        # Tài liệu mô tả thiết kế, hướng dẫn thực nghiệm và hình ảnh
    ├── architecture.md          # Mô tả chi tiết kiến trúc phân tầng
    ├── mapping.md               # Bảng ánh xạ cột từ OLTP sang Gold
    ├── data_dictionary.md       # Từ điển dữ liệu các bảng
    ├── data_contract.md         # Hợp đồng dữ liệu và xử lý thay đổi schema
    ├── data_lineage.md          # Dòng chảy dữ liệu chi tiết
    ├── data_quality.md          # Quy tắc kiểm tra chất lượng và Quarantine
    ├── data_catalog.md          # Danh mục dữ liệu
    ├── oltp_schema.md           # Mô tả 11 bảng OLTP nguồn
    ├── quy_trinh_mo_hinh_hoa_silver_sang_gold.md # Giải thích từng bước biến đổi Silver sang Gold
    ├── kiem_thu_chiu_loi_va_tang_dan.md          # Hướng dẫn kiểm thử với 3 đợt CSV
    ├── huong_dan_thuc_thi_chuong_3.md            # Hướng dẫn kiểm chứng trực tiếp trên DB ở Chương 3
    ├── commands_chuong_3.md                      # Tập lệnh thực hành Chương 3
    ├── benchmark.md             # Giải thích cách đo và giới hạn của benchmark
    ├── operations.md            # Ghi chú vận hành hệ thống
    ├── runbook.md               # Hướng dẫn xử lý sự cố và khôi phục
    ├── images/                  # Hình ảnh sơ đồ, kết quả thực nghiệm và giao diện Dashboard
    └── verification/            # Kết quả nghiệm thu và số liệu benchmark lưu trữ
```
