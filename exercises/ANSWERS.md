# Bài làm Ngày 27 · FinOps

Họ tên: Đỗ Quốc Khánh

Mã sinh viên: 2A202603823

## Bài 1 · Chi phí trên mỗi ticket giải quyết được

Một request RAG dùng Sonnet với 8.200 token đầu vào và 500 token đầu ra tốn 0,0214 USD. Với 100 ticket mỗi cấu hình, bảng dưới đây tính cả chi phí của các ticket phải chuyển cho người xử lý. Các khoản tiền tính bằng USD.

| Cấu hình | Mỗi call | Tổng tiền model | Công cụ | Nhân công | Tổng | Agent giải quyết | Chi phí/ticket giải quyết được |
|---|---:|---:|---:|---:|---:|---:|---:|
| A · Sonnet | 0,0100 | 3,00 | 0,20 | 12,00 | 15,20 | 92 | 0,1652 |
| B · Haiku | 0,0005 | 0,20 | 0,20 | 45,00 | 45,40 | 70 | 0,6486 |

1. Mỗi call của B chỉ tốn 1/20 so với A, nhưng mỗi ticket giải quyết được lại tốn gấp 3,93 lần. Riêng 30 lần chuyển cho người xử lý chiếm 99,1% tổng chi phí của B.
2. Gọi h là chi phí mỗi lần chuyển. Từ (3,2 + 8h)/92 = (0,4 + 30h)/70 suy ra 2.200h = 187,2. Hai cấu hình hòa vốn tại h ≈ 0,0851 USD. Trên mức này A rẻ hơn.
3. Một ticket có thể phát sinh nhiều request do thử lại. B gọi 400 lần nhưng chỉ xử lý được 70 ticket. Đo theo token hoặc request bỏ qua chi phí nhân công và dễ khiến đội vận hành chọn B.

## Bài 2 · Phân bổ chi phí

1. Trong [báo cáo prod](showback.md), acme dẫn đầu với 0,1320 USD (40,8% tổng 0,3237 USD). Nếu toàn bộ 0,0270 USD chưa gán tenant thuộc về lawfirm thì lawfirm sẽ đạt 0,1430 USD và vượt acme. Theo tính năng, summary đứng đầu với 39,8%.
2. Chi phí thiếu ít nhất một tag bắt buộc chiếm 5,8%. req-007 thiếu user_id và req-008 thiếu feature. Gateway nên lấy danh tính từ phiên xác thực hoặc tài khoản dịch vụ, suy ra feature từ route và ghi model thực tế từ router. Chỉ yêu cầu bổ sung khi vẫn thiếu thông tin trước khi gọi model.
3. Nên bắt đầu bằng showback để các nhóm đối soát phần chưa phân bổ trước khi tính tiền. Vì chưa phải trả trực tiếp, các nhóm có thể trì hoãn tối ưu. Nên giao người phụ trách và rà soát hằng tuần.

## Bài 3 · Chọn ngưỡng cascade

1. Trong [11 ngưỡng](pareto.csv) (xem thêm [biểu đồ Pareto](pareto.png)), 0,6 cho chi phí thấp nhất khi yêu cầu giải quyết ít nhất 90%. Agent xử lý đúng 905/1.000 ticket, chuyển 17,4% sang Sonnet. Chi phí mỗi ticket giải quyết được giảm khoảng 75,6%, từ 0,00819 xuống 0,00199 USD (tính theo số chưa làm tròn).
2. Với 1,50 USD mỗi ticket sai, ngưỡng tốt nhất là 1,0. Số ticket cần người xử lý giảm từ 95 xuống 17, kéo chi phí mỗi ticket giải quyết được từ 0,15945 xuống 0,03454 USD. Gọi thẳng Sonnet còn rẻ hơn, ở mức 0,03413 USD.
3. Khi chưa tính nhân công, chỉ ngưỡng 1,0 đắt hơn Sonnet trực tiếp (0,00860 so với 0,00819 USD). Mọi ticket đều trả tiền cả hai model để đạt cùng tỷ lệ 98,3%.
4. Cần kiểm tra độ tin cậy của điểm confidence trên dữ liệu thực theo nhóm khách hàng và độ khó, đo thêm p95 độ trễ và chi phí chuyển người. Chạy thử trên một phần lưu lượng và theo dõi tỷ lệ giải quyết vì ngưỡng 0,6 chỉ vượt yêu cầu 0,5 điểm phần trăm.

## Bài 4 · Prompt caching

1. Sonnet hòa vốn ở 20,8% với TTL 5 phút và 51,3% với TTL 1 giờ. Chọn 1 giờ khi nhiều lần tái sử dụng cách nhau 5–60 phút và chi phí đọc, ghi kỳ vọng thấp hơn cả phương án 5 phút lẫn không cache.
2. Đặt phần ổn định trước cho 9 hit và 1 miss. Đưa mã đơn lên đầu khiến mỗi mã mới đổi khóa prefix, chỉ còn 2 hit và 8 miss. Mỗi miss vẫn ghi cache với giá bằng 1,25 lần giá input thường ở TTL 5 phút.
3. Với 80% hit, chi phí giảm từ 64.200 xuống 30.120 USD/tháng. Output chiếm 0,005/0,01004 ≈ 49,8% mỗi request. Có thể rút gọn mẫu trả lời, giới hạn token đầu ra và kiểm tra lại chất lượng.
4. Đo trên llama.cpp với Qwen3-4B Q4_K_M, một slot và 10 mã đơn theo thứ tự của bài. Lặp mỗi phần ổn định 12 lần để tạo prompt 313 token. Khi đặt phần ổn định trước, 9/10 request tái sử dụng phần lớn prompt (chỉ xử lý lại 9 token), TTFT trung vị 18,5 ms. Khi đặt mã đơn trước, chỉ 2/10 request tái sử dụng được phần lớn prompt, TTFT trung vị 126,5 ms. TTFT được ước lượng bằng thời gian HTTP cục bộ khi sinh đúng một token sau khi làm nóng máy chủ.

