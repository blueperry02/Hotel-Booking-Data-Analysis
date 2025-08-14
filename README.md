# Hotel-Booking-report:

### Dashboard Link : 
https://app.powerbi.com/groups/me/reports/58a0e049-b0d6-44e9-bd63-0352d4cf33fc/bac59f77a422e71d6dc4?experience=power-bi


### MÔ TẢ BÀI TOÁN :

Bạn được tuyển dụng vào một **chuỗi khách sạn cao cấp** để phân tích hiệu suất kinh doanh dựa trên dữ liệu đặt phòng trong **2 năm qua**.

Bạn quản lý khách sạn đang đối mặt với nhiều **vấn đề kinh doanh** và họ cần bạn **tìm ra insights quan trọng** để tối ưu doanh thu, giảm tỷ lệ hủy phòng và cải thiện trải nghiệm khách hàng.

## Nhiệm vụ của bạn:**

Trả lời các câu hỏi kinh doanh

Đề xuất chiến lược tối ưu hóa doanh thu khách sạn

Trực quan hóa dữ liệu bằng BI Tools 

Báo cáo kết quả dưới dạng **dashboard**

## **Xác định Vấn Đề Cần Giải Quyết**

Dựa trên yêu cầu của doanh nghiệp, các vấn đề cần phân tích bao gồm:

1. **Hiệu suất đặt phòng**:
    - Phòng nào có tỷ lệ lấp đầy thấp nhất?
    - Khách hàng thường đặt phòng theo mùa hay có xu hướng cụ thể?
2. **Doanh thu & Dịch vụ**:
    - Những dịch vụ nào được sử dụng nhiều nhất?
    - Khách sạn có phụ thuộc quá nhiều vào một nhóm khách hàng cụ thể không?
3. **Tối ưu hóa giá phòng**:
    - Giá phòng hiện tại có ảnh hưởng đến lượng đặt phòng không?
    - Nên điều chỉnh giá theo mùa hay không?
4. **Tỷ lệ hủy phòng**:
    - Bao nhiêu % đặt phòng bị hủy?
    - Có lý do nào phổ biến dẫn đến việc hủy phòng không?

**Từ những vấn đề trên sẽ phát triển các câu hỏi quan trọng:**

**Tỷ lệ lấp đầy phòng theo tháng, theo mùa là bao nhiêu?**

**Phòng nào có doanh thu cao nhất?**

**Có bao nhiêu % khách quay lại đặt phòng?**

**Dịch vụ nào mang lại doanh thu cao nhất?**

**Tỷ lệ hủy đặt phòng trung bình là bao nhiêu?**


## Steps followed:


- Bước 1: Tải dữ liệu vào Power BI, tập dữ liệu là tệp csv.
- Bước 2: Kiểm tra lại dữ liệu: cột, kiểu, giá trị null hoặc bị thiếu,...
- Bước 3: Tải và thêm dữ liệu vào mô hình dữ liệu.
- Bước 4: Viết DAX để tính toán các chỉ số cho dashboard :
- Cancellation_rate = DIVIDE(
    CALCULATE(
        SUM(bookings_senior_fact[booking_id]),
        FILTER(bookings_senior_fact,bookings_senior_fact[status]= "Cancelled")),
    SUM(bookings_senior_fact[booking_id]))
- Count_Dupplicate = 
      COUNTROWS(
          FILTER(
              VALUES(bookings_senior_fact[customer_id]),
              CALCULATE(COUNTROWS(bookings_senior_fact) > 1
              )))
- CRR = DIVIDE([Count_Dupplicate],COUNTA(customers_senior_dim[customer_id]))
- total_of_payment_room = CALCULATE(SUM(payments_senior_dim[amount]), 
      FILTERS(rooms_senior_dim[room_id]))
-  fill_rate = CALCULATE(
    COUNT(bookings_senior_fact[room_id]),
    FILTER(bookings_senior_fact, bookings_senior_fact[status] = "Confirmed"))
- room_revenue_max = TOPN(1,
VALUES(rooms_senior_dim[room_number]),
[total_of_payment_room],
DESC)
- Bước 5: Xây dựng dashboard

## Insight:
### Snapshot of Dashboard (Power BI Sevice):
![z6907723356164_d0e8e16c908381eabde807764f2c2afd](https://github.com/user-attachments/assets/60a4df47-4656-403a-b1be-7dee30e50362)
![z6907723356131_d3ef5b8a12d3a46f43d46bc69e051d28](https://github.com/user-attachments/assets/c73ee0eb-11bd-4d34-9a03-7a79eacd1072)


