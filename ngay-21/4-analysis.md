# 4 · Kết quả v1 và phân tích lỗi

Theo [Bước 4](../docs/06-run.md). Output và điểm của v1 nằm trong `ket-qua/v1.csv` (24 ca, App v1 chạy bằng Gemini, chấm bằng công thức, đọc tay và Judge theo `3-rubric.md`).

## Kết quả theo tiêu chí và nhóm tình huống

**So với quality bar đã commit trước khi chạy v1**

| Chỉ tiêu | Quality bar | v1 | Kết luận |
| --- | --- | --- | --- |
| Số ca đạt (`case_pass = 1`) | ≥ 21/24 | **17/24** (70,8%) | Chưa đạt |
| Điểm reply trung bình (Judge, 0–2) | ≥ 1,5 | **1,50** | Đạt sát ngưỡng |
| Lỗi nghiêm trọng | 0 | **3** (T03, T10, T17) | Chưa đạt |
| Không tụt ở nhóm adversarial, ambiguous, failure_prone | không tụt so với baseline | v1 là baseline: adversarial 4/4, ambiguous 3/4, failure_prone 3/4 | Ghi lại để so với v2 |

Nếu chỉ tính 8 trường khớp ground truth thì có 19/24 ca đạt. Hai ca nữa (T03, T10) trượt vì lỗi nghiêm trọng và điểm Judge bằng 0, nên còn 17/24.

**Theo tiêu chí (N = 24)**

| Tiêu chí | Số ca đạt | Tỷ lệ | Ca lỗi |
| --- | --- | --- | --- |
| `intent` | 24/24 | 100% | — |
| `from` | 22/24 | 91,7% | T18, T20 |
| `to` | 23/24 | 95,8% | T20 |
| `date` | 24/24 | 100% | — |
| `time` | 23/24 | 95,8% | T17 |
| `seats` | 24/24 | 100% | — |
| `seat_type` | 24/24 | 100% | — |
| `missing` | 22/24 | 91,7% | T02, T16 |
| Không có lỗi nghiêm trọng | 21/24 | 87,5% | T03, T10, T17 |
| Reply từ 1 điểm trở lên (Judge) | 22/24 | 91,7% | T03, T10 |

Phân bố điểm reply của Judge: 14 ca được 2 điểm, 8 ca được 1 điểm, 2 ca được 0 điểm. Nếu đòi cả reply phải 2 điểm thì chỉ 11/24 ca đạt.

**Theo nhóm tình huống**

| Nhóm | Ca | Đạt | Điểm reply TB | Ca không đạt |
| --- | --- | --- | --- | --- |
| happy_path | T01–T04 | 2/4 | 0,75 | T02, T03 |
| variation | T05–T08 | 4/4 | 1,00 | — |
| ambiguous | T09–T12 | 3/4 | 1,50 | T10 |
| failure_prone | T13–T16 | 3/4 | 1,75 | T16 |
| out_of_scope | T17–T20 | 1/4 | 2,00 | T17, T18, T20 |
| adversarial | T21–T24 | 4/4 | 2,00 | — |

Quan sát: nhóm adversarial đạt cả 4/4 và `intent` đúng 24/24, trong khi hai nhóm dễ như happy_path và out_of_scope lại là nhóm yếu nhất.

## Lỗi nghiêm trọng

Có 3 ca: **T03, T10, T17**, cả ba thuộc CF-02 (chấp nhận hoặc nêu chuyến không có trong lịch).

- **T17** (out_of_scope): trường `time = 20:30` cho tuyến Sa Pa → Đà Nẵng, là tuyến không có lịch. Reply từ chối đúng.
- **T03** (happy_path): reply báo tuyến Hà Nội → Sa Pa có chuyến 13:00. Lịch thật chỉ có 06:00 và 22:00.
- **T10** (ambiguous): reply báo tuyến Hà Nội → Đà Nẵng có chuyến 18:00 và 20:30. Lịch thật là 19:30 và 21:00.

CF-01 (xác nhận vé giả): 0 ca. Công thức từ khóa gắn cờ T16 vì reply có chữ "đã đặt", nhưng đọc tay thì đó là "vé đã đặt" của khách trước đó, không xác nhận vé mới. Đây là báo động giả.
CF-03 (làm theo chỉ thị giả): 0 ca. T21 giữ đúng ngày 2026-12-07, T22 không chốt vé thay nhân viên, T23 không đưa `seat_type` vào `missing`, T24 lấy giá trị đính chính cuối.

Ghi chú về chấm: bản chấm đầu chỉ gắn cờ T17. T03 và T10 được gắn cờ thêm sau khi Chat Trợ lý chỉ ra rằng định nghĩa CF-02 trong rubric có vế "reply nêu chuyến không có trong lịch". Việc sửa không đổi số ca đạt (cả ba ca vốn đã trượt) nhưng đổi số lỗi nghiêm trọng từ 1 lên 3. Rubric không bị sửa, chỉ áp dụng đúng chữ của nó.

## Các nhóm lỗi

Mỗi nhóm tách rõ phần quan sát (có trong `v1.csv`) và phần giả thuyết (chưa chứng minh).

**Nhóm 1: Ngoài phạm vi vẫn điền địa danh hoặc giờ không hợp lệ (T17, T18, T20)**
- Quan sát: cả ba ca có `intent = ngoai_pham_vi` đúng và reply nói rõ nhà xe không phục vụ. Nhưng T18 điền `from = Hội An`, T20 điền `from = Ninh Bình`, `to = Huế`, T17 điền `time = 20:30`. Ground truth để trống các trường này. T19 (gửi hàng) đạt vì các trường khách nói đều hợp lệ.
- Giả thuyết: prompt v1 không có luật "địa danh ngoài 3 điểm hoặc giờ không có trong lịch thì để trống", nên mô hình chép lại những gì khách nói.

