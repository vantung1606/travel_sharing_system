# Wayfare — Hệ thống Chia sẻ Hành trình Du lịch Thông minh (Travel Sharing System)

Kho lưu trữ tổng hợp (Umbrella Repository) liên kết đầy đủ 3 thành phần mã nguồn của đồ án tốt nghiệp **Wayfare**:

| Thành phần | Công nghệ chính | Repository |
|---|---|---|
| **Backend API** | Java 21, Spring Boot 3, Spring Security (JWT + OAuth2 Google), MySQL, STOMP WebSocket, Google Gemini AI, Cloudinary | [`travel_sharing_backend`](https://github.com/vantung1606/travel_sharing_backend) |
| **Web Frontend** | React 18, Vite, Tailwind CSS, Leaflet Map, STOMP/SockJS | [`travel_sharing_frontend`](https://github.com/vantung1606/travel_sharing_frontend) |
| **Mobile App** | React Native, Expo Router, TypeScript, Google Sign-In | [`travel_sharing_mobile`](https://github.com/vantung1606/travel_sharing_mobile) |

---

## Tính năng nổi bật
- **Lập lịch trình du lịch thông minh (WanderAI):** Sinh lịch trình theo ngày/điểm đến/ngân sách/gu trải nghiệm bằng Google Gemini, đồng bộ bản đồ tọa độ địa lý và lưu trữ MySQL.
- **Quản lý hành trình & chia sẻ nhóm:** Thêm/sửa/xóa/sắp xếp điểm dừng, quản lý chi tiêu theo nhóm, mời thành viên, xuất PDF, bật/tắt công khai/riêng tư và sao chép lịch trình cộng đồng.
- **Mạng xã hội du lịch & Kiểm duyệt AI (WanderAI Shield):** Đăng bài viết kèm ảnh/video/địa điểm/lịch trình, chấm điểm an toàn nội dung tự động, tương tác thích/bình luận/lưu/theo dõi, báo cáo vi phạm.
- **Nhắn tin thời gian thực:** Chat 1-1 và chat nhóm chuyến đi qua STOMP WebSocket.
- **Hệ thống danh hiệu (XP Tier):** Tự động tính và đồng bộ 4 cấp bậc (*Tân Thủ Khám Phá*, *Lữ Hành Bạc*, *Nhà Thám Hiểm Vàng*, *Huyền Thoại Kim Cương*) xuyên suốt Web, Mobile và Admin.
- **Phân quyền & Quản trị (RBAC):** Quản trị viên & Giám sát viên (Moderator) duyệt địa điểm, xử lý báo cáo vi phạm, theo dõi nhật ký kiểm toán (`AuditLog`).

---

## Hướng dẫn clone đầy đủ cả 3 repository

```bash
git clone --recurse-submodules https://github.com/vantung1606/travel_sharing_system.git
```

Hoặc clone riêng từng repository theo bảng liên kết ở trên.
