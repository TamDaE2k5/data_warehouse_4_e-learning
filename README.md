# Xây dựng Kho dữ liệu Hệ thống Học trực tuyến (Online Learning Data Warehouse)

[![Warehouse checks](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml/badge.svg)](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml)

> [English documentation](README.en.md)

Đồ án môn **Kho dữ liệu (DAE1408)** — xây dựng hệ thống kho dữ liệu phân tích cho nền tảng học trực tuyến (E-Learning) theo kiến trúc phân tầng **PostgreSQL (OLTP & Staging/Silver/Quarantine) → ClickHouse (Gold OLAP) → Streamlit Dashboard**, hỗ trợ nạp tăng dần, lưu vết lịch sử học viên **SCD Type 2** kết hợp `ASOF JOIN`, cổng kiểm soát chất lượng **Fail-Closed (123 kiểm tra)**, công bố nguyên tử có khả năng khôi phục, xuất 10 báo cáo SQL và đo kiểm hiệu năng đối chứng giữa **ClickHouse** và **PostgreSQL**.

Toàn bộ hệ thống đóng gói chạy cục bộ bằng Docker với bộ sinh dữ liệu tổng hợp (synthetic data) giai đoạn 2022–2024, không chứa dữ liệu người dùng thực tế.

![Tổng quan doanh thu và ghi danh trên Dashboard](docs/images/dashboard-overview.jpg)

---

## 1. Thông tin dự án

