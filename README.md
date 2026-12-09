# Lab 2: Thiết lập Môi trường DevOps & Áp dụng Nguyên tắc CALMS

[![Lab 2 DevOps Verification](https://github.com/tudavid9a-stack/lab2/actions/workflows/lab2-verify.yml/badge.svg)](https://github.com/tudavid9a-stack/lab2/actions/workflows/lab2-verify.yml)

## Thông tin Sinh viên
- **Họ và tên:** Lê Anh Tú
- **Lớp:** KTPM K22B
- **MSSV:** DTC235180185
- **GitHub:** https://github.com/tudavid9a-stack

## Cấu trúc Thư mục

```text
lab2/
├── .github/workflows/
│   └── lab2-verify.yml        # GitHub Actions kiểm tra automation script & Docker app
├── configs/
│   ├── Dockerfile             # Đóng gói Node.js app (node:18-alpine)
│   ├── package.json           # Khai báo metadata & script start
│   ├── server.js              # HTTP server trả về JSON tại cổng 3000
│   ├── setup-dev-env.ps1      # Automation script cho Windows (PowerShell)
│   └── setup-dev-env.sh       # Automation script cho Linux/macOS (Bash)
├── scripts/
│   └── verify.sh              # Script kiểm tra cấu hình Lab 2
├── devops-check.sh            # Script kiểm tra toolchain (VS Code, Git, Docker, Node.js)
├── ho_ten_mssv.txt            # Thông tin sinh viên
├── .gitignore
└── README.md
```

---

## Bước 1: Kiểm tra DevOps Toolchain

Chạy `devops-check.sh` để kiểm tra phiên bản các công cụ cốt lõi (`VS Code`, `Git`, `Docker`, `Node.js`):

```bash
bash devops-check.sh
```

---

## Bước 2: Automation — Giải pháp Tự động hóa Môi trường Dev

### Bài toán
Team có 5 developer. Mỗi lần có thành viên mới tham gia, việc hướng dẫn cài đặt công cụ, tạo cấu trúc thư mục dự án, khởi tạo Git và file cấu hình mất tới **2 giờ** và dễ xảy ra sai sót thủ công.

### Giải pháp
Viết **script tự động hóa thiết lập môi trường** (`configs/setup-dev-env.sh` cho Linux/macOS và `configs/setup-dev-env.ps1` cho Windows PowerShell):
1. Tự động kiểm tra các công cụ tiên quyết (`git`, `node`).
2. Tự động khởi tạo cấu trúc thư mục chuẩn (`src/`, `tests/`, `docs/`).
3. Tự động chạy `git init` nếu chưa có repository Git.
4. Tự động sinh các file cấu hình mặc định (`.gitignore`, `README.md`).

Nhờ áp dụng nguyên tắc **Automation**, thời gian onboarding thành viên mới giảm từ **2 giờ xuống còn vài giây** với một lệnh duy nhất:

```bash
# Linux / macOS / Git Bash
bash configs/setup-dev-env.sh

# Windows PowerShell
.\configs\setup-dev-env.ps1
```

---

## Bước 3: Lean — Đóng gói Ứng dụng với Docker

Để loại bỏ vấn đề **"It works on my machine"** (khác OS, khác phiên bản Node.js giữa Windows/macOS/Linux), ứng dụng Node.js được đóng gói bằng `configs/Dockerfile` dựa trên `node:18-alpine`.

### Build và chạy container

```bash
cd configs
docker build -t devops-lab2-app .
docker run -d -p 3000:3000 --name lab2-app devops-lab2-app
curl http://localhost:3000
```

**Kết quả JSON trả về:**

```json
{
  "message": "Hello from Docker!",
  "lab": "DevOps Lab 2 — Lean Principle",
  "timestamp": "2026-...",
  "node_version": "v18.x.x",
  "platform": "linux"
}
```

**Nhận xét khi chia sẻ image `devops-lab2-app` cho developer khác:**
Dù developer khác sử dụng Windows, macOS hay Linux và chưa cài đúng phiên bản Node.js trên máy host, khi chạy image `devops-lab2-app` trong Docker container, ứng dụng đều chạy trên cùng runtime `Node.js v18` và nền tảng `linux`, trả về kết quả giống hệt nhau trong vài giây.

---

## Bước 4: DevOps Toolchain Map & Tổng kết CALMS

### 4.1 Sơ đồ DevOps Toolchain Map

```mermaid
flowchart LR
    Plan["1. Plan<br/>GitHub Projects / Jira"] --> Code["2. Code<br/>VS Code + Git + GitHub"]
    Code --> Build["3. Build<br/>Maven / npm / Docker Build"]
    Build --> Test["4. Test<br/>Postman & Newman / JUnit / SonarQube / OWASP ZAP"]
    Test --> Artifact["5. Release / Artifact<br/>Nexus / Docker Hub"]
    Artifact --> Deploy["6. Deploy<br/>Terraform + Ansible + Docker / Kubernetes"]
    Deploy --> CI["7. CI/CD Orchestration<br/>GitHub Actions / Jenkins"]
    CI --> Monitor["8. Operate & Monitor<br/>Prometheus / Grafana / Logs"]
```

### 4.2 Bảng Công cụ DevOps đã học

| Giai đoạn | Công cụ | Đã dùng ở lab nào? | Mục đích |
|-----------|---------|:------------------:|----------|
| **Plan** | GitHub Projects | — | Quản lý task, roadmap |
| **Code** | Git + GitHub | Lab 1, 5 | Quản lý mã nguồn |
| **Code** | VS Code | Lab 2 | IDE lập trình |
| **Build** | Maven | Lab 7 | Build Java project |
| **Test** | Postman / Newman | Lab 6 | Kiểm thử API tự động |
| **Test** | SonarQube | Lab 6, 7 | Phân tích mã nguồn tĩnh |
| **Test** | OWASP ZAP | Lab 6 | Kiểm thử bảo mật |
| **Deploy** | Docker | Lab 2, 7, 8 | Container hóa ứng dụng |
| **Deploy** | Terraform | Lab 3 | Infrastructure as Code (IaC) |
| **Deploy** | AWS | Lab 3 | Hạ tầng Cloud |
| **CI/CD** | GitHub Actions | Lab 1, 2, 8 | Tự động kiểm thử & deploy |
| **CI/CD** | Jenkins | Lab 7, 8 | Điều phối CI/CD pipeline |
| **Artifact** | Nexus | Lab 7 | Lưu trữ và quản lý artifact |

### 4.3 Tổng kết CALMS trong Thực tế

| Nguyên tắc | Đã áp dụng thực tế | Lab nào? |
|-----------|--------------------|:--------:|
| **C**ulture | Team workflow với Git Flow + Code Review | Lab 5 |
| **A**utomation | CI/CD pipeline tự động deploy website | Lab 1 |
| **A**utomation | Script `setup-dev-env.sh` / `setup-dev-env.ps1` tự động hóa thiết lập môi trường dev trong vài giây | Lab 2 |
| **L**ean | Docker — môi trường nhất quán mọi nơi, loại bỏ "It works on my machine" | Lab 2 |
| **L**ean | Infrastructure as Code — không cấu hình hạ tầng thủ công | Lab 3 |
| **M**easurement | Test reports (Newman, SonarQube metrics) | Lab 6 |
| **M**easurement | Pipeline duration, success rate | Lab 7 |
| **S**haring | Code Review trên GitHub | Lab 5 |
| **S**haring | Toolchain map & README — chia sẻ kiến thức trong team | Lab 2 |

---

## Bước 5: CALMS Self-Assessment

### 5.1 Tự đánh giá DevOps Maturity (Thang điểm 1–5)

| Nguyên tắc | 1 (Yếu) | 3 (Trung bình) | 5 (Xuất sắc) | Điểm tự đánh giá |
|-----------|---------|----------------|--------------|:----------------:|
| **C**ulture | Dev vs Ops đổ lỗi cho nhau | Dev với Ops ngồi chung team | Mọi người cùng chịu trách nhiệm production | **4 / 5** |
| **A**utomation | Deploy thủ công 100% | Có CI/CD cho 1 số project | Toàn bộ pipeline tự động | **4 / 5** |
| **L**ean | Setup môi trường mất > 1 ngày | Có script, Docker 1 phần | 1 lệnh → môi trường sẵn sàng | **4 / 5** |
| **M**easurement | Không biết app có đang chạy không | Có monitoring cơ bản | Dashboard real-time + alert | **3 / 5** |
| **S**haring | Mỗi người tự biết, không document | Có wiki nội bộ | Code review + post-mortem + knowledge sharing | **4 / 5** |
| **TỔNG** | | | | **19 / 25** |

### 5.2 Kế hoạch Cải thiện (3 hành động cụ thể)

1. **Chuẩn hóa Measurement & Monitoring:** Tích hợp health-check, metrics (Prometheus/Grafana) và thông báo cảnh báo tự động khi pipeline hoặc dịch vụ gặp sự cố.
2. **Tối ưu hóa Automation & Lean:** Mở rộng việc dùng Docker Compose và GitHub Actions cho tất cả bài tập/dự án cá nhân để chỉ cần 1 lệnh là dựng xong toàn bộ môi trường.
3. **Nâng cao Sharing & Culture:** Duy trì viết `README.md` rõ ràng, áp dụng chuẩn Conventional Commits và thực hiện Code Review chi tiết trên mọi Pull Request.
