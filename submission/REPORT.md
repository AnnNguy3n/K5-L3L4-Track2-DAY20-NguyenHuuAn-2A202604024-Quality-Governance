# Báo cáo công bố orders

## R1 · Chất lượng và đối soát

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trong lô tích hợp, Q01 có 32/4.054 đơn vị sai số tiền và Q02 có 8/2.000 đơn vị sai trạng thái, cả hai đều nhận `HOLD`. Q03 thiếu mã khách ở 9/4.252 lượt nhận và Q04 sai miền giá trị ở 27/4.252 lượt, nên các lượt lỗi bị cách ly. Q05 ghi nhận 162/4.090 khóa trùng và trả `WARN`, còn Q06 có 60/4.252 lượt ngoài hạn nhưng vẫn đạt ngưỡng 95% đúng hạn. Đổi Q05 thành `HOLD` sẽ chặn cả lô dù Silver xử lý được replay. Trong ca hold, ứng viên tính O-1042 thành 480.000 VND trong khi Silver ghi 240.000 VND, minh họa lý do cần so từng nhóm để khoản thừa ở nhóm này không bù mất khoản thiếu ở nhóm khác. Sau xử lý, Gold của lô tích hợp công bố 1.630 dòng với tổng 358.429.000 VND.

## R2 · Nguồn đối chứng

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Dòng quarantine có `ingest_id=orders:0:816` dẫn tới dòng 817 của tệp sự kiện, nơi đơn `O-00141`, phiên bản `source_seq=2`, ghi 261.500 VND. Khoản tiền là số nguyên dương và trạng thái `paid` thuộc miền cho phép nên bản ghi qua Q04. Với đúng cặp khóa đó, sổ thanh toán ghi 261.000 VND, vì vậy Q01 phát hiện khoản chênh 500 VND. Trong vận hành, em sẽ đối chiếu với sổ giao dịch do hệ thống thanh toán duy trì độc lập và dùng cả số thứ tự thay đổi để tránh ghép nhầm phiên bản của cùng đơn.

## R3 · Hợp đồng và RACI

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Đổi tên cột làm truy vấn dùng `status` mất trường bắt buộc nên bản minor bị chặn với `BREAKING_REQUIRES_MAJOR`. Bản major thiếu duyệt nhận `MISSING_CONSUMER_APPROVAL`. Khi đủ phê duyệt gắn với SHA-256 của bản đề xuất và fixture chuyển đổi chạy đạt, CI ghi `MIGRATION_VERIFIED`. Em đề xuất giữ song song hai tên trong 30 ngày để ba consumer chuyển truy vấn và so kết quả, rồi bỏ tên cũ ở phiên bản 2.0.0 sau khi cả ba duyệt. Theo RACI, `orders_owner` chịu trách nhiệm cuối cùng (A), `orders_steward` và `platform_custodian` thực hiện (R), còn `privacy_officer` cùng ba consumer `revenue_dashboard`, `cancel_training_set`, `orders_agent` tham vấn (C).

## R4 · Lineage và độ phủ

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong ca deck, job `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường của cột là `source.orders/status → bronze.order_events/after.status → silver.orders/status → serving.orders_agent/order_status`. Deck quan sát được hai cạnh từ Bronze tới view, còn cạnh nguồn tới Bronze chỉ có trong đăng ký, nên tác động từ nguồn tới view được ghi là `POSSIBLE_IMPACT` (2/3). Ca full có thêm sự kiện `COMPLETE` của `ingest_orders` với quan hệ cột nguồn tới Bronze, đưa độ phủ lên 3/3 và xác nhận `CONFIRMED_IMPACT`.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Cùng principal `agent_north`, yêu cầu `req-01` đọc NORTH được `ALLOW_REGION` và trả một dòng, còn `req-03` đọc SOUTH bị `REGION_DENIED` trước khi chạy SQL. Detector nhận đúng 78 span, với 0 báo nhầm và 0 bỏ sót trên bộ kiểm công khai. Nhãn `restricted` đánh dấu họ tên, email, điện thoại và số định danh để kiểm soát ở cấp cột. View loại họ tên, điện thoại và số định danh, che email và giới hạn vùng qua cổng đọc, nhưng ghi chú tự do vẫn phụ thuộc vào detector. Theo Điều 2 khoản 1 và 11 Luật 91/2025/QH15 và Điều 3 khoản 1, 7, 11 Nghị định 356/2025/NĐ-CP, khi áp dụng với dữ liệu thật cần xét cả khả năng nối mã khách hoặc email đã che với một cá nhân. Em đề xuất giữ quarantine tối đa 30 ngày để đối soát và phát lại, xóa sớm khi hoàn tất, đồng thời ghi căn cứ và người duyệt nếu phải giữ lâu hơn, theo nguyên tắc mục đích và thời hạn tại Điều 3 khoản 2–4 và Điều 14 khoản 1, 3 của Luật.
