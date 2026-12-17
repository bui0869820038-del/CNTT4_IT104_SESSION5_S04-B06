# nhat_ky

# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: Bùi Nhật Minh
Lớp: CNTT4

1. Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng “Giữ”.
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn thấy khi thử: tên mục của script, thông báo của trình kiểm, ô mà trình duyệt dừng lại khi bấm gửi, vai trò và số vùng trong ngăn Accessibility.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
| --- | --- | --- | --- |
| `<form action="/dat-moc-khoa" method="post">` (dòng 53) | Giữ | Đơn hàng có họ tên, số điện thoại: dữ liệu cá nhân không nằm trên địa chỉ và lịch sử | Đổi tạm sang `get`, mở tệp trực tiếp, gửi thử: địa chỉ hiện `ho_ten=...`; trả lại `post` thì địa chỉ không có dữ liệu |
|  <p>Muốn đổi màu len thì ghi vào ô Ghi chú; mỗi đơn đổi được một màu.</p>(dòng 96) | Giữ | vì tính quan trọng của đoạn cao  nhưng suy đi tính lại để đảm bảo tính nhất quán thì nên giữ nguyên và khắc phục và lưu ý nên chuyển xuống footer | Hiện tại thì phần web làm ra cũng ít mà nên không cần phải thay đổi hoặc di rời  thuộc tính để nhất quán và tinh gọn . Nếu là chuyện tương lai thì tính sau  |
| <p>Len Sợi Nhỏ nhận đơn trong nhóm lớp, trả tiền khi nhận hàng.</p>(dòng99) | giữ | thường sẽ dùng <i> để trình bày tại <footer> nhưng trình bày thì không bắt buộc . Xét theo phần trên trên thì em thấy được web còn ít và quyết định trình bày theo cách tinh gọn  | Hiện tại thì phần web làm ra cũng ít mà nên không cần phải thay đổi hoặc di rời  thuộc tính để nhất quán và tinh gọn . Nếu là chuyện tương lai thì tính sau  |
| <div class="menu">(dòng 11) | thay đổi  | làm ngăn accessibility thiếu và ảnh hưởng trực tiếp đến phần kinh doanh và tiềm năng của dịch vụ , trang web | thay đổi cả cặp thẻ của  <div> thành  cặp <nav>.em đăng lên các trang web chấm điểm SEO thấy điểm cao hơn đây là phần chủ yếu và dễ chứng minh nhất |
|  <label for="email">Email</label>(dòng 59) | thay đổi  | việc đoạn code html không hoàn thiện tính năng này ảnh hưởng trực tiếp đến UX trải nghiệm của khách hàng với trang web và ảnh hưởng đến việc kinh doanh , uy tín của Vân  | thay đổi phần for khớp với id “thu-dien-tu” thì sẽ giúp cải thiện trải nghiệm thu thập thông tin , kinh doanh của Vân , và dùng của khách hàng được cải thiện  |
| <input type="tel" id="so-dien-thoai" name="so_dien_thoai" pattern="0[0-9]{10}" placeholder="0912345678" required>(dòng 64) | thay đổi | Dòng 64 gợi ý placeholder tổng là 10 số nhưng điều kiện pattern là 11 số gây nhầm lẫn
- việc này ảnh hưởng trực tiếp đến việc thu thập dữ liệu , thông tin để phục vụ cho việc bán hàng , hỗ trợ khách hàng của vân . Cũng ảnh hưởng đến việc Khách hàng trải nghiệm dịch vụ qua trang web , gây mất uy tin và khẳng định rằng Vân rất thiếu chuyên nghiệp | số điện thoại ở việt nam gồm 10 số , việc điều kiện đang sai cấu trúc ta đổi đoạn pattern và dữ liệu bên trong thành patternt=”0[0-9]{9} là đủ 10 số giống với placeholder thì sẽ giúp cải thiện trải nghiệm thu thập thông tin , kinh doanh của Vân , và dùng của khách hàng được cải thiện  |

## 1 và 4 :Công cụ nào thấy vấn đề nào

| Vấn đề (dòng) | Script | Trình kiểm W3C | Gửi thử biểu mẫu | Ngăn Accessibility |
| --- | --- | --- | --- | --- |
| <div> ở dòng 11 có class/id "menu": vùng này có thẻ ngữ nghĩa riêng là <nav>.  | thấy | không | không | thấy |
| From line 59, column 13; to line 59, column 31 không trùng id với for  `<label for="email">Email`  | thấy | thấy | không | không |
| Dòng 64 gợi ý placeholder tổng là 10 số nhưng điều kiện pattern là 11 số gây nhầm lẫn | không | không | có  | không |

## 5. Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: …
- Đề xuất tôi giữ, và cách tôi kiểm chứng: …
- Đề xuất tôi loại, và vì sao: …
1. **vấn đề 1** :<div> ở dòng 11 có class/id "menu": vùng này có thẻ ngữ nghĩa riêng là <nav>.
- việc  trang không đủ vùng tối thiểu , sẽ khiến cho việc kinh doanh của cả Vân và khách hàng ảnh hưởng do thiếu tính  Accessibility và điểm SEO không được đánh giá cao khiến trang web khó tiếp cận với khách hàng hơn . Ngoài ra còn ảnh hưởng đến phần uy tín của Vân vì trang web chưa hoàn thiện v..
**Vấn đề 2**  :From line 59, column 13; to line 59, column 31 không trùng id với for  `<label for="email">Email`  
- việc đoạn code html không hoàn thiện tính năng này ảnh hưởng trực tiếp đến UX trải nghiệm của khách hàng với trang web và ảnh hưởng đến việc kinh doanh , uy tín của Vân
**Vấn đề 3** : Dòng 64 gợi ý placeholder tổng là 10 số nhưng điều kiện pattern là 11 số gây nhầm lẫn
- việc này ảnh hưởng trực tiếp đến việc thu thập dữ liệu , thông tin để phục vụ cho việc bán hàng , hỗ trợ khách hàng của vân . Cũng ảnh hưởng đến việc Khách hàng trải nghiệm dịch vụ qua trang web , gây mất uy tin và khẳng định rằng Vân rất thiếu chuyên nghiệp