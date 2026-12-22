| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `package.json` dòng 3 | Loại bỏ | Agent giới hạn test vào một tệp. Đã dùng `git restore --source=HEAD~1 -- package.json` để chạy đủ test. | Trước sửa, `git diff HEAD~1` cho thấy lệnh chỉ chạy `test/report.test.js`. `npm test` qua 3/3 nhưng `node --test` qua 5/7, lỗi 2. Sau sửa, `npm test` qua 7/7. |
| `src/report.js` dòng 21–22 | Loại bỏ | Đã bỏ chú thích và phần năm trong hàm dm vì đề yêu cầu giữ ngày/tháng. | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` trước sửa báo `12c12,14`, hạn của Bình đổi từ 14/12 thành 14/12/2026. Sau sửa chỉ còn `12a13,14`. |
| `src/report.js` dòng 27, filter | Sửa | Đã đổi điều kiện thành `!t.done && !t.owner` để loại việc đã xong. | Trước sửa, `node --test` vẫn hiện “Viết tài liệu” trong test số 3. Lần đầu Codex sửa nhầm dòng 14, `npm test` qua 6/7. Codex trả dòng 14 về như cũ và sửa biến free, chạy lại qua 7/7. |
| `src/report.js` dòng 27, map | Giữ | Dòng việc đã có tên và hạn, cách nhau bằng dấu chấm giữa. | Sau sửa, `node src/app.js 2026-12-11` in `- Cập nhật thư viện · 10/12`. |
| `src/report.js` dòng 37–38 | Giữ | Tiêu đề và danh sách việc chưa giao nằm cuối báo cáo chung. | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` báo `12a13,14`, chỉ thêm tiêu đề “Việc chưa giao:” và một việc sau 12 dòng cũ. |
| `src/report.js` dòng 46, 47, 53 | Giữ | Lọc việc sắp đến hạn theo tên và báo khi danh sách trống. | `node src/app.js 2026-12-11 Nam` ghi `- Không có việc nào` ở mục sắp đến hạn. Nam vẫn có 2 việc quá hạn. |
| `src/report.js` dòng 47, 51 | Giữ | Khi không có việc quá hạn, báo rõ cho người đọc. | `node src/app.js 2026-12-11 Bình` ghi `Quá hạn: 0` rồi `- Không có việc nào`. Mục sắp đến hạn vẫn có “Chuẩn bị demo”. |

Số dòng tính theo bản agent giao ở commit `07d42da`.

Codex nhận yêu cầu sửa 3 lỗi đã nêu, chạy các lệnh kiểm tra trong bảng và ghi lại kết quả.

Số lượt gửi Codex để sửa mã nguồn trong cuộc trò chuyện này: 1.
