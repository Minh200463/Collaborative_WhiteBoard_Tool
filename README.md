⚙️ Hướng dẫn cài đặt (Sử dụng Docker)
Đảm bảo bạn đã cài đặt Docker Desktop.

Clone dự án:
---------------------

# Bash
git clone https://github.com/Minh200463/Collaborative_WhiteBoard_Tool.git
# Backend
  cd WhiteBoard_Backend
  git clone https://github.com/Collaborative-WhiteBoard-Tool/WhiteBoard_Backend.git
  npm install
# Frontend
  cd WhiteBoard_Frontend
  git clone https://github.com/Collaborative-WhiteBoard-Tool/WhiteBoard_Frontend.git
  npm install

Tip: Clone nhanh:
  git clone --recursive https://github.com/Minh200463/Collaborative_WhiteBoard_Tool.git
# Backend
  cd WhiteBoard_Backend
  npm install
# Frontend
  cd WhiteBoard_Frontend
  npm install
  
---------------------

# Cấu hình môi trường:
Tạo file .env từ file .env.example và điền các thông tin cần thiết (Database URI, Google Client ID, JWT Secret...).

# Khởi chạy hệ thống:

#Bash
docker-compose up


⚠️ LƯU Ý VỀ TỐC ĐỘ TẢI TRANG
❗Dự án được triển khai trên gói miễn phí của Render. Nếu server chưa nhận được yêu cầu trong một thời gian, nó sẽ tự động chuyển sang chế độ "ngủ".
❗Lần truy cập đầu tiên có thể mất từ 30 - 60 giây để server khởi động.
❗Vui lòng kiên nhẫn đợi một lát, ứng dụng sẽ phản hồi bình thường sau khi server thức dậy.