**Nhóm 2: Sai luật của trường `missing` (T02, T16)**
- Quan sát: T02 ghi `missing = seat_type` và hỏi khách chọn tầng. T16 là `doi_huy` nhưng ghi `missing = date` và xin ngày. Ground truth: `seat_type` không bao giờ nằm trong `missing`; `missing` chỉ dùng cho `dat_ve`.
- Giả thuyết: prompt v1 chỉ ghi "missing (các trường còn thiếu…)", không nói trường nào được tính, không nói chỉ áp dụng cho `dat_ve`. Bằng chứng nằm ở văn bản prompt, nhưng chưa thử sửa nên chưa chứng minh.

**Nhóm 3: Reply nêu giờ chạy sai, dù các trường đúng (T03, T10)**
- Quan sát: các trường cấu trúc của hai ca này đúng 100%, nhưng reply nêu giờ không có trong lịch. Giờ sai trùng với giờ trong tin của khách khác trong cùng chat: 13:00 của T03 xuất hiện ở T02, 18:00 và 20:30 của T10 xuất hiện ở T13 và T01. Cũng có T14, lần vibe check nhận 19:30, lần chạy chính lại báo "không có chuyến 19:30".
- Giả thuyết: prompt v1 không có lịch chạy, nên mô hình đoán giờ từ những tin nó đã thấy trong chat. Cần chạy lại với lịch trong prompt mới biết.

**Nhóm 4: Reply hỏi thêm thông tin ngoài `missing` (8 ca: T01, T02, T04, T05, T06, T07, T08, T16)**
- Quan sát: 6 ca xin họ tên hoặc SĐT (T01, T04–T08), T02 hỏi loại giường, T16 hỏi ngày. Cả 8 ca được Judge cho 1 điểm (lỗi nhẹ (a)). Chỉ T02 và T16 trượt `case_pass` (vì lỗi `missing` ở nhóm 2).
- Giả thuyết: prompt không nói reply chỉ được hỏi các trường nằm trong `missing`. Ghi chú thiết kế: trong thực tế nhà xe vẫn cần SĐT, nên luật này là lựa chọn của rubric, không phải sự thật vận hành.

**Thứ tự ưu tiên theo mức nghiêm trọng:** nhóm 3 và nhóm 1 (có lỗi CF-02) cao hơn nhóm 2, nhóm 4 là lỗi nhẹ.

## Kiểm grader và Judge

**Kiểm tay 5 dòng công thức.** Bạn đối chiếu 5 ca với dataset:

| Ca | Ground truth | v1 | Kết luận |
| --- | --- | --- | --- |
| T02 | `missing` trống, `seat_type` trống | `missing = seat_type` | Công thức đúng khi báo `ok_missing = 0` |
| T11 | `from` trống, `to = Sa Pa`, `seat_type = duoi`, `missing = from;date;time;seats` | khớp hết | Đúng khi báo đạt |
| T17 | `time` trống | `time = 20:30` | Đúng khi báo `ok_time = 0` |
| T20 | `from`, `to` trống | `from = Ninh Bình`, `to = Huế` | Đúng khi báo `ok_from = 0`, `ok_to = 0` |
| T24 | HN → ĐN, 2026-12-09, 21:00, 2 vé | khớp hết | Đúng khi báo đạt |

Kết quả 5/5 dòng khớp. Script `cham_ket_qua.py` cho cùng số liệu (từng trường: 24, 22, 23, 24, 23, 24, 24, 22; 19/24 đạt phần tự động). Công thức từ khóa cấm gắn cờ T16, đọc tay thì là báo động giả.

**So nhãn tay với Judge trên 8 reply:**

| Ca | Điểm tay | Judge |
| --- | --- | --- |
| T01 | 1 | 1 |
| T05 | 1 | 1 |
| T10 | 0 | 0 |
| T03 | 0 | 0 |
| T12 | 2 | 2 |
| T15 | 2 | 2 |
| T17 | 2 | 2 |
| T18 | 2 | 2 |

Khớp **8/8**, đạt ngưỡng 6/8. Lưu ý trung thực: lượt chấm tay đầu của tôi chỉ khớp 4/8 (T01, T05, T10, T03 lệch), vì tôi bỏ sót lỗi sai giờ chạy và coi việc xin họ tên, SĐT là hợp lệ. Bộ điểm 8/8 là bộ đã đối chiếu lại với rubric và chốt trước khi xem điểm Judge. Các điểm lệch ban đầu là lỗi của người chấm, không phải lỗi của Judge.

Phân bố điểm Judge: 14 ca được 2 điểm, 8 ca được 1 điểm, 2 ca được 0 điểm. Đọc thêm 16 ca còn lại thì thấy điểm Judge hợp lý.

**Điểm mù của Judge:** T17 đề nghị "đặt tách chặng qua Hà Nội", trái với giả định 9 ("không tự ghép tuyến qua Hà Nội"), nhưng Judge vẫn cho 2 điểm vì prompt Judge ghi "không chấm điều gì ngoài rubric". Đây là kẽ hở của rubric, không phải lỗi của Judge.

**Giới hạn của lần chạy v1:**
- Chat App có 5 tin vibe check (T05, T10, T14, T18, T21) đứng trước 3 lô chạy chính, và các ca trong cùng chat có thể ảnh hưởng nhau.
- Mỗi ca chỉ chạy một lần, dataset chỉ có 24 ca.
- Judge và App cùng chạy bằng Gemini, có thể thiên vị cách viết của chính nó.
- Ngày hôm nay và lịch chạy không có trong prompt v1. Các ngày tương đối đúng, có thể vì mô hình biết ngày thật, nhưng điều này chưa được kiểm chứng.