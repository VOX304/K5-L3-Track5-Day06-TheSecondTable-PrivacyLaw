# Lab 6 · Ghi kết quả · Nhóm TheSecondTable

> Ghi kết quả kiểm thử thực tế; phần DPIA tính đối chiếu từ CSV và cần xác nhận bằng script local.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H), và kết luận sau khi chữa: H7. Được sử dụng số chuyến đã tổng hợp theo quận để điều phối xe nếu dữ liệu đã được khử nhận dạng thực sự, không còn khả năng xác định cá nhân. Nhóm chọn mã LUAT_KHAC do bộ mã của bài tập chưa có trường hợp riêng cho dữ liệu đã khử nhận dạng.

- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H2. H1 sử dụng dữ liệu vị trí chuyến đi để ghép tài xế và tính cước, được phép vì cần thiết để thực hiện dịch vụ đã thỏa thuận. H2 sử dụng lịch sử chuyến đi để gửi SMS khuyến mãi, không được phép vì khách chưa đồng ý với mục đích tiếp thị. Có quyền xử lý dữ liệu cho một mục đích không đồng nghĩa có quyền sử dụng cho mục đích khác.

- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: Màn hình B hợp lệ vì đáp ứng đủ 5 điều kiện. Màn hình C không đáp ứng điều kiện tự nguyện (tu_nguyen = khong), vì tài xế không thể nhận chuyến nếu từ chối FaceCheck.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý. Phải xử lý 9 hệ thống, giữ lại chứng từ kế toán theo luật. |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý. Phải ngừng sử dụng dữ liệu của khách trong tập huấn luyện gợi ý. |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý. Cần phản hồi ngay và ngừng tiếp thị trên cả công cụ SMS và danh sách quảng cáo. |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý. Cần hoàn tất xử lý 9 hệ thống trước hạn, ngoại trừ dữ liệu phải giữ theo luật. |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac` — bản sao dữ liệu đã gửi cho đối tác bảo hiểm. Nhóm đã bổ sung hệ thống này vào `ban-do-muc-dich.csv`, với mục đích KHAC, cơ sở KHONG_CO và không thuộc diện giữ theo luật. Khi khách yêu cầu xóa, phải xử lý cả bản sao tại đối tác và yêu cầu bằng chứng xác nhận.

- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan`. Chứng từ kế toán thuộc diện lưu trữ bắt buộc phải được giữ theo Điều 41 Luật Kế toán số 88/2015/QH13. Chỉ giữ dữ liệu cần thiết trong thời hạn luật định, hạn chế truy cập và ngừng sử dụng cho các mục đích khác.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: Khái quát tuổi theo khoảng 10 năm, giữ quận và giới tính. Tập du-lieu/bang-12.csv: 12 dòng · 4 nhóm · k = 3 · l = 1 · bỏ 0 dòng (0.0%). ĐẠT · đã ghi ket-qua/cong-bo-12.csv.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: Nữ, 30–39 tuổi, Quận 3 có 3 bản ghi đều đến Bệnh viện Ung bướu; k = 3 nhưng l = 1. Người biết một bản ghi thuộc nhóm có thể suy ra điểm đến mà không cần biết bản ghi cụ thể. Đây là tấn công đồng nhất.
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: Bỏ tuổi (ký hiệu *), khái quát quận thành vùng, giữ giới tính, bỏ nhóm dưới 5 bản ghi. Tập du-lieu/chuyen-di-cong-bo.csv: 300 dòng · 9 nhóm · k = 5 · l = 2 · bỏ 2 dòng (0.7%). ĐẠT · đã ghi ket-qua/cong-bo-300.csv. Giữ 298/300 dòng.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 2 · số trường thu thừa: 2 (tính từ CSV theo thuật toán `kiem_dpia.py`, chưa có log chạy chính thức trên máy nhóm). Hai chặng: FaceCheck và Cloud Backup ở Singapore; hai trường thu thừa: danh_ba_dien_thoai, danh_sach_ung_dung. Vị trí máy chủ SDK chưa xác định, phải xác minh.
- Rủi ro còn lại cao nhất sau biện pháp: 3 (điểm dự kiến từ CSV, chưa kiểm chứng hiệu quả control) · kết luận trong `dpia.md`: CHAP_NHAN_CO_DIEU_KIEN. Dừng P3, P5, P6; không triển khai nguyên trạng đặc tả 0.9.
- Câu hỏi nhóm muốn gửi Pháp chế: Thỏa thuận với tài xế có đủ căn cứ Điều 19 cho xác thực sinh trắc học và chấm điểm an toàn khi từ chối đồng ý khiến tài xế không được nhận chuyến không? Điều kiện nào phải đáp ứng để sử dụng điểm cho xếp chuyến/kỷ luật và để FaceCheck xử lý ảnh, chuyển dữ liệu sang Singapore hoặc tái sử dụng dữ liệu đã khử nhận dạng?

**Kết luận:** Hoàn thành nội dung dự thảo Lab 6. Chu trình 2 đã kiểm tra phạm vi 10 hệ thống; Chu trình 3 đạt cả tập 12 và 300 dòng theo log thực tế. DPIA đề xuất CHAP_NHAN_CO_DIEU_KIEN; phải chạy `python3 scripts/kiem_dpia.py`, đối chiếu số liệu và `python3 -m labkit` trước khi nộp. Kết luận nghiệp vụ và chữ ký cần nhóm xác nhận.
