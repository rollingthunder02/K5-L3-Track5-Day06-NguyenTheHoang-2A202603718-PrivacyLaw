# Charter quản trị dữ liệu CaseCo · v0 · Nguyễn Thế Hoàng (@rollingthunder02)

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

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): (1) Đặt xe, ghép tài xế, tính cước và CSKH dựa trên thực hiện thỏa thuận (`THOA_THUAN`, Điều 19 khoản 1 điểm d); (2) Lưu hóa đơn, chứng từ thanh toán dựa trên nghĩa vụ pháp luật khác (`LUAT_KHAC`, Điều 19 khoản 1 điểm đ — Luật Kế toán 88/2015/QH13 Điều 41); (3) Gửi SMS khuyến mãi, phân tích nâng cao, huấn luyện gợi ý và tệp đối tượng quảng cáo dựa trên sự đồng ý riêng của chủ thể (`DONG_Y`, Điều 9).
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): Xin đồng ý tách riêng theo từng mục đích với ô chưa tick sẵn (cấm mặc định đồng ý theo Nghị định 356/2025 Điều 6), nêu rõ loại dữ liệu (nhất là dữ liệu nhạy cảm), bên nhận và thời hạn lưu; hệ thống ghi nhận nhật ký đồng ý kèm dấu thời gian và phiên bản nội dung; người dùng có thể rút đồng ý ngay trong mục Cài đặt trên ứng dụng dễ như lúc cho.
- Quy trình yêu cầu của chủ thể: Tiếp nhận qua ứng dụng, email DPO và tổng đài; xác minh danh tính trước khi xử lý; Owner chịu trách nhiệm đúng hạn là Trưởng phòng CSKH phối hợp cùng DPO; tuân thủ thời hạn theo Nghị định 356/2025 Điều 5 (phản hồi trong 2 ngày làm việc; thực hiện 10/15 ngày cho xem–sửa–cung cấp, 15/20 ngày cho rút đồng ý–hạn chế–phản đối, 20/30 ngày cho xóa) dựa trên bản đồ mục đích và lineage tại [ban-do-muc-dich.csv](../../ngay-06/ban-do-muc-dich.csv).
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: Gồm (1) `sao_luu` đám mây vùng Singapore, (2) `danh_sach_quang_cao` gửi nền tảng quảng cáo nước ngoài, (3) `facecheck_sg` (API nhận diện khuôn mặt tại Singapore, đang trong diện có điều kiện), và (4) `sdk_ben_thu_ba` (chưa rõ vị trí, yêu cầu tắt/gỡ); tình trạng hồ sơ: cần lập và nộp Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (Mẫu 09 kèm Mẫu 01a/01b) tới A05 – Bộ Công an trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91 Điều 20, Nghị định 356 Điều 18).
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: Đã hoàn thành DPIA cho tính năng FaceCheck và SafeScore tại [dpia.md](../../ngay-06/dpia.md) với kết luận `CHAP_NHAN_CO_DIEU_KIEN` (6 điều kiện bắt buộc), rủi ro còn lại cao nhất mức 3 (`R1`: lộ ảnh khuôn mặt/CCCD từ nhà cung cấp, `1 × 3`), người ký là Giám đốc Vận hành và DPO; đồng thời đã lập bản nháp DPIA cho tệp đối tượng quảng cáo tại [dpia-nhap.md](../dpia-nhap.md).
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): Áp dụng khái quát hóa theo quy tắc tại [khai-quat.json](../../ngay-06/khai-quat.json) (đạt tối thiểu `k ≥ 3` cho bảng mẫu 12 dòng và hướng tới `k ≥ 5`, `l ≥ 2`, tỷ lệ loại bỏ dòng nhỏ `≤ 5%` cho dữ liệu công bố lớn hơn để chống tấn công đồng nhất).
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: Trưởng bộ phận Pháp chế kiêm Nhân sự bảo vệ dữ liệu cá nhân (DPO, `dpo@caseco.vn`) là đầu mối tiếp nhận báo cáo sự cố, điều phối thông báo cho chủ thể bị ảnh hưởng trong vòng 72 giờ (Nghị định 356 Điều 29), báo cáo A05 theo Mẫu 08 (Điều 28) và lưu hồ sơ vi phạm tối thiểu 5 năm.
