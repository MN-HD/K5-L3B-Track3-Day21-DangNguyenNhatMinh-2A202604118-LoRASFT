# LAB 21 · Báo cáo cá nhân

**Dang Nguyen Nhat Minh · 2A202604118 · L3B**  
**Repo** `K5-L3B-Track3-Day21-DangNguyenNhatMinh-2A202604118-LoRASFT`  
**Thiết lập** LogiX-VN · `Qwen/Qwen3-0.6B` · Colab Tesla T4 cho huấn luyện và CP3 · llama.cpp trên CPU cho CP4. Adapter do tôi huấn luyện và mọi lượt đánh giá đều chạy live.  
**Tệp mô hình** [Adapter LoRA](https://drive.google.com/drive/folders/1Uu0lzVBD0WrhF3jVwfDfQyQzb4PK0ZRh?usp=sharing) · [GGUF f16, Q8_0 và Q4_K_M](https://drive.google.com/drive/folders/10ArLAfaaW6p0LzZZjgQ5sQbD6O3R0G_G?usp=sharing)  
**Công cụ AI đã dùng** ChatGPT hỗ trợ lệnh chạy, đọc log, xử lý sự cố và soạn báo cáo dựa trên kết quả đã lưu.

## 1 · Mask audit

Ở task A-0002, quyết định 3 có 37/1194 token được tính loss. Phần được tính loss là lời gọi công cụ đang học và token kết thúc lượt. Kết quả công cụ chỉ cung cấp ngữ cảnh. Chi tiết xem `submission/mask_audit.md`.

## 2 · Huấn luyện và dữ liệu

Lọc 1058 trajectory theo verdict còn 782, sau khử trùng còn 727. Tập huấn luyện contract tool có 1040 dòng, mỗi dòng ứng với một quyết định. Split theo `task_id` giữ các task dev ngoài tập train. LoRA dùng r=16, α=32, `all-linear`, lr=0.0002, 1 epoch, seed 21. Huấn luyện đủ 130 bước trong 13.0 phút. Loss giảm cho thấy mô hình khớp hơn với các token mục tiêu trong tập train. Khả năng hoàn thành tác vụ được đo riêng trên dev.

## 3 · So sánh trên cùng tập dev

Mỗi contract có 60 task dev và 3 lượt chạy cho mỗi task. Một task chỉ đạt pass³ khi cả ba lượt đều PASS.

| Cấu hình | Prompt | pass³ | Token/lượt thành công |
|---|---|---:|---:|
| Base mạnh nhất · tool | few | 0.25 (25.00%) | 14,207 |
| Adapted · tool | zero | 0.92 (91.67%) | 3,491 |
| Base → adapted · SQL | few cho cả hai | 16.67% → 31.67% | — |

Adapter zero-shot vượt base four-shot trên contract tool và cần ít token hơn cho mỗi lượt thành công, kể cả khi tính token của các lượt thất bại. Điểm SQL trên tập dev tăng 15.00 điểm phần trăm.

## 4 · Kiểm tra sau export

So sánh HF và GGUF trên cùng 30 task dev của contract tool, ba lượt mỗi task.

| Phiên bản | MB | pass¹ | pass³ |
|---|---:|---:|---:|
| adapted (HF, trước export · cùng task) | — | 0.9778 | 0.9333 |
| n21-f16.gguf | 1198.2 | 0.9667 | 0.9000 |
| n21-Q8_0.gguf | 639.4 | 0.9667 | 0.9000 |
| n21-Q4_K_M.gguf | 396.7 | 0.9667 | 0.9000 |

Các bản GGUF có chat template nhúng. Trên tập con này, pass³ giảm từ 93.33% xuống 90.00% sau export. Hai bản lượng tử hóa đạt cùng pass³ với f16, trong đó Q4_K_M có dung lượng nhỏ nhất.

## 5 · Giới hạn

Kết quả dựa trên dữ liệu tổng hợp LogiX-VN, một cấu hình huấn luyện và ba lượt mỗi task. CP4 chỉ dùng 30 task đầu trong tập dev của contract tool. Chênh lệch giữa HF và GGUF phản ánh toàn bộ quy trình export và thay đổi runtime, nên phép đo này chưa xác định được phần chênh lệch do riêng từng yếu tố.
