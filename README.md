# JMeter
## Kiểm tra hiệu năng trang web
### Mục tiêu:

- Sử dụng jMeter để tạo một kịch bản kiểm tra mô phỏng người dùng truy cập trang web https://www.w3schools.com.
- Chạy kịch bản kiểm tra và ghi lại kết quả.
- Phân tích kết quả kiểm tra, bao gồm thời gian phản hồi, số lượng yêu cầu thành công, số lượng yêu cầu thất bại, v.v.
- Dựa trên kết quả phân tích, đưa ra kết luận về hiệu năng của trang web.
### Kịch bản kiểm tra:

- Thread Group:
  - Số lượng thread: 1000
  - Thời gian chạy: 60 giây
  - Ramp-up period: 10 giây
- HTTP Request:
  - URL: 
    - https://www.w3schools.com/
    - https://www.w3schools.com/java/
    - https://www.w3schools.com/c/
  - Method: GET
  - Content encoding: UTF-8
- Listeners:
  - View Results Tree
  - Aggregate Report
### Kết quả kiểm tra:
![alt text](image.png)
![alt text](<Screenshot 2026-06-03 172638.png>)
### Phân tích kết quả kiểm tra:

- Tổng request: 3000
- Thành công: 0
- Thất bại: 3000
- Tốc độ: khoảng 39 request/s
- Thời gian phản hồi trung bình: 180 ms
### Kết luận:
- Máy chủ đã nhận được request nhưng từ chối truy cập.
- Website có cơ chế chống bot.
