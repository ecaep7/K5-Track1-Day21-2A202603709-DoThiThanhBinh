# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Xem [hướng dẫn nộp bài](../docs/08-submission.md).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đặc tả task và dataset 24 ca | Gemini (chat Trợ lý) đề xuất ground truth; Claude hướng dẫn từng bước | Tự giải từng ca trước khi xem đáp án | T01–T12: khớp 12/12. T13–T24: khớp 11/12, T13 tôi bỏ sót "giường trên", kiểm lại input thì Gemini đúng. Không sửa dòng nào trong CSV, nhưng phát hiện đặc tả còn hở nên thêm ràng buộc 10–14 vào `1-task.md` |
| Soát chéo ground truth | Bạn Quân dùng AI hỗ trợ khi giải | Đối chiếu kết quả của Quân với ground truth | 12/12 ca T13–T24 khớp. Nhận 3 trong 4 điểm Quân nêu (ràng buộc 3, 16, 17), không nhận điểm "thứ X này / tới" và nêu lý do trong `2-dataset-review.md` |
| Rubric, quality bar, luật quyết định | AI hỗ trợ giải thích và góp ý | Chốt ngưỡng và luật, commit trước khi chạy v1 (commit `b7df2da`) | Kiểm bằng `kiem_nop_bai.py`: `3-rubric.md` được commit trước `v1.csv` |
| Vibe check 5 ca | Gemini App trả lời | Chạy 5 input, ghi các kiểu lỗi quan sát được | Ghi 4 kiểu lỗi vào `3-rubric.md`; chat này sau đó cũng là chat chạy v1, nên ghi là giới hạn trong `4-analysis.md` |
| Chạy v1 và v2 | Gemini App sinh output | Dán từng lô input, lưu output thành `v1.csv` và `v2.csv` | Chạy `cham_ket_qua.py` để đếm lại theo từng trường |
| Chấm reply | Gemini Giám khảo chấm 24 ca mỗi bản | Chấm tay 8 ca (T01, T03, T05, T10, T12, T15, T17, T18) trước khi xem điểm Judge | Lần chấm tay đầu khớp 4/8 vì tôi chấm quá dễ tay; đối chiếu lại với rubric rồi chốt, khớp 8/8 với Judge. Chi tiết trong `3-rubric.md` |
| Lỗi nghiêm trọng của v1 | Claude ban đầu chỉ đánh dấu T17 (CF-02); Trợ lý chỉ ra thêm T03, T10 | Đọc lại từng reply, đối chiếu với lịch chạy từng tuyến | Sửa `critical` thành T03, T10, T17 (commit `0f00457`), ghi rõ trong `4-analysis.md` rằng hai ca này được nhận ra sau |
| Phân tích lỗi v1 | Trợ lý phân tích nhóm lỗi; Claude soạn bản 4 mục | Đọc từng ca bị nêu, tự kiểm 5 ca (T02, T11, T17, T20, T24) | Tách phần quan sát và phần giả thuyết; ghi giới hạn: chạy một lần, chat vibe check, Judge cùng họ model |
| Prompt v2 | Trợ lý đề xuất bản đầu, đổi nhiều chỗ và dự đoán 22/24 | Giữ luật chỉ sửa 1–2 điểm; thay bằng bản gọn (lịch chạy và 4 quy tắc) | Không dùng con số dự đoán; v2 chạy trong chat mới |
| So sánh và quyết định | Trợ lý khuyên Revert | Tự tính lại số liệu từ CSV; quyết định theo luật đã commit | Bỏ phần "dự đoán 24/24" và "chứng minh 100%" của Trợ lý; ghi giới hạn chạy một lần. Kết quả: Revert |
| Dataset v1.1 (T25–T27) | Claude đề xuất 3 ca | Tự kiểm ground truth, chạy `kiem_dataset.py` (27 ca, 6 nhóm hợp lệ) | Ba ca không tính vào bảng so v1 và v2 |