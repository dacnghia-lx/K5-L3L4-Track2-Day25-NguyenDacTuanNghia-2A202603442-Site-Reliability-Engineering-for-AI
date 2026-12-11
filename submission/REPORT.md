# SRE cho gateway chăm sóc khách hàng

Nguyễn Đắc Tuấn Nghĩa · MSSV 2A202603442

Máy đo dùng Intel Core i5-12400F (6 lõi, 12 luồng), Windows 11 Pro, Python 3.12.10. Các lượt chạy dùng seed 25, tải đến theo lịch Poisson. Kết quả mô tả dịch vụ mô phỏng trên máy này.

## Phần A · Người dùng chờ bao lâu?

**A1.** Với một lượt chat, TTFT đo thời gian từ khi gateway nhận request đến token đầu tiên từ provider. TPOT đo khoảng thời gian trung bình giữa các token tiếp theo. Hàng đợi hoặc retry có thể khiến khách chờ lâu mới thấy phản hồi dù phần còn lại xuất hiện đều. Vì vậy, SLI độ trễ là p95 TTFT trên các request thành công, còn availability là số HTTP 200 chia cho toàn bộ request. Theo dõi cả hai giúp phát hiện trường hợp p95 đẹp vì nhiều request đã bị từ chối. `good_rate` đếm các HTTP 200 có TTFT ≤ 800 ms trên toàn bộ request. [Baseline](../results/baseline.json)

**A2.** Cả 137 request đều thành công. Khi lọc dòng có `status == 200` rồi sắp `ttft_ms` tăng dần, phần tử ở chỉ số `int(0.95 × 137) = 130` (đếm từ 0) là **188 ms**, khớp p95 trong JSON. TPOT p95 là 8,58 ms/token. Baseline đạt cả hai mục tiêu trong lượt thử 15 giây. [Log từng request](../results/baseline.requests.jsonl) · [Tổng hợp](../results/baseline.json)

**A3.** Cửa sổ 30 ngày có 43.200 phút. Với SLO 99%, ngân sách tương đương 432 phút mất dịch vụ hoàn toàn nếu lưu lượng đều. Ở 300 request/phút, 12.960.000 request cho phép tối đa **129.600 request lỗi**. Khi lưu lượng thay đổi theo giờ, tính ngân sách trên số request thực tế. [SLO](slo.json) · [Replay theo lưu lượng ngày và đêm](../results/alerts.json)

## Phần B · Chi phí phục hồi khi provider lỗi

**B1.** Mỗi ô lần lượt ghi tỷ lệ thành công (%), TTFT p95 (ms) và số lần gọi provider trên mỗi request khách. Dấu ∅ nghĩa là không có request thành công để tính p95. Các bước cộng dồn, cùng seed và cùng tải. Lịch hoàn tất giữa các luồng vẫn có thể khác nhau.

| Chính sách được đo | Lỗi 503 ngẫu nhiên | Model chính ngừng hoạt động | Giới hạn token |
|---|---:|---:|---:|
| [Starter](../results/before/chaos.json) | 76,81 / 157 / 1 | 0 / ∅ / 1 | 85,19 / 187 / 1 |
| [Retry theo status, tối đa 2 lần](../results/steps/retry/chaos.json) | 92,75 / 172 / 1,217 | 0 / ∅ / 2 | 85,19 / 188 / 1,148 |
| [Thêm full jitter và chờ retry-after](../results/steps/jitter/chaos.json) | 91,3 / 172 / 1,188 | 0 / ∅ / 2 | 88,89 / 1125 / 1,173 |
| [Thêm breaker](../results/steps/breaker/chaos.json) | 94,2 / 203 / 1,232 | 0 / ∅ / 0,174 | 77,78 / 235 / 0,889 |
| [Thêm fallback](../results/steps/fallback/chaos.json) | 100 / 172 / 1,29 | 100 / 94 / 1,145 | 81,48 / 1078 / 1,012 |
| [Thêm bucket và shedding](../results/chaos.json) | 100 / 172 / 1,29 | 100 / 109 / 1,145 | 80,25 / 266 / 0,988 |

