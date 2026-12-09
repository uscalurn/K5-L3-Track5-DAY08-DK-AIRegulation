# Charter quản trị dữ liệu CaseCo · v0 · Nhóm DK

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–7 từ fork Ngày 7. Ngày 8 điền mục "Tuân thủ pháp luật về AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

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

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

Bảng xếp loại đầy đủ: [capstone/khung-ai/xep-loai-rui-ro.csv](../khung-ai/xep-loai-rui-ro.csv), tính trên danh mục tham khảo của lớp ([danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv), 7 hệ thống AI; chưa phải danh mục Ngày 7 của nhóm). Phân tích hai ca biên: [ngay-08/tranh-luan.md](../../ngay-08/tranh-luan.md).

- **Thị trường và luật áp dụng:** CaseCo đang hoạt động ở Việt Nam, nên Luật Trí tuệ nhân tạo 134/2025/QH15 (cùng Nghị định 142/2026 và Quyết định 33/2026) áp dụng cho cả 7 hệ thống. CaseCo chuẩn bị mở dịch vụ ở Ba Lan và đã bán DriverFast cho một hãng taxi ở Berlin, nên EU AI Act áp dụng cho hệ thống có đầu ra dùng ở EU. Phạm vi EU đã được thẻ tình huống xác nhận cho DriverFast, SafeScore, phát hiện gian lận, chatbot và FaceCheck. Với ETA và gợi ý điểm đến, phạm vi EU mới là giả định (app Ba Lan có tính năng này); nếu không có thì chuyển sang `NGOAI_PHAM_VI`.
- **Số hệ thống rủi ro cao:** theo EU AI Act có **3** (A05 phát hiện gian lận, A08 SafeScore, A10 DriverFast, cùng thuộc Phụ lục III điểm 4); theo Luật 134/2025 có **0**, vì tuyển dụng và quản lý người lao động không có trong danh mục QĐ 33/2026. Cả 3 hệ thống này hai luật xếp khác nhau. Chatbot (A06) chỉ khác tên bậc, không khác bản chất: `MINH_BACH` ở EU, `TRUNG_BINH` ở Việt Nam. ETA, gợi ý điểm đến và FaceCheck ở mức tối thiểu hoặc thấp theo cả hai luật. Hai ca A05 và A08 còn phụ thuộc vào câu hỏi gửi Pháp chế (tài xế có phải "người lao động" theo điểm 4(b) không).
- **Phân loại và ký hồ sơ (đề xuất, chưa có quyết định bổ nhiệm hay chữ ký nào):** chủ sở hữu từng hệ thống (cột `owner_tuan_thu`) lập hồ sơ phân loại vì họ nắm mục đích sử dụng; Trưởng phòng Pháp chế thẩm định căn cứ pháp lý; Tổng giám đốc CaseCo ký duyệt hồ sơ trước khi hệ thống được đưa vào sử dụng. Người ký không phải người vận hành hệ thống, để chủ hệ thống không tự duyệt kết quả của mình.
- **Ba nghĩa vụ ưu tiên** (hạn là mục tiêu nội bộ, đều trước hạn luật):
  1. Chatbot (A06): cho khách biết đang nói với AI (`EU-T50-1`, Điều 50(1)), kèm gắn nhãn và hồ sơ phân loại theo Luật 134/2025 (`VN-MB`, `VN-PL`). Hạn **2027-01**, trước ngày mở Ba Lan. Nghĩa vụ Điều 50 đã áp dụng từ 2/8/2026 nên không nên chờ.
  2. Phát hiện gian lận (A05): có người xem xét trước khi khóa tài khoản hay giữ tiền cuốc (`EU-HO`, Điều 14). Hạn **2027-05**, hạn luật 2/12/2027. Đây là hệ thống tác động thẳng nhất tới thu nhập tài xế.
  3. DriverFast (A10): kiểm tra dữ liệu huấn luyện và thiên lệch (`EU-DG`, Điều 10) và chỉ định đại diện được ủy quyền tại EU (`EU-AR`, Điều 22). Hạn **2027-06**, hạn luật 2/12/2027, vì đã có khách ở Berlin và quy tắc loại hồ sơ trên 60 tuổi (A07) có nguy cơ phân biệt đối xử.

  SafeScore (A08) có hạn 2027-09, sau ba mục trên vì mới sắp mở ở Ba Lan. Không hệ thống nào thuộc danh mục QĐ 33/2026 nên các hạn chuyển tiếp 1/3/2027 và 1/9/2027 của Việt Nam không áp dụng cho CaseCo.
- **Khung quản lý:** dùng **NIST AI RMF** làm khung làm việc hằng ngày, **ISO/IEC 42001** để dành nếu khách như hãng taxi ở Berlin yêu cầu chứng nhận. Lý do: NIST AI RMF không cần chứng nhận và chia việc thẳng theo bốn chức năng, khớp với việc nhóm đang làm: Govern (chủ sở hữu và người ký phân loại), Map (mục đích sử dụng, ai bị ảnh hưởng, như phân tích U02 và U06), Measure (kiểm tra thiên lệch của DriverFast), Manage (cơ chế con người can thiệp và xử lý sự cố). ISO/IEC 42001 là chuẩn hệ thống quản lý có thể được đánh giá và cấp chứng nhận, tốn công hơn, nên chỉ nên làm khi có khách hàng đòi bằng chứng.
