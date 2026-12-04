# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: [`results/quality.json`](../results/quality.json) (khóa `integration`), [`results/integration.json`](../results/integration.json), [`results/gate.json`](../results/gate.json) (`hold.order_diffs`).

Trên dữ liệu tích hợp, số đơn vị lỗi trên số đủ điều kiện lần lượt là Q01 32/4.054 (`HOLD`), Q02 8/2.000 (`HOLD`), Q03 9/4.252 (`QUARANTINE`), Q04 27/4.252 (`QUARANTINE`), Q05 162/4.090 (`WARN`) và Q06 60/4.252 (`PASS`). Q06 vẫn đạt ngưỡng 95% dù có 60 lần nhận trễ. Nếu đổi Q05 sang `HOLD`, riêng việc có khóa nguồn lặp cũng đủ chặn một lô vốn có thể công bố sau khi xử lý replay. Gold đối soát số hàng và số tiền theo cutoff, ngày, vùng và tiền tệ vì chênh lệch trái dấu giữa các nhóm có thể triệt tiêu trong tổng lô. Ở ca `hold`, O-1042 có 240.000 VND ở Silver và 480.000 VND trong ứng viên, nên con trỏ giữ `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: [`results/quarantine.jsonl`](../results/quarantine.jsonl) (dòng `rule_id` = `Q01`), [`data/integration/order_events.jsonl`](../data/integration/order_events.jsonl) (đọc dòng theo `raw_ref`), [`data/integration/payments_ledger.csv`](../data/integration/payments_ledger.csv).

Đơn `O-00141` với `source_seq = 2` nằm ở dòng 817 của fixture tích hợp, được trỏ tới bởi bản ghi Q01 trong quarantine. Sự kiện ghi 261.500 VND, là số nguyên không âm, và có trạng thái `paid` hợp lệ nên đạt Q04. Ledger cùng khóa ghi 261.000 VND, nên Q01 bắt chênh lệch 500 VND. Hệ thống thật cần sổ thanh toán có thẩm quyền và khóa đối chiếu ổn định, vì kiểm kiểu và miền giá trị chỉ xác nhận giá trị hợp lệ về hình thức.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: [`results/ci/results.xml`](../results/ci/results.xml), [`results/ci/summary.json`](../results/ci/summary.json), [`contracts/ownership.yaml`](../contracts/ownership.yaml).

JUnit ghi `BREAKING_REQUIRES_MAJOR` cho ca đổi tên ở 1.5.0 vì consumer đang đọc `status` sẽ mất cột, và ghi `MISSING_CONSUMER_APPROVAL` khi ứng viên 2.0.0 thiếu phê duyệt gắn với SHA-256 của tệp. Ca major đã duyệt đạt `MIGRATION_VERIFIED` sau khi kiểm ánh xạ và fixture. Phương án chuyển tiếp là thêm `order_status` ở 1.5.0 và giữ cả hai cột trong ít nhất hai chu kỳ phát hành, sau đó bỏ `status` ở 2.0.0 khi cả ba consumer đã xác nhận chuyển xong. Theo ownership, RACI cho thay đổi là **A** `orders_owner`, **R** `orders_steward` và `platform_custodian`, **C** `privacy_officer`, `revenue_dashboard`, `cancel_training_set` và `orders_agent`. Ba consumer trên phải có phê duyệt khớp phiên bản và digest trước khi phát hành major.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: [`results/lineage/deck/events.jsonl`](../results/lineage/deck/events.jsonl), [`results/lineage/deck/impact.json`](../results/lineage/deck/impact.json), [`results/lineage/full/impact.json`](../results/lineage/full/impact.json).

Run `normalize_orders` trong `deck` có ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường đi kỳ vọng là `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Ở độ phủ 2/3, đoạn từ Bronze đến view đã được quan sát, còn tác động từ nguồn đến view là `POSSIBLE_IMPACT`. Ca `full` bổ sung `START` và `COMPLETE` của `ingest_orders` với cạnh nguồn → Bronze, nâng độ phủ lên 3/3 và xác nhận tác động từ nguồn.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: [`results/audit.jsonl`](../results/audit.jsonl), [`results/access.json`](../results/access.json), [`results/pii.json`](../results/pii.json) (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` được đọc vùng `NORTH` và nhận một hàng, còn `req-03` bị `REGION_DENIED` khi yêu cầu vùng `SOUTH` và không thực hiện SQL. Detector ghi 78 khớp đúng, không báo nhầm hoặc bỏ sót trên fixture công khai. Nhãn `restricted` vẫn áp dụng cho họ tên, email, điện thoại và số định danh khi detector bỏ sót, còn `customer_id` dùng nội bộ vì có thể nối lại với hồ sơ cá nhân. Theo ghi chú pháp lý của lab, Điều 2 Luật 91/2025/QH15 và Điều 3 Nghị định 356/2025/NĐ-CP hỗ trợ việc xem xét khả năng định danh, kể cả qua liên kết dữ liệu. View thu hẹp quyền theo vùng, che email và PII phát hiện được trong ghi chú, nhưng mã đơn và email che một phần vẫn có thể hỗ trợ liên kết. Theo đề xuất vận hành trong lab, giới hạn quarantine ở 30 ngày để đối soát và phát lại, xóa sớm khi xong mục đích và ghi lý do cùng người phê duyệt nếu có ngoại lệ lưu giữ, dựa trên Điều 3 và Điều 14 của Luật như trình bày trong [ghi chú pháp lý](../docs/LEGAL_NOTES.md).