**B2.** Với lời gọi sinh văn bản trong mock, gateway thử lại một lần mỗi model cho 429, 500, 502, 503 và 504. Các lỗi này có thể hết sau khi quota hồi hoặc provider phục hồi. Gửi lại cùng payload sau lỗi 400 hoặc cùng thông tin xác thực sau 401/403 không giải quyết được nguyên nhân. Timeout có thể xảy ra sau khi provider đã nhận request, nên trong production cần cơ chế chống thực hiện trùng trước khi mở retry cho thao tác tạo đơn hay thanh toán.

Retry có thể cứu lỗi thoáng qua nhưng làm tăng số lần gọi vào model đã sập. Breaker đếm lỗi liên tiếp theo model, mở sau 4 lỗi, rồi cho một request thăm dò sau 3 giây. Probe thành công đóng breaker, thất bại mở lại. Khi breaker mở, request mới có thể đi thẳng sang `fallback-small`. Lượt retry đã được gateway nhận trước khi breaker mở vẫn có thể chạy. Đổi model còn có tác động đến chất lượng câu trả lời, ngoài các chỉ số độ trễ và thành công mà mock đo được. [Policy](policy.py) · [So sánh outage](../results/chaos.json)

**B3.** Khoảng jitter được lấy đều từ 0 đến trần tăng theo lần retry. Với 429, gateway cộng jitter sau thời gian tối thiểu trong `retry-after`. Provider mô phỏng trả ít nhất một giây, nên riêng thời gian đợi đã vượt mục tiêu 800 ms. Khi chỉ thêm backoff có `retry-after` vào retry, success ở kịch bản giới hạn token tăng từ 85,19% lên 88,89%, còn p95 TTFT tăng từ 188 lên 1.125 ms. Trong lượt cuối, 65/81 request thành công, 62/81 vừa thành công vừa kịp SLO. P95 trên các request thành công là 266 ms nhưng p99 lên tới 2.141 ms. So với starter, success giảm từ 85,19% xuống 80,25%. Breaker của harness nhận một cờ thành công/thất bại cho mỗi lần gọi nên cũng đếm 429 như lỗi model. Hạn mức tính theo key dùng chung giữa hai model, vì thế fallback cũng có thể trả 429. Chính sách ưu tiên tôn trọng tín hiệu provider, giới hạn số lần thử và chấp nhận rằng một số lượt chat sẽ trễ. [Từng request bị giới hạn](../results/chaos-ratelimit.requests.jsonl)

## Phần C · Giữ tài nguyên cho tenant còn lại

**C1.** Với 6 slot và thời gian xử lý xấp xỉ 0,395 s/request, công suất ước tính khoảng 15 request/s. Bucket riêng nạp 9 request/s cho mỗi tenant. Một tenant gửi đều ở mức này chiếm khoảng 3,6 slot, còn chỗ cho dòng `shop` có tải chào 5 req/s. Sức chứa 16 cho phép các cụm request đến sát nhau. Nếu nhiều tenant cùng dùng hết burst, ngưỡng 13 request đang xử lý chặn hàng đợi chung tiếp tục tăng. Đây là giới hạn xấp xỉ vì gateway đọc rồi tăng inflight ở hai vùng khóa khác nhau. [Baseline](../results/baseline.requests.jsonl) · [Cấu hình](policy.py)

**C2.** Good rate của `shop` tăng từ 11,11% lên 97,22% (35/36), p95 TTFT giảm từ 9.843 xuống 469 ms. `noisy` tăng từ 5,57% lên 32,13% (98/305). Trong 207 request `noisy` bị từ chối, 200 nhận 429 và 7 nhận 503. Một request `shop` cũng nhận 503 khi gateway đầy. Trả 429 khi tenant hết token giúp bảo vệ slot cho tenant khác. Trả 503 sớm khi tổng inflight chạm trần giúp request bị từ chối tránh chờ đến khi chắc chắn trễ. Mỗi lượt từ chối vẫn tính vào mẫu số availability và good rate. [Trước](../results/before/fairness.json) · [Sau](../results/fairness.json)

**C3.** Ba gateway giữ bucket riêng có thể cấp cho cùng một tenant tổng cộng 27 request/s và burst 48. Trong production, dùng một bucket chung cho mỗi tenant. Một script Lua trên Redis đọc thời gian, nạp, kiểm tra và trừ token nguyên tử. Nên tính chi phí theo token đầu vào và dự trù token đầu ra, rồi đối soát theo mức dùng thực tế khi stream kết thúc. Hai request có độ dài khác nhau sẽ không chiếm slot lâu như nhau. [Số token trong log](../results/baseline.requests.jsonl)

