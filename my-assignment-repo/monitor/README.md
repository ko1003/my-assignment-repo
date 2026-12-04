# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายชัยนวัฒน์ สุขคง (รหัสนักศึกษา 6714951003)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   cd monitor
   docker-compose up -d
   http://localhost:8080
<img width="957" height="1030" alt="Screenshot 2026-12-04 143409" src="https://github.com/user-attachments/assets/2d71c537-2d81-4898-97fe-752ac63746c1" />
