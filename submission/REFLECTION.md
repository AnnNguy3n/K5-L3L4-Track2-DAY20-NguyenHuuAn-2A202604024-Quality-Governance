# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Ở CP0, cộng trực tiếp các lượt nhận cho O-1042 cho kết quả 480.000 VND. Sau phép đo baseline, em chuyển sang khử replay ở Silver trước khi cộng tiền. Phép kiểm `test_replay_keeps_one_row` kiểm việc giữ một bản ghi, còn `results/gate.json` cho thấy O-1042 còn 240.000 VND. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Precision và recall đều bằng 1 trên bộ PII công khai. Nếu khách viết số điện thoại theo một định dạng ngoài các mẫu đã kiểm, detector có thể bỏ sót trong ghi chú giao hàng và phần đó có thể xuất hiện trong view. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Ở CP0–CP5, em tự viết mã và dùng Codex để giải thích tài liệu, ý tưởng, vai trò từng đoạn mã, gợi ý gỡ lỗi và đề xuất test. Ở CP6, em dùng Codex giải thích cách xem và đối chiếu số liệu, gợi ý cách viết và sửa REPORT và REFLECTION. Việc kiểm chứng ở CP6 gồm đối chiếu sự kiện với ledger theo cùng khóa, so run ID với RunEvent và chạy bộ chấm công khai. |