## Phần D · Đầu gối và capacity

**D1.** Goodput là số request thành công và có token đầu trong 800 ms chia cho thời lượng bậc tải. Mẫu được phát open-loop trong 6 giây mỗi bậc, nên số request thực tế mỗi giây dao động quanh tải chào.

| Tải chào (req/s) | Goodput starter (req/s) | Goodput cuối (req/s) | TTFT p95 cuối (ms) |
|---:|---:|---:|---:|
| 4 | 3,5 | 3,5 | 156 |
| 8 | 6,33 | 6,33 | 188 |
| 12 | 11,83 | 11,83 | 390 |
| 16 | 17,5 | 16,83 | 547 |
| 20 | 8,0 | 16,67 | 578 |
| 24 | 8,17 | 17,0 | 594 |
| 28 | 3,0 | 17,0 | 656 |

Theo định nghĩa của harness, bậc đầu tiên có `good_rate < 0,99` dịch từ 20 xuống 16 req/s. Chính sách cuối bắt đầu từ chối tải sớm hơn, nhưng tại 28 req/s goodput vẫn đạt 17,0 req/s, bằng 100% đỉnh đo được. Starter chỉ còn 3,0 req/s và TTFT p95 lên 4.969 ms tại cùng bậc. [Ramp trước](../results/before/ramp.csv) · [Ramp sau](../results/ramp.csv) · [Tổng hợp](../results/ramp_meta.json)

**D2.** Trung bình `total_ms` của 137 request baseline là 394,84 ms. Đây là xấp xỉ cho thời gian giữ slot ở tải nhẹ vì còn gồm hàng đợi và chi phí gateway. Theo định luật Little, ở trạng thái ổn định khi cả 6 slot bận, λ ≈ 6 / 0,39484 = **15,2 req/s**. Đỉnh goodput quan sát được là 17,0 req/s, cao hơn ước lượng khoảng 12%. Goodput của bậc ngắn có thể vượt ước lượng này vì harness tính cả request hoàn tất sau thời điểm ngừng phát tải và chia cho 6 giây. Muốn ước lượng công suất bền vững cần kéo dài từng bậc và đo thời gian thực giữ slot. [Mẫu thời gian](../results/baseline.requests.jsonl) · [Kết quả ramp](../results/ramp.csv)

**D3.** Bậc tải chào cao nhất đo được vẫn đạt cả availability 99% và p95 TTFT 800 ms là 12 req/s. Tối thiểu theo phép ngoại suy là ⌈60/12⌉ = 5 provider. Nếu dành 20% dự phòng công suất trên từng replica, chọn ⌈60/(12 × 0,8)⌉ = **7 provider và 7 gateway**. Giả định mỗi provider có 6 slot độc lập, cân bằng tải đều, hỗn hợp tenant và độ dài stream giống lab. Ghép một gateway cho mỗi provider là cấu hình triển khai để kiểm tra. Lab không đo được số gateway tối thiểu độc lập với provider. Trước khi triển khai cần thử 60 req/s trên cả cụm và kiểm tra quota theo key có được chia sẻ giữa các replica hay không. [Bậc tải đạt SLO](../results/ramp.csv)

## Phần E · Cảnh báo và ứng phó

**E1.** Burn rate bằng tỷ lệ lỗi trong cửa sổ chia cho 1% lỗi cho phép. Mỗi phút, một luật kích hoạt khi burn vượt ngưỡng ở **cả hai** cửa sổ. Cửa sổ dài đo mức tiêu ngân sách tích lũy, cửa sổ ngắn xác nhận lỗi còn tiếp diễn. Với tải đều, phần ngân sách tiêu ở ngưỡng bằng burn × số phút cửa sổ dài / 43.200. [Luật](alerts.json)

| Mức | Cửa sổ dài / ngắn | Ngưỡng | Ngân sách tương đương | Kết quả replay |
|---|---|---:|---:|---|
| Page nhanh | 60 / 5 phút | 14,4× | 2% | Page `fast_burn` sau 34 phút |
| Page chậm | 360 / 30 phút | 6× | 5% | Page `slow_burn` sau 273 phút |
| Ticket | 4.320 / 360 phút | 1× | 10% | Ticket `chronic` sau 2.200 phút, không page |

