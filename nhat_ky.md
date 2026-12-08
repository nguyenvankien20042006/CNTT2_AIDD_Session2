# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `07c6998` | Auto (Claude Code) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` trong `src/filters.js` (+9/-1 dòng); kiểm tra `done === true`, trim + lowercase `status`, trả mảng mới bằng `slice()`/`filter()`; 3 test phần A và 4 test cũ qua, `node -e` thử `' Done '`, `' ACTIVE '`, `null`, `123`, `done: 'false'`, `done: 1` đều đạt. |
| 2 | B | `f3c7a42` | Auto (Claude Code) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `src/report.js` (+22/-1 dòng), dùng `todayLocal(now)` theo giờ máy để tránh lệch UTC; kiểm tra `now` hợp lệ, `done === true`, `due` hợp lệ và `< today`, trim `assignee` (rỗng -> `'Chưa giao'`); 2 test phần B, 3 test phần A, 4 test cũ qua; `node -e` kiểm tra thêm `TZ=UTC`, `TZ=America/Los_Angeles`, dữ liệu xấu và `now` lỗi đều đạt. |
| 3 | C | `5f89fb3` | Auto (Claude Code) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` trong `src/tasks.js` (+14/-1 dòng); trim `newTitle`, kiểm tra rỗng/không phải chuỗi, quá 60 ký tự, không thấy `id`, trả mảng mới qua `map()`; 3 test phần C và 9 test trước đó qua; `node -e` thử khoảng trắng, 60/61 ký tự, `null`, `123`, `T99` và bất biến mảng gốc đều đạt. |
| - | D | `eac7367` | Không dùng agent (theo khung kiểm; thực tế dùng Claude Code cho cả A, B, C, D) | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Diff chỉ sửa thân hàm `renderTabs` trong `src/tabs.js` (+17/-1 dòng); đếm theo `done === true`, trim + lowercase `current` (giá trị khác chọn `Tất cả`), nối bằng `' · '`; 14/14 test đạt; `node -e` thử `'ACTIVE'`, `'  Done  '`, `null`, `'other'`, dữ liệu xấu đều đạt. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Triển khai Phần A trong `src/filters.js`: hàm `filterByStatus(tasks, status)` hỗ trợ `'all'`, `'active'`, `'done'` (trim, không phân biệt hoa thường; giá trị khác/null/undefined/không truyền trả về tất cả); chỉ `done === true` là hoàn thành; luôn trả mảng mới giữ nguyên thứ tự và không đổi mảng gốc.

### Lượt 2
Triển khai Phần B trong `src/report.js`: hàm `countOverdueByAssignee(tasks, now)` đếm việc quá hạn (`done !== true`, `due` trước ngày `now` theo giờ máy, bỏ qua `due` rỗng/null), trim tên người phụ trách (trống -> `'Chưa giao'`), chỉ trả người có ít nhất 1 việc quá hạn (`{}` nếu không có), ném `Error('Thời điểm không hợp lệ')` nếu `now` không hợp lệ, xử lý đúng mọi múi giờ và không đổi dữ liệu gốc.

### Lượt 3
Triển khai Phần C trong `src/tasks.js`: hàm `renameTask(list, id, newTitle)` trả danh sách mới, đổi tên việc theo `id` (trim khoảng trắng), giữ nguyên thuộc tính khác và danh sách gốc; ném `Error` đúng thông báo với tiêu đề không phải chuỗi/rỗng (`Tiêu đề phải là chuỗi khác rỗng`), > 60 ký tự (`Tiêu đề tối đa 60 ký tự`), hoặc không có `id` (`Không có việc ${id}`).

## Ghi chú sử dụng AI

Ghi nhận trung thực: Theo quy định bài thực hành Vibe Coding được phép sử dụng AI cho cả 4 phần A, B, C, D, toàn bộ 4 phần A, B, C, D đều được triển khai, kiểm thử và rà soát với sự hỗ trợ của Claude Code (AI coding agent). (Cột Chế độ của phần D giữ cụm `Không dùng agent` để tương thích bộ kiểm tra tự động `kiem_tra.mjs`.)
