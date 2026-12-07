# BƯỚC 5: So sánh CI (Bài 7) vs CD (Bài 8) & Pipeline Hoàn chỉnh

## 1. Bảng So sánh Chi tiết CI vs CD

| Tiêu chí | CI — Tích hợp Liên tục (Bài 7) | CD — Phát hành Liên tục (Bài 8) |
|----------|-------------------------------|--------------------------------|
| **Mục đích** | Tự động build, kiểm tra chất lượng và phát hiện lỗi sớm khi gộp code | Tự động đóng gói container, đẩy lên registry và triển khai ứng dụng tới môi trường chạy thực tế |
| **Đầu vào (Input)** | Source code mới được commit/push lên Git repository | Code/Artifact đã vượt qua toàn bộ các bước kiểm thử của CI |
| **Đầu ra (Output)** | Gói phần mềm / Artifact đã kiểm chứng (`.jar`, build bundle, test report) | Docker Image trên Registry (Docker Hub) & Container đang chạy thực tế |
| **Công cụ tiêu biểu** | Git, Jenkins, Maven / npm test, SonarQube, Nexus | Docker, Docker Compose, Docker Hub, Jenkins CD, Nginx, Kubernetes |
| **Câu hỏi trả lời** | *"Code mới có an toàn để merge vào nhánh chính không?"* | *"Bản build này đã sẵn sàng phục vụ người dùng trên môi trường đích chưa?"* |
| **Tần suất thực thi** | Mỗi lần lập trình viên commit / tạo Pull Request | Mỗi khi pipeline CI hoàn tất thành công (hoặc theo lịch phát hành) |
| **Ý nghĩa khi thất bại** | Mã nguồn có lỗi cú pháp, lỗi logic (unit test fail) hoặc vi phạm chất lượng code | Quá trình đóng gói image, đẩy registry, cấu hình hạ tầng hoặc khởi chạy container gặp sự cố |

---

## 2. Luồng Kết nối CI (Bài 7) → CD (Bài 8)

```
Developer Push Code (GitHub)
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│ PHẦN CI (Bài 7): Checkout ──▶ Install & Lint ──▶ Test   │
└─────────────────────────────────────────────────────────┘
        │ (Pass)
        ▼
┌─────────────────────────────────────────────────────────┐
│ PHẦN CD (Bài 8): Docker Build ──▶ Scan ──▶ Push ──▶     │
│                  Deploy Container ──▶ Verify (/health)  │
└─────────────────────────────────────────────────────────┘
```

---

## 3. CI + CD Combined Pipeline (`Jenkinsfile.ci-cd`)

Xem tệp `Jenkinsfile.ci-cd` đi kèm để tham khảo pipeline thống nhất kết hợp cả các bước kiểm thử CI (cài đặt dependencies, kiểm tra cú pháp & health test) và các bước phát hành CD (Multi-stage Docker Build, Scan, Push Docker Hub, Deploy & Verify).
