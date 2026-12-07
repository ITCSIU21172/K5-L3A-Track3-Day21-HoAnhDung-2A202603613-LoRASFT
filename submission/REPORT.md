# LAB 21 · Báo cáo (1 trang)

Nhóm: Ho Anh Dung (2A202603613) · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B · Repo: K5-L3A-Track3-Day21-HoAnhDung-2A202603613-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1hB1IzOmbtb4XTaNAxYVCnfZBNwCkxfvJ?usp=sharing · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Trong mode `decision`, chỉ quyết định cuối của assistant (`<tool_call>…</tool_call><|im_end|>`, chiếm 37 / 1194 token ≈ 3.1%) được tính loss; toàn bộ system prompt, lịch sử hội thoại, khối `<think>` và `<tool_response>` đều bị loại khỏi loss. Tool result không được tính loss vì đó là phản hồi từ môi trường bên ngoài chứ không phải hành động của model (train lên phần này sẽ dạy model tự bịa observation). Dùng mode `everything` sẽ tính loss trên toàn bộ 1194 token và phân tán tín hiệu học vào phần context không cần sinh.

## 2 · Train
Config: LoRA r=16, α=32, target modules all-linear, lr=2e-4, 1 epoch (contract A `tool`) · pool dữ liệu: 1058 trajectory đọc vào → 782 sau lọc verdict → 727 sau khử trùng (tách theo `task_id`, không trùng tập dev) · chạy trên Colab T4.
Loss giảm trên tập train chỉ cho biết model khớp token mẫu tốt hơn, không đảm bảo model thực hiện đúng chuỗi gọi tool nhiều bước trên môi trường SQLite thật nên không dùng loss để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (sql) | base → adapted | 0.17 → 0.27 | |

Kết luận: Adapter LoRA SFT thắng vượt trội so với prompt tốt nhất của base model (`few`-shot) trên contract `tool` (`pass^3` tăng từ `0.27` lên `1.00` trên cùng 60 dev task), đồng thời giảm lượng token tiêu tốn mỗi task giải được gần 4 lần (`13283` → `3396` tokens/solved). Trên contract không được train (`sql`, dùng cùng prompt `few`-shot), adapter không gây regression mà còn cải thiện nhẹ (`0.17` → `0.27`, tỉ lệ đúng format tăng từ `0.68` lên `0.96`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |

Quá trình merge và export sang GGUF (`f16` và `Q8_0`) không làm mất điểm nào trên slice 30 dev task (`pass^3` giữ nguyên `1.00`, `format = 1.00`). Chat template của Qwen3 đã được nhúng trực tiếp vào file GGUF (`template_in_gguf: true`, 4168 ký tự).

## 5 · Điều chúng tôi chưa chắc
Phép đo trên tập dev (60 task cho bước 3, 30 task ở bước 4) mới chạy với `k = 3`, `temperature = 0.7` và một cấu hình LoRA cố định (`r=16, α=32, lr=2e-4`), chưa khảo sát độ ổn định qua nhiều seed hay các bài toán ngoài dữ liệu synthetic LogiX-VN. Ngoài ra, bản `n21-Q4_K_M.gguf` chưa hoàn tất vòng chấm do `llama-server` mặc định chạy CPU chậm trên Colab.