| Hạng mục | Thông tin |
|---|---|
| **Trường** | Học viện Công nghệ Bưu chính Viễn thông (PTIT) |
| **Khoa / Bộ môn** | Khoa Viễn thông 1 — Bộ môn Kỹ thuật dữ liệu |
| **Học phần** | Kho dữ liệu (`DAE1408`) |
| **Đề tài** | Xây dựng kho dữ liệu hệ thống học trực tuyến (*Online Learning Data Warehouse*) |
| **Giảng viên hướng dẫn** | TS. Nguyễn Thị Thu Hiên |
| **Nhóm thực hiện** | Nhóm 8 |
| **Kho lưu trữ** | [TamDaE2k5/data_warehouse_4_e-learning](https://github.com/TamDaE2k5/data_warehouse_4_e-learning) |

---

## 2. Danh sách thành viên và phân công nhiệm vụ

| STT | Họ và tên | Mã sinh viên | Nhiệm vụ đảm nhiệm | Mức độ đóng góp |
| :---: | :--- | :---: | :--- | :---: |
| 1 | **Chu Minh Đạt** | `B23DCKD011` | Thực hiện mô hình hóa dữ liệu đa chiều (Galaxy Schema, SCD Type 2) | 100% |
| 2 | **Nguyễn Hoàng Long** | `B23DCKD039` | Xây dựng nền tảng hạ tầng (Infra Docker, PostgreSQL, ClickHouse) | 100% |
| 3 | **Nghiêm Đình Tâm** | `B23DCKD059` | Phát triển đường ống dữ liệu (Pipeline ETL, Watermark, Quarantine) | 100% |
| 4 | **Nguyễn Đình Ước** | `B23DCKD079` | Kiểm thử vận hành hệ thống và thực hiện đo kiểm benchmark hiệu năng | 100% |

---

## 3. Kiến trúc hệ thống và mô hình dữ liệu

Hệ thống phân tách hoàn toàn tải công việc tác nghiệp (**OLTP**) và phân tích (**OLAP**) qua các tầng dữ liệu rõ ràng (chi tiết tại [docs/architecture.md](docs/architecture.md)):

```mermaid
flowchart LR
  O[(PostgreSQL OLTP<br/>learning_oltp.oltp)] --> J[Change Journal<br/>oltp.change_journal]
  O --> E[Python ETL<br/>Schema Guard & Validator]
  J --> E
  E --> Q[(Quarantine<br/>dwh_staging.quarantine)]
  E --> S[(PostgreSQL Silver<br/>dwh_staging.silver)]
  S --> B[ClickHouse Shadow Build<br/>gold_build]
  B --> G{Quality Gate<br/>123 kiểm tra}
  G -->|Pass| P[Recoverable Exchange<br/>Advisory Lock]
  P --> W[(ClickHouse Gold<br/>gold)]
  W --> D[Streamlit Dashboard<br/>6 trang phân tích]
  W --> R[10 Báo cáo SQL<br/>R01–R10]
  W --> C[Benchmark đối chứng<br/>Q1–Q7 PG vs CH]
```

### Điểm nhấn kỹ thuật chính
- **Mô hình Galaxy Schema (4 Fact + 7 Conformed Dimensions):**
  - **4 bảng Fact** giữ nguyên độ mịn (*grain*) độc lập: `fact_enrollments` (`ReplacingMergeTree`), `fact_payments`, `fact_lesson_completions`, `fact_quiz_attempts`.
  - **7 bảng Dimension dùng chung**: `dim_user` (**SCD Type 2** theo khoảng nửa mở `[valid_from, valid_to)` kết hợp `ASOF JOIN`), `dim_course`, `dim_instructor`, `dim_lesson`, `dim_quiz`, `dim_payment_method`, `dim_date` (1.097 ngày gồm 2022–2024 và bản ghi Unknown `0`).
  - **2 bảng tổng hợp / Materialized Views**: `mv_monthly_revenue_summary` và `mv_course_completion_stats`.
- **Phân tách quyền tối thiểu (Least Privilege):** Tài khoản `learning_reader` chỉ có quyền đọc nguồn `learning_oltp` (`READ ONLY`); `learning_stage` thao tác trên `dwh_staging` và bị cô lập khỏi OLTP.
- **Nạp tăng dần an toàn & chịu lỗi:** Ghi nhận biến động qua `oltp.change_journal` và checkpoint transaction ID an toàn (`safe_xid`), xử lý late commits, ngăn replay bản ghi cũ và hỗ trợ khôi phục bảng khi công bố bị gián đoạn giữa chừng.
- **Kiểm dịch dữ liệu lỗi (Quarantine) & Cổng chất lượng Fail-Closed:** Bản ghi mới sai hợp đồng bị đưa vào `quarantine.quarantine_records` kèm payload JSON gốc; bản ghi cập nhật lỗi giữ nguyên phiên bản sạch gần nhất; toàn bộ **123 kiểm tra** (đếm dòng, duy nhất, khóa ngoại, SCD2, đối soát doanh thu 0 VND, fingerprint toàn cột) phải đạt trước khi công bố ra `gold`.

![Phân tích bài kiểm tra và tìm kiếm quiz trên Dashboard](docs/images/dashboard-quizzes.jpg)

---

## 4. Hướng dẫn cài đặt và chạy

### Yêu cầu môi trường
- Hệ điều hành Linux, macOS hoặc Windows (WSL2 / Docker Desktop hỗ trợ Linux containers).
- **Docker Engine** và **Docker Compose v2** (`docker compose`).
- Không cần cài đặt PostgreSQL hay ClickHouse trên máy host (chỉ cần Python 3 nếu chạy `scripts/verify.py` hoặc phát triển cục bộ).

### 4.1. Khởi chạy toàn bộ hệ thống (Dữ liệu mặc định ~5.72 triệu dòng)

Chạy các lệnh sau từ thư mục gốc của repository:

```sh
# 1. (Tùy chọn) Tạo file .env từ mẫu để tùy chỉnh cổng, mật khẩu hoặc giới hạn RAM/CPU
cp .env.example .env

# 2. Khởi động dịch vụ PostgreSQL và ClickHouse
docker compose up -d --wait postgres clickhouse

# 3. Build image Python runner và Streamlit dashboard
docker compose build runner dashboard

# 4. Khởi tạo schema/roles, sinh dữ liệu nguồn (500.000 enrollments / 5.722.103 dòng),
#    chạy full ETL, kiểm định 123 tiêu chí, xuất 10 báo cáo CSV và chạy benchmark PG vs CH
docker compose run --rm runner python cli.py all

# 5. Khởi động giao diện Streamlit Dashboard tại http://localhost:8501
docker compose --profile demo up -d --wait dashboard
```

> **Lưu ý:** Bước `cli.py all` mặc định tạo **500.000 lượt ghi danh (5.722.103 dòng nguồn)** giai đoạn 2022–2024 và có thể mất vài phút tùy cấu hình máy. Khi nguồn đã có dữ liệu, lặp lại `cli.py all` sẽ tái sử dụng dữ liệu nguồn sẵn có.

### 4.2. Chạy thử nhanh với tập dữ liệu nhỏ (Khuyên dùng khi kiểm tra nhanh)

Trên một môi trường mới chưa sinh dữ liệu, chạy lệnh dưới đây **thay cho** `cli.py all` mặc định:

```sh
docker compose up -d --wait postgres clickhouse
docker compose build runner dashboard
docker compose run --rm -e DW_MIN_SOURCE_ROWS=0 runner python cli.py all --enrollments 5000 --runs 3
docker compose --profile demo up -d --wait dashboard
```

> Nếu tiếp tục chạy `pipeline` trên tập dữ liệu nhỏ này về sau, hãy đặt `DW_MIN_SOURCE_ROWS=0` trong file `.env` (mặc định hệ thống đặt ngưỡng bảo vệ `5000000` dòng cho tập dữ liệu chuẩn).

### 4.3. Vận hành nạp tăng dần, kiểm thử lỗi và chẩn đoán hệ thống

```sh
# Tùy chọn 1: Sinh thêm dữ liệu biến động tổng hợp (update/delete/late commit) vào OLTP
docker compose run --rm runner python -m demo.seed_incremental

# Tùy chọn 2: Nạp 3 đợt CSV kịch bản kiểm thử (Batch 1: sạch, Batch 2: trùng lặp, Batch 3: tiêm lỗi email)
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 1
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 2
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 3

# Chạy ETL tăng dần xử lý các thay đổi đã commit
docker compose run --rm runner python cli.py pipeline --mode incremental

# Kiểm tra trạng thái kết nối, quyền DB, publication và quarantine
docker compose run --rm runner python cli.py doctor

# Xuất lại 10 báo cáo phân tích (R01–R10) vào artifacts/reports/
docker compose run --rm runner python cli.py reports

# Chạy benchmark đối chứng 7 truy vấn (Q1–Q7) giữa ClickHouse và PostgreSQL
docker compose run --rm runner python cli.py benchmark --runs 5 --warmups 2
```

### 4.4. Truy cập Dashboard và dừng hệ thống

- Mở trình duyệt tại: **`http://localhost:8501`** (6 trang: *Overview*, *Finance*, *Learning*, *Quizzes*, *Markets*, *Quality & operations*).
- Các cổng mặc định chỉ lắng nghe trên `127.0.0.1`: PostgreSQL `55432`, ClickHouse HTTP `58123`, Dashboard `8501`.
- Dừng container (giữ nguyên dữ liệu volume):
  ```sh
  docker compose --profile demo stop
  ```

### 4.5. Chạy bộ kiểm thử tự động toàn diện

1. **Kiểm thử tích hợp End-to-End trong môi trường Docker cô lập hoàn toàn** (chỉ cần Python chuẩn + Docker trên host; tự cấp phát port trống, chạy từ volume rỗng qua 12 bước gồm ETL, báo cáo, benchmark parity, unit/integration tests, các kịch bản hỏng/khôi phục, kiểm tra live dashboard và `doctor`):
   ```sh
   python3 scripts/verify.py
   ```
   *(Trên Windows PowerShell có thể dùng `scripts/verify.ps1`.)*

2. **Kiểm tra Lint, Format (Ruff) và Unit Tests offline** (giống job CI trên GitHub Actions):
   ```sh
   python -m pip install -r requirements.lock.txt -r demo/requirements.lock.txt -r requirements-dev.txt
   python scripts/check.py --fail-on-skip
   ```

---

## 5. Cấu trúc mã nguồn

```text
.
├── cli.py                      # Điểm vào CLI thống nhất: setup, generate, pipeline, validate, reports, benchmark, doctor, all
├── docker-compose.yml          # Định nghĩa 4 service: postgres, clickhouse, runner, dashboard
├── Dockerfile                  # Multi-stage Docker build cho runner và dashboard (Python 3.12)
├── .env.example                # Biến môi trường mẫu (cổng loopback, mật khẩu demo, giới hạn RAM/CPU)
├── pyproject.toml              # Cấu hình Ruff lint/format
├── requirements*.txt           # Danh sách thư viện Python được ghim phiên bản (runner, dashboard, dev)
├── .github/workflows/          # GitHub Actions CI: static checks & fresh-volume smoke verification
├── oltp/                       # Nguồn tác nghiệp OLTP
│   ├── schema.sql              # DDL 11 bảng chuẩn hóa 3NF trong schema oltp
│   ├── change_journal.sql      # Bảng nhật ký thay đổi và trigger ghi nhận giao dịch OLTP
│   └── generate_data.py        # Bộ sinh dữ liệu tổng hợp (mặc định 500.000 enrollments / 5.72M dòng)
├── etl/                        # Đường ống ETL, bảo vệ dữ liệu và điều phối
│   ├── config.py               # Đọc cấu hình kết nối và ngưỡng kiểm soát từ môi trường
│   ├── common.py               # Kết nối DB, PostgreSQL Advisory Lock, ghi manifest nguyên tử
│   ├── bootstrap.py            # Khởi tạo database, roles phân quyền tối thiểu, triggers và DDL
│   ├── schema_guard.py         # Kiểm soát hợp đồng schema và ép kiểu an toàn
│   ├── validator.py            # Kiểm tra quy tắc nghiệp vụ cấp bản ghi
│   ├── watermark.py            # Quản lý checkpoint & safe_xid cho nạp tăng dần
│   ├── extract.py              # Trích xuất dữ liệu nguồn theo batch & change journal
│   ├── stage.py                # Điều phối nạp Silver và cách ly bản ghi lỗi sang Quarantine
│   ├── transform_gold.py       # Chuyển đổi Silver → ClickHouse Gold (SCD2, ASOF JOIN, ReplacingMergeTree)
│   ├── load_clickhouse.py      # Dựng bảng bóng gold_build và công bố nguyên tử sang gold
│   ├── validate.py             # Cổng kiểm toán Fail-Closed (123 kiểm tra + fingerprint toàn cột)
│   ├── integrity.py            # Kiểm tra toàn vẹn UUID và nội dung các bảng Gold
│   ├── pipeline.py             # Điều phối toàn trình Full / Incremental Load và phục hồi khi lỗi
│   └── doctor.py               # Chẩn đoán sức khỏe kết nối, phân quyền, quarantine và publication
├── dw/ddl/                     # DDL tầng Staging, Control và Gold Warehouse
│   ├── staging_schema.sql      # DDL các schema staging, silver, quarantine
│   ├── control_schema.sql      # Bảng trạng thái run, pending changes, tombstones và publication plan
│   ├── gold_schema.sql         # DDL 7 bảng Dimension và 4 bảng Fact trong ClickHouse
│   ├── load_gold.sql           # Truy vấn ánh xạ và nạp dữ liệu từ Silver sang Gold
│   ├── materialized_views.sql  # Bảng tổng hợp và Materialized Views trên ClickHouse
│   └── aggregate_feeds.sql     # Quản lý feed tổng hợp khi hoán đổi bảng công bố
├── analytics/                  # Báo cáo phân tích kinh doanh
│   ├── queries.sql             # 10 câu truy vấn phân tích R01–R10 (Rollup, CUBE, Drill-Across, SCD2...)
│   └── reports.py              # Xuất trọn bộ 10 báo cáo CSV kèm manifest và SHA-256
├── benchmark/                  # Đo kiểm hiệu năng ClickHouse vs PostgreSQL
│   ├── postgres_schema.sql     # Lược đồ bản sao đối chứng 11 bảng Gold trên PostgreSQL
│   ├── queries.py              # Bộ thực thi & chuẩn hóa đối chiếu kết quả đa tập (multiset parity)
│   ├── run_benchmark.py        # Chạy benchmark luân phiên Q1–Q7, đối chiếu SHA-256 toàn bảng
│   ├── evidence.py             # Xuất gói bằng chứng benchmark bất biến (JSON/CSV/Markdown)
│   └── sql/                    # 14 file SQL tương đương cho 7 truy vấn Q1–Q7 trên PG và CH
├── demo/                       # Giao diện Streamlit Dashboard và công cụ nạp dữ liệu mẫu
│   ├── app.py                  # Ứng dụng Streamlit 6 trang phân tích & vận hành
│   ├── data.py                 # Truy vấn đọc Gold an toàn theo khóa chia sẻ & đối soát
│   ├── charts.py               # Biểu đồ Altair/Plotly trực quan hóa chỉ số
│   ├── presentation.py         # Định dạng nhãn, tiền tệ VND, số liệu và xuất CSV an toàn
│   ├── styles.css              # Giao diện tùy chỉnh cho Dashboard
│   ├── seed_incremental.py     # Sinh thay đổi tăng dần ngẫu nhiên có kiểm soát vào OLTP
│   ├── generate_csv_datasets.py# Sinh bộ dữ liệu kiểm thử 3 đợt (data/batch_1..3)
│   ├── load_dataset_to_oltp.py # Nạp dữ liệu CSV từ data/batch_X vào OLTP
│   └── verify_v2.py            # Kịch bản kiểm chứng dòng dữ liệu nâng cao
├── data/                       # 3 bộ CSV mẫu (batch_1, batch_2, batch_3) phục vụ kiểm thử nạp & lỗi
├── docker/                     # Cấu hình khởi tạo PostgreSQL (init-databases.sql) và ClickHouse (clickhouse.xml)
├── scripts/                    # Công cụ kiểm tra chất lượng & kiểm thử tự động
│   ├── check.py                # Chạy Ruff lint/format và bộ unittest (offline / integration)
│   ├── verify.py               # Tự động dựng cụm Docker cô lập và chạy kiểm thử 12 bước
│   └── verify.ps1              # Wrapper chạy verify.py trên Windows PowerShell
├── tests/                      # Bộ kiểm thử tự động (unit, DB integration, dashboard, failure scenarios)
└── docs/                       # Tài liệu kiến trúc, từ điển dữ liệu, ánh xạ, vận hành và bằng chứng kiểm thử
```

---

## 6. Tài liệu kỹ thuật và bằng chứng kiểm thử

- **Tài liệu thiết kế & vận hành:**
  - [Kiến trúc hệ thống](docs/architecture.md) · [Ánh xạ nguồn–đích](docs/mapping.md) · [Từ điển dữ liệu](docs/data_dictionary.md) · [Hợp đồng dữ liệu](docs/data_contract.md) · [Dòng chảy dữ liệu](docs/data_lineage.md) · [Chất lượng dữ liệu](docs/data_quality.md) · [Runbook vận hành](docs/runbook.md) · [Phạm vi bảo mật](SECURITY.md)
- **Hướng dẫn thực nghiệm chi tiết (Tiếng Việt):**
  - [Hướng dẫn thực thi bạch hóa Chương 3](huong_dan_thuc_thi_chuong_3.md) · [Tập lệnh thực thi Chương 3](commands_chuong_3.md) · [Kiểm thử chịu lỗi với 3 batch CSV](docs/kiem_thu_chiu_loi_va_tang_dan.md)
- **Kết quả đo kiểm & bằng chứng:** Xem [docs/verification/README.md](docs/verification/README.md) và [phương pháp luận benchmark](docs/benchmark.md). Trên tập dữ liệu lớn lịch sử (~5,72–5,76 triệu dòng nguồn, [docs/verification/benchmark.md](docs/verification/benchmark.md)), ClickHouse đạt tốc độ truy vấn nhanh hơn PostgreSQL từ **1,245×** (`Q2`) đến **31,88×** (`Q7`: 7.111,6 ms xuống 223,1 ms) và **11,677×** (`Q5 CUBE`). Các phép kiểm chứng nâng cấp gần nhất với `scripts/verify.py` (tập dữ liệu nhỏ 5.000 lượt ghi danh, 12 bước E2E) và `scripts/check.py --fail-on-skip` (Ruff + 69 unit tests offline) đều vượt qua không lỗi.
