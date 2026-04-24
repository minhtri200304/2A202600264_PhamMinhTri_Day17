# Day 17 Submission
**Student:** Phạm Minh Trí

**ID:** 2A202600264

**Date:** 24/04/2026

**Product idea:** Xây dựng hệ thống AI giúp số hóa nội dung từ ảnh chụp bảng trắng
---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Người dùng tin tưởng và chấp nhận sử dụng kết quả trích xuất từ AI thay vì việc chỉ chụp ảnh lại và tự gõ tay hoặc vẽ lại thủ công do lo ngại sai lệch dữ liệu kỹ thuật (biểu đồ, code, sơ đồ).

**In-Scope** (tối đa 3):
- Trích xuất Text, Markdown — test giả định: AI có thể nhận diện chữ viết tay thô, lệch dòng trên bảng trắng với độ chính xác >85%
- Số hóa Sơ đồ/Flowchart cơ bản — test giả định: Người dùng cần tái sử dụng cấu trúc sơ đồ (flowchart/mindmap) vào công việc hơn là chỉ lưu trữ một file ảnh tĩnh
- OCR → text editable — test giả định: output usable (có thể chỉnh sửa & dùng lại)

**Out-of-Scope:**
- Nhận diện chữ viết tay đa ngôn ngữ (ngoài Anh/Việt) — lý do bỏ: Tập trung tối ưu độ chính xác cho thị trường mục tiêu trước khi mở rộng.
- Real-time camera scan — lý do bỏ: không cần để test value, chỉ là UX improvement
- Mobile app native — lý do bỏ: web đủ để validate

**Non-Goals:**
- Không đạt độ chính xác OCR cao với mọi loại chữ viết tay
- Trở thành một ứng dụng lưu trữ ảnh

---

## 2. PRD Skeleton

### Problem Statement
> Nhân viên văn phòng và sinh viên tốn rất nhiều thời gian sau mỗi buổi họp/học để gõ lại nội dung từ ảnh chụp bảng trắng, dẫn đến việc chậm trễ trong lưu trữ thông tin và mất đi tính liên kết của dữ liệu (không search được, không edit được).

### Target User
> Những người thường xuyên brainstorming bằng bảng trắng, yêu cầu tốc độ chuyển hóa ý tưởng thành văn bản/sơ đồ để chia sẻ nhanh.

### User Stories
**Story 1:**
> As a sinh viên, I want chuyển ảnh bảng thành text, so that tôi có thể học lại dễ dàng

**Story 2:**
> As a nhân viên, I want lưu nội dung họp thành tài liệu chỉnh sửa được, so that tôi không phải viết lại

### AI-Specific

**Model Selection:**
- Model: Tesseract OCR + GPT-4o
- Lý do chọn:
    - Triển khai nhanh cho MVP
    - Khả năng hiểu ngữ cảnh tốt giúp phân biệt giữa vết bẩn trên bảng và dấu chấm câu, cũng như hiểu cấu trúc sơ đồ phức tạp.
    - Đủ tốt với text cơ bản
- Trade-offs chấp nhận: 
    - Chi phí API cao ở giai đoạn đầu
    - Latency khoảng 3-5 giây
    - Sai với chữ xấu/mờ
- Trade-offs không chấp nhận: 
    - Output không đọc được hoặc không edit được

**Data Requirements:**
- Nguồn: ảnh bảng trắng thực tế 
- Owner: team
- Update frequency: bổ sung liên tục khi test

**Fallback UX:**
- Chiến lược: Human-in-the-loop 
- Trigger: 
    - Text sai nhiều
    - OCR confidence thấp
- Hành động: 
    - Highlight vùng nghi ngờ
- User options: 
    - Người dùng click vào vùng highlight để sửa nhanh hoặc chọn các phương án gợi ý
    - Upload lại ảnh

### Success Metrics
- Primary metric: Thời gian từ lúc upload ảnh đến khi có bản digital hoàn chỉnh (mục tiêu: giảm 70% so với gõ tay)
- Ngưỡng thành công: 80% người dùng không cần sửa quá 5 lỗi trên mỗi trang tài liệu
- Timeframe đo lường: 3 tuần test

### Dependencies & Constraints
- Phụ thuộc vào độ ổn định của API bên thứ ba
- Chất lượng ảnh đầu vào
- Hiệu năng OCR với chữ viết tay

---

## 3. Hypothesis Table


### Hypothesis 1
> "Chúng tôi tin rằng việc tự động chuyển chữ viết tay thành định dạng Markdown sẽ giúp thư ký cuộc họp giảm thời gian soạn biên bản.
> Chúng tôi sẽ biết mình đúng khi thấy thời gian hoàn thành biên bản họp đã giảm xuống đáng kể trong 10 case test đầu tiên."

Riskiest assumption: AI có khả năng đọc được các kiểu chữ viết tay (xấu/mờ) hoặc chữ viết bị bóng đèn phản chiếu trên bảng

Cách test cheapest: Sử dụng Prompt Engineering nâng cao trên ChatGPT Plus với 50 mẫu ảnh bảng trắng khó nhất để đo tỷ lệ lỗi mà không cần xây dựng App hoàn chỉnh.


---

## 4. PMF Scorecard

**Aha Moment:**
> Khoảnh khắc người dùng nhấn nút "Convert" và thấy sơ đồ tay loằng ngoằng trên bảng biến thành một sơ đồ sạch đẹp trên màn hình chỉ trong vài giây.

**Actionable Metric:**
> Export Rate: Tỷ lệ người dùng thực hiện hành động "Xuất file/Copy" sau khi AI xử lý xong ảnh.

**PMF Method:**
> Sean Ellis Test: Đặt câu hỏi "Bạn cảm thấy thế nào nếu không thể sử dụng sản phẩm này nữa?".
> Ngưỡng thành công: Hơn 40% trả lời "Rất thất vọng".

**Vanity Metrics tôi sẽ không dùng:**
- Số lượng ảnh upload 
- Số user đăng ký
---

## 5. AI Critique Log

**Điểm AI chỉ ra:**
1. Vấn đề ánh sáng/góc chụp: AI chỉ ra rằng chất lượng ảnh chụp bảng thường rất tệ (lóa, tối) — Action: Accept — Lý do: Thêm bước tiền xử lý ảnh trước khi đưa vào OCR.
2. Chi phí vận hành: Việc gọi Vision API liên tục cho mọi user sẽ rất tốn kém — Action: Partial — Lý do: Dùng Model nhỏ tại chỗ (Local/Edge) để lọc ảnh rác trước khi gửi lên Cloud AI.
3. Tính riêng tư: User lo ngại dữ liệu bảng trắng bị dùng để train model — Action: Accept — Lý do: Cam kết không lưu trữ data cho khách hàng Enterprise.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Từ idea “AI full note system” → focus vào “OCR bảng trắng usable”

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> Hypothesis. Tôi đang lo ngại việc test "độ chính xác" bằng cảm nhận của người dùng sẽ rất chủ quan. Cần một bộ benchmark định lượng hơn cho các kiểu chữ viết tay khác nhau.

Open questions bạn muốn giải đáp tiếp:
1. Làm sao để xử lý các bảng trắng cực lớn (Wide board) mà một lần chụp không bao quát hết?
2. OCR cần chính xác bao nhiêu % để user chấp nhận?
---



