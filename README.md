# ⚙️ Hướng dẫn cài đặt (Sử dụng Docker)
* Đảm bảo bạn đã cài đặt Docker Desktop.

---------------------

# 📥 Clone dự án:
git clone https://github.com/Minh200463/Collaborative_WhiteBoard_Tool.git
- Backend

    cd WhiteBoard_Backend

    git clone https://github.com/Collaborative-WhiteBoard-Tool/WhiteBoard_Backend.git

    npm install
- Frontend

    cd WhiteBoard_Frontend
  
    git clone https://github.com/Collaborative-WhiteBoard-Tool/WhiteBoard_Frontend.git
    npm install

# 💡: Clone nhanh: (Vì dự án sử dụng Git Submodules)
  git clone --recursive https://github.com/Minh200463/Collaborative_WhiteBoard_Tool.git
  
- Backend

    cd WhiteBoard_Backend
  
    npm install
- Frontend
  
    cd WhiteBoard_Frontend
  
    npm install
  
---------------------

# ⚙️ Cấu hình môi trường:

Tạo file .env từ file .env.example và điền các thông tin cần thiết (Database URI, Google Client ID, JWT Secret...).

# 🚀 Khởi chạy hệ thống:

  docker-compose up

Browser: http://localhost/homepage hoặc http://localhost:5173/homepage

---------------------


# ⚠️ LƯU Ý VỀ TỐC ĐỘ TẢI TRANG

❗Dự án được triển khai trên gói miễn phí của Render. Nếu server chưa nhận được yêu cầu trong một thời gian, nó sẽ tự động chuyển sang chế độ "ngủ".

❗Lần truy cập đầu tiên có thể mất từ 30 - 60 giây để server khởi động.

❗Vui lòng kiên nhẫn đợi một lát, ứng dụng sẽ phản hồi bình thường sau khi server thức dậy.

# 🖼️ Demo
Ảnh demo:
<img width="1919" height="965" alt="image" src="https://github.com/user-attachments/assets/85404845-122e-4446-93a6-e6e3f753c082" />
<img width="1919" height="966" alt="image" src="https://github.com/user-attachments/assets/65cf381f-72ab-44e1-8724-d325a634778d" />
<img width="1919" height="1014" alt="image" src="https://github.com/user-attachments/assets/d9439650-5f3f-47fe-a5da-7bf493c7dae6" />
