# Giá lịch sử dùng trong nghiên cứu DA09

Các tệp này phục vụ bài toán dự báo độ biến động trong năm phiên tiếp theo của MBB, TCB và VCB. Mẫu nghiên cứu chính kết thúc ngày 07/12/2026. Phần [mô phỏng bổ sung](#mô-phỏng-bổ-sung) có dữ liệu riêng đến 18/12/2026. Ngày và giờ theo giờ Việt Nam (UTC+7). [Bảng kiểm kê](coverage.csv) ghi số dòng dữ liệu, phạm vi thời gian và mã SHA-256 của từng tệp thuộc mẫu chính.

| Tệp | Phạm vi | Dòng | Sử dụng |
|---|---|---:|---|
| [Ngày SSI](1d/ssi_daily.csv) | 09/12/2024 – 07/12/2026 | 1.980 | 495 phiên mỗi mã MBB, TCB, VCB và chỉ số VNINDEX |
| [Một giờ VCI, toàn kỳ](1h/vci_1h_full.csv) | 09/12/2024 – 07/12/2026 | 7.337 | Nến giờ của ba cổ phiếu để tính biến động trong phiên |
| [Một giờ VCI, mẫu ban đầu](1h/vnstock_vci_1h.csv) | 09/12/2024 – 15/07/2026 | 5.852 | Bản gốc dùng trong thử nghiệm hồi quy và so sánh với nến 15 phút |
| [Biến động từ nến giờ](1h/rv1h.csv) | 09/12/2024 – 07/12/2026 | 495 | Giá trị RV1h theo ngày cho ba mã, tính bằng % |
| [TCB 15 phút](15m/TCB_15m.csv) | 02/01/2025 – 07/12/2026 | 7.666 | Thử nghiệm bổ sung RV15m cho TCB |
| [VCB 15 phút](15m/VCB_15m.csv) | 02/01/2025 – 07/12/2026 | 7.649 | Thử nghiệm bổ sung RV15m cho VCB |

Tệp một giờ toàn kỳ đã bao gồm các dòng của mẫu ban đầu. Chỉ chọn một trong hai tệp khi tính RV1h để tránh trùng nến. Bộ 15 phút dùng cho DA09 chỉ có TCB và VCB. Hai tệp 15 phút kết thúc lúc 10:45 ngày 07/12/2026 nên phiên cuối chưa đủ nến để tính RV15m.

## Nguồn và đơn vị

- Giá ngày từ SSI FastConnect V3 OHLC. Cột `ts` là ngày giao dịch. Giá cổ phiếu tính theo đồng, VNINDEX tính theo điểm. Dữ liệu giữ nguyên mức giá tại thời điểm trích xuất từ SSI.
- Giá một giờ từ VCI qua Vnstock, cột thời gian là `time`. Đơn vị giá là nghìn đồng mỗi cổ phiếu. Giá 15 phút từ VCI dùng cột `ts` và đơn vị đồng mỗi cổ phiếu.
- Các cột `open`, `high`, `low`, `close` lần lượt là giá mở cửa, cao nhất, thấp nhất và đóng cửa. Cột `volume` giữ khối lượng theo nguồn. Mã nằm ở cột `symbol` của dữ liệu ngày và giờ, hoặc trong tên tệp 15 phút. Khi so sánh mức giá giữa các khung cần quy đổi đơn vị và kiểm tra cách điều chỉnh giá của từng nguồn.

## Cách lấy mẫu

1. **Nến giờ.** Một phiên hợp lệ phải có đủ năm mốc 09:00, 10:00, 11:00, 13:00 và 14:00. Mỗi mã có một cột trong `rv1h.csv`. Ô trống biểu thị thiếu dữ liệu. Có 465 phiên đủ RV1h đồng thời ở ba mã. 29 phiên đầu thiếu nến và VCB còn thiếu một mốc ngày 10/04/2025.
2. **Nến 15 phút.** Chọn 16 mốc 09:15, 09:30, 09:45, 10:00, 10:15, 10:30, 10:45, 11:00, 11:15, 13:00, 13:15, 13:30, 13:45, 14:00, 14:15 và 14:45. Sau khi bỏ các mốc phụ, TCB có 477 phiên đủ nến và VCB có 476. Thử nghiệm hồi quy ban đầu chỉ sử dụng dữ liệu đến hết 15/07/2026.
3. **Tính biến động trong phiên.** Bắt đầu từ giá mở cửa nến đầu, sau đó lấy liên tiếp giá đóng cửa các nến đúng mốc. Với mỗi cặp giá liên tiếp, tính `r = 100 × (ln(P_mới) − ln(P_cũ))`. RV1h và RV15m đều bằng căn bậc hai của tổng các giá trị `r²` trong phiên. Bỏ qua phiên thiếu mốc, không nội suy.
4. **Mục tiêu dự báo.** Tính lợi suất logarit từ giá đóng cửa ngày trên toàn bộ lịch SSI trước khi lọc theo độ đầy đủ của nến giờ. Mục tiêu tại ngày t là độ lệch chuẩn mẫu của năm lợi suất ngày kế tiếp, tính bằng %. Chỉ huấn luyện bằng các dòng có ngày kết thúc kỳ mục tiêu trước t.

Nghiên cứu dùng 297 phiên đầu để xác lập mẫu ban đầu, 99 phiên tiếp theo để xác thực và 99 phiên cuối để kiểm tra. Mỗi giai đoạn 99 phiên có 94 ngày lập dự báo đủ kết quả năm phiên trong cùng giai đoạn.

## Mô phỏng bổ sung

Thư mục [replay_20261218](replay_20261218/) lưu riêng chín phiên từ 08/12 đến 18/12/2026. Dữ liệu này phục vụ mô phỏng sau khi đã quan sát kết quả. Khi tái lập hai giai đoạn lịch sử của mẫu chính, chỉ dùng các tệp trong bảng ở đầu trang.

- Ghép [36 dòng giá ngày SSI](replay_20261218/daily_20261208_20261218.csv) với `1d/ssi_daily.csv` theo cột `symbol` và `ts`.
- Ghép [135 nến giờ VCI](replay_20261218/hourly_20261208_20261218.csv) với `1h/vci_1h_full.csv` theo cột `symbol` và `time`.
- Nối thêm dòng, sắp xếp theo mã và thời gian, kiểm tra khóa không trùng rồi tính lại biến trên toàn chuỗi 504 phiên. Xem [mã SHA-256 của hai tệp bổ sung](replay_20261218/coverage.csv).

Sau ngày 07/12 có bốn ngày gốc đủ năm phiên tiếp theo để đối chiếu, từ 08/12 đến 11/12. Các kỳ này chồng lấn. Chưa có dữ liệu nến 15 phút cho phần mô phỏng bổ sung.
