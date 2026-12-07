# Capstone · Bản nháp DPIA · Nhóm TheSecondTable

> Bản nháp ngày 07/12/2026. Chọn MKT-07 Phần A: SMS khuyến mãi theo tuyến lặp lại. Nội dung và điểm sau giảm thiểu cần Owner và DPO xác nhận trước khi triển khai.

## 1 · Mô tả

- Tính năng: gửi SMS ưu đãi theo nhóm khách có tuyến đi lặp lại và đã chủ động đồng ý với tiếp thị cá nhân hóa. Bên kiểm soát: CaseCo; Owner quyết định sử dụng dữ liệu chuyến đi: Trưởng khối Vận hành. Bên xử lý: nhà mạng vận hành công cụ SMS tại Việt Nam theo hợp đồng. Không cấp dữ liệu cho đối tác bảo hiểm hoặc nền tảng quảng cáo trong phạm vi DPIA này.
- Nguồn: [Quyết định MKT-07 Phần A](https://github.com/VOX304/K5-L3-Track5-Day02-NhomFirstTable-GovernanceCouncil/blob/main/capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md); [Catalog Ngày 3](https://github.com/congcoderht/K5-L3-Track5-Day03-Nhom1B-MetadataCatalog/blob/86984f095cb6464756164179c5d21f82a90098c4/capstone/catalog/README.md); [hệ thống](../du-lieu/he-thong.csv) và [lineage](../du-lieu/lineage.csv) Ngày 6.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| app_dat_xe | crm_cskh | so_dien_thoai; hồ sơ khách cần để đối chiếu | Việt Nam | CaseCo |
| app_dat_xe | kho_phan_tich | khach_id; lich_su_chuyen; vi_tri | Việt Nam | CaseCo; xử lý phân khúc trong vùng hạn chế |
| kho_phan_tich | Vùng lọc chiến dịch nội bộ (đề xuất) | khach_id; cờ tuyến lặp lại 0–1 | Việt Nam | CaseCo |
| crm_cskh / hồ sơ đồng ý | Vùng lọc chiến dịch nội bộ (đề xuất) | so_dien_thoai; dong_y_tiep_thi; trạng thái rút đồng ý | Việt Nam | CaseCo |
| crm_cskh / vùng lọc chiến dịch | cong_cu_sms | so_dien_thoai; phan_khuc tối thiểu | Việt Nam | Nhà mạng, bên xử lý theo hợp đồng |
| cong_cu_sms | CaseCo | trạng thái gửi; yêu cầu từ chối; mã chiến dịch | Việt Nam (đề xuất, cần xác nhận) | CaseCo |

Luồng phân khúc và phản hồi là thiết kế kiểm soát đề xuất, không phải lineage đã được xác nhận. Lineage hiện hữu còn có app_dat_xe → sao_luu tại Singapore hằng tuần; đây là sao lưu nguồn dùng chung, không phải chuyển dữ liệu phục vụ gửi SMS. Phải rà hồ sơ chuyển xuyên biên giới của luồng sao lưu. Không cho công cụ SMS chuyển tiếp dữ liệu ra nước ngoài khi chưa đánh giá và phê duyệt.

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Tạo phân khúc khách có tuyến lặp lại cho tiếp thị | Điều 9 Luật 91/2025/QH15: đồng ý tự nguyện, cụ thể cho việc dùng lịch sử chuyến đi để cá nhân hóa tiếp thị | khach_id; lịch sử chuyến tối thiểu để tính cờ 0–1; không xuất GPS thô |
| Gửi ưu đãi qua SMS | Điều 9: đồng ý nhận SMS, đối chiếu cả quy định chống tin nhắn rác | so_dien_thoai; dong_y_tiep_thi; cờ phân khúc |
| Kiểm soát việc gửi và tôn trọng rút đồng ý | Điều 9 đối với quản lý đồng ý cho chiến dịch; nghĩa vụ pháp lý về quyền chủ thể và trách nhiệm giải trình áp dụng riêng | mã khách hoặc mã chiến dịch; trạng thái đồng ý/rút; thời điểm; trạng thái gửi |

Không dùng căn cứ thực hiện hợp đồng đặt xe tại Điều 19 để mặc nhiên mở rộng sang tiếp thị. Nếu bằng chứng opt-in hiện tại chỉ bao gồm nhận SMS mà không bao gồm phân tích lịch sử chuyến đi thì phải xin đồng ý phù hợp trước khi phân khúc.

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: họ tên, email, CCCD, dữ liệu thanh toán, tọa độ GPS chi tiết và toàn bộ lịch sử chuyến không cần chuyển cho công cụ SMS. Tọa độ chỉ được dùng nội bộ nếu chứng minh cần để tính cờ tuyến lặp lại; ưu tiên thông tin vùng đã khái quát. Không khẳng định hệ thống đang thu các trường ngoài danh mục nếu chưa có bằng chứng.
- Cách ít xâm phạm hơn đã cân nhắc: gửi ưu đãi chung cho người đã opt-in; nếu cá nhân hóa cần thiết, tính cờ 0–1 nội bộ, không xuất Excel hay tuyến cụ thể. Không suy diễn địa chỉ nhà, nơi làm việc, bệnh viện, tôn giáo. Lọc số sai định dạng, xác minh quyền sử dụng số khi cần, kiểm tra danh sách rút đồng ý ngay trước gửi. Đề xuất xóa tệp chiến dịch tạm tối đa 30 ngày sau khi kết thúc; bằng chứng đồng ý và danh sách chặn tối thiểu lưu theo lịch đã được duyệt và nghĩa vụ pháp lý.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Gửi quảng cáo khi không có đồng ý hợp lệ (9) | 3 | 3 | Cổng opt-in theo mục đích; thiếu bằng chứng thì chặn; kiểm tra 100% người nhận | Trưởng Marketing | 3 (1×3) |
| Suy luận nơi ở, nơi làm việc hoặc điểm đến nhạy cảm từ tuyến đi (9) | 3 | 3 | Tính cờ 0–1 trong vùng hạn chế; không xuất tọa độ hoặc tuyến chi tiết; kiểm tra tệp đầu ra | Trưởng khối Vận hành | 3 (1×3) |
| Gửi nhầm người do số điện thoại sai hoặc đổi chủ (6) | 3 | 2 | Lọc số lỗi; xác minh số khi cần; loại số chưa đủ tin cậy; không đưa nội dung riêng tư vào SMS | Trưởng bộ phận Chăm sóc khách hàng | 2 (1×2) |
| Tiếp tục gửi sau khi khách rút đồng ý (6) | 3 | 2 | Đồng bộ danh sách chặn ngay; kiểm tra trước gửi; kiểm thử rút đồng ý đầu-cuối và xác nhận nhà mạng | Trưởng Marketing | 2 (1×2) |
| Nhà mạng làm lộ hoặc tái sử dụng tệp khách (6) | 2 | 3 | Hợp đồng giới hạn mục đích; mã hóa; phân quyền; xóa và chứng minh xóa; kiểm toán bên xử lý | Trưởng khối Vận hành | 3 (1×3) |
| Giữ tệp chiến dịch quá lâu hoặc xuất bản sao ngoài kiểm soát (6) | 2 | 3 | Cấm xuất file thô; đặt lịch xóa; ghi log và kiểm kê bản sao; kiểm tra khôi phục | Trưởng khối Vận hành | 3 (1×3) |
| Tin nhắn gây phiền hà hoặc làm khách mất quyền kiểm soát (6) | 3 | 2 | Giới hạn tần suất; cách từ chối dễ dùng; dừng chiến dịch nếu vượt 40 khiếu nại/tháng theo biên bản Ngày 2 | Trưởng Marketing | 2 (1×2) |

Điểm cao nhất trước: 9; điểm cao nhất sau: 3, chỉ là ước tính có điều kiện, chưa có bằng chứng triển khai.

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): CHAP_NHAN_CO_DIEU_KIEN. Chưa mở chiến dịch khi chưa chứng minh đồng ý phù hợp, cờ 0–1, kiểm tra số điện thoại, rút đồng ý đầu-cuối và hợp đồng nhà mạng. Trưởng Marketing giám sát khiếu nại; vượt 40/tháng thì dừng và mở lại đánh giá. Owner và DPO rà DPIA, nghĩa vụ hồ sơ theo Điều 21 Luật 91 và Nghị định 356; kiểm tra hồ sơ sao lưu Singapore. Không áp dụng kết luận này để bán hoặc chuyển lịch sử chuyến cho đối tác bảo hiểm.
- Soát chéo: RACI Ngày 2 giao A cho Trưởng khối Vận hành đối với SMS; Catalog Ngày 3 giao cùng chức danh owner bảng chuyen_di; phân loại Ngày 5 giao cùng chức danh cho lich_su_chuyen (MAT) và tọa độ đón (HAN_CHE). Số điện thoại thuộc Trưởng bộ phận Chăm sóc khách hàng (MAT), cờ dong_y_tiep_thi thuộc Trưởng Marketing (MAT); đây là owner cấp trường khác, không thay thế A của quyết định. Cờ tuyến lặp lại là trường mới đề xuất; phải phân loại và duyệt owner trước khi sử dụng. Cần nhóm TheSecondTable xác nhận kế thừa các nguồn Bàn 1. [RACI](https://github.com/VOX304/K5-L3-Track5-Day02-NhomFirstTable-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) · [Phân loại](https://github.com/congcoderht/K5-L3-Track5-Day05-Ban1-SecurityLifecycle/blob/main/ngay-05/phan-loai-truong.csv).
- Người ký: Trưởng khối Vận hành (chức danh A theo RACI; chờ ký). DPO tham vấn pháp lý, Steward kiểm tra dữ liệu, Trưởng Marketing và Trưởng Data Engineering thực hiện. Ngày lập bản nháp: 07/12/2026.
