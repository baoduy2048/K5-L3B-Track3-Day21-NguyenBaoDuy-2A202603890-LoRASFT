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

Ở row mẫu A-0002 (quyết định 3/4), chỉ khối `<tool_call>{"name": "assign_vehicle", ...}</tool_call><|im_end|>` của quyết định cuối được tính loss: 37/1194 token, khoảng 3.1%. Mọi thứ phía trước (system prompt chứa luật và schema tool, câu hỏi của người dùng, các lượt `get_shipment` và `find_vehicles` trước đó, và mọi `<tool_response>`) đều là context: model nhìn thấy nhưng không bị chấm loss. Tool result bị loại vì đó là dữ liệu môi trường (database) trả về chứ không phải thứ model sinh ra; nếu train lên nó, model sẽ học tự bịa kết quả tool (ví dụ tự viết danh sách xe) thay vì gọi tool rồi chờ kết quả thật. Với mode `everything`, số token mang loss tăng từ 37 lên 1194, nên phần lớn gradient đổ vào việc chép lại system prompt, câu hỏi và tool result thay vì học ra quyết định đúng. Prompt lúc inference là prefix của text training (`True`), còn nếu render cả trajectory thành một chuỗi thì chỉ 1/4 lượt có prefix đúng; đó là lý do dữ liệu được tách thành mỗi quyết định một row.
