# DPIA · FaceCheck và SafeScore · Nguyễn Thế Hoàng (@rollingthunder02)

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck (xác thực khuôn mặt tài xế đầu mỗi ca để chống cho mượn tài khoản) và SafeScore (thu thập GPS, tốc độ, gia tốc để chấm điểm an toàn lái xe và xếp mức ưu tiên chuyến), áp dụng cho toàn bộ tài xế trên ứng dụng tài xế CaseCo, dự kiến triển khai sau khi hoàn tất DPIA và khắc phục các điều kiện bắt buộc.
- Bên kiểm soát dữ liệu: Công ty CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore) và nhà cung cấp dịch vụ đám mây sao lưu (Singapore); ngoài ra có bên thứ ba cung cấp SDK phân tích trên app tài xế.
- Số tài xế bị ảnh hưởng (ước lượng): Toàn bộ đội ngũ tài xế đang hoạt động của CaseCo (ước tính khoảng 5.000 tài xế).

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: `anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat`. Trong đó `anh_khuon_mat` và `vector_khuon_mat` là dữ liệu sinh trắc học nhận diện cá nhân; `anh_cccd` là ảnh giấy tờ tùy thân chứa thông tin định danh nhạy cảm; `toa_do_gps` là dữ liệu vị trí cá nhân qua dịch vụ định vị theo thời gian thực; `danh_sach_ung_dung` phản ánh hành vi sử dụng trên không gian mạng.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Không cần quét mặt đầu mỗi ca với tất cả tài xế vì Quý 3/2026 chỉ phát sinh 41 vụ cho mượn tài khoản. Phương án ít xâm phạm hơn là chỉ yêu cầu xác thực ngẫu nhiên theo mức độ rủi ro hoặc khi có dấu hiệu bất thường (đổi thiết bị, đăng nhập vùng lạ, có khiếu nại hành khách) kết hợp xác thực OTP/thiết bị.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Không cần gửi `anh_cccd` lặp lại ở mỗi lần quét. Chỉ đối chiếu một lần duy nhất khi đăng ký tài xế để trích xuất mẫu chuẩn lưu an toàn tại Việt Nam (hoặc so khớp ngay trên thiết bị), không truyền ảnh giấy tờ tùy thân ra nước ngoài hằng ngày.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không cần thiết và xâm phạm đời tư khi tài xế đang nghỉ hoặc không chở khách. Chỉ được thu `toa_do_gps` khi tài xế đang thực hiện chuyến chở khách, giảm tần suất lấy mẫu (ví dụ 5–10 giây/lần) và chỉ ghi nhận `gia_toc` khi vượt ngưỡng phanh/tăng tốc đột ngột.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Máy báo thu thừa hai trường `danh_ba_dien_thoai` và `danh_sach_ung_dung` (do SDK phân tích bên thứ ba bật mặc định). Nhóm yêu cầu tắt ngay cấu hình thu thập mặc định hoặc gỡ bỏ hoàn toàn SDK này trước khi phát hành, đồng thời xóa toàn bộ dữ liệu đã lỡ thu.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: Từ chối và bắt buộc đàm phán lại. Hợp đồng xử lý dữ liệu (DPA) phải cấm tuyệt đối FaceCheck sử dụng ảnh hay vector tài xế để huấn luyện mô hình và buộc xóa ảnh đầu vào ngay sau khi khớp (tối đa 24 giờ thay vì 90 ngày).

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: Gồm 3 chặng: (1) `app_tai_xe → facecheck_sg` gửi `anh_khuon_mat` và `anh_cccd` sang máy chủ FaceCheck tại Singapore; (2) `kho_tai_xe → sao_luu_sg` sao lưu hằng đêm toàn bộ kho tài xế (gồm cả sinh trắc học và GPS) sang đám mây tại Singapore; (3) `app_tai_xe → sdk_ben_thu_ba` gửi `danh_ba_dien_thoai` và `danh_sach_ung_dung` tới SDK bên thứ ba chưa rõ vị trí máy chủ (tạm coi là chuyển ra nước ngoài và phải tắt/gỡ).
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Lập Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b theo Nghị định 356/2025 Điều 18), gửi Cục An ninh mạng và phòng, chống tội phạm sử dụng công nghệ cao (A05) – Bộ Công an trong thời hạn 60 ngày kể từ ngày đầu tiên chuyển dữ liệu ra nước ngoài (Luật 91/2025, Điều 20).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Thông báo minh bạch trước khi xử lý về loại dữ liệu thu thập (nêu rõ dữ liệu nhạy cảm gồm sinh trắc học và vị trí), từng mục đích riêng biệt, bên nhận dữ liệu (FaceCheck Singapore), thời hạn lưu trữ, cách tính điểm an toàn, hậu quả khi không khớp/điểm thấp và quyền khiếu nại, rút/phản đối của tài xế.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Tài xế gửi khiếu nại trực tiếp trên ứng dụng tài xế hoặc tổng đài hỗ trợ tài xế; Bộ phận Vận hành tài xế (con người xem xét lại, không khóa vĩnh viễn hoàn toàn tự động) có trách nhiệm kiểm tra và phản hồi trong vòng 24 giờ.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: Ảnh khuôn mặt xóa ngay sau khi xác thực xong (tối đa 24 giờ); vector khuôn mặt lưu trong thời gian tài xế còn hợp tác và xóa hoàn toàn trong 30 ngày sau khi chấm dứt hợp tác; GPS chi tiết và gia tốc xóa hoặc ẩn danh hóa sau 90 ngày. Khi hết hạn phải xóa tự động khỏi cả hệ thống chính và bản sao lưu.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: Tài xế gửi yêu cầu qua mục Cài đặt trên ứng dụng hoặc email DPO; CaseCo phản hồi trong 2 ngày làm việc và thực hiện trong 15 ngày (tối đa 20 ngày khi có bên xử lý/bên thứ ba như FaceCheck cùng thực hiện theo Nghị định 356/2025 Điều 5), đồng thời thông báo bằng văn bản/API để FaceCheck ngừng xử lý và xóa dữ liệu liên quan.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): Khi lộ dữ liệu sinh trắc học hoặc vị trí, CaseCo phải thông báo cho tài xế bị ảnh hưởng trong vòng 72 giờ kể từ khi phát hiện (Nghị định 356/2025, Điều 29.1.a); thông báo cho cơ quan chuyên trách (A05 – Bộ Công an) theo Mẫu số 08 nêu rõ tính chất vụ việc, loại và số lượng dữ liệu, đầu mối, hậu quả và biện pháp khắc phục (Điều 28); lưu hồ sơ vi phạm ít nhất 5 năm sau khi khắc phục (Điều 29.1.c). Hợp đồng với FaceCheck bắt buộc nhà cung cấp thông báo ngay cho CaseCo (tối đa trong 24 giờ) khi phát hiện sự cố để CaseCo kịp hạn 72 giờ.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): Chỉ được triển khai sau khi hoàn thành đủ 6 điều kiện: (1) Tắt cấu hình mặc định hoặc gỡ bỏ SDK bên thứ ba thu thừa danh bạ và danh sách ứng dụng; (2) Ký phụ lục DPA cấm FaceCheck lưu ảnh quá 24 giờ và cấm dùng ảnh cải thiện mô hình, đồng thời bỏ gửi ảnh CCCD mỗi ca; (3) Giới hạn SafeScore chỉ thu GPS khi đang chở khách và ban hành lịch lưu giữ tự động xóa; (4) Không sử dụng điểm an toàn cho mục đích kỷ luật (P3) cho tới khi cập nhật thỏa thuận hợp tác minh bạch; (5) Chuẩn bị sẵn hồ sơ Mẫu 09 nộp A05 trong 60 ngày và ưu tiên đưa sao lưu về Việt Nam; (6) Vận hành quy trình khiếu nại có con người duyệt lại trong 24 giờ.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Rủi ro còn lại cao nhất là R1 (ảnh khuôn mặt/CCCD bị lộ từ FaceCheck) ở mức điểm 3 (khả năng 1 × mức hại 3). Mức rủi ro này có thể chấp nhận được sau khi đã khóa chặt điều kiện hợp đồng (xóa ảnh trong 24 giờ, không gửi CCCD mỗi ca, mã hóa đầu cuối và cam kết báo sự cố trong 24 giờ để kịp hạn 72 giờ).
- Người ký (owner nghiệp vụ): Giám đốc Vận hành · Nhân sự bảo vệ dữ liệu: Trưởng bộ phận Pháp chế (DPO) · Ngày: 07/12/2026
