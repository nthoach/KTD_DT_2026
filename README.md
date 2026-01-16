# KTD_DT_2026

Tài liệu giảng dạy môn Kỹ thuật Điện và Điện tử (KTD-DT) năm 2026 dành cho sinh viên ngành Công nghệ Điện tử và Ô tô (CDT & OTO).

## Mục lục
- [Giới thiệu](#giới-thiệu)
- [Cấu trúc Repository](#cấu-trúc-repository)
- [Tài liệu Giảng dạy](#tài-liệu-giảng-dạy)
- [Virtual Lab](#virtual-lab)
- [Hướng dẫn cài đặt và sử dụng phần mềm](#hướng-dẫn-cài-đặt-và-sử-dụng-phần-mềm)
- [Cách sử dụng](#cách-sử-dụng)
- [Đóng góp](#đóng-góp)
- [Liên hệ](#liên-hệ)

## Giới thiệu
Repository này chứa các tài liệu giảng dạy, bài giảng, và các module thực hành ảo cho môn học Kỹ thuật Điện và Điện tử. Nội dung được thiết kế để hỗ trợ sinh viên ngành CDT & OTO hiểu và áp dụng các khái niệm cơ bản về mạch điện, phân tích mạch, và mô phỏng.

## Cấu trúc Repository
```
KTD_DT_2026/
├── 2026_EEE_Lecture*.pdf          # Các file bài giảng PDF
├── EEE_Lecture_1_Introduction_paint.pdf  # Bài giảng vẽ tay
├── 22. Kỹ thuật điện và điện tử.pdf     # Tài liệu tham khảo
├── Sach Tham Khao/                 # Thư mục sách tham khảo
└── Virtual Lab/                    # Thư mục phòng thí nghiệm ảo
    ├── Circuits-1.1.2/             # Phiên bản phần mềm Circuits
    ├── Module-1 Node Analysis/     # Phân tích nút
    ├── Module-2 Mesh Analysis/     # Phân tích vòng
    ├── Module-3 Operational Amplifier/  # Khuyếch đại thuật toán
    ├── Module-4 RC and RL Circuits/     # Mạch RC và RL
    ├── Module-5 RLC Circuits/           # Mạch RLC
    ├── Module-6 Op-Amp with Capacitor/  # Op-Amp với tụ điện
    ├── Module-7 Sinusoidal Steady State Analysis/  # Phân tích trạng thái ổn định sinusoidal
    ├── Module-7a Frequency Response of a Circuit/   # Phản ứng tần số của mạch
    ├── Module-8 Power Calculations/     # Tính toán công suất
    ├── EE202-Circuit-Theory-main/       # Tài liệu lý thuyết mạch điện
    └── LTSpice-for-coursework-main/     # Mô phỏng LTSpice cho các bài lab
        ├── 1. I-V characteristics of Ohm's law with DC and AC inputs/
        ├── 2. RC and RL circuits/
        ├── 3. LCR Circuits/
        ├── 4. Characteristics of P-N J diode/
        ├── 5. Bipolar Junction Transistor (BJT) IV Characteristics/
        └── Project/
```

## Tài liệu Giảng dạy
- **Bài giảng chính**: Các file PDF từ Lecture 1 đến Lecture 10, bao gồm các chủ đề như Giới thiệu, Khái niệm cơ bản, Mạch AC, Mạch 3 pha, Từ trường, Máy điện.
- **Tài liệu bổ sung**: Sách "Kỹ thuật điện và điện tử" và các tài liệu tham khảo khác.

## Virtual Lab
Virtual Lab bao gồm các công cụ và tài liệu để thực hành mô phỏng mạch điện ảo. Phần này sử dụng nhiều phần mềm khác nhau để hỗ trợ học tập.

### MATLAB/Simulink Modules (Circuits-1.1.2)
Sử dụng phần mềm Circuits (phiên bản 1.1.2) để mô phỏng các mạch điện. Mỗi module bao gồm:
- File `.mlx`: Script MATLAB Live để hướng dẫn và tính toán.
- Thư mục `Simulink/`: Các file `.slx` cho mô phỏng Simulink, bao gồm ví dụ (Example) và bài tập (Exercise).

#### Các Module Chi Tiết
1. **Module-1 Node Analysis**: Phân tích nút trong mạch điện. Bao gồm các ví dụ và bài tập về giải hệ phương trình nút.
2. **Module-2 Mesh Analysis**: Phân tích vòng (mesh) trong mạch. Tập trung vào luật Kirchhoff cho vòng kín.
3. **Module-3 Operational Amplifier**: Các ứng dụng của op-amp, như khuếch đại, so sánh, và lọc.
4. **Module-4 RC and RL Circuits**: Mạch RC và RL, bao gồm đáp ứng thoáng qua và ổn định.
5. **Module-5 RLC Circuits**: Mạch RLC nối tiếp và song song, phân tích tần số và công suất.
6. **Module-6 Op-Amp with Capacitor**: Op-amp tích hợp với tụ điện, ứng dụng trong mạch tích phân và vi phân.
7. **Module-7 Sinusoidal Steady State Analysis**: Phân tích trạng thái ổn định với tín hiệu sinusoidal, sử dụng phương pháp phức.
8. **Module-7a Frequency Response**: Phản ứng tần số của mạch, bao gồm Bode plot và pha.
9. **Module-8 Power Calculations**: Tính toán công suất trong mạch AC và DC, hiệu suất và yếu tố công suất.

### LTSpice Simulations (LTSpice-for-coursework-main)
Bộ sưu tập các mô phỏng mạch sử dụng LTSpice, tương ứng với các bài lab trong khóa học ECS 327 tại IISER Bhopal. Bao gồm các file `.asc` (schematic), `.net` (netlist), và `.plt` (plot settings).

#### Các Bài Lab LTSpice
1. **1. I-V characteristics of Ohm's law with DC and AC inputs**: Đặc tính I-V của định luật Ohm với đầu vào DC và AC.
2. **2. RC and RL circuits**: Mạch RC và RL, đáp ứng thoáng qua.
3. **3. LCR Circuits**: Mạch LCR, phân tích tần số và cộng hưởng.
4. **4. Characteristics of P-N J diode**: Đặc tính diode P-N junction, I-V curve.
5. **5. Bipolar Junction Transistor (BJT) IV Characteristics**: Đặc tính IV của BJT, đường đặc tính đầu vào và đầu ra.
6. **Project/**: Dự án lab cuối khóa, ứng dụng tổng hợp.

### Tài liệu Lý thuyết (EE202-Circuit-Theory-main)
Thư mục này chứa tài liệu lý thuyết về lý thuyết mạch điện, bao gồm giấy phép (LICENSE) và các tài liệu bổ sung.

Để biết thêm chi tiết, xem README.md trong từng thư mục con.

## Hướng dẫn cài đặt và sử dụng phần mềm

### MATLAB và Simulink
MATLAB là môi trường lập trình và Simulink là công cụ mô phỏng khối cho hệ thống động.

#### Cài đặt MATLAB
MathWorks cung cấp phiên bản MATLAB và Simulink miễn phí cho sinh viên thông qua Student License.

1. Truy cập trang MathWorks cho sinh viên: [mathworks.com/academia/students](https://www.mathworks.com/academia/students.html).
2. Đăng ký tài khoản với email sinh viên (.edu) hoặc đăng nhập nếu đã có.
3. Xác minh tư cách sinh viên: Cung cấp thông tin trường học hoặc tải lên ID sinh viên để xác nhận.
4. Chọn và tải MATLAB cùng Simulink (bao gồm các toolbox cần thiết như Simulink Control Design nếu cần).
5. Chạy file cài đặt và làm theo hướng dẫn. Sử dụng license sinh viên miễn phí (không cần mua).
6. Sau cài đặt, khởi động MATLAB và đăng nhập để kích hoạt license.
7. Nếu trường bạn có Total Academic Headcount (TAH) license, hãy liên hệ khoa CNTT để lấy thông tin kích hoạt thay thế.

Lưu ý: Phiên bản sinh viên hạn chế một số toolbox nâng cao và chỉ dùng cho mục đích học tập cá nhân.

#### Sử dụng MATLAB/Simulink cho Virtual Lab
1. Mở MATLAB.
2. Điều hướng đến thư mục chứa file (ví dụ: `Virtual Lab/Module-1 Node Analysis/`).
3. **Chạy file .mlx (MATLAB Live Script)**:
   - Double-click file `.mlx` (ví dụ: `Node__Analysis.mlx`).
   - Script sẽ mở trong MATLAB Live Editor.
   - Chạy từng section bằng cách nhấn "Run Section" hoặc "Run All".
   - Theo dõi hướng dẫn và kết quả tính toán.
4. **Chạy file .slx (Simulink Model)**:
   - Double-click file `.slx` (ví dụ: `Example_1.slx`).
   - Model Simulink sẽ mở.
   - Nhấn "Run" (play button) để mô phỏng.
   - Xem kết quả trong Scope hoặc các block output.
   - Để chỉnh sửa: Thêm/chỉnh sửa block từ Library Browser, kết nối và chạy lại.
5. Lưu ý: Đảm bảo MATLAB path bao gồm thư mục làm việc để truy cập các file.

### LTSpice
LTSpice là phần mềm mô phỏng mạch SPICE miễn phí từ Analog Devices.

#### Cài đặt LTSpice
1. Truy cập trang web Analog Devices: [analog.com](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html).
2. Tải LTSpice (phiên bản mới nhất, miễn phí).
3. Chạy file cài đặt và làm theo hướng dẫn. Không cần license.
4. Sau cài đặt, khởi động LTSpice để kiểm tra.

#### Sử dụng LTSpice cho Virtual Lab
1. Mở LTSpice.
2. Điều hướng đến thư mục chứa file (ví dụ: `Virtual Lab/LTSpice-for-coursework-main/1. I-V characteristics of Ohm's law with DC and AC inputs/`).
3. **Mở và chạy file .asc (Schematic)**:
   - Double-click file `.asc` (ví dụ: `Lab1.1.asc`).
   - Schematic mạch sẽ mở.
   - Nhấn "Run" (running man icon) để mô phỏng.
   - Kết quả sẽ hiển thị trong waveform viewer.
4. **Chỉnh sửa mô phỏng**:
   - Thêm/chỉnh sửa linh kiện từ toolbar (resistor, voltage source, etc.).
   - Đặt tham số (right-click trên linh kiện > Edit).
   - Thiết lập simulation: View > SPICE Directive, thêm lệnh như `.tran 1m` cho transient analysis.
5. **Xem file .plt (Plot Settings)**: Double-click để tải cài đặt plot.
6. Lưu ý: LTSpice tự động tạo file .net (netlist) khi chạy. Để debug, xem netlist nếu có lỗi.

Nếu gặp vấn đề, tham khảo tài liệu chính thức hoặc diễn đàn LTSpice/MathWorks.

## Cách sử dụng
1. **Đọc bài giảng**: Bắt đầu từ Lecture 1 để nắm khái niệm cơ bản.
2. **Thực hành ảo với MATLAB/Simulink**: Mở MATLAB, chạy các file `.mlx` và `.slx` trong các Module để mô phỏng.
3. **Mô phỏng với LTSpice**: Mở LTSpice, tải các file `.asc` trong LTSpice-for-coursework-main để chạy các bài lab.
4. **Bài tập**: Sử dụng các file Exercise trong Simulink và các assignment trong LTSpice để luyện tập.
5. **Tham khảo**: Đọc sách trong Sach Tham Khao và tài liệu trong EE202-Circuit-Theory-main nếu cần.

### Yêu cầu phần mềm
- MATLAB với Simulink để chạy Virtual Lab (các module Circuits).
- LTSpice để chạy các mô phỏng trong LTSpice-for-coursework-main.
- Adobe Reader hoặc trình đọc PDF cho bài giảng.

## Đóng góp
Nếu bạn muốn đóng góp hoặc báo lỗi, vui lòng tạo issue hoặc pull request trên GitHub.

## Liên hệ
