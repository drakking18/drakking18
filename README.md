# Xin chào, tôi là Trọng Mạnh (`drakking18`) 👋

**Sinh viên ngành Cơ Kỹ Thuật | Định hướng Mô phỏng Cơ học, Động học & Điều khiển Robot**

Tôi tập trung vào việc chuyển hóa các bài toán lý thuyết cơ kỹ thuật thành phần mềm điều khiển trực quan: sử dụng **MATLAB** để xây dựng, kiểm chứng lõi toán học và phát triển **Python** để đóng gói thành ứng dụng Web điều khiển cánh tay robot.

---

### 🧠 Lõi Thuật Toán Động Học D-H (Phát triển trên MATLAB)
Thay vì dùng các thư viện hộp đen có sẵn, tôi tự xây dựng bộ giải động học từ nền tảng ma trận chuyển đổi đồng nhất **Denavit-Hartenberg (D-H)** để làm chủ hoàn toàn chuyển động của tay máy nhiều bậc tự do (6-DOF):
- **Động học thuận & nghịch 6D:** Xác định chính xác đồng thời cả **tọa độ vị trí** $[x, y, z]$ lẫn **hướng tiếp cận** (Roll, Pitch, Yaw) của đầu công tác.
- **Thuật toán giải nghịch lai (Hybrid Solver):** Kết hợp **phương pháp Giải tích** (cho tốc độ phản hồi tức thời ở các cấu hình $\le 3$ khớp hoặc cấu trúc đặc biệt) và **lặp số Ma trận Jacobian** (tự động hội tụ nghiệm cho tay máy tổng quát $> 3$ khớp).
- **Ma trận công cụ & An toàn công nghiệp:** Tích hợp ma trận biến đổi đầu công cụ (TCP) và bộ ràng buộc thực tế (giới hạn góc khớp cơ học, vùng làm việc cầu an toàn $R_{safe}$, chống tự va chạm giữa các khâu).

---

### 🌐 Hệ Sinh Thái Dự Án Trọng Tâm (Từ Lý Thuyết Đến Ứng Dụng Web)

| Dự án | Nền tảng | Vai trò trong hệ thống |
| :--- | :--- | :--- |
| **[CODE_PYTHON_FOR_ARM_ROBOT](https://github.com/drakking18/CODE_PYTHON_FOR_ARM_ROBOT)** | `Python` `NumPy` `SciPy` `Web UI` | **Ứng dụng Web điều khiển & mô phỏng 3D:** Chuyển thể toàn bộ lõi thuật toán D-H 6D từ MATLAB sang Python, cung cấp giao diện Web tương tác thời gian thực để thiết lập thông số, tinh chỉnh ràng buộc và sẵn sàng kết nối phần cứng robot thật. |
| **[CODE_MATLAB_FOR_ARM_ROBOT](https://github.com/drakking18/CODE_MATLAB_FOR_ARM_ROBOT)** | `MATLAB` | **Thư viện lõi & Kiểm chứng thuật toán:** Thiết kế, mô phỏng không gian làm việc 3D, kiểm thử độ hội tụ của bộ Giải tích/Jacobian và chuẩn hóa các điều kiện biên cơ khí. |
| **[Arduino-Practice-Projects](https://github.com/drakking18/Arduino-Practice-Projects)** | `Arduino` `C++` `EasyEDA` | **Thực hành Hệ thống Nhúng & Thiết kế Mạch:** Chuỗi dự án làm chủ phần cứng từ tín hiệu số/tương tự, cảm biến, giao tiếp module đến cơ cấu chấp hành, kèm sơ đồ nguyên lý chuẩn kỹ thuật và mã nguồn điều khiển. |

---

### 🛠 Công Cụ & Kỹ Năng Chuyên Môn
- **Mô phỏng & Tính toán kỹ thuật:** MATLAB, SolidWorks (mô hình hóa cơ khí & thông số hình học).
- **Lập trình & Phát triển ứng dụng:** Python (NumPy, SciPy), xây dựng giao diện Web điều khiển ngoại tuyến, Git & GitHub.
- **Hệ thống nhúng & Thiết kế mạch:** Lập trình vi điều khiển Arduino (C/C++), thiết kế sơ đồ nguyên lý (EasyEDA), giao tiếp cảm biến & cơ cấu chấp hành.
