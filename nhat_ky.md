# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `07c6998` | Auto (Claude Code) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` trong `src/filters.js` (+9/-1 dòng); kiểm tra `done === true`, trim + lowercase `status`, trả mảng mới bằng `slice()`/`filter()`; 3 test phần A và 4 test cũ qua, `node -e` thử `' Done '`, `' ACTIVE '`, `null`, `123`, `done: 'false'`, `done: 1` đều đạt. |
| 2 | B | `f3c7a42` | Auto (Claude Code) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `src/report.js` (+22/-1 dòng), dùng `todayLocal(now)` theo giờ máy để tránh lệch UTC; kiểm tra `now` hợp lệ, `done === true`, `due` hợp lệ và `< today`, trim `assignee` (rỗng -> `'Chưa giao'`); 2 test phần B, 3 test phần A, 4 test cũ qua; `node -e` kiểm tra thêm `TZ=UTC`, `TZ=America/Los_Angeles`, dữ liệu xấu và `now` lỗi đều đạt. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Triển khai Phần A trong `src/filters.js`: hàm `filterByStatus(tasks, status)` hỗ trợ `'all'`, `'active'`, `'done'` (trim, không phân biệt hoa thường; giá trị khác/null/undefined/không truyền trả về tất cả); chỉ `done === true` là hoàn thành; luôn trả mảng mới giữ nguyên thứ tự và không đổi mảng gốc.

### Lượt 2
Triển khai Phần B trong `src/report.js`: hàm `countOverdueByAssignee(tasks, now)` đếm việc quá hạn (`done !== true`, `due` trước ngày `now` theo giờ máy, bỏ qua `due` rỗng/null), trim tên người phụ trách (trống -> `'Chưa giao'`), chỉ trả người có ít nhất 1 việc quá hạn (`{}` nếu không có), ném `Error('Thời điểm không hợp lệ')` nếu `now` không hợp lệ, xử lý đúng mọi múi giờ và không đổi dữ liệu gốc.