Starter phát 5 đợt page nhiễu và page cả `blip` dài 3 phút. Bản cuối có 0 đợt page nhiễu và không page `blip`. [Replay trước](../results/before/alerts.json) · [Replay sau](../results/alerts.json)

**E2. Runbook cho người trực khi nhận page nhanh**

1. Xác nhận cửa sổ 60 và 5 phút đều vượt ngưỡng. Xem tổng request và lỗi theo tenant, model và mã HTTP, rồi đối chiếu p95 TTFT, `good_rate` và thay đổi triển khai gần nhất. Kiểm tra cả mẫu số để tránh suy diễn từ ít request.
2. Dùng `correlation_id` nối request với `trace_id` trong span. Kiểm tra `reason`, `attempts`, `fallback` và `model`. Nhiều 503 từ provider kèm số lần gọi tăng gợi ý upstream lỗi. Nhiều `tenant_rate_limit` tập trung ở một tenant gợi ý tải dồn. [Ví dụ log](../results/chaos-outage.requests.jsonl) · [Span](../results/chaos-outage.spans.jsonl)
3. Nếu model chính lỗi, xác minh fallback còn khỏe, chuyển tải có kiểm soát và theo dõi amplification. Nếu bị 429, kiểm tra quota và tôn trọng thời gian chờ. Nếu hàng đợi tăng vì một tenant, siết quota của tenant đó rồi so sánh `shop.good_rate` trước/sau. Đổi từng biện pháp để biết biện pháp nào có tác dụng.
4. Báo SRE lead và đội provider ngay nếu cả hai model lỗi hoặc burn cửa sổ ngắn tiếp tục vượt ngưỡng sau giảm thiểu. Ghi giờ và tác động từng hành động. Khi burn ngắn dưới ngưỡng đủ một cửa sổ, lỗi và TTFT trở lại mục tiêu ở các tenant, khôi phục lưu lượng từng bước. Đóng sự cố khi kiểm tra lại ở tải bình thường và đã có người phụ trách theo dõi ngân sách còn lại.

**E3. Postmortem mô phỏng · `fast_burn`**

Trong 60 phút, tỷ lệ lỗi cấu hình của luồng chăm sóc khách hàng là 25%. Lỗi vượt nền tiêu **4,66% ngân sách lỗi 30 ngày**, sau khi tính theo lưu lượng thực của replay. Tệp replay không ghi tenant bị ảnh hưởng hay nội dung hội thoại. [Sự cố và tác động](../results/alerts.json)

| Phút mô phỏng | Sự kiện quan sát được |
|---:|---|
| 7.800 | Tỷ lệ lỗi bắt đầu tăng. |
| 7.834 | Bộ cảnh báo phát page đầu tiên. |
| 7.860 | Khoảng lỗi được tiêm kết thúc theo lịch mô phỏng. |

Replay chỉ chứa lưu lượng và lỗi tổng hợp. Provider chính suy giảm là một giả thuyết cần kiểm tra bằng lỗi phân theo model và tình trạng fallback. Không có bằng chứng rằng thao tác của người trực đã kết thúc sự cố. Luật mới phân biệt được đợt lỗi kéo dài với spike ngắn, song 34 phút trôi qua trước page đầu tiên. Đội gateway phụ trách bổ sung dashboard theo model và tenant trước buổi diễn tập tới. SRE trực phụ trách phát lại lịch sử để so thời gian phát hiện và số page nhiễu trước khi đổi ngưỡng. Đội provider phụ trách diễn tập mất model chính và ghi kết quả probe, thời gian chuyển tải cùng goodput sau chuyển.

## Ghi chú dùng AI

Codex đã viết policy, luật cảnh báo và báo cáo, chạy harness trên máy của Nguyễn Đắc Tuấn Nghĩa, tính lại p95 từ JSONL và đối chiếu số liệu với JSON/CSV. Các bước trung gian ở phần B là phép đo lại trên những biến thể cộng dồn của policy. Runbook và các hành động sau sự cố là đề xuất. Timeline phần E lấy từ replay mô phỏng.
