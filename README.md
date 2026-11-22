# Hệ Thống Đo Nhiệt Độ, Độ Ẩm & Cảnh Báo Ngưỡng (ATmega16 + DHT11)

> **Trạng thái:** đã bảo vệ, hoàn thành trong học kỳ 2026.1.
> Báo cáo và slide: [`docs/report/`](docs/report/).
>
> Phụ lục A của báo cáo lấy mã trực tiếp từ `src/tempsen.c`, nên sửa file này rồi build lại PDF sẽ đổi nội dung báo cáo.

Dự án Đồ án 2 - Đại học Bách Khoa Hà Nội (HUST).  
Ứng dụng vi điều khiển **ATmega16** thu thập dữ liệu nhiệt độ và độ ẩm từ cảm biến **DHT11**, hiển thị trực quan lên màn hình **LCD 16x2** và kích hoạt cảnh báo thông qua dàn LED khi nhiệt độ hoặc độ ẩm vượt ngưỡng cài đặt.

---

## 📌 Tính Năng Nổi Bật

- **Đọc dữ liệu chính xác từ DHT11**
- **Hiển thị trực quan qua LCD 16x2**:
  - **Dòng 1**: Hiển thị nhiệt độ (kèm phần thập phân) và độ ẩm tương đối (`T:28.5°C H:65%RH`).
  - **Dòng 2**: Hiển thị ngưỡng và trạng thái (`T>=30° H>=80% OK`; `T!` nóng, `H!` ẩm, `!!` cả hai).
  - Tự động hiển thị thông báo lỗi `DHT11: No Signal - Check Pin PA1` khi mất kết nối hoặc cảm biến lỗi.
- **Hệ thống cảnh báo tự động**:
  - So sánh nhiệt độ với ngưỡng **30°C** và độ ẩm với ngưỡng **80 %RH** (hằng số `TEMP_TH`, `HUMI_TH` trong `tempsen.c`).
  - Khi $T \ge 30^\circ\text{C}$ **hoặc** $H \ge 80\%$: hiện trạng thái cảnh báo trên LCD và bật sáng cả 5 LED (PD0–PD4).
  - Khi cả hai dưới ngưỡng: trạng thái `OK`, dàn LED tắt. PD5–PD7 là chân điều khiển LCD nên không dùng làm LED cảnh báo.
- **Tối ưu phần cứng**: Tắt JTAG để tái sử dụng PORT C điều khiển LCD 4-bit; hỗ trợ Makefile tự động hóa toàn bộ quy trình biên dịch và nạp firmware.

---

## 🛠️ Cấu Trúc Thư Mục

```text
├── .vscode/               # Cấu hình IntelliSense C/C++ cho VS Code
│   ├── c_cpp_properties.json
│   └── settings.json
├── docs/
│   ├── ref/               # Tài liệu kỹ thuật, sơ đồ kit và chân MCU
│   ├── report/            # Báo cáo PDF, slide bảo vệ, nguồn LaTeX
│   └── troubleshooting.md # Ghi chú xử lý lỗi
├── src/                   # Mã nguồn C và Makefile
│   ├── hunget_lcd.h       # Thư viện giao tiếp LCD 16x2 chế độ 4-bit (chuẩn Kit BK)
│   ├── tempsen.c          # Chương trình chính (DHT11, xử lý logic, LCD, LED)
│   └── Makefile           # Script build tự động với avr-gcc và avrdude
├── tools/                 # Công cụ phần mềm đi kèm
│   └── progisp/           # Trình nạp GUI ProgISP và driver USBasp
├── .gitignore             # Danh sách loại trừ file build, cache và tệp tạm
└── README.md              # Tài liệu hướng dẫn dự án
```

---

## 🔌 Sơ Đồ Đấu Nối Phần Cứng (Pinout)

### 1. Cảm biến DHT11
| Chân DHT11 | Chân ATmega16 | Chức năng / Ghi chú |
| :--- | :--- | :--- |
| **VCC** | 5V | Nguồn cấp 5V |
| **GND** | GND | Mass hệ thống |
| **DATA** | **PA1** (PORT A, chân 39 trên DIP-40) | Giao tiếp 1-wire (cần trở kéo lên 4.7kΩ - 10kΩ nếu module chưa tích hợp) |

### 2. Màn hình LCD 16x2 (Chế độ 4-bit)
> [!IMPORTANT]
> Chương trình thực hiện tắt tính năng **JTAG** (`MCUCSR = (1 << JTD); MCUCSR = (1 << JTD);`) khi khởi động để giải phóng các chân **PC4 - PC7** làm GPIO xuất dữ liệu ra LCD.

| Chân LCD | Chân ATmega16 | Chức năng |
| :--- | :--- | :--- |
| **D4** | **PC4** | Bit dữ liệu 4 |
| **D5** | **PC5** | Bit dữ liệu 5 |
| **D6** | **PC6** | Bit dữ liệu 6 |
| **D7** | **PC7** | Bit dữ liệu 7 |
| **RS** (Chân 4) | **PD6** | Register Select (Lệnh: 0, Dữ liệu: 1) |
| **RW** (Chân 5) | **PD5** | Read/Write (Ghi: 0) |
| **EN** (Chân 6) | **PD7** | Chốt xung kích hoạt (Enable Strobe) |
| **VSS / VDD / VEE** | GND / 5V / Biến trở | Nguồn và chân chỉnh độ tương phản |

### 3. Dàn LED Cảnh Báo (Active LOW)
- **5 LED đơn**: Kết nối vào các chân **PD0, PD1, PD2, PD3, PD4**.
- Cơ chế kích hoạt:
  - Mức logic `0` (LOW): LED **SÁNG** (cảnh báo).
  - Mức logic `1` (HIGH): LED **TẮT** (bình thường).

---

## ⚙️ Cấu Hình Fuse Bits (Chuẩn Kit Không Thạch Anh Ngoài)

Dự án cấu hình sử dụng dao động nội tần số **8.0 MHz** (Calibrated Internal RC Oscillator), không cần hàn thêm thạch anh ngoài:
- **High Fuse (HFUSE)**: `0xD9` (Tắt JTAG để giải phóng PORT C cho LCD, bật nạp SPI ISP).
- **Low Fuse (LFUSE)**: `0xE4` (Dao động nội 8.0MHz, thời gian khởi động 6 CK + 65 ms (giá trị điển hình ở 5V)).
👉 **Mã nhập nhanh trong ProgISP**: **`0xD9E4`** (Tích chọn ô *Program Fuse* trước khi bấm Auto).

*(Ghi chú: Nếu Kit của bạn có hàn sẵn thạch anh ngoài 8MHz thì set Low Fuse = `0xFF` -> Mã `0xD9FF`).*

---

## 🚀 Hướng Dẫn Biên Dịch & Nạp Code

### Yêu cầu cài đặt
- Trình biên dịch **AVR-GCC** (kèm bộ công cụ `avr-binutils`).
- Trình nạp **AVRDUDE** hoặc phần mềm **ProgISP**.
- Tiện ích `make`.

---

### Cách 1: Sử dụng dòng lệnh (Makefile)

1. Di chuyển vào thư mục `src`:
   ```bash
   cd src
   ```

2. Biên dịch mã nguồn thành file `.hex`:
   ```bash
   make
   ```
   *(File thực thi `tempsen.elf` và file mã máy `tempsen.hex` sẽ được tự động tạo ra).*

3. Nạp firmware vào vi điều khiển bằng **USBasp**:
   ```bash
   make flash
   ```

4. Nạp Fuse bits cho cấu hình dao động RC nội 8 MHz của báo cáo:
   ```bash
   make fuse
   ```

5. Dọn dẹp các file tạo ra sau khi build:
   ```bash
   make clean
   ```

---

### Cách 2: Nạp code bằng phần mềm ProgISP

1. Cắm mạch nạp USBasp vào máy tính (đảm bảo đã cài đặt driver trong thư mục `tools/progisp/win-driver`).
2. Mở file [tools/progisp/progisp.exe](tools/progisp/progisp.exe).
3. Tại ô **Select Chip**, chọn: `ATMEGA16`.
4. Nhấn **Load Flash** và trỏ đến file `src/tempsen.hex` (tạo bằng `make`).
5. Tích chọn các mục cần nạp (như *Program Flash*, *Verify Flash*).
6. Nhấn nút **Auto** để bắt đầu nạp chương trình vào vi điều khiển.
