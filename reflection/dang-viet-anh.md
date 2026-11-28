# Reflection — Đặng Việt Anh

1. Vai trò + phần mình làm (trỏ tới file / commit):
Thành viên, phụ trách câu hỏi, đáp án chuẩn và phần đánh giá. Mình soạn 10 câu ở CP2, sau được nhóm chuyển thành câu ôn trong `data/review_questions.json` (`388dc60`). Mình bổ sung câu thử vào `eval/benchmark.csv` (`62f6d11`), sửa `eval/metric_spec.yaml` (`6b3df6c`), cập nhật cột chấm của `eval/run-1.csv` (`2a5444b`), rồi đưa điểm `run-3` vào `eval/report.md` và `eval/README.md` (`6baeb1b`).

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
Mình dùng Claude để gợi ý đề xuất cột `pass` và `ghi_chu` của `run-3` theo `pass_criterion`. Đây mới là điểm đề xuất: metric hỏi đáp quy định người chấm. Với ca sát ngưỡng như B03, cách đọc tiêu chí khác nhau có thể đổi kết quả từ 22/26 thành 23/26.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
B07 yêu cầu chọn model cho 3 bài toán, tiêu chí đòi 3 model khác nhau, nhưng cả hai lượt đều chọn Claude 3 Haiku cho hai bài. Nhóm đã viết lại prompt nhánh hỏi đáp để yêu cầu chọn khác nhau khi ưu tiên khác nhau, vậy mà câu này vẫn trượt và tổng điểm giữ nguyên 22/26. Mình học được rằng thêm chỉ dẫn vào prompt chưa chắc sửa được lỗi, phải chạy lại cùng bộ câu thử mới biết. B07 do mình viết, và mình thấy đề không nói phải dùng 3 model khác nhau trong khi tiêu chí lại đòi vậy; lần sau yêu cầu nào dùng để chấm thì phải ghi trong đề.
