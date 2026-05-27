1. So sánh POST và PUT

| Tiêu chí                  | POST                                                | PUT                                                                         |
| ------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------- |
| Mục đích                  | Tạo mới tài nguyên hoặc gửi dữ liệu để server xử lý | Cập nhật hoặc thay thế toàn bộ tài nguyên tại một URL cụ thể                |
| Ai sinh ID?               | Thường là server sinh ID                            | Thường client đã biết ID hoặc chỉ định ID trong URL                         |
| Idempotent                | Không idempotent                                    | Có idempotent                                                               |
| Kết quả khi gọi nhiều lần | Có thể tạo ra nhiều tài nguyên khác nhau            | Gọi nhiều lần với cùng dữ liệu thì kết quả cuối cùng không đổi              |
| Khi nào dùng              | Khi tạo mới tài nguyên mà client chưa biết ID       | Khi cập nhật/thay thế tài nguyên đã có hoặc tạo tài nguyên tại URL xác định |
| Ví dụ                     | `POST /api/v1/orders`                               | `PUT /api/v1/orders/ORD001`                                                 |

2. Idempotent là gì?

Idempotent nghĩa là gọi cùng một request nhiều lần thì kết quả cuối cùng trên server vẫn giống như gọi một lần.

Ví dụ với PUT:

PUT /api/v1/orders/ORD001

Body:

{
"customerName": "Nguyễn Văn A",
"address": "Hà Nội",
"productId": "P001",
"quantity": 2
}

Nếu gọi request này 1 lần hay 5 lần thì đơn hàng ORD001 vẫn chỉ có một trạng thái cuối cùng như trên.

Ngược lại, với POST:

POST /api/v1/orders

Nếu gọi 5 lần, hệ thống có thể tạo ra 5 đơn hàng khác nhau với 5 orderId khác nhau.

3. Ai đúng trong tình huống tranh luận?

Đồng nghiệp B đúng.

Nên dùng:

POST /api/v1/orders

Lý do:

Trong bài toán này, client chỉ gửi thông tin đơn hàng gồm:

{
"customerName": "Nguyễn Văn A",
"address": "Hà Nội",
"productId": "P001",
"quantity": 2
}

Client không tự tạo orderId. Hệ thống backend sẽ tự sinh orderId bằng UUID.

Vì vậy, đây là hành động tạo mới tài nguyên Order, và tài nguyên mới này sẽ được server quyết định ID. Theo nguyên tắc REST API, trường hợp này nên dùng POST.

4. Vì sao không nên dùng PUT?

Không nên dùng:

PUT /api/v1/orders

vì PUT thường được dùng khi client đã biết chính xác tài nguyên cần cập nhật hoặc thay thế, ví dụ:

PUT /api/v1/orders/ORD001

Trong khi bài này là tạo mới đơn hàng, và orderId do server tự sinh. Client chưa biết orderId, nên không phù hợp với PUT.