# Lab 6 · Ghi kết quả · Nguyễn Thế Hoàng (@rollingthunder02)

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H1–H8), và kết luận sau khi chữa: H7 (dùng số chuyến đã gộp theo quận để điều phối xe) và H8 (khách bấm SOS gửi vị trí cho người thân); kết luận cả hai đều là `DUOC` (H7 vì dữ liệu đã tổng hợp không còn gắn cá nhân cụ thể; H8 vì bảo vệ tính mạng, sức khỏe trong tình huống khẩn cấp theo Điều 19.1.a Luật 91/2025).
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): Cặp H1 và H5 (hoặc H1 và H2) — cùng dùng dữ liệu vị trí/lịch sử chuyến nhưng H1 (`DUOC`, `THOA_THUAN`) phục vụ đặt xe tính cước, còn H5 (`KHONG`, `KHONG_CO`) bán cho công ty bảo hiểm và H2 (`KHONG`, thiếu `DONG_Y` riêng) dùng để gửi SMS khuyến mãi.
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: Màn hình duy nhất hợp lệ là **B**; màn hình **C** hỏng điều kiện **tự nguyện (`tu_nguyen = khong`)** vì nếu tài xế bấm "Để sau" thì không nhận được cuốc nào.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý: phản hồi trễ 3 ngày (12/11 so với hạn 09/11), hoàn thành đúng hạn xóa 04/12, xử lý 9 hệ thống và giữ lại `he_thong_ke_toan` theo luật. |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý: chỉ ảnh hưởng `tap_huan_luyen_goi_y` (nội bộ CaseCo nên hạn 15 ngày), đã trễ hạn phản hồi và cần hoàn tất trước 12/12. |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý: có bên ngoài (`cong_cu_sms`, `danh_sach_quang_cao`) nên hạn thực hiện 20 ngày, nhưng đã quá hạn phản hồi 2 ngày làm việc (07/12) và cần phản hồi ngay. |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý: phản hồi đúng hạn (01/12), còn 22 ngày để xóa trên 9 hệ thống (gồm cả `file_excel_doi_tac`) và giữ lại `he_thong_ke_toan` theo luật. |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac` (nhân viên xuất Excel từ `kho_phan_tich` gửi đối tác bảo hiểm tháng 9/2026).
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan` phải giữ lại theo **Luật Kế toán 88/2015/QH13 Điều 41** (bắt buộc lưu trữ hóa đơn, chứng từ kế toán 5–10 năm), nhưng phải ngừng sử dụng dữ liệu này cho mọi mục đích khác.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: `tuoi: {"khoang": 10}`, `quan: "giu"`, `gioi_tinh: "giu"` → máy in `k = 3`, `l = 1`, bỏ `0 dòng (0.0%)`, kết quả `ĐẠT`.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: Nhóm **`30–39 · Quận 3 · Nữ`** vẫn bị lộ vì `l = 1` — cả 3 người trong nhóm đều có cùng điểm đến nhạy cảm là **Bệnh viện Ung bướu** (tấn công đồng nhất: biết ai thuộc nhóm là biết chắc họ đi Bệnh viện Ung bướu).
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: Chưa thực hiện phần mở rộng 300 chuyến; tập trung hoàn thiện bảng 12 dòng đạt `k = 3`, `l = 1`.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: `3` (`app_tai_xe → facecheck_sg`, `kho_tai_xe → sao_luu_sg`, `app_tai_xe → sdk_ben_thu_ba`) · số trường thu thừa: `2` (`danh_ba_dien_thoai`, `danh_sach_ung_dung`).
- Rủi ro còn lại cao nhất sau biện pháp: `3` (`R1`: ảnh khuôn mặt và ảnh CCCD bị lộ từ FaceCheck, `1 × 3`) · kết luận trong `dpia.md`: `CHAP_NHAN_CO_DIEU_KIEN`.
- Câu hỏi nhóm muốn gửi Pháp chế: Việc quét khuôn mặt tài xế đầu ca để chống cho mượn tài khoản có đủ căn cứ áp dụng Điều 19 khoản 1 điểm d Luật 91/2025 (thực hiện thỏa thuận) hay bắt buộc phải xin sự đồng ý tự nguyện theo Điều 9 kèm phương án xác thực thay thế cho tài xế từ chối?

**Kết luận:** Mỗi hoạt động xử lý dữ liệu cá nhân đều phải có cơ sở pháp lý riêng theo từng mục đích, tuân thủ nguyên tắc tối thiểu hóa và lưu có thời hạn; trước khi triển khai tính năng có dữ liệu sinh trắc học, định vị và chuyển ra nước ngoài như FaceCheck/SafeScore, doanh nghiệp phải hoàn tất DPIA, chặn thu thừa từ SDK, khóa chặt điều khoản nhà cung cấp và lập hồ sơ Mẫu 09 nộp A05 đúng hạn.
