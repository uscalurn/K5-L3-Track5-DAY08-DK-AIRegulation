# Lab 8: ghi chép của nhóm

**Nhóm:** DK · **Thành viên có mặt:** @uscalurn, @Nguyenvantung04, @NguyenQuangDao.

## Ba câu hỏi

**1. Hệ thống nào hai luật xếp khác nhau nhiều nhất?**

MoodCam (U05) có độ chênh lớn nhất: `CAM` ở EU và `THAP` theo giả định đối chiếu tại Việt Nam. Hệ thống suy luận cảm xúc của tài xế để chấm thái độ phục vụ, thuộc trường hợp bị cấm theo Điều 5(1)(f) EU AI Act. Nhóm chọn `DUNG`.

Với hệ thống hoạt động ở cả hai thị trường, DriverFast (U01) thuộc nhóm rủi ro cao theo Phụ lục III điểm 4(a) của EU AI Act, trong khi tuyển dụng không nằm trong danh mục rủi ro cao của QĐ 33/2026/QĐ-TTg.

Tham chiếu: [Ma trận nghĩa vụ](ma-tran.csv), [chu trình EU](bac-eu.csv).

**2. CaseCo đóng vai gì với FaceCheck và Robotaxi?**

CaseCo là `BEN_TRIEN_KHAI` trong cả hai trường hợp vì sử dụng hệ thống do bên khác cung cấp.

- **FaceCheck (U04):** Xác minh khuôn mặt 1:1, không thuộc nhóm nhận dạng sinh trắc từ xa tại Phụ lục III điểm 1(a). CaseCo cần xác định căn cứ xử lý, giới hạn mục đích và quyền truy cập theo Điều 6, 9 GDPR và Điều 30–31 Luật 91/2025/QH15.
- **Robotaxi (U09):** Thuộc nhóm rủi ro cao tại Việt Nam. CaseCo cần giám sát an toàn, bảo đảm quyền can thiệp của con người, giải trình và xử lý sự cố (`VN-HO`, `VN-GT`, `VN-SC`). Trước khi thí điểm, cần kiểm tra hồ sơ phù hợp và điều kiện pháp lý của nhà cung cấp theo Điều 13–14 Luật 134/2025/QH15.

Tham chiếu: [Ma trận nghĩa vụ](ma-tran.csv), [bài sự cố](su-co.csv).

**3. Nếu chỉ ưu tiên một nghĩa vụ trước 02/12/2027 cho DriverFast?**

Nhóm chọn `EU-DG` — quản trị dữ liệu theo Điều 10 EU AI Act. Dữ liệu huấn luyện thiên lệch có thể khiến hệ thống loại ứng viên đủ điều kiện ngay từ vòng sàng lọc.

CaseCo cần kiểm tra nguồn dữ liệu, tính đại diện, chênh lệch tỷ lệ duyệt theo giới và độ tuổi; sau đó kiểm thử lại khi đã xử lý thiên lệch. Khi áp dụng mốc chuyển tiếp, cần đối chiếu Điều 111 và Điều 113 với phiên bản hệ thống đã cung cấp.

Tham chiếu: [Ma trận nghĩa vụ](ma-tran.csv), [chu trình NIST](nist.csv).

## Câu hỏi nhóm mang sang Ngày 9

**Ai nên phê duyệt một hệ thống rủi ro cao trước khi đưa vào sử dụng?**

Nhóm chọn Tổng giám đốc CaseCo là người có thẩm quyền phê duyệt. Chủ sở hữu nghiệp vụ lập hồ sơ, Trưởng phòng Pháp chế thẩm định. Chỉ triển khai khi có đủ bằng chứng kiểm thử, tuân thủ pháp luật, giám sát của con người và phương án xử lý sự cố.

## Nguồn tham khảo

- [Thẻ tình huống](../du-lieu/the-tinh-huong.csv) và [danh mục nghĩa vụ](../du-lieu/nghia-vu.csv).
- [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng).
- [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj).
- [Luật 134/2025/QH15](https://vanban.chinhphu.vn/?docid=216334&pageid=27160&typegroupid=3).
- [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160).
- [Nghị định 142/2026/NĐ-CP](https://vanban.chinhphu.vn/?docid=218029&pageid=27160).
- [QĐ 33/2026/QĐ-TTg](https://vanban.chinhphu.vn/?docid=218658&pageid=27160).

## Kết quả kiểm tra

`python -m labkit` và `python -m labkit --capstone` đều PASS trên bản đã kiểm tra. Ba cảnh báo S1 được giữ do giới hạn ba mã nghĩa vụ ưu tiên mỗi luật; các nghĩa vụ còn lại đã được giải thích trong cột căn cứ. Checker Capstone hiện đối chiếu theo danh mục mẫu 7 hệ thống.
