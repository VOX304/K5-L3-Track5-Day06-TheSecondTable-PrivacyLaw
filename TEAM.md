# TEAM · Track 5 · Day 06

- **Tên nhóm:** TheSecondTable
- **Lớp:** K5 · L3 · Track 5 (Data and AI Governance)
- **Nhóm đọc chéo DPIA của chúng tôi:** Cập nhật theo phân cặp đọc chéo trên lớp

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 6 và capstone Ngày 6 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | VOX304 | | | Issue #2: Chu trình 2 — bản đồ mục đích (`ngay-06/ban-do-muc-dich.csv`), kiểm tra 8 yêu cầu chủ thể (`scripts/kiem_yeu_cau.py`, bằng chứng `Y02`); Issue #8: Capstone — bản nháp DPIA (`capstone/dpia-nhap.md`) và mục Bảo vệ dữ liệu cá nhân trong `capstone/van-hanh/charter-v0.md` |
| 2 | thangdktd |Nguyễn Hồng Thắng |2A202603829 | Issue #1 (đã xong): Chu trình 1 — cơ sở pháp lý (`ngay-06/co-so-phap-ly.csv`) và 4 màn hình đồng ý (`ngay-06/dong-y.csv`); Issue #5: Lab 6 DPIA mục đích và căn cứ (`ngay-06/muc-dich.csv`); Issue #9: tổng hợp `ngay-06/lab-6.md` và chạy `labkit` / `labkit --capstone` kiểm tra bài nộp |
| 3 | congcoderht | | | Issue #3: Chu trình 3 — công bố bảng 3-ẩn danh (`ngay-06/khai-quat.json`, `scripts/kiem_an_danh.py`); Issue #6: Lab 6 DPIA rủi ro và biện pháp giảm thiểu (`ngay-06/rui-ro.csv`) |
| 4 | dpduc313 | | | Issue #4 (phụ trách dự kiến): Lab 6 DPIA luồng dữ liệu FaceCheck và SafeScore (`ngay-06/luong-du-lieu.csv`), đối chiếu đặc tả với `du-lieu/sdk-thu-thap.csv` và bàn giao sơ đồ luồng |
| 5 | vinhnk2753-blip | | | Issue #7: Lab 6 DPIA tổng hợp và chốt báo cáo (`ngay-06/dpia.md`), đối chiếu luồng/mục đích/rủi ro, chạy `scripts/kiem_dpia.py` và bàn giao kết quả cùng `ket-qua/dpia-tom-tat.md`; hoàn thiện `TEAM.md` |

