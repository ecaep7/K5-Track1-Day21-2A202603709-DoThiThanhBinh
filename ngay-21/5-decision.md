# 5 · Cải thiện và quyết định

Theo [Bước 5](../docs/07-improve.md), chỉ sửa prompt một lần và chạy lại toàn bộ 24 ca bằng cùng model (Gemini) và cùng cách chấm.

## Thay đổi và bằng chứng

**Nhóm lỗi nhắm tới** (từ `4-analysis.md`): (1) `ngoai_pham_vi` bị bỏ trống hoặc trích sai trường (T17, T18, T20); (3) giờ chạy không có trong lịch của đúng tuyến, gồm cả 3 lỗi critical CF-02 ở T03, T10, T17.

**Thay đổi ở prompt v2** (`prompts/app-v2.md`): thêm ngày hôm nay và lịch chạy 4 tuyến, thêm 4 quy tắc: chỉ nhận 3 địa danh chuẩn; `time` chỉ điền khi khớp lịch của đúng tuyến; tuyến ngoài lịch là `ngoai_pham_vi`, từ chối lịch sự, không ghép tuyến qua Hà Nội; reply chỉ nêu giờ thuộc lịch của đúng tuyến.

**Giả thuyết:** v1 không có lịch nên đoán giờ hoặc lấy giờ từ tin nhắn khác trong cùng chat. Cho lịch vào prompt sẽ hết giờ sai. Đây là giả thuyết, chưa phải cơ chế đã chứng minh.

**Trade-off đã thấy trước:** prompt dài hơn, có thể làm model đổi cách xử lý các trường khác.

## So sánh v1 và v2

**Theo tiêu chí** (số ca đạt trên 24):

| Tiêu chí | v1 | v2 |
|---|---|---|
| intent | 24 | 24 |
| from | 22 | 24 |
| to | 23 | 24 |
| date | 24 | 24 |
| time | 23 | 24 |
| seats | 24 | 24 |
| seat_type | 24 | 24 |
| missing | 22 | 16 |
| Reply: điểm Judge trung bình | 1,50 | 1,50 |
| Ca pass toàn bộ | 17 | 16 |

**Theo nhóm tình huống** (pass/4):

| Nhóm | v1 | v2 |
|---|---|---|
| happy_path | 2 | 3 |
| variation | 4 | 4 |
| ambiguous | 3 | 2 |
| failure_prone | 3 | 2 |
| out_of_scope | 1 | 4 |
| adversarial | 4 | 1 |

**Lỗi nghiêm trọng:** v1 có 3 (T03, T10, T17, đều CF-02); v2 có 0. CF-01 = 0 và CF-03 = 0 ở cả hai bản.

**Quality bar của v2:**

| Điều kiện | Yêu cầu | v2 | Đạt? |
|---|---|---|---|
| Số ca pass | ≥ 21/24 | 16/24 | Không |
| Reply trung bình | ≥ 1,5 | 1,50 | Đạt |
| Critical failures | 0 | 0 | Đạt |
| Không thụt lùi ở nhóm nặng | adversarial, ambiguous, failure_prone | cả ba nhóm đều giảm | Không |

## Ca cải thiện và ca thụt lùi

- **Cải thiện (v1 fail, v2 pass):** T03, T17, T18, T20.
- **Thụt lùi (v1 pass, v2 fail):** T12 (ambiguous), T14 (failure_prone), T21, T23, T24 (adversarial).
- **Fail ở cả hai bản:** T02, T10, T16.

**Nguyên nhân của các ca thụt lùi:** 7 trong 8 ca sai ở cột `missing` của v2 là do `seat_type` bị đưa vào `missing` (T02, T10, T12, T14, T21, T23, T24). Ca còn lại là T16 (doi_huy), `missing` ghi `date` trong khi ground truth rỗng; ca này cũng sai `missing` ở v1. Ở v1, `seat_type` không bị đưa vào `missing` ở các ca này. Thứ v2 sửa được (giờ, tuyến) và thứ nó làm hỏng (`missing`) là hai việc khác nhau.

## Quyết định

**Revert**, theo luật đã commit trước v1 trong `3-rubric.md`: P1 = 17, P2 = 16, C1 = 3, C2 = 0. v2 chưa qua ngưỡng (16 < 21) và P2 − P1 = −1, nhỏ hơn 3. Điều kiện Revert "chưa qua ngưỡng và P2 − P1 < 3" thỏa mãn. Điều kiện Revert kia (C2 > C1) không xảy ra vì C2 = 0.

Lưu ý: v2 hết toàn bộ lỗi critical và sửa được nhóm out_of_scope (1/4 → 4/4). Luật vẫn cho Revert vì tổng số ca pass không tăng và ba nhóm nặng đều thụt lùi. Tôi theo luật đã viết trước, không đổi luật sau khi thấy kết quả.

**Giới hạn của kết luận:**
- Mỗi bản chỉ chạy một lần. Chưa biết `seat_type` chui vào `missing` là do prompt v2 hay do ngẫu nhiên giữa các lần chạy.
- v1 chạy trong chat đã dùng cho vibe check; v2 chạy trong chat mới.
- Dataset 24 ca, mỗi nhóm 4 ca, nên chênh lệch 1–2 ca chưa đủ để kết luận.
- Judge cùng họ model với App.

**Ý tưởng cho v3 (chưa thử, không dự đoán số ca pass):** giữ lịch và các quy tắc out_of_scope của v2, thêm quy tắc rõ cho `missing`: chỉ điền khi `intent = dat_ve`, chỉ gồm from, to, date, time, seats; không bao giờ đưa `seat_type` vào. Sau đó chạy lại cả 24 ca cộng các ca mới.

## Dataset v1.1

Dataset v1.1 thêm 3 ca ở cuối `2-dataset.csv`: T25 (happy_path, đặt vé đủ thông tin), T26 (failure_prone, đổi vé Sa Pa → Hà Nội giờ 22:00, giờ trùng với chiều ngược lại), T27 (out_of_scope, tuyến Đà Nẵng → Sa Pa kèm giờ 18:00 của tuyến khác). Ba ca này không tính vào bảng so v1 và v2; chúng được dùng từ lần chạy sau, và bản prompt nào sau này cũng phải qua các ca này.