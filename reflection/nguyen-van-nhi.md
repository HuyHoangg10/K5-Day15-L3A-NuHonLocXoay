# Reflection — Nguyễn Văn Nhi

> Làm ở guide bước 5.3. Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. Vai trò + phần mình làm (trỏ tới file / commit):
   Thành viên, phụ trách tìm data và khám phá người dùng, giữ kho `kb-nvqs/`. Đào data hỏi đáp cổng Chính phủ (N = 24, PR #12), nhóm Facebook (N = 180) và khảo sát (`evidence/`, PR #23).
   Dựng và đối chiếu kho luật: ẩn danh bài hỏi đáp, chép tay Đ4–5 TT 148 rồi đối chiếu 36/VBHN-BQP, sửa lỗi trích PDF (PR #16–#18, `kb-nvqs/DATA_CARD.md`).
   Làm cải tiến lượt 2: luật 6a và liệt kê id hợp lệ cho `can_cu` (PR #24, `codebase/prompts.py`).
   Chạy lượt 2 chính thức `run-7` (23/27), mô phỏng chi phí `simulate-1`, xuất `demo-slides.pdf`, điền impact §2 (PR #34, #40); khai báo dùng AI (PR #26).

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   Dùng Claude Code (Claude Opus) để viết script đếm (`evidence/count.py`, `count_fb.py`, `survey/count_survey.py`), đọc nhóm Facebook công khai ở chế độ chỉ đọc, sửa prompt, viết script chấm cột `pass` bằng code, nháp tài liệu và slide.
   Phải sửa lại: regex ẩn danh bỏ sót họ tên đầy đủ, ngày sinh, địa chỉ thôn/xã nên rà tay từng bài (`DATA_CARD.md` §3); `gpt-4o-mini` chép sai mã căn cứ ở run-2 nên thêm danh sách id hợp lệ vào ngữ cảnh.
   Kịch bản video demo AI viết lấy ca thường không có trong bộ câu thử, nên đổi trang 4 slide sang GT11; AI ghi sai họ của đội trưởng, sửa theo `TEAMS.md`.
   Mình giữ các quyết định: chọn nhóm lỗi để sửa, chạy run-7 đúng một lần, không sửa `expected`, chốt Iterate.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   GT19 (đang bảo lưu kết quả học, có được tạm hoãn không) trượt ở run-1: model trả `not_eligible` dù kho luật không có quy định riêng về bảo lưu, tức là kết luận "không" khi còn thiếu dữ kiện.
   Với người dùng, câu "không thuộc diện" nặng hơn câu "cần hỏi thêm", vì có thể khiến sinh viên bỏ một quyền hợp pháp. Nên mình chọn nhóm lỗi này (GT04, GT09, GT19, GT20) để sửa thay vì nhóm nhiều câu hơn mà ít nguy hiểm hơn.
   Luật 6a chỉ cho `not_eligible` khi người dùng đã tự nói dữ kiện loại trừ; ở run-7 GT19 đạt và nhóm này lên 3/4.
   Bài học: phải đo trên câu chưa chỉnh theo (14 câu ngoài mẫu: 24/28 so với 22/28) và chạy lượt chính thức một lần, vì số trên chính bộ thử đã chỉnh (run-6) dễ đẹp hơn thật.
