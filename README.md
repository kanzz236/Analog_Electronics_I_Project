# ĐỀ TÀI 8 – MẠCH ĐIỀU KHIỂN ĐỘ SÁNG MA TRẬN LED 5×4 THEO CẢM BIẾN ÁNH SÁNG

## 1. Mục tiêu đề tài

Thiết kế mạch điện tử tương tự có khả năng tự động điều chỉnh độ sáng của ma trận LED 5×4 dựa trên cường độ ánh sáng môi trường.

Nhóm lựa chọn **phương án A – thuần phần cứng tương tự**, không sử dụng vi điều khiển.

### Nguyên lý hoạt động dự kiến

1. **LDR** cảm nhận cường độ ánh sáng môi trường và tạo tín hiệu điện áp thay đổi theo ánh sáng.
2. **LM393** so sánh tín hiệu cảm biến với hai ngưỡng điện áp để phân loại thành ba vùng: ánh sáng yếu, trung bình và mạnh.
3. **Mạch chọn mức** sử dụng transistor, diode và điện trở để chọn một trong ba mức điều khiển PWM tương ứng.
4. **NE555** tạo xung PWM. Mức điều khiển được chọn sẽ làm thay đổi độ rộng xung.
5. **MOSFET logic-level** đóng/ngắt dòng điện qua ma trận LED theo tín hiệu PWM.
6. Ma trận LED 5×4 thay đổi độ sáng theo điều kiện ánh sáng môi trường.

> Lưu ý: NE555 có nhiệm vụ tạo xung PWM, không tự nhận biết ba vùng ánh sáng và không tự chọn duty cycle. Mạch chọn mức nằm giữa khối LM393 và khối NE555, cần được thiết kế cụ thể để tự động chọn ba mức PWM.

## 2. Linh kiện dự kiến

| Khối | Linh kiện | Số lượng dự kiến | Chức năng |
|---|---|---:|---|
| Cảm biến | LDR | 1 | Cảm nhận ánh sáng môi trường |
| Phân loại | LM393 | 1 | Tạo hai ngưỡng so sánh để phân loại ba vùng ánh sáng |
| Tạo PWM | NE555 | 1 | Tạo xung PWM điều khiển độ sáng LED |
| Chọn mức | Transistor, diode, điện trở | Theo sơ đồ thiết kế | Chọn một trong ba mức điều khiển PWM |
| Công suất | IRLZ44N hoặc MOSFET logic-level tương đương | 1 | Đóng/ngắt dòng điện cấp cho LED |
| Hiển thị | LED đỏ 5 mm | 20 | Ghép thành ma trận LED 5×4 |
| Hạn dòng | Điện trở cho từng LED/nhánh LED | 20 nếu mỗi LED dùng một điện trở | Giới hạn dòng điện qua LED |
| Nguồn | Nguồn DC 9 V, IC 7805, tụ lọc | Theo sơ đồ thiết kế | Cấp nguồn cho các khối mạch |
| Linh kiện phụ | Điện trở, biến trở, tụ điện | Theo sơ đồ cuối cùng | Phân áp, định thời, hiệu chỉnh và lọc nhiễu |

**Lưu ý:** Danh sách và số lượng trên chỉ là dự kiến ban đầu. Nhóm sẽ chốt giá trị và số lượng sau khi hoàn thành sơ đồ nguyên lý, tính toán và mô phỏng.

## 3. Phân công công việc