## Bài 5 · Rủi ro của semantic cache

1. Ở 0,85 có 8 hit trên 16 cặp, trong đó 7 hit sai (87,5%). Hai câu về SALE50 và SALE20 đạt 0,930 nhưng có thể có điều kiện áp dụng khác nhau. Trả nhầm khiến khách tin rằng mã của mình còn hiệu lực. Kiểm tra entity giữ lại 1 hit đúng và loại cả 7 hit sai.
2. Ngưỡng 0,95 loại hết cả hit đúng, nên không tiết kiệm được lần gọi nào trên tập này.
3. Hai câu khác nhau ở từ phủ định, ngày viết bằng chữ hoặc địa danh có thể có cùng tập entity rỗng. Nên giới hạn cache vào FAQ ổn định và tra cứu trực tiếp với dữ liệu cá nhân.
4. Đo thực tế bằng `gemini-embedding-001` (`python ex05_semantic_cache_trap/trap.py --gemini`) trên 16 cặp cho thấy embedding thật đẩy điểm của **cả hai nhóm** lên cao: paraphrase đạt 0,930–0,996 nhưng near-miss cũng đạt 0,860–0,950 (cặp `#55501` vs `#55510` chạm 0,950). Ở ngưỡng 0,85, số hit tăng lên 16/16 với **8/8 false hit** (false-hit rate 50%, nặng hơn về số near-miss lọt qua so với 7/8 ở trigram); ở 0,90 vẫn còn 5 false hit (38%); ở 0,95 đạt 5 true hit, 0 false hit nhưng mất 3/8 paraphrase và near-miss cao nhất đã sát ngưỡng. Kết hợp `entity_guard` ở ngưỡng 0,85 giữ trọn **8/8 true hit và 0 false hit**.

## Bài 6 · Lấy mẫu log

1. Giữ 8.538/50.000 log, giảm 5,86 lần và giữ đủ 98/98 ERROR. Mức giảm thấp hơn 10–100 lần vì trace có WARN, ERROR, quá chậm hoặc quá đắt được giữ toàn bộ. Với một triệu log 4 KB mỗi ngày, chi phí ước tính giảm từ 2,10 xuống 0,36 USD/ngày.
2. Dùng chung bucket giúp giữ nhất quán các bước cùng mức log trong một trace. Với trace thường, nếu giữ DEBUG (1%) thì cũng giữ INFO (10%). Tung đồng xu riêng dễ làm mất các bước trước lỗi.
3. Head sampling quyết định trước khi biết tổng thời gian và chi phí. Một trace khởi đầu bình thường có thể vượt 10 giây hoặc 1 USD sau nhiều lần thử lại. Tail sampling đánh giá được cả hai sau khi trace kết thúc.
4. Tăng tạm tỷ lệ INFO cho route cần điều tra, giảm DEBUG ở nhóm ít ưu tiên, đặt hạn mức log theo ngày và tự khôi phục tỷ lệ cũ khi hết phiên debug. Giữ nguyên quy tắc cho trace bất thường.

## Bài 7 · Kiểm định phương án giảm chi phí

Baseline của bài 7 có eval 0,920 và chi phí 0,00819 USD/ticket giải quyết được. Hai cột thời gian tính bằng ms.

| Ứng viên | USD/ticket | Eval | p95 latency | p95 TTFT | Kết quả | Exit | Lý do loại |
|---|---:|---:|---:|---:|---|---:|---|
| Cascade 0,6 | 0,00199 | 0,905 | 3900 | 700 | PASS | 0 | — |
| Chỉ Haiku | 0,00049 | 0,818 | 1900 | 300 | FAIL | 1 | eval_below_min, eval_regression |
| Mã đơn ở đầu | 0,00910 | 0,920 | 3350 | 560 | FAIL | 1 | no_savings |
| Scale-to-zero | 0,00680 | 0,920 | 9400 | 8900 | FAIL | 1 | latency_p95, ttft_p95 |

1. Haiku rẻ nhất, giảm 94% chi phí nhưng eval dưới 0,90 và giảm 0,102 so với mức giảm tối đa 0,02.
2. Có thể chuyển các request đầu tiên sang dịch vụ dự phòng trong khi máy chủ khởi động. Đo lại cả chi phí dự phòng và p95 để xác nhận TTFT ≤ 800 ms, latency ≤ 4.000 ms.
3. Đặt mã đơn ở đầu làm chi phí tăng 11%. Gate phải yêu cầu tiết kiệm thực sự để tránh triển khai một thay đổi tăng chi phí vận hành dù vẫn đạt SLO.
4. Chạy gate trong CI trước khi hợp nhất cấu hình router và chạy lại trên lưu lượng thử nghiệm trước khi triển khai rộng. Chỉ cho phép chủ dịch vụ và trưởng nhóm SRE cùng duyệt ngoại lệ có thời hạn, ghi rõ lý do và kế hoạch quay lui.
