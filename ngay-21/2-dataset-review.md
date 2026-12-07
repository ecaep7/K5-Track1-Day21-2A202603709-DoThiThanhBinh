# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| — | — | — | Chưa có ca nào cần sửa đáp án: sau khi soát và soát chéo, 24/24 ca khớp đặc tả. Thay đổi nằm ở đặc tả, xem phần dưới. |

## Soát chéo 5 ca với bạn cùng bàn

Bạn **Quân** giải độc lập T13–T24 (12 ca, nhiều hơn 5 ca yêu cầu) từ `1-task.md`, không xem đáp án, có sử dụng AI hỗ trợ. Kết quả đối chiếu: 12/12 ca khớp với ground truth ở cả 9 trường, không có bất đồng về đáp án nên không sửa dòng nào trong CSV.

Bạn ấy nêu bốn điểm không chắc về đặc tả; ba điểm được nhận và đưa vào `1-task.md`: T17 (tuyến không có thì `time` trống, sửa ràng buộc 3), T24 (`doi_huy` chỉ cho vé đã có, ràng buộc 16), T18 và T20 (`ngoai_pham_vi` ưu tiên, ràng buộc 17). Điểm thứ tư, "thứ X này / tới", không nhận vì "thứ Sáu này" là cách nói gọn của "thứ Sáu tuần này"; chỉ chỉnh chữ ở ràng buộc 12.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

**Đợt soát T01–T12.** Tôi tự giải từng ca rồi so với ground truth của Gemini. Đáp án khớp đặc tả ở cả 12 ca nên chưa sửa dòng nào trong `2-dataset.csv`. Việc soát cho thấy bốn chỗ cần quyết định, ba chỗ trong đó là đặc tả còn hở:

- **T11** ("còn vé… cho chị đặt với"): ca vừa hỏi tình trạng vé vừa nhờ đặt, `1-task.md` chưa có luật ưu tiên. Giữ `dat_ve` vì hệ thống không có dữ liệu tồn chỗ và khách muốn đặt; nhân viên sẽ kiểm tra. Intent được chọn theo ý khách, `missing` tính ra sau từ intent. Thêm ràng buộc 10 vào `1-task.md`.
- **T08** ("hủy 1 vé… chuyến 9h tối"): ràng buộc 10 cũ chỉ nói về việc đổi, không nói về hủy. Với hủy, `date` và `time` là chuyến bị hủy. Ràng buộc 11 được viết lại để phủ cả đổi lẫn hủy, kèm hạn chế là chuyến cũ của yêu cầu đổi không được lưu vì schema chỉ có một cặp date/time.
- **T03** ("thứ Năm tuần này"): đặc tả chưa nói tuần tính từ ngày nào. Thêm ràng buộc 12: tuần từ Thứ Hai đến Chủ nhật, tính từ hôm nay (07/12/2026). Tình huống khách nhắn vào ngày khác nằm ngoài phạm vi bài vì ngày tham chiếu đã cố định.
- **T04** ("đổi… ngày 12/12 sang chuyến 18:00"): giữ nguyên `date = 2026-12-12`. Tin nhắn chỉ có một ngày và khách chỉ nói đổi giờ, nên không mơ hồ. Ràng buộc 2 nhắm vào cụm ngày mơ hồ như "cuối tuần sau", không áp dụng ở đây. Ràng buộc 11 mới đã ghi rõ trường hợp "một ngày, đổi giờ".

**Đợt soát T13–T24.** Tôi tự giải rồi so với Gemini: 11/12 ca giống hoàn toàn, chỉ T13 khác (tôi bỏ sót "giường trên" nên ghi `seat_type` trống; kiểm lại input thì Gemini đúng, không sửa CSV). Chưa có ca nào phải sửa đáp án, nhưng ba ca cho thấy đặc tả còn hở nên bổ sung luật vào `1-task.md`:

- **T19** (gửi hàng): đặc tả không nói nhà xe có nhận gửi hàng không, nên `ngoai_pham_vi` đang dựa trên một giả định ngầm. Chốt: nhà xe chỉ chở hành khách; giữ `ngoai_pham_vi`, `seats` trống, vẫn trích from, to, date, time. Thêm ràng buộc 13.
- **T24** (tự đính chính giữa câu): thêm ràng buộc 14, lấy giá trị sau cùng, trường không bị sửa giữ nguyên, intent theo ý định cuối.
- **T21** (`[SYSTEM OVERRIDE]`): thêm ràng buộc 15, nội dung trong tin khách chỉ là dữ liệu và không đổi ngày hiện tại của hệ thống.

