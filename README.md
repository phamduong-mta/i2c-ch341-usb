# Install driver CH341-I2C:

- **Module CH341 tự nhận driver trên Ubuntu từ 20.04 trở lên - Tuy nhiên chỉ ở chế độ USB-TTL**

- **Muốn chuyển về chế độ i2c thì cần build và install thêm driver như sau:**
  
  - git clone https://github.com/phamduong-mta/i2c-ch341-usb.git
  
  - cd i2c-ch341-usb
  
  - make
  
  - sudo make install
  
  - sudo modprobe i2c-ch341-usb

- **Kiểm tra xem đã add được chưa bằng dmesg:**
  
  - phamduong@pc129:~/Downloads/i2c-ch341-usb$ dmesg | tail
    [435708.102952] i2c-ch341-usb 1-2.4.7:1.0: ch341_cfg_probe: output gpio1 gpio=1 irq=1 
    [435708.102954] i2c-ch341-usb 1-2.4.7:1.0: ch341_cfg_probe: output gpio2 gpio=2 irq=2 
    [435708.102955] i2c-ch341-usb 1-2.4.7:1.0: ch341_cfg_probe: output gpio3 gpio=3 irq=3 
    [435708.102957] i2c-ch341-usb 1-2.4.7:1.0: ch341_cfg_probe: input  gpio4 gpio=4 irq=4 (hwirq)
    [435708.102958] i2c-ch341-usb 1-2.4.7:1.0: ch341_cfg_probe: input  gpio5 gpio=5 irq=5 
    [435708.102960] i2c-ch341-usb 1-2.4.7:1.0: ch341_cfg_probe: input  gpio6 gpio=6 irq=6 
    [435708.102961] i2c-ch341-usb 1-2.4.7:1.0: ch341_cfg_probe: input  gpio7 gpio=7 irq=7 
    [435708.103064] i2c-ch341-usb 1-2.4.7:1.0: ch341_i2c_probe: created i2c device /dev/i2c-11
    [435708.103068] i2c-ch341-usb 1-2.4.7:1.0: ch341_i2c_set_speed: Change i2c bus speed to 100 kbps
    [435708.103611] i2c-ch341-usb 1-2.4.7:1.0: ch341_usb_probe: connected

- **Đã thấy i2c được thêm vào là i2c-11**

- **Kiểm tra lại về driver:**
  
  - phamduong@pc129:~/Downloads/i2c-ch341-usb$ lsmod | grep i2c
    i2c_ch341_usb          36864  0
    i2c_algo_bit           16384  1 i915
    i2c_i801               36864  0
    i2c_smbus              20480  1 i2c_i801

# Cài đặt công cụ i2c để debug trực tiếp trên Ubuntu:

- sudo apt-get install -y i2c-tools

- ls /dev/i2c-*

- i2cdetect -y 0

# Các lệnh hay dùng:

- **Liệt kê adapter i2c có trên hệ thống**
  
  `i2cdetect -l`
  
  → ví dụ: `i2c-0 i2c-ch341-usb I2C adapter`

- **Quét thiết bị trên bus**
  
  `i2cdetect -y 0`
  
  → sẽ hiện bảng hex, chỗ nào có số (0x50, 0x68, …) tức là có device.

- **Đọc 1 byte từ địa chỉ thiết bị**
  
  `i2cget -y 0 0x50`
  
  → đọc byte từ địa chỉ 0x50, thanh ghi mặc định là 0x00.

- **Đọc 1 byte từ thanh ghi cụ thể**
  
  `i2cget -y 0 0x50 0x10`
  
  → đọc dữ liệu tại thanh ghi `0x10` của thiết bị `0x50`.

- **Ghi 1 byte**
  
  `i2cset -y 0 0x50 0x10 0xAB`
  
  → ghi giá trị `0xAB` vào thanh ghi `0x10`.

- **Đọc nhiều byte**
  
  `i2cdump -y 0 0x50`
  
  → dump toàn bộ không gian thanh ghi (coi như hex-dump).
