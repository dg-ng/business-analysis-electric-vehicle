# 🛵 Phân Tích Nghiệp Vụ: Quy Trình Bán Xe & Chăm Sóc Khách Hàng
### Business Analysis: Electric Vehicle Sales & Customer Care Process — Xe điện Lan Anh

Tiểu luận cuối kỳ môn **Phân Tích Nghiệp Vụ Kinh Doanh** — Đại học Kinh tế TP.HCM (UEH)

---

## 📋 Mục Lục
- [Tổng quan](#tổng-quan)
- [Giới thiệu doanh nghiệp](#giới-thiệu-doanh-nghiệp)
- [Phân tích hệ thống hiện tại](#phân-tích-hệ-thống-hiện-tại-as-is)
- [Đề xuất hệ thống mới](#đề-xuất-hệ-thống-mới-to-be)
- [Mô hình hóa yêu cầu](#mô-hình-hóa-yêu-cầu)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Công cụ sử dụng](#công-cụ-sử-dụng)

---

## Tổng Quan

Dự án thực hiện phân tích nghiệp vụ toàn diện cho doanh nghiệp **Xe điện Lan Anh** — một cửa hàng bán lẻ xe điện tại Hà Nội với hơn 15 năm hoạt động. Mục tiêu là xác định các điểm yếu trong quy trình hiện tại và đề xuất hệ thống mới giúp tối ưu hóa quy trình bán hàng và chăm sóc khách hàng.

**Phạm vi dự án:**
- Phân tích quy trình As-Is và xác định các vấn đề tồn tại
- Xây dựng quy trình To-Be cải tiến
- Mô hình hóa yêu cầu hệ thống mới
- Thiết kế prototype website mô phỏng hệ thống mới

---

## Giới Thiệu Doanh Nghiệp

**Xe điện Lan Anh** thành lập năm 2009, kinh doanh các sản phẩm:
- Xe ga 50cc, xe máy 50cc, xe máy điện, xe đạp điện
- Phụ tùng: ắc quy, sạc, phụ tùng thay thế
- Dịch vụ: sửa chữa, bảo dưỡng, thay dầu

**Triết lý kinh doanh:** *"Nói thật, làm thật, giá trị thật"*

| | |
|---|---|
| **Vision** | Trở thành cửa hàng xe điện uy tín tại Hà Nội, tiên phong ứng dụng công nghệ |
| **Mission** | Mang đến trải nghiệm mua xe điện chính hãng, bền đẹp, giá hợp lý |
| **Strategy** | Digital Transformation · Customer-Centric · Data-Driven Operations |

---

## Phân Tích Hệ Thống Hiện Tại (As-Is)

### Các vấn đề được xác định
Nhóm sử dụng **Fishbone Diagram** và **Stakeholder Power/Interest Grid** để phân tích:

- Quy trình quản lý khách hàng thủ công, dễ thất thoát thông tin
- Thiếu hệ thống theo dõi lịch bảo trì và hậu mãi
- Không có kênh thu thập phản hồi khách hàng tự động
- Hạn chế trong quản lý tồn kho và doanh số

### Stakeholder Analysis
- Phân tích 10+ stakeholder nội bộ và bên ngoài
- Xây dựng Power/Interest Grid để ưu tiên quản lý
- Xác định vai trò và mức độ ảnh hưởng của từng stakeholder

---

## Đề Xuất Hệ Thống Mới (To-Be)

### Yêu cầu hệ thống
- **Business Requirements:** Tăng độ nhận diện thương hiệu, mở rộng thị phần, đạt 90%+ mức độ hài lòng
- **Functional Requirements:** Quản lý bán hàng, CRM, lịch bảo trì, phản hồi khách hàng
- **Non-functional Requirements:** Hiệu suất, bảo mật, khả năng mở rộng

### Cải tiến chính
- Hệ thống CRM tích hợp quản lý thông tin khách hàng
- Tự động hóa gửi lịch bảo trì, hướng dẫn sử dụng
- Dashboard theo dõi tỷ lệ hài lòng, doanh số, phản hồi
- Website bán hàng với đầy đủ chức năng cho khách hàng và nhân viên

---

## Mô Hình Hóa Yêu Cầu

| Sơ đồ | Mô tả |
|---|---|
| **Use Case Diagram** | Tổng quát và chi tiết theo từng Actor |
| **ERD** | Entity Relationship Diagram cho hệ thống mới |
| **Class Diagram** | Mô hình lớp của hệ thống |
| **BPMN As-Is** | Quy trình nghiệp vụ hiện tại |
| **BPMN To-Be** | Quy trình nghiệp vụ đề xuất |
| **Rich Picture** | Mô tả tổng quan hệ thống |

---

## Cấu Trúc Thư Mục
```
business-analysis-electric-vehicle/
├── README.md
├── Report Business Analysis Electric Vehicles.pdf         # Báo cáo đầy đủ
├── DIAGRAMS/                                              # Các sơ đồ Use Case, ERD, Class Diagram
└── PICTURES/                                              # Hình ảnh prototype website

```

## Công Cụ Sử Dụng

- **Business Process Modeling:** BPMN, Rich Picture
- **Requirements Modeling:** Use Case Diagram, ERD, Class Diagram
- **Analysis Tools:** Fishbone Diagram, Stakeholder Power/Interest Grid, VMOST
- **Prototype:** Website mockup

---
## Tác Giả

[dungnguyenbo@gmail.com](mailto:dungnguyenbo@gmail.com)  
[github.com/dg-ng](https://github.com/dg-ng)
> 🏫 **Đại học Kinh tế TP.HCM (UEH)** — Trường Kinh doanh — Khoa Công nghệ Thông tin Kinh doanh
