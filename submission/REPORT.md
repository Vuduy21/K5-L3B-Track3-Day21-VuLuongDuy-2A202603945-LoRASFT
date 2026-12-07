# LAB 21 · Báo cáo (1 trang)

Nhóm: Vu Luong Duy (2A202603945), bài cá nhân · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuLuongDuy-2A202603945-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/drive/folders/1JGSu1GK3ln_MPKdA2rFrrdLIL5QVhatX?usp=drive_link · Link GGUF: https://drive.google.com/drive/folders/1wyT_-PecRPDgb9iBNLb-619aF3IK-4wP?usp=sharing · Công cụ AI đã dùng: Claude Code

## 1 · Mask audit
Chỉ quyết định cuối (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3,1%) ở dòng mẫu. System prompt và tool result bị loại khỏi loss, vì tool result là lời của môi trường; train lên nó sẽ dạy model tự bịa observation thay vì chờ kết quả thật. Chế độ `everything` tính loss trên 100% token (kể cả tool result), để phần system prompt dài và lặp lại lấn át tín hiệu từ quyết định.

## 2 · Train
Config: LoRA r=16, α=32, target all-linear, lr 2e-4, 1 epoch (130 bước), fp16 trên Colab T4 · rows: 1040 · thời gian: 12,3 phút.
Dữ liệu: 1058 dòng đọc → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng train (mỗi quyết định một dòng); 34.400/1.118.648 token mang loss (3,08%); 10.092.544/606.142.464 tham số train được (1,67%). Loss giảm từ 0,65 xuống 0,004, nhưng điều đó chỉ cho thấy model khớp dữ liệu train (có thể do dữ liệu lặp lại, dễ học thuộc), không cho biết model làm đúng task; vì vậy kết luận chỉ dựa vào pass^k trên dev ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (SQL) | base → adapted | 0.1667 → 0.2833 | |

Base thử zero (pass^k 0.07) và few (0.27); few tốt hơn nên là baseline. Tất cả run đều `live`, chấm trên 180 episode mỗi run (60 task × k=3).

Kết luận: adapter thắng prompt mạnh nhất của base trên contract tool (pass^k 1.00 so với 0.27) và dùng ít token hơn cho mỗi task giải được (3396 so với 13283), vì ví dụ đã nằm trong weights nên prompt ngắn hơn (1056 so với 1920 token/call). Trên contract SQL (không được train) adapter không làm hỏng mà còn tăng nhẹ (0.1667 → 0.2833, format 0.68 → 0.94). Số tuyệt đối 1.0 quá cao nên cần đọc thận trọng, xem §5.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.0 |
| n21-f16.gguf | 1198.2 | 0.9667 |
| n21-Q8_0.gguf | 639.4 | 0.9667 |
| n21-Q4_K_M.gguf | 396.7 | 0.9333 |

Chạy lại 30 task dev (k=3, 90 episode mỗi file), cùng task IDs với điểm trước export (`same_task_ids: true`), prompt zero, `enable_thinking=false` được gửi. Export làm mất một ít điểm: f16 và Q8_0 giảm từ 1.0 xuống 0.9667, Q4_K_M xuống 0.9333 (pass^1 0.9444), đổi lại dung lượng giảm từ 1198 MB xuống 397 MB; format vẫn 1.0 ở mọi file. Chat template có nằm trong GGUF (4168 ký tự, `template_in_gguf: true`). Chưa thử `--no-template-kwargs`.

## 5 · Điều chúng tôi chưa chắc
- **Điểm 1.00 của adapter có thể là học thuộc mẫu.** Adapted đạt pass^k 1.00 (180/180 lượt) và loss train xuống 0,004. Dev tách theo `task_id` với train, nhưng các task LogiX sinh từ cùng khuôn, nên task khác ID vẫn có thể rất giống nhau. Vì vậy kết quả chỉ cho thấy adapter thắng trên dev này, chưa chứng minh tổng quát hoá sang task có dạng khác. Nhóm chưa kiểm tra độ giống giữa dev và train.
- **Cỡ mẫu nhỏ và một lần chạy.** 60 task dev, k = 3 (180 lượt mỗi run), nhiệt độ 0,7, một lần chạy cho mỗi cấu hình, không lặp seed, không có khoảng tin cậy. Sau export chỉ chạy 30 task (90 lượt) nên không so sánh trực tiếp với 60 task ở CP3 được; chênh 0,03–0,07 giữa HF và GGUF tương đương 1–2 task, có thể nằm trong nhiễu.
- **Regression SQL.** Adapter tăng pass^k từ 0.1667 lên 0.2833 và format từ 0.68 lên 0.94 trên 60 task; mức tăng nhỏ trên mẫu nhỏ nên chỉ kết luận được là không thấy adapter làm hỏng SQL, chưa kết luận nó cải thiện SQL.
- **Base được chọn prompt tốt nhất trong hai mode** (zero và few, 4 ví dụ). Nhóm không thử many-shot (`--many`) nên baseline có thể chưa phải mạnh nhất có thể.
- **Điều kiện đo.** Train và chấm trên Colab T4 (fp16), chấm adapter và base bằng backend HF với `--batch 4` (sau khi `--batch` mặc định 16 bị hết bộ nhớ GPU ở base few-shot); chấm GGUF bằng `llama-server`. Hai backend khác nhau nên chênh lệch sau export gồm cả ảnh hưởng của lượng tử hoá lẫn khác biệt backend, chưa tách riêng được. Chưa thử `--no-template-kwargs`.
