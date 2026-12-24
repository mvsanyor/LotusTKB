<p align="center">
  <img src="./assets/image/logo.png" alt="LotusTKB" width="320">
</p>

<h1 align="center">LotusTKB – Phần mềm xếp thời khóa biểu cho trường phổ thông</h1>

<p align="center">
  <strong>Xếp thời khóa biểu khoa học, tối ưu.</strong><br>
  Miễn phí cho giáo dục · Windows 10/11 (64-bit) · Không quảng cáo · Bảo mật dữ liệu nội bộ
</p>

<p align="center">
  <a href="https://github.com/mvsanyor/LotusTKB/releases/download/v1.1.0/LotusTKB_Setup.exe"><strong>⬇️ Tải trực tiếp LotusTKB v1.1.0 (.exe)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://mvsanyor.github.io/LotusTKB/">🌐 Trang giới thiệu</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/mvsanyor/LotusTKB/releases">📦 Tất cả phiên bản</a>
  &nbsp;·&nbsp;
  <a href="https://youtu.be/m6-4Sf6lZvU">▶️ Video hướng dẫn</a>
</p>

<p align="center">
  <img src="./assets/image/man-hinh-trang-chu.jpg" alt="Giao diện trang chủ LotusTKB" width="900">
</p>

---

## ⬇️ Tải về & Thông tin bản phát hành mới nhất