| Thành viên | Công việc chính | Nội dung phụ trách trong báo cáo | Kết quả cần bàn giao |
|---|---|---|---|
| Người 1 | Phân tích đề tài, xây dựng sơ đồ khối, tìm hiểu cảm biến LDR và thiết kế nguồn | Mục 1: Giới thiệu, mục tiêu; phần cảm biến và nguồn | Sơ đồ khối; nguyên lý LDR; phương án nguồn và các tính toán liên quan |
| Người 2 | Thiết kế khối so sánh dùng LM393 để phân loại ba mức ánh sáng | Phần thiết kế khối cảm biến và phân loại | Sơ đồ LM393; cách đặt hai ngưỡng; giải thích trạng thái đầu ra ứng với ba vùng ánh sáng |
| Người 3 | Thiết kế NE555 tạo PWM và mạch chọn một trong ba mức PWM | Phần thiết kế khối tạo PWM; phần mô phỏng | Sơ đồ NE555 và mạch chọn mức; giải thích cách thay đổi duty cycle; kết quả mô phỏng |
| Người 4 | Thiết kế tầng công suất MOSFET và ma trận LED 5×4 | Phần thiết kế khối hiển thị và công suất; phần lắp mạch | Sơ đồ mắc MOSFET và ma trận LED; tính điện trở hạn dòng; mạch lắp thực tế |
| Cả nhóm | Ghép nối các khối, kiểm thử toàn hệ thống, đo đạc và hoàn thiện báo cáo | Phần kết quả, đánh giá, so sánh mô phỏng với thực tế và kết luận | Mạch hoàn chỉnh; bảng kết quả đo; nhận xét và báo cáo cuối cùng |

### Cách phối hợp

- Cả nhóm thống nhất sơ đồ khối và nguyên lý hoạt động trước khi thiết kế từng phần.
- Mỗi thành viên cần ghi rõ điện áp vào/ra, mức logic và cách kết nối của khối mình phụ trách để ghép mạch không bị lệch.
- Người 3 phụ trách chính việc mô phỏng toàn mạch trên Proteus; các thành viên còn lại cung cấp và kiểm tra mô hình khối của mình.
- Người 4 phụ trách chính việc lắp mạch thực tế; cả nhóm cùng kiểm tra và hỗ trợ đo đạc.
- Người 1 tổng hợp nội dung và thống nhất định dạng báo cáo.
- Sau khi ghép mạch, cả nhóm cùng kiểm tra ba trường hợp ánh sáng: yếu, trung bình và mạnh.

## 4. Các nội dung cần thực hiện

1. Phân tích yêu cầu đề tài và đề xuất sơ đồ khối.
2. Thiết kế, tính toán các khối mạch và giải thích nguyên lý hoạt động.
3. Mô phỏng mạch trên phần mềm phù hợp (dự kiến Proteus).
4. Lắp ráp mạch thực tế.
5. Đo đạc, kiểm tra hoạt động ở ba vùng ánh sáng.
6. So sánh kết quả mô phỏng với kết quả thực tế, đánh giá sai số và nêu hướng cải tiến.

## 5. Một số lưu ý kỹ thuật

- LM393 có đầu ra kiểu open-collector, cần bố trí điện trở kéo lên phù hợp.
- Hai ngưỡng của LM393 phải được thiết lập để tạo ra ba vùng ánh sáng rõ ràng.
- Mạch chọn mức phải tự động nhận trạng thái từ LM393; không dùng thao tác xoay biến trở bằng tay để chọn mức khi mạch đang hoạt động.
- Ưu tiên MOSFET logic-level có thể mở tốt với điện áp điều khiển cổng dự kiến.
- Mỗi LED cần có điện trở hạn dòng riêng, trừ khi cấu trúc mắc LED và phương án hạn dòng được tính toán theo cách khác.
- Cần kiểm tra dòng tải và công suất tiêu tán của IC 7805; không mặc định nguồn 9 V qua 7805 luôn đáp ứng được mọi mức tải.
- Cần thống nhất cách mắc ma trận LED và phương án điều khiển trước khi chốt linh kiện, giá trị điện trở và sơ đồ PCB.

## 6. Yêu cầu đối với báo cáo

- Báo cáo tối đa 6 trang A4 theo yêu cầu đề bài.
- Phần đầu báo cáo ghi thông tin các thành viên và bảng phân công công việc.
- Có sơ đồ khối, sơ đồ nguyên lý, phân tích và tính toán linh kiện.
- Có kết quả mô phỏng và hình ảnh mạch thực tế.
- Có bảng kết quả đo/kiểm thử, so sánh mô phỏng với thực tế và nhận xét.
- Trình bày rõ ràng, thống nhất ký hiệu và đơn vị; chỉ đưa vào báo cáo những kết quả nhóm đã thực hiện hoặc kiểm chứng.
