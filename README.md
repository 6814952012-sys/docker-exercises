# แบบฝึกหัด Docker: Load Balancer และ Server Monitoring

## สมาชิกผู้พัฒนา
- นาย ภัทรพล นาคสกุล 6814952012

## โครงสร้างโปรเจกต์
- `exercise1-load-balance/` : HAProxy + Flask 2 ตัว (Round Robin)
- `exercise2-monitor/` : ระบบตรวจสอบสถานะเซิร์ฟเวอร์
- `docs/screenshots/` : ภาพหน้าจอผลการทำงาน

## แบบฝึกหัดที่ 1: Load Balancer
```bash
cd exercise1-load-balance
docker compose up --build
```
![Server 1](docs/screenshots/lb-server1.png)
![Server 2](docs/screenshots/lb-server2.png)

เปิด http://localhost:8080 แล้วกด Refresh ข้อความจะสลับระหว่าง Server 1 กับ Server 2

## แบบฝึกหัดที่ 2: Server Monitoring
```bash
cd exercise2-monitor
docker compose up --build
```
![Online](docs/screenshots/dashboard-online.png)
![Offline](docs/screenshots/dashboard-offline.png)

เปิด http://localhost:8080 ดูสถานะ Online / Offline ของเซิร์ฟเวอร์ (แก้เป้าหมายที่ `config/servers.json`)