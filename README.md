# ⏰ AlarmBot - Bot Báo Thức Đơn Giản Trên Telegram

![AlarmBot Banner](https://via.placeholder.com/1200x400/EA580C/FFFFFF?text=ALARM+BOT)

**AlarmBot** là một bot Telegram đơn giản nhưng cực kỳ hữu ích giúp bạn đặt báo thức, nhắc nhở theo thời gian một cách dễ dàng mà không cần cài thêm ứng dụng.

Phù hợp cho học sinh, sinh viên, người làm việc bận rộn hoặc những ai muốn một công cụ nhắc nhở nhẹ nhàng, nhanh chóng.

## ✨ Tính năng chính

- Đặt báo thức theo giờ cụ thể (`/alarm 7:30`)
- Đặt báo thức lặp lại theo ngày trong tuần (Thứ 2 đến Chủ Nhật)
- Đặt nhắc nhở một lần (one-time reminder)
- Hỗ trợ nhiều báo thức cùng lúc
- Gửi tin nhắn báo thức kèm nội dung tùy chỉnh
- Xem danh sách báo thức đang hoạt động (`/list`)
- Xóa báo thức dễ dàng (`/delete`)
- Chế độ im lặng (snooze) trong 5-10 phút
- Giao diện thân thiện với nút bấm (Inline Keyboard)
- Hoạt động 24/7 trên server

## 🛠️ Công nghệ sử dụng

- **Ngôn ngữ**: Python 3.10+
- **Framework**: `python-telegram-bot` (v20+) hoặc **aiogram 3.x**
- **Scheduler**: APScheduler (Async)
- **Database**: SQLite (đơn giản, không cần cài đặt)
- **Deployment**: VPS, Railway, Render, Docker

## 📁 Cấu trúc dự án

## 🚀 Hướng dẫn cài đặt & chạy

### 1. Clone dự án
```bash
git clone https://github.com/tonight386/AlarmBot.git
cd AlarmBot
pip install -r requirements.txt
cp .env.example .env
python main.py
