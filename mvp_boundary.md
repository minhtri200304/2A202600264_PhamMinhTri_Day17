## In-Scope (MVP)

- Upload ảnh bảng trắng (từ điện thoại hoặc máy tính)
- Tự động:
  - Detect vùng bảng (crop + perspective transform)
  - Làm sạch ảnh (denoise, tăng contrast)
- OCR chữ viết tay cơ bản (text ngắn, rõ nét)
- Xuất kết quả:
  - Text thuần
  - File .txt hoặc .pdf đơn giản
- UI đơn giản:
  - Upload → xử lý → hiển thị kết quả

 Mục tiêu: chứng minh giả thuyết “user muốn chuyển bảng trắng thành text usable”

---

## Out-of-Scope (không làm trong MVP nhưng có thể làm sau)

- Nhận diện công thức toán (Math OCR)
- Nhận diện sơ đồ / flowchart / graph
- Phân tích bố cục (heading, bullet, structure)
- Real-time scan (camera live)
- Mobile app native (chỉ làm web demo trước)
- Tích hợp với Notion / Google Docs

 Đây là các feature “nice-to-have” nhưng chưa cần để validate

---

## Non-Goals (KHÔNG làm)

- Không build full note-taking platform (như Notion)
- Không đảm bảo OCR chính xác 100%
- Không xử lý mọi loại chữ viết tay phức tạp
- Không hỗ trợ mọi loại bảng (ví dụ bảng quá mờ, quá nghiêng)
- Không tối ưu cho production scale

 Giữ phạm vi nhỏ để tập trung validate core value