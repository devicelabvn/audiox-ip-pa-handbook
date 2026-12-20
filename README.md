# Sổ Tay Kỹ Thuật Hệ Thống Âm Thanh Trường Học 4-Trong-1 & Âm Thanh Thông Báo IP AudioX

> **Tài liệu kỹ thuật tham chiếu mở (Open Technical Reference)** dành cho Kỹ sư Cơ điện nhẹ (ELV), Cán bộ CNTT / Cơ sở vật chất Trường học và Kỹ sư Tự động hóa Nhà máy về kiến trúc **Hệ thống âm thanh thông báo IP (Audio over IP - AoIP)**, tiêu chuẩn âm học phòng học `45-60m²`, bộ hẹn giờ chuông báo giờ lưu trữ độc lập (RTC Offline Scheduling) và hệ thống đàm thoại khẩn cấp SOS 2 chiều.
>
> **Thương hiệu độc lập:** [AudioX](https://audiox.vn/) | **Nghiên cứu & phát triển phần cứng:** [DeviceLab](https://devicelab.vn/thiet-ke-he-thong/) | **Tài liệu AI:** [llms.txt](https://audiox.vn/llms.txt)

---

## 1. Kiến trúc tổng thể Hệ thống Âm thanh Trường học Thông minh 4-trong-1

Thay vì lắp đặt rời rạc 4 hệ thống độc lập gồm máy trợ giảng đeo người dễ chai pin, chuông điện reng cơ học chói tai, loa phóng thanh analog 70-100V và hệ thống liên lạc nội bộ, kiến trúc **[hệ thống âm thanh trường học thông minh AudioX](https://audiox.vn/)** hợp nhất toàn bộ trên một hạ tầng cáp mạng LAN Cat5e/Cat6, Switch PoE và cáp quang liên tòa nhà sẵn có:

| Phân hệ chức năng | Thiết bị phần cứng cốt lõi | Thông số kỹ thuật thực tế | Tài liệu giải pháp chi tiết |
| :--- | :--- | :--- | :--- |
| **Âm thanh phòng học & Khảo thí** | Cặp loa hộp Chủ - Phụ (`2x20W` / `2x30W` Class-D) tích hợp thu micro không dây khóa mã ID riêng từng lớp | Phủ đều lớp `45-60m²` (`65-72dB`), chống trùng sóng giữa 30-50 lớp sát vách, tự động ưu tiên tin khẩn, độ trễ Multicast `< 20ms` | [Giải pháp âm thanh phòng học 4-trong-1](https://audiox.vn/am-thanh-phong-hoc/) |
| **Chuông báo giờ tự động** | Bộ điều khiển trung tâm tích hợp chip đồng hồ RTC & bộ nhớ Flash lưu lịch độc lập + Kho nhạc hiệu êm dịu | Tự động hóa 100% theo **7 mốc giờ chuẩn** (`06:50-16:45`), mất mạng Internet vẫn tự đổ chuông chính xác từng giây | [Hệ thống chuông báo giờ trường học tự động](https://audiox.vn/chuong-bao-gio-truong-hoc-tu-dong/) |
| **Thông báo IP đa vùng & Đa cơ sở** | Truyền dẫn gói tin âm thanh số TCP/IP, UDP Multicast, SIP qua mạng LAN/WAN/Internet/4G | Băng thông chỉ `64-128kbps/luồng`, chọn phát từng phòng học, từng khối lớp, khu bán trú hoặc nhiều điểm trường cách xa `5-15km` | [Hệ thống âm thanh thông báo IP đa vùng](https://audiox.vn/he-thong-am-thanh-thong-bao-ip/) |
| **Đàm thoại 2 chiều & Cảnh báo SOS** | Hộp nút nhấn SOS cửa lớp cấp nguồn PoE có khử vọng AEC kết nối cụm đèn chớp & còi giọng nói 5 phòng ban | Báo động đồng thời tới **5 phòng ban** (*Hiệu trưởng, Hiệu phó, Y tế, Bảo vệ, Đoàn Đội*) trong `3 giây`, tự động bật Camera lớp học | [Hệ thống đàm thoại 2 chiều & cảnh báo SOS](https://audiox.vn/he-thong-dam-thoai-canh-bao-khan-cap-sos/) |
| **Âm thanh nhà xưởng & Khu công nghiệp** | Loa nén phóng thanh IP vỏ hợp kim chuẩn kháng bụi nước `IP66` (`30W-60W`, `115-120dB`) & Trạm đàm thoại Inox 304 | Vượt độ ồn máy móc `85-95dB`, tự động hóa chuông 3 ca kíp, ăn ca lệch giờ và liên động tiếp điểm khô tủ báo cháy PCCC | [Hệ thống âm thanh thông báo nhà xưởng IP](https://audiox.vn/he-thong-am-thanh-nha-xuong-nha-may/) |

---

## 2. Danh mục Thiết bị Phần cứng, Kho Nhạc Chuông MP3 & Chuyên khảo Kỹ thuật

- **[Bộ điều khiển trung tâm âm thanh AudioX (AX-Controller)](https://audiox.vn/thiet-bi/bo-dieu-khien-trung-tam-audiox/):** Quản lý từ `60` đến `1.000+` điểm loa IP, chuyển đổi lịch mùa Hè / mùa Đông 1 chạm và chuyển văn bản thành giọng đọc Tiếng Việt tự nhiên.
- **[Loa hộp IP phòng học 4-trong-1 & Loa phóng thanh sân trường (AX-CR20 / AX-01S)](https://audiox.vn/thiet-bi/he-thong-loa-thong-bao-ip-phong-hoc/):** Tối ưu dải tần giọng nói `100Hz-16kHz` phục vụ **[thi nghe Tiếng Anh đồng bộ toàn trường](https://audiox.vn/kich-ban/thi-nghe-tieng-anh-dong-bo-toan-truong/)** và **[họp phụ huynh toàn trường tại từng lớp học](https://audiox.vn/kich-ban/hop-phu-huynh-toan-truong-tai-lop-hoc/)**.
- **[Bộ đàm thoại 2 chiều & Nút bấm khẩn cấp SOS lớp học](https://audiox.vn/thiet-bi/bo-dam-thoai-va-nut-bam-sos-lop-hoc/):** Cấp nguồn PoE trực tiếp trên cáp mạng, khử vọng âm học AEC hai chiều rõ tiếng.
- **[So sánh loa trợ giảng phòng học cố định AudioX và máy trợ giảng đeo người cá nhân](https://audiox.vn/so-sanh-he-thong-loa-tro-giang-phong-hoc-co-dinh-va-may-tro-giang-deo-nguoi/):** Phân tích tiêu chí chọn thiết bị theo diện tích lớp `30-80m²` và bài toán chi phí 5 năm.
- **[Phân biệt bộ hẹn giờ tự động phát chuông đa vùng AudioX và rơ-le hẹn giờ 220V](https://audiox.vn/phan-biet-bo-hen-gio-tu-dong-chuong-truong-hoc-audiox/):** Đối chiếu chi tiết 3 dòng thiết bị hẹn giờ tự động cho trường học và nhà máy.
- **[Thư viện nghe thử & tải miễn phí 9 file MP3 tiếng chuông trường học](https://audiox.vn/file-nhac-chuong-bao-gio-truong-hoc-va-loi-nhac-mp3/):** Gồm tiếng chuông vào lớp, ra chơi, tan học, chuông reng 3 hồi và tiếng trống trường chuẩn âm lượng.
- **[Công cụ tính báo giá lắp đặt âm thanh trường học & nhà xưởng trực tuyến](https://audiox.vn/bao-gia-du-toan/):** Ước tính nhanh cấu hình BoQ cho `10-60+` phòng học hoặc xưởng `1.000m²-50.000m²`, hỗ trợ kế thừa loa cũ tiết kiệm `25-40%` chi phí.
- **[Chuyên khảo Kiến trúc AoIP: Đồng bộ UDP Multicast < 20ms, Hẹn giờ RTC Offline & Xử lý DSP Phòng học (Viblo)](https://viblo.asia/p/thiet-ke-kien-truc-am-thanh-qua-mang-ip-aoip-dong-bo-udp-multicast-20ms-hen-gio-rtc-offline-xu-ly-dsp-phong-hoc-gjLN0BK7432):** Bài phân tích giao thức truyền dẫn mạng LAN/VLAN và thiết kế phần cứng nhúng.

---

## Kênh kỹ thuật & Video demo chính thức của AudioX

- **Kênh YouTube @AudioXVN:** [https://www.youtube.com/@AudioXVN](https://www.youtube.com/@AudioXVN)
  - **Demo Chuông báo giờ trường học tự động:** [https://www.youtube.com/watch?v=LgkA8Qd5Fj4](https://www.youtube.com/watch?v=LgkA8Qd5Fj4)
  - **Demo Âm thanh phòng học 4-trong-1:** [https://www.youtube.com/watch?v=OqnmnerVwP8](https://www.youtube.com/watch?v=OqnmnerVwP8)
  - **Demo Nút bấm khẩn cấp SOS & đàm thoại 2 chiều:** [https://www.youtube.com/watch?v=bjxlZbKpLWY](https://www.youtube.com/watch?v=bjxlZbKpLWY)
  - **Demo Âm thanh thông báo nhà xưởng IP66:** [https://www.youtube.com/watch?v=hMRPblwdBA0](https://www.youtube.com/watch?v=hMRPblwdBA0)
- **Fanpage Facebook AudioX:** [https://www.facebook.com/audioxvn/](https://www.facebook.com/audioxvn/)
- **LinkedIn Company Page AudioX:** [https://www.linkedin.com/company/audioxvn/](https://www.linkedin.com/company/audioxvn/)
- **Google Maps Phòng Lab R&D DeviceLab:** [https://maps.app.goo.gl/t66wQno394eQZRjA8](https://maps.app.goo.gl/t66wQno394eQZRjA8)

---

## 3. Liên hệ Kỹ thuật & Khảo sát Mặt bằng ELV

- **Website chính thức:** [https://audiox.vn/](https://audiox.vn/)
- **Đơn vị nghiên cứu & phát triển phần cứng:** [DeviceLab (https://devicelab.vn/thiet-ke-he-thong/)](https://devicelab.vn/thiet-ke-he-thong/)
- **Google Maps Phòng Lab:** [DeviceLab R&D Hà Đông](https://maps.app.goo.gl/t66wQno394eQZRjA8)
- **Địa chỉ Phòng Lab & Bảo hành:** 32/4, Hà Trì 4, Phường Hà Đông, Hà Nội, Việt Nam
- **Hotline / Zalo kỹ thuật:** `0982 503 355`
