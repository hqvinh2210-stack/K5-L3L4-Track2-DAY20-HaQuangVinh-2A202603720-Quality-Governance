# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Sau khi đối chiếu `baseline` với ca `hold` của CP2, cách xử lý replay được đổi sang giữ một bản ghi đại diện cho mỗi khóa nguồn khi payload giống nhau. `test_replay_keeps_one_row` xác nhận O-1042 chỉ còn một hàng trị giá 240.000 VND ở Silver. `test_hold_keeps_previous_pointer` xác nhận ứng viên tính đơn này thành 480.000 VND bị chặn và con trỏ vẫn ở `gold-prev`. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Ở ca `deck`, lineage quan sát được 2/3 cạnh kỳ vọng. Vì thiếu sự kiện `ingest_orders`, tác động từ `source.orders/status` tới `serving.orders_agent/order_status` chỉ được đánh dấu `POSSIBLE_IMPACT`. Ca `full` bổ sung sự kiện này và xác nhận đường đi. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Tôi dùng Codex để hỗ trợ cài môi trường, sinh mã CP1–CP5. Kết quả kiểm tra được ghi bằng `run.py check CP1` đến `run.py check CP5`, cùng `run.py all` và `evaluate.py`. Tệp `results/score_public.json` ghi 85/85 điểm tự động. |