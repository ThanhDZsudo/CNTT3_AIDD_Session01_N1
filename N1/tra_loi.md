1. Bước phải chọn No, keep planning và vì sao

Chọn No, keep planning ngay từ Bước 1 (và chỉnh lại cả Bước 2, 3) vì:
Bước 1 gọi sort trực tiếp lên danh sách đang có làm thay đổi mảng gốc (vi phạm yêu cầu giữ nguyên danh sách cho màn hình lịch sử), và chỉ so sánh chuỗi nên không xử lý được due: null.
Bước 2 chỉ nói đưa việc đã xong xuống cuối nhưng chưa nói việc sắp xếp theo hạn bên trong nhóm đã xong.
Bước 3 chỉ chạy npm test không kiểm chứng được hàm sortByDue mới (không có test cho chức năng này).

2. Những trường hợp kế hoạch chưa nói tới

Việc chưa có hạn (due: null) phải đứng sau mọi việc có hạn, ở cả nhóm chưa xong lẫn nhóm đã xong.
Các việc cùng hạn (hoặc cùng due: null) phải giữ nguyên thứ tự ban đầu.
Nhóm việc đã xong cũng phải được sắp xếp theo hạn (hạn sớm trước, cùng hạn giữ thứ tự cũ, due: null cuối nhóm).
Hàm phải trả về mảng mới và giữ nguyên danh sách gốc (cả thứ tự lẫn nội dung từng việc).
Các trường hợp biên như danh sách rỗng, toàn việc chưa xong hoặc toàn việc đã xong.
