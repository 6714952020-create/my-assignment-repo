# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายพีรพัฒน์ ศุภนันทิ (รหัสนักศึกษา 6714952020)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

## ผลการทดสอบการทำงาน
<img width="1919" height="1079" alt="Screenshot 2026-12-04 134511" src="https://github.com/user-attachments/assets/4810ee27-5791-4c20-b2bc-8d533f9ebdaf" />
<img width="1919" height="1079" alt="Screenshot 2026-12-04 134452" src="https://github.com/user-attachments/assets/73b96383-2729-455a-aaf1-a4c819a41c5c" />

### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1919" height="1079" alt="Screenshot 2026-12-04 135734" src="https://github.com/user-attachments/assets/27b981a4-2840-40b4-bc0f-fd3edfccdf65" />





### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="954" height="1030" alt="Screenshot 2026-12-04 140236" src="https://github.com/user-attachments/assets/09ab0546-60f6-4f44-978d-3289148bac9c" />
