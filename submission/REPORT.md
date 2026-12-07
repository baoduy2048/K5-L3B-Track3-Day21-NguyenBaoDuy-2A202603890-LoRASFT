# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Bảo Duy (cá nhân) · Máy: Colab T4 · Adapter: live do tôi train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenBaoDuy-2A202603890-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: (https://drive.google.com/drive/folders/1d4UwhH-eAfuEsiN5iPjE011m6pkyA-hV?usp=sharing) · Công cụ AI đã dùng: Claude Code 

## 1 · Mask audit
phần tính loss là phần cuối của dòng training, tool result ko tính vì đây là dữ liệu do môi trường trả về ko phải do model tự sinh ra.
## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, effective batch 8, max_length 1536, seed 21, fp16 (T4) · rows: 1040 (1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → 1040 row, mỗi quyết định một row; 3.08% token được tính loss) · trainable params: 10,092,544 / 606,142,464 · thời gian: 11.3 phút (130 step).
Loss giảm từ 0.65 (step 5) xuống ≈0.01 chỉ sau ~30 step và kết thúc ở ≈0.002–0.005: model thuộc rất nhanh định dạng tool-call của các row train. Nhưng loss đo trên dữ liệu train theo kiểu teacher forcing và chỉ trên 3% token quyết định, nên không nói được model có tự sinh đúng chuỗi tool qua nhiều lượt trên task dev chưa thấy và để lại đúng state database hay không; vì vậy tôi không chọn hay đánh giá adapter theo loss mà dùng pass^k ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 dev task mỗi contract, temperature 0.7.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.28 (0.1667 → 0.2833) | |

Base zero-shot: pass^k 0.07, 16631 tokens / solved. Format hợp lệ SQL: base 0.68 → adapted 0.97.

Kết luận: Trên contract A (tool-call), adapter zero-shot thắng rõ prompt mạnh nhất của base (few-shot): pass^k 0.27 → 1.00 trên cùng 60 dev task, k = 3. Few-shot chỉ giúp base từ 0.07 lên 0.27, còn adapter giải cả 60 task ở cả 3 lượt. Adapter cũng rẻ hơn: prompt mỗi call 1056 thay vì 1920 token (không cần 4 ví dụ) và gần như không tốn token cho lượt hỏng, nên tokens / solved giảm ≈3.9 lần (13283 → 3396). Đổi lại, ở bước 3 tôi không thấy mất mát nào: regression trên contract B (SQL, không train, cùng prompt few-shot) không giảm mà tăng 0.17 → 0.28, chủ yếu vì tỉ lệ trả lời đúng định dạng tăng 0.68 → 0.97 (pass^1 chỉ tăng 0.28 → 0.34). Cái giá thực sự là cần GPU để train (11.3 phút trên T4) và một bước export có thể làm mất điểm (§4).

## 4 · Export
30 dev task đầu (`--limit 30`), k = 3, llama-server `--jinja`. Dòng "trước export" là adapted HF tính lại trên đúng 30 task này.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.9667 |
| n21-Q8_0.gguf | 639.4 | 0.9667 |
| n21-Q4_K_M.gguf | 396.7 | 0.9333 |

Chat template có trong GGUF: có (`template_in_gguf: true`).
Export có làm mất điểm nhưng ít: f16 và Q8_0 đều 0.9667 (1/30 task, A-0044, có lượt hỏng), Q4_K_M 0.9333 (thêm A-0188), format vẫn 1.00 ở mọi file. Vì f16 gần như giữ nguyên trọng số mà vẫn tụt so với HF, phần mất đầu tiên nhiều khả năng đến từ đường chạy mới (chat template lưu trong GGUF, llama-server parse tool call) hơn là từ làm tròn; Q8_0 không mất gì thêm, Q4_K_M mất thêm 1 task để đổi lấy file nhỏ bằng 1/3 f16. Chat template có nằm trong GGUF (`template_in_gguf: true`), nên file đã export được coi là một model mới và đã được đo lại trên dev slice.

## 5 · Điều chúng tôi chưa chắc
- **Cỡ mẫu nhỏ:** 60 dev task mỗi contract, k = 3, temperature 0.7, một lần train với một seed (21). Ở export chỉ có 30 task, nên chênh 1 task = 0.033 pass^k; khác biệt HF → f16 → Q4_K_M (1–2 task) có thể chỉ là nhiễu sampling, chưa đủ để kết luận chắc chắn.
- **pass^k = 1.00 có thể đánh giá quá cao khả năng tổng quát:** split theo `task_id` nên không có task dev nào trong train, nhưng task dev được sinh từ cùng template và cùng thế giới LogiX với task train. Adapter có thể chỉ thuộc template; chưa thử trên câu hỏi diễn đạt khác hoặc database khác.
- **Regression chỉ đo một contract (SQL)** với một prompt (few-shot); mức tăng chủ yếu đến từ định dạng, chưa rõ adapter có làm hỏng khả năng nào khác của model (hội thoại thường, kiến thức chung) không.
- **Baseline chỉ gồm zero và few-shot (4 ví dụ)**, chưa chạy many-shot (`--many`), nên "prompt tốt nhất của base" có thể còn cao hơn.
- **Điều kiện chạy:** bước 3 chạy với batch nhỏ hơn mặc định để tránh OOM trên T4 (chỉ đổi tốc độ, không đổi cách chấm); trước và sau export chạy trên hai backend khác nhau (transformers và llama-server), nên một phần chênh lệch có thể do khác biệt cài đặt sampling giữa hai backend.