## Vai trong ba chu trình và Lab 6

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to đặc tả và yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-06/lab-6.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · cơ sở pháp lý | thangdktd | VOX304 | vinhnk2753-blip |
| Chu trình 2 · yêu cầu của chủ thể | VOX304 | congcoderht | thangdktd |
| Chu trình 3 · k-ẩn danh | congcoderht | dpduc313 | VOX304 |
| Lab 6 | dpduc313 (#4), thangdktd (#5), congcoderht (#6), vinhnk2753-blip (#7) | VOX304, vinhnk2753-blip | vinhnk2753-blip (#7), thangdktd (#9) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @vinhnk2753-blip

- Việc đã làm: Phụ trách Issue #7 (tổng hợp ba phần luồng, mục đích, rủi ro để hoàn thiện và chốt báo cáo `ngay-06/dpia.md`, chạy `scripts/kiem_dpia.py` xuất sơ đồ `ket-qua/dpia-tom-tat.md`) và tổng hợp bảng phân công nhóm theo hệ thống Issues (#1–#9) vào `TEAM.md`.
- Điều học được: DPIA chỉ có giá trị thực chất khi đối chiếu chặt cả ba mảnh ghép (luồng dữ liệu xuyên biên giới, mục đích ẩn không có cơ sở pháp lý, và rủi ro tác động trực tiếp đến tài xế), sẵn sàng dừng các mục đích trái luật và gắn điều kiện kỹ thuật–pháp lý kèm hạn báo sự cố 72 giờ theo Nghị định 356/2025/NĐ-CP Điều 28–29.

### @thangdktd

- Việc đã làm: Hoàn thành và đóng Issue #1 — đánh giá cơ sở pháp lý 8 hoạt động (`ngay-06/co-so-phap-ly.csv`) và 4 màn hình đồng ý (`ngay-06/dong-y.csv`) đạt kiểm tra `kiem_co_so.py`, `kiem_dong_y.py`; phụ trách Issue #5 (`ngay-06/muc-dich.csv`) và Issue #9 (tổng hợp `ngay-06/lab-6.md`, kiểm tra `labkit` và `labkit --capstone`).
- Điều học được: Đồng ý chỉ hợp lệ khi đủ cả 5 điều kiện theo Luật 91/2025 Điều 9 và Nghị định 356/2025 Điều 6 (ô bật sẵn ở màn hình D và điều kiện ép buộc nhận chuyến ở màn hình C đều làm mất hiệu lực đồng ý), còn dữ liệu đã khử nhận dạng thực sự (`H7`) không còn là dữ liệu cá nhân.

### @VOX304

- Việc đã làm: Khởi tạo fork nhóm `TheSecondTable`, chia 9 ticket trên GitHub Issues (#1–#9); phụ trách Issue #2 (`ngay-06/ban-do-muc-dich.csv`, đối chiếu 9 hệ thống và lineage cho 8 yêu cầu chủ thể, chuẩn bị bằng chứng `Y02`) và Issue #8 (Capstone `capstone/dpia-nhap.md` và mục Bảo vệ dữ liệu cá nhân trong `capstone/van-hanh/charter-v0.md`).
- Điều học được: Muốn trả lời quyền xem, sửa, xóa và rút đồng ý đúng hạn theo Nghị định 356/2025 Điều 5 thì phải bám sát lineage để không bỏ sót các bản sao ngoài danh mục hệ thống chính và đối chiếu nhất quán owner nghiệp vụ từ RACI, catalog, phân loại sang DPIA.

### @congcoderht

- Việc đã làm: Phụ trách Issue #3 (xây dựng quy tắc khái quát hóa `ngay-06/khai-quat.json` đạt 3-ẩn danh cho bảng 12 dòng và phân tích trường hợp vẫn lộ thông tin nhạy cảm) và Issue #6 (đánh giá rủi ro tài xế và đề xuất biện pháp giảm thiểu có owner nghiệp vụ trong `ngay-06/rui-ro.csv`).
- Điều học được: Đạt `k`-ẩn danh chưa đủ nếu một nhóm có `l = 1` (tấn công đồng nhất vẫn làm lộ điểm đến nhạy cảm), và trong DPIA phải ghi trung thực điểm rủi ro còn lại kèm chức danh nghiệp vụ chịu trách nhiệm thay vì giao cho đơn vị kỹ thuật.

### @dpduc313

- Việc đã làm: Phụ trách dự kiến Issue #4 — đối chiếu đặc tả FaceCheck và SafeScore (`du-lieu/mo-ta-tinh-nang.md`) với dữ liệu thực thu của SDK (`du-lieu/sdk-thu-thap.csv`) để lập bảng luồng dữ liệu `ngay-06/luong-du-lieu.csv` và đánh dấu các chặng chuyển ra nước ngoài, nơi lưu chưa rõ.
- Điều học được: Kiểm tra ghi chú vận hành và cấu hình mặc định của SDK bên thứ ba thường phát hiện những chặng chuyển dữ liệu ra nước ngoài (sao lưu đám mây, SDK chưa rõ máy chủ) và dữ liệu thu thừa (danh bạ, danh sách ứng dụng) không hề xuất hiện trong phần mô tả tính năng chính.
