# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["app_tai_xe"] ==>|"anh_khuon_mat, anh_cccd ⚠"| n1["facecheck_api"]
    n1["facecheck_api"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n0["app_tai_xe"]
    n0["app_tai_xe"] -->|"anh_khuon_mat, vector_khuon_mat, ket_qua_khop, thoi_diem_que ⚠"| n2["kho_tai_xe"]
    n2["kho_tai_xe"] -->|"ket_qua_khop"| n3["he_thong_tai_khoan"]
    n0["app_tai_xe"] -->|"toa_do_gps, toc_do, gia_toc ⚠"| n2["kho_tai_xe"]
    n2["kho_tai_xe"] -->|"toa_do_gps, toc_do, gia_toc ⚠"| n4["mo_hinh_safescore"]
    n4["mo_hinh_safescore"] -->|"diem_an_toan, muc_uu_tien"| n5["he_thong_xep_chuyen"]
    n4["mo_hinh_safescore"] -->|"diem_an_toan"| n6["bo_phan_thuong_ky_luat"]
    n2["kho_tai_xe"] ==>|"anh_khuon_mat, vector_khuon_mat, ket_qua_khop, thoi_diem_que ⚠"| n7["cloud_backup"]
    n0["app_tai_xe"] -->|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n8["sdk_phan_tich"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: app_tai_xe → facecheck_api (2 trường, nhạy cảm: anh_khuon_mat, anh_cccd)
- Ra nước ngoài: kho_tai_xe → cloud_backup (7 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, toa_do_gps)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): danh_ba_dien_thoai, danh_sach_ung_dung
