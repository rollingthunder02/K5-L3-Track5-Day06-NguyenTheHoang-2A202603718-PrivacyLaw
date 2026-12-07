# Capstone · Bản nháp DPIA · Nguyễn Thế Hoàng (@rollingthunder02)

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: Tạo và đồng bộ tệp đối tượng quảng cáo (`danh_sach_quang_cao`) hằng tháng để chạy chiến dịch tiếp thị nhắm mục tiêu lại khách hàng · Bên kiểm soát: Công ty CaseCo · Bên xử lý, bên thứ ba: Nền tảng quảng cáo trực tuyến đặt máy chủ ở nước ngoài (`BEN_THU_BA`).

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `khach_id;email;lich_su_chuyen;vi_tri` | `VN` | `CASECO` |
| `kho_phan_tich` | `danh_sach_quang_cao` | `email_bam;phan_khuc` | `NUOC_NGOAI` | `BEN_THU_BA` |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Phân khúc khách hàng nội bộ để đo lường hiệu quả dịch vụ | Điều 9 Luật 91/2025 (`DONG_Y` riêng cho phân tích) | `khach_id;lich_su_chuyen` |
| Tải tệp đối tượng lên nền tảng quảng cáo để chạy chiến dịch tiếp thị | Điều 9 Luật 91/2025 (`DONG_Y` riêng, tự nguyện cho tiếp thị và chia sẻ bên thứ ba) | `email_bam;phan_khuc` |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: `vi_tri` chi tiết không cần thiết cho việc tạo tệp đối tượng quảng cáo; ngoài ra mọi khách hàng chưa bật đồng ý tiếp thị đều không được đưa vào danh sách xuất sang nền tảng quảng cáo.
- Cách ít xâm phạm hơn đã cân nhắc: Chỉ chạy quảng cáo theo ngữ cảnh hoặc gửi thông báo ưu đãi trực tiếp trong ứng dụng CaseCo cho nhóm khách đã bật đồng ý (không đẩy dữ liệu khách ra nền tảng quảng cáo nước ngoài), hoặc chỉ đồng bộ mã băm có gắn cờ kiểm tra đồng ý theo thời gian thực và tự động loại bỏ ngay khi khách rút đồng ý.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Đẩy dữ liệu của khách chưa đồng ý hoặc đã rút đồng ý tiếp thị lên nền tảng quảng cáo | 3 | 2 | Lọc cứng theo cờ `dong_y_tiep_thi = true` trước mỗi đợt đồng bộ; tự động gửi lệnh xóa khỏi tệp đối tượng trong 24 giờ khi khách rút đồng ý | Giám đốc Marketing | 2 (1×2) |
| Chuyển dữ liệu định danh gián tiếp (`email_bam`) ra nước ngoài cho bên thứ ba thiếu hồ sơ pháp lý | 3 | 3 | Lập và nộp hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài (Mẫu 09) tới A05 trong 60 ngày; ký thỏa thuận chia sẻ dữ liệu với nền tảng | Trưởng bộ phận Pháp chế | 2 (1×2) |
| Bên thứ ba tái định danh `email_bam` và kết hợp lập hồ sơ hành vi ngoài phạm vi chiến dịch | 2 | 3 | Ký điều khoản cấm bên thứ ba sử dụng danh sách cho mục đích khác hoặc chia sẻ lại; thiết lập tự động hết hạn tệp đối tượng sau 30 ngày | Giám đốc Marketing | 3 (1×3) |
| Tệp xuất trung gian bị lộ hoặc giữ lại trên máy cá nhân khi tải lên thủ công | 2 | 2 | Tự động hóa đồng bộ qua API có mã hóa thay vì xuất file thủ công; xóa bản tạm ngay sau khi đẩy thành công | Giám đốc Sản phẩm | 1 (1×1) |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **Chấp nhận có điều kiện (`CHAP_NHAN_CO_DIEU_KIEN`)** — chỉ được tiếp tục chạy chiến dịch sau khi: (1) lọc chặt chỉ đưa khách đã có đồng ý riêng hợp lệ theo Điều 9, (2) tự động đồng bộ lệnh rút đồng ý/xóa trong vòng 20 ngày theo Nghị định 356 Điều 5, (3) hoàn tất hồ sơ Mẫu 09 nộp A05, và (4) đặt thời hạn tự động xóa tệp đối tượng sau 30 ngày.
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? Có — các owner đều là chức danh nghiệp vụ (`Giám đốc Marketing`, `Trưởng bộ phận Pháp chế`, `Giám đốc Sản phẩm`), khớp với phân công quản trị dữ liệu của CaseCo và không giao owner cho IT/Data Engineering.
- Người ký: Giám đốc Marketing · Nhân sự bảo vệ dữ liệu: Trưởng bộ phận Pháp chế (DPO) · Ngày: 07/12/2026
