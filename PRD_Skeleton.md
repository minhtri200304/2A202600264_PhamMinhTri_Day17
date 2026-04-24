## Problem
Người dùng chụp ảnh bảng trắng nhưng không thể chuyển thành nội dung có thể chỉnh sửa, tìm kiếm và tái sử dụng.

---

## Target User
Sinh viên và nhân viên văn phòng thường xuyên sử dụng bảng trắng trong học tập và làm việc.

---

## User Story #1
As a sinh viên  
I want chuyển ảnh bảng trắng thành text  
so that tôi có thể học lại và tìm kiếm nội dung dễ dàng  

---

## User Story #2
As a nhân viên văn phòng  
I want lưu lại nội dung buổi họp dưới dạng tài liệu chỉnh sửa được  
so that tôi không phải viết lại và không mất ý tưởng  

---

## AI-Specific (bắt buộc)

### Model Selection
- Sử dụng:
  - OpenCV → xử lý ảnh (detect bảng, crop, làm sạch)
  - OCR model (Tesseract / CRNN)
- Lý do:
  - Nhẹ, dễ triển khai cho MVP
  - Phù hợp với text cơ bản trên bảng trắng
  - Không cần train lớn ban đầu

---

### Data Source
- Dữ liệu tự thu thập:
  - Ảnh bảng trắng từ lớp học / phòng họp
- Dataset public:
  - IAM Handwriting Dataset (chữ viết tay)
- Augmentation:
  - Blur, noise, ánh sáng kém để giống thực tế

---

### Fallback UX
Khi AI sai / không tự tin:
- Highlight vùng text không chắc chắn
- Cho phép user:
  - Edit lại trực tiếp
  - Nhập tay bổ sung
- Hiển thị confidence score (ví dụ: 70%)