| Thông tin | Chi tiết |
| :--- | :--- |
| **Phiên bản** | **v1.1.0** |
| **Link tải trực tiếp** | **[Tải LotusTKB_Setup.exe (v1.1.0)](https://github.com/mvsanyor/LotusTKB/releases/download/v1.1.0/LotusTKB_Setup.exe)** |
| **Dung lượng** | `99.319.751 bytes` (~94,7 MB) |
| **Hệ điều hành** | Windows 10 / 11 (64-bit) |
| **Thư viện nền** | Đã tích hợp sẵn (.NET 10 Self-Contained & Visual C++ x64) — cài xong dùng ngay |
| **Kiểm tra toàn vẹn (SHA-256)** | `d46af1df38b3548371cda86ba5ff8397ace5c91e286fb0928426cccef1f20c2f` |

> **Kiểm tra SHA-256 sau khi tải (tùy chọn, trên PowerShell):**
> ```powershell
> Get-FileHash .\LotusTKB_Setup.exe -Algorithm SHA256
> ```
> Mã trả về khớp với chuỗi SHA-256 ở bảng trên nghĩa là tệp cài đặt nguyên vẹn, đúng bản phát hành chính thức.

---

## ✨ Điểm mới trong phiên bản v1.1.0

- **Hạn chế đổi môn học trong buổi cho giáo viên:** bổ sung tùy chọn cấu hình toàn trường (3 mức độ) giúp giảm số lần giáo viên phải chuyển môn trong cùng một buổi dạy.
- **Tách riêng mức độ tối ưu tiết trống giáo viên:** cho phép tinh chỉnh độc lập giữa tối ưu tiết trống **trong buổi** và **trong tuần**, đồng thời gom gọn các tùy chọn tối ưu tiết dạy giáo viên.
- **Bộ cài gọn nhẹ & ổn định hơn:** tích hợp trực tiếp thư viện nền Microsoft Visual C++ (x64) vào ứng dụng, giảm khoảng 18 MB dung lượng bộ cài và không cần chạy trình cài `VC_redist` riêng; bổ sung kiểm tra, cảnh báo rõ ràng nếu máy bị thiếu thư viện nền khi mở app hoặc khi chạy xếp lịch.

---

## 🌟 Tính năng nổi bật

- **Phù hợp thực tế trường phổ thông Việt Nam:** hỗ trợ Tiểu học, THCS và THPT; đáp ứng mô hình dạy **2 buổi/ngày** và linh hoạt số ngày học trong tuần (5, 6 hoặc 7 ngày).
- **Quản lý nhiều điểm trường & phòng bộ môn:** sắp xếp giáo viên dạy liên điểm trường có tính thời gian di chuyển; hỗ trợ phòng bộ môn và sân bãi đa năng theo sức chứa từng môn.
- **Hệ thống 35 ràng buộc đầy đủ:** bao quát các ràng buộc về giáo viên, học sinh/lớp học, môn học, dạy ghép nhiều lớp và cài đặt chung toàn trường.
- **Tối ưu đồng thời cho học sinh và giáo viên:**
  - *Học sinh:* giảm số buổi học, lớp học không trống tiết, cân bằng độ khó môn học trong ngày.
  - *Giáo viên:* gom buổi dạy, gom ngày nghỉ liên tục, hạn chế tiết trống, hạn chế đổi môn trong buổi, đáp ứng linh hoạt lịch bận và nghỉ chuyên môn.
- **Xếp linh hoạt, kế thừa kết quả:** cho phép cố định (ghim) nhanh từng tiết trực tiếp trên lưới tổng quát; lần xếp sau kế thừa ưu điểm từ phương án trước; hỗ trợ lưu nhiều phương án để đối chiếu.
- **Nhập liệu nhanh & xuất bản đẹp mắt:** hỗ trợ dán dữ liệu trực tiếp từ Excel; xuất thời khóa biểu tổng quát ra **Excel**, xuất phiếu lịch dạy giáo viên và lịch học từng lớp ra **PDF** rõ nét, sẵn sàng ban hành.

---

## 🧭 Quy trình sử dụng 5 bước

1. **Thiết lập danh mục nhà trường:** số ngày học, thời gian học, điểm trường, dãy phòng học, phòng bộ môn, danh sách giáo viên, lớp học và môn học.
2. **Phân công giảng dạy:** nhập toàn bộ phân công chuyên môn tập trung tại một bảng duy nhất (hỗ trợ dán từ Excel) cùng bảng quy định số tiết dạy.
3. **Thiết lập ràng buộc:** cấu hình 35 ràng buộc cho giáo viên, học sinh, môn học và cài đặt tối ưu chung toàn trường.
4. **Xếp thời khóa biểu:** chọn chế độ xếp phù hợp, theo dõi tiến trình và lưu nhiều phương án để so sánh.
5. **Xuất file thời khóa biểu:** xuất bảng tổng quát ra Excel, xuất phiếu lịch dạy giáo viên và lịch học lớp ra PDF.

Xem trực quan toàn bộ quy trình tại **[Video hướng dẫn sử dụng LotusTKB trên YouTube](https://youtu.be/m6-4Sf6lZvU)** hoặc xem ảnh từng bước trên **[trang giới thiệu](https://mvsanyor.github.io/LotusTKB/)**.

---

## 🔐 Bảo mật & Quyền riêng tư

- **Xử lý ngoại tuyến 100%:** toàn bộ dữ liệu giáo viên, lớp học và thời khóa biểu nằm trên máy tính của nhà trường, không tải lên máy chủ xử lý.
- **Tệp dữ liệu `.ltkb` mã hóa 2 lớp:** nén và mã hóa **AES-256-GCM**, hỗ trợ đặt mật khẩu bảo vệ dẫn xuất bằng **PBKDF2**. Khi đã đặt mật khẩu, chỉ người giữ mật khẩu mới mở được tệp.
- **Không thu thập dữ liệu chuyên môn:** phần mềm chỉ kết nối kiểm tra phiên bản mới một cách ẩn danh, không thu thập thông tin cá nhân hay nội dung thời khóa biểu.

---

## 🛠️ Hướng dẫn cài đặt

1. Tải tệp **[LotusTKB_Setup.exe (v1.1.0)](https://github.com/mvsanyor/LotusTKB/releases/download/v1.1.0/LotusTKB_Setup.exe)** từ kênh GitHub Releases chính thức ở trên.
2. Mở tệp cài đặt, đọc và đồng ý điều khoản sử dụng (EULA), chọn thư mục cài đặt rồi bấm **Cài đặt**.
3. Sau khi hoàn tất, mở **LotusTKB** từ lối tắt trên Desktop hoặc Start Menu.

> **Lưu ý về cảnh báo Windows SmartScreen:** Do LotusTKB là phần mềm miễn phí cho giáo dục và chưa mua chứng chỉ ký số thương mại (Code Signing), Windows có thể hiển thị màn hình xanh *"Windows protected your PC"* khi mở bộ cài lần đầu. Nếu bạn đã tải đúng từ link GitHub chính thức (và mã SHA-256 khớp bảng trên), hãy bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để tiếp tục cài đặt.

---

## 📄 Giấy phép & Liên hệ

- **Thỏa thuận cấp phép người dùng (EULA):** [Xem bản HTML](./assets/eula.html) · [Xem bản văn bản](./assets/EULA.txt)
- **Tác giả:** Mai Văn Sanyor
- **Liên hệ góp ý / báo lỗi:** `mvsanyor@gmail.com`

> **Lưu ý về bản quyền:** Kho lưu trữ này chỉ dùng làm trang giới thiệu và kênh phát hành bộ cài chính thức của **LotusTKB**. Phần mềm được cấp phép sử dụng **miễn phí cho giáo dục (phi thương mại)**, mã nguồn là **mã nguồn đóng** và thuộc quyền sở hữu trí tuệ của tác giả Mai Văn Sanyor.
