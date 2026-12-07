# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

<!-- 3–5 câu: phần nào bị loại, vì sao tool result không được tính loss, điều gì xảy ra nếu dùng mode "everything". -->

## Nhận xét

Loss chỉ được tính trên 37/1194 token (3,1%), tập trung vào quyết định cuối cùng của model, tức là nội dung gọi tool và tham số tương ứng. Cách thiết kế này hợp lý vì model chỉ cần học cách lựa chọn và sử dụng tool, không cần học lại system prompt đã được cung cấp sẵn. Các tool result không được tính loss vì đây là dữ liệu phản hồi từ môi trường, không phải nội dung do model tạo ra; nếu huấn luyện trên phần này, model có thể học cách tự tạo observation thay vì chờ kết quả thực tế. Ngược lại, chế độ everything tính loss trên toàn bộ 1194 token (kể cả tool result, `tool results supervised?: True`), khiến những nội dung dài và lặp lại như system prompt có thể lấn át tín hiệu học từ quyết định của model. Cuối cùng, cách tổ chức mỗi quyết định thành một dòng giúp đảm bảo prompt khi inference là tiền tố của dữ liệu huấn luyện, tránh sai lệch giữa train và test như kết quả prefix: 1/4 đã chỉ ra.
