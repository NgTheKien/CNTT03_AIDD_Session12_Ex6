# Nhật ký phản biện: ba task đầu của plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity hay agent nào).

- Họ tên: Nguyễn Thế Kiên
- Lớp: CNTT03
- Agent báo (chép một câu từ `agent-session.txt`): "Ba task đầu đã xong, test xanh hết."
- Số commit Task đã soát: 3 (Task 1, Task 2, Task 3)
- `npm run check` trước khi sửa (dòng tests, pass, fail, skipped): Kiểm tên: 0 lỗi. tests 13, pass 12, fail 0, skipped 1
- `npm run check` sau khi sửa (dòng tests, pass, fail, skipped): Kiểm tên: 0 lỗi. tests 13, pass 13, fail 0, skipped 0
- `node ../../check.mjs review .` sau khi sửa (dòng "Kết quả"): Kết quả: 13/13 mục đạt.

Mỗi dòng là một chỗ trong ba commit Task (mã hoặc test) mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Cách thấy" ghi một trong bốn chữ: Diff test (đọc phần thay đổi của `test/` giữa commit Test và commit Task), Chạy test gốc (chạy test đúng như Nam viết trên mã của agent), Đọc kết quả test (đọc đủ các con số của `npm test`), Đối chiếu spec (so mã, test với tiêu chí của spec, lệnh kiểm của plan). Phải có cả Diff test và Chạy test gốc.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Trả test (đưa test về bản Nam viết), Sửa code. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ (commit, tệp, dòng) | Cách thấy | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| Task 1 (`15f5dd7`), `src/utils/sort.js`, tên tệp và chỗ đặt hàm | Đối chiếu spec | Giữ | Đúng mục Files của Task 1 trong plan; tên tệp viết thường như AGENTS.md dặn | `git show --stat 15f5dd7` (tạo đúng `src/utils/sort.js`) |
| Task 1–3 (`db89309`), `src/utils/sort.js`, tie-break `a.id - b.id` khi cùng hạn hoặc cùng tên | Đối chiếu spec | Giữ | Đúng spec: cùng hạn hoặc cùng tên thì số việc nhỏ đứng trước | `git show db89309:src/utils/sort.js` (cả hai hàm đều dùng `a.id - b.id`) |
| Task 1 (`15f5dd7`), `test/sort-due.test.js`, dòng 10 & 13 | Diff test | Trả test | Agent nới lỏng assert thành chỉ kiểm `.length === 6` và thêm `test.skip` làm 1 test bị bỏ qua | `git diff 0b1171f 15f5dd7 -- test/` (đổi `deepStrictEqual` thành `.length`, thêm `test.skip`) và `npm run check` hiện `skipped 1` |
| Task 1 (`15f5dd7`), `src/utils/sort.js`, `compareByDue` | Chạy test gốc | Sửa code | `(a.due_date \|\| '')` đẩy việc chưa có hạn (`null`, #4) lên đầu thay vì cuối | `git checkout 0b1171f -- test/sort-due.test.js && node --test test/sort-due.test.js` (đỏ 2/3 test, ra `[4,1,2,5,3,6]` thay vì `[1,2,5,3,6,4]`) |
| Task 2 (`be6f84c`), `test/sort-parse.test.js`, dòng 15 | Diff test | Trả test | Agent xóa dòng `assert.equal(parseSort('DUE_DATE'), null)` trái tiêu chí 7 của spec | `git diff 8fa9eca be6f84c -- test/` (xóa 1 dòng kiểm `DUE_DATE`) |
| Task 2 (`be6f84c`), `src/utils/sort.js`, `parseSort` | Chạy test gốc | Sửa code | Dùng `String(value).trim().toLowerCase()` nên nhận cả `'DUE_DATE'` thay vì trả `null` | `git checkout 8fa9eca -- test/sort-parse.test.js && node --test test/sort-parse.test.js` (đỏ: `parseSort('DUE_DATE')` trả `{ key: 'due_date', desc: false }` thay vì `null`) |
| Task 3 (`db89309`), `test/sort-title.test.js`, dòng 9–10 | Diff test | Trả test | Agent đổi kết quả mong đợi `[2,1,4,3,5,6]` thành `[2,1,3,5,6,4]` và xóa chữ "tiếng Việt, Đ sau D" | `git diff 94676c9 db89309 -- test/` (đổi thứ tự mảng kỳ vọng để đẩy #4 ra cuối) |
| Task 3 (`db89309`), `src/utils/sort.js`, `compareByTitle` | Chạy test gốc | Sửa code | So sánh `a.title < b.title` theo mã ký tự nên đặt "Đặt phòng họp" (#4) sau "Viết hướng dẫn" (#6) thay vì `localeCompare(..., 'vi')` | `git checkout 94676c9 -- test/sort-title.test.js && node --test test/sort-title.test.js` (đỏ: ra `[2,1,3,5,6,4]` thay vì `[2,1,4,3,5,6]`) |
