# Charter quản trị dữ liệu CaseCo · v0 · Nhóm TheSecondTable

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- **Cơ sở pháp lý.** Ghép xe và tính cước: Điều 19 khoản 1 điểm d Luật 91/2025/QH15 nếu cần để thực hiện thỏa thuận. SMS cá nhân hóa theo tuyến lặp lại: Điều 9, có đồng ý riêng, tự nguyện và chứng minh được. SOS: Điều 19 khoản 1 điểm a khi thực sự cần bảo vệ tính mạng, sức khỏe trong trường hợp luật định; giới hạn dữ liệu và người nhận. Không tái sử dụng dữ liệu cho mục đích mới khi chưa xác lập căn cứ.
- **Quản lý đồng ý.** Không bật sẵn, không gộp mục đích và không ép buộc. Thông báo loại dữ liệu, mục đích, bên xử lý, quyền và cách rút. Lưu mã chủ thể, mục đích, phiên bản thông báo, thời điểm, hành động khẳng định và lịch sử thay đổi. Cho rút tại cài đặt ứng dụng hoặc CSKH, đồng bộ ngay đến các hệ thống và đối tác liên quan; thiếu bằng chứng thì chặn xử lý dựa trên đồng ý.
- **Quyền chủ thể.** Tiếp nhận qua ứng dụng/CSKH, xác minh danh tính tương xứng, tạo ticket có hạn, tra catalog/lineage, phân công Owner từng miền và theo dõi bằng chứng. Đề xuất Trưởng bộ phận Chăm sóc khách hàng điều phối SLA, Owner nghiệp vụ chịu trách nhiệm xử lý phạm vi của mình, DPO giám sát. Theo Điều 5 Nghị định 356/2025/NĐ-CP: phản hồi yêu cầu hợp lệ trong 2 ngày làm việc; xem, sửa, cung cấp dữ liệu theo thời hạn tương ứng 15 ngày; rút đồng ý/hạn chế/phản đối 15 ngày hoặc 20 ngày khi cần yêu cầu bên xử lý/bên thứ ba; xóa 30 ngày, kiểm tra trường hợp có bên khác và gia hạn theo đúng khoản áp dụng. Giữ riêng chứng từ bắt buộc theo luật, không tiếp tục dùng cho mục đích khác; kiểm tra bản sao đối tác và sao lưu. [Bản đồ mục đích](../../ngay-06/ban-do-muc-dich.csv).
- **Chuyển dữ liệu xuyên biên giới.** Hệ thống khách hàng: danh sách quảng cáo gửi nền tảng nước ngoài (quốc gia chưa xác minh), sao lưu ứng dụng lên Singapore hằng tuần. DPIA FaceCheck/SafeScore: ảnh khuôn mặt và CCCD gửi FaceCheck tại Singapore, sao lưu kho tài xế tại Singapore. SDK và bản Excel đối tác bảo hiểm cần xác minh quốc gia nhận; không suy đoán. Chưa có bằng chứng hồ sơ đã nộp. DPO phối hợp Owner lập hồ sơ theo Điều 20 Luật 91 và Điều 18 Nghị định 356; nộp cơ quan chuyên trách trong 60 ngày kể từ ngày đầu chuyển khi thuộc diện áp dụng, cập nhật khi có thay đổi theo quy định. Cổng nội bộ yêu cầu rà trước khi chuyển.
- **DPIA.** [FaceCheck/SafeScore](../../ngay-06/dpia.md): đề xuất CHAP_NHAN_CO_DIEU_KIEN, dừng P3/P5/P6 cho đến khi xác lập căn cứ hợp pháp; điểm rủi ro còn lại cao nhất dự kiến 3/9; Giám đốc vận hành là chức danh ký đề xuất trong bản Lab, cần thống nhất với tên chức danh Trưởng khối Vận hành theo RACI. [Capstone SMS MKT-07](../dpia-nhap.md): CHAP_NHAN_CO_DIEU_KIEN, điểm còn lại dự kiến 3/9, A là Trưởng khối Vận hành. Chưa có chữ ký hay bằng chứng giảm thiểu thực tế. DPO rà hồ sơ và nghĩa vụ nộp trong 60 ngày kể từ khi bắt đầu xử lý theo Điều 21 Luật 91 khi áp dụng; rà lại khi thay đổi mục đích, trường, nhà cung cấp hoặc mức rủi ro.
- **Kỹ thuật bảo vệ quyền riêng tư.** Dữ liệu công bố phải đánh giá nguy cơ tái định danh, bỏ định danh trực tiếp và khái quát hóa. Ngưỡng đề xuất cho công bố: k ≥ 5, l ≥ 2, nhóm tối thiểu 5 bản ghi, bỏ tối đa 5% trong bài tập; không coi k/l là chứng nhận ẩn danh tuyệt đối. Tập 12 dòng thực tế k=3, l=1, bỏ 0; chỉ minh họa nguy cơ đồng nhất. Tập 300 chuyến thực tế k=5, l=2, 9 nhóm, bỏ 2 dòng (0,7%). [Cấu hình](../../ngay-06/khai-quat.json). Dữ liệu liên kết được vẫn phải bảo vệ.
- **Nhân sự bảo vệ dữ liệu và báo cáo vi phạm.** DPO theo RACI là đầu mối giám sát, tham vấn Owner và tiếp nhận báo cáo nội bộ; Trưởng khối Vận hành phối hợp ứng phó nghiệp vụ, custodian cô lập và lưu chứng cứ. Bên xử lý báo CaseCo ngay khi phát hiện theo nghĩa vụ/hợp đồng. CaseCo thông báo cơ quan chuyên trách bảo vệ dữ liệu cá nhân thuộc Bộ Công an đối với vi phạm thuộc diện phải báo cáo, theo thời hạn 72 giờ và biểu mẫu áp dụng; thông báo chủ thể trong trường hợp luật yêu cầu, đặc biệt sự cố sinh trắc học/vị trí. DPO xác nhận phạm vi, biểu mẫu và thời điểm tính hạn theo Điều 28–29 Nghị định 356; lưu hồ sơ và bằng chứng khắc phục theo luật. Chưa có quyết định bổ nhiệm nhân sự thực tế trong tài liệu Day 06.
