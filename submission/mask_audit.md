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

Ở dòng được kiểm tra, mask decision chỉ tính loss trên 37/1194 token (3,1%), gồm lời gọi assign_vehicle và token kết thúc lượt. Kết quả công cụ vẫn nằm trong ngữ cảnh để mô hình ra quyết định, nhưng bị loại khỏi loss vì đó là quan sát do môi trường cung cấp. Chế độ everything tính loss trên cả 1194 token, kể cả kết quả công cụ, nên sẽ dạy mô hình dự đoán cả dữ liệu mà nó phải nhận từ môi trường. Prompt inference là tiền tố của văn bản huấn luyện ở dòng được kiểm tra, còn phép render toàn bộ trajectory chỉ đạt 1/4 lượt, cho thấy vì sao cần kiểm tra theo từng dòng quyết định.
