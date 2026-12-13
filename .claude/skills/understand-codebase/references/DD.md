# DETAILED DESIGN — [Tên dự án]

## 1. Tổng quan
- Mục đích: mô tả AS-IS, không phải thiết kế tính năng mới.
- Phạm vi: [repo/module]
- Phiên bản: [Git SHA + dirty status]
- Ngày phân tích / kiểm chứng: [date/status]

## 2. Danh sách luồng nghiệp vụ
| Flow ID | Luồng nghiệp vụ | Trigger | Kết quả | Thành phần | Trạng thái tài liệu | Link |
|---|---|---|---|---|---|---|

<!-- Repeat section 3 for each flow. In split mode use one file per flow. -->
## 3. BF-[ID] — [Tên luồng nghiệp vụ]

### 3.1. Mô tả nghiệp vụ
- Mục đích:
- Tác nhân:
- Điều kiện bắt đầu:
- Sự kiện kích hoạt:
- Kết quả đầu ra / trạng thái kết thúc:
- Phạm vi, revision, trạng thái kiểm chứng:

### 3.2. Business Flow Diagram
<!-- Mermaid flowchart. Label nodes with step IDs; branch labels match table guards. -->

### 3.3. Sequence Diagram
<!-- Mermaid sequenceDiagram. Label interactions with step IDs, use alt/opt/loop/par as evidenced. -->

### 3.4. Mô tả chi tiết các bước xử lý
| Bước | Thành phần xử lý | Input | Logic xử lý chi tiết | Output / Bước tiếp | Xử lý ngoại lệ | Source Code |
|---|---|---|---|---|---|---|
| [01. Tên bước] | [Service/Class] | [DTO/fields] | [1. Điều kiện; 2. Truy vấn; 3. Quy tắc; 4. Rẽ nhánh] | [Result / step ID] | [Error / next ID] | [SRC-01] |

### 3.5. Business Rules
| Rule ID | Bước | Điều kiện | Quy tắc xử lý | Kết quả | Source Code |
|---|---|---|---|---|---|

### 3.6. State Transition
| Bước | Đối tượng | Trạng thái trước | Sự kiện | Điều kiện | Trạng thái sau | Source Code |
|---|---|---|---|---|---|---|

### 3.7. Database Operations và transaction
| Bước | Table / Entity | Operation | Điều kiện | Dữ liệu thay đổi | Transaction / rollback | Source Code |
|---|---|---|---|---|---|---|

### 3.8. API & Integration
| Bước | Hệ thống | API / Topic / Process | Input | Output | Correlation / idempotency | Source Code |
|---|---|---|---|---|---|---|

### 3.9. Exception Handling
| Bước | Trường hợp lỗi | Cách xử lý | Trạng thái / bước tiếp | Retry / timeout / compensation | Source Code |
|---|---|---|---|---|---|

### 3.10. Test và hướng dẫn đọc source code
| Bước | Test / file / method | Hành vi chứng minh hoặc điều cần hiểu |
|---|---|---|

### 3.11. Source Code Reference
| Ref | Bước | File:line-range | Class#method / identifier | Loại bằng chứng |
|---|---|---|---|---|

### 3.11a. Đối chiếu yêu cầu và implementation (khi có tài liệu tham chiếu liên quan)
<!-- Omit when no relevant references exist. If unreadable, record UNKNOWN and explain. Use stable comparison IDs and link conflicts to open questions. -->
| ID đối chiếu | Bước / Rule ID | Tài liệu tham chiếu (file, mục/trang, phiên bản) | Yêu cầu / thiết kế ghi nhận | Implementation hiện tại | Source Code | Kết quả (MATCH / CONFLICT / UNKNOWN) | Câu hỏi / Hành động |
|---|---|---|---|---|---|---|---|

### 3.12. Các vấn đề chưa xác định
| ID | Bước | Câu hỏi / giới hạn | Nhãn | Bằng chứng hiện có |
|---|---|---|---|---|

### 3.13. Kết quả kiểm chứng
- Scope / SHA:
- Independent review: [yes/no]
- Các giới hạn: [unrun tests, missing modules/config, unreadable references]
- Phạm vi tài liệu tham chiếu đã đối chiếu / phiên bản: [pointers hoặc không có]
- Mâu thuẫn còn mở: [ID hoặc không có; VERIFIED không đồng nghĩa đã giải quyết]
- Trạng thái: [NEEDS_REVIEW / VERIFIED / STALE]
