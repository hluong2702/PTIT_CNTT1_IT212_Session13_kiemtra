LỊCH SỬ PROMPT - DỰ ÁN: HỆ THỐNG QUẢN LÝ CHUỖI PHÒNG HÁT KARAOKE
(Karaoke Booking & POS System)
Sinh viên: Hoàng Lương - MSSV: B24DTCN243
Vai trò đảm nhận: IT Consultant & System Analyst

====================================================================
PROMPT 1 - Khởi tạo bối cảnh và xác định Actors/Modules tổng quan
====================================================================
Role:
Bạn là một IT Consultant & System Analyst có 10 năm kinh nghiệm tư vấn
triển khai phần mềm quản lý cho ngành dịch vụ - giải trí tại Việt Nam.

Context:
Tôi đang tư vấn xây dựng một hệ thống quản lý cho một chuỗi phòng hát
karaoke có nhiều chi nhánh. Hệ thống cần hỗ trợ đặt phòng, gọi món ăn/
thức uống trong lúc hát, tính tiền, và quản lý khách hàng thân thiết.
Khách hàng chủ yếu đặt phòng qua app/website hoặc gọi điện, nhân viên
lễ tân xử lý check-in/check-out và thanh toán tại quầy.

Task:
Hãy đề xuất tối thiểu 3 phân hệ (module) cốt lõi và tối thiểu 3 nhóm
đối tượng người dùng (actor) khác nhau cho hệ thống này. Với mỗi actor,
mô tả ngắn gọn vai trò và quyền hạn chính trong hệ thống.

Constraints:
- Trả lời bằng tiếng Việt
- Không đề xuất quá 5 module (giữ phạm vi vừa đủ cho một bài tập)
- Nêu rõ lý do vì sao mỗi module là cần thiết

Output Format:
- Danh sách Module (tên + mô tả 1 dòng)
- Danh sách Actor (tên + vai trò + quyền hạn chính) dạng bảng

====================================================================
PROMPT 2 - Yêu cầu chi tiết hóa Use Case cho từng Actor
====================================================================
Task:
Dựa trên 4 module và 4 actor đã thống nhất ở trên (Khách hàng, Nhân
viên Lễ tân, Quản lý Chi nhánh, Nhân viên Pha chế/Bếp), hãy liệt kê chi
tiết các use case (chức năng) mà từng actor thực hiện được trong mỗi
module. Với những use case có quan hệ include/extend với nhau, hãy chỉ
rõ.

Constraints:
- Mỗi module chỉ nên có 3-5 use case, tránh liệt kê tràn lan
- Dùng động từ hành động ở đầu mỗi use case (VD: "Đặt phòng", không
  viết "Chức năng đặt phòng")

Output Format:
Bảng gồm cột: Module | Use case | Actor thực hiện | Ghi chú
(include/extend nếu có)

====================================================================
PROMPT 3 - Yêu cầu vẽ sơ đồ Use Case bằng Mermaid
====================================================================
Task:
Hãy chuyển bảng use case ở trên thành một sơ đồ Use Case Diagram bằng
cú pháp Mermaid (dùng flowchart LR, actor là node dạng stadium, use
case là node dạng oval, gom use case theo từng module bằng subgraph).

Constraints:
- Chỉ trả về code Mermaid trong 1 code block, không giải thích thêm
- Đặt tên node ngắn gọn, không dấu tiếng Việt trong ID node (tiếng Việt
  chỉ để trong label hiển thị)
- Thể hiện rõ quan hệ include bằng đường nét đứt có nhãn "include"

Output Format:
Một code block ```mermaid duy nhất

====================================================================
PROMPT 4 - Rà soát và bổ sung Actor còn thiếu trong sơ đồ Use Case
====================================================================
Task:
Rà soát lại sơ đồ Use Case vừa tạo. Tôi thấy sơ đồ đang thiếu vai trò
"Quản lý Chi nhánh" - actor này cần các use case liên quan đến quản
trị: xem báo cáo doanh thu, quản lý nhân viên, cấu hình giá phòng, và
tạo chương trình khuyến mãi. Hãy thêm actor này cùng các use case liên
quan vào sơ đồ, gom vào một subgraph "Quản trị & Báo cáo" riêng.

Constraints:
- Giữ nguyên toàn bộ phần sơ đồ cũ, chỉ bổ sung thêm phần mới
- Vẫn tuân thủ quy tắc đặt tên node như Prompt 3

Output Format:
Trả lại toàn bộ code Mermaid đã cập nhật (1 code block hoàn chỉnh)

====================================================================
PROMPT 5 - Thiết kế cơ sở dữ liệu (ERD) cho hệ thống
====================================================================
Task:
Từ các use case đã xác định, hãy thiết kế lược đồ cơ sở dữ liệu quan
hệ (ERD) cho hệ thống, bao gồm các bảng: Khách hàng, Loại phòng, Phòng,
Nhân viên, Đặt phòng, Hóa đơn, Chi tiết hóa đơn, Món ăn, Khuyến mãi.
Xác định rõ khóa chính (PK), khóa ngoại (FK), và các mối quan hệ 1-N,
N-N giữa các bảng.

Constraints:
- Tên bảng và tên trường viết không dấu, dùng snake_case
- Mỗi bảng cần có ít nhất 4-6 trường thuộc tính hợp lý
- Vẽ bằng cú pháp erDiagram của Mermaid

Output Format:
Một code block ```mermaid duy nhất chứa erDiagram

====================================================================
PROMPT 6 - Bổ sung trường trạng thái cho bảng Đặt phòng
====================================================================
Task:
Bảng "dat_phong" (Booking) hiện chưa có trường thể hiện trạng thái xử
lý của một lượt đặt phòng (VD: đã đặt - đang sử dụng - đã hoàn thành -
đã hủy). Hãy thêm trường trạng thái (trang_thai) vào bảng dat_phong, và
liệt kê rõ các giá trị hợp lệ có thể có của trường này để tôi dùng làm
enum khi cài đặt.

Constraints:
- Chỉ chỉnh sửa bảng dat_phong, không thay đổi các bảng khác trong ERD
- Liệt kê tối đa 5 trạng thái, mô tả ngắn gọn ý nghĩa từng trạng thái

Output Format:
1. Đoạn code Mermaid erDiagram đã cập nhật (chỉ phần bảng dat_phong)
2. Bảng liệt kê: Giá trị trạng thái | Ý nghĩa | Khi nào chuyển sang
   trạng thái này

====================================================================
PROMPT 7 - Viết User Stories theo từng Actor
====================================================================
Task:
Hãy viết User Stories cho hệ thống, nhóm theo từng actor (Khách hàng,
Nhân viên Lễ tân, Nhân viên Pha chế/Bếp, Quản lý Chi nhánh). Mỗi user
story viết theo cấu trúc chuẩn: "Là [actor], tôi muốn [hành động], để
[mục đích/giá trị mang lại]".

Constraints:
- Mỗi actor có 4-6 user story
- User story phải bám sát các use case đã liệt kê ở Prompt 2, không
  bịa thêm chức năng chưa có trong phạm vi hệ thống

Output Format:
Markdown, chia theo heading từng actor, mỗi story là 1 gạch đầu dòng

====================================================================
PROMPT 8 - Đặc tả yêu cầu chức năng (Functional Requirements) chi tiết
====================================================================
Task:
Dựa trên toàn bộ use case và user story đã có, hãy viết đặc tả yêu cầu
chức năng (Functional Requirements) chi tiết cho từng module, đánh mã
số yêu cầu theo định dạng FR-[Module]-[STT] (VD: FR-BOOK-01).
Với mỗi yêu cầu, mô tả: input đầu vào, xử lý chính, output đầu ra, và
điều kiện lỗi cần xử lý (VD: đặt trùng phòng, phòng đang bảo trì).

Constraints:
- Bao phủ đủ 4 module: Đặt phòng, POS, Thành viên & Khuyến mãi, Quản
  trị & Báo cáo
- Văn phong rõ ràng, đúng thuật ngữ SRS chuẩn, không dùng văn nói

Output Format:
Bảng: Mã yêu cầu | Tên chức năng | Mô tả xử lý | Điều kiện lỗi/ngoại lệ

====================================================================
PROMPT 9 - Yêu cầu phi chức năng (Non-Functional Requirements)
====================================================================
Task:
Hãy bổ sung phần Yêu cầu phi chức năng cho hệ thống, bao gồm tối thiểu
các khía cạnh: hiệu năng (performance), bảo mật (security), khả năng
mở rộng (scalability), khả năng sẵn sàng (availability), và khả năng
sử dụng (usability). Với mỗi khía cạnh, đưa ra tiêu chí đo lường cụ thể
phù hợp với quy mô một chuỗi karaoke vừa (5-10 chi nhánh).

Constraints:
- Mỗi khía cạnh có ít nhất 2 tiêu chí đo lường cụ thể (có con số)
- Không sao chép chung chung kiểu "hệ thống phải nhanh và an toàn"

Output Format:
Bảng: Khía cạnh | Tiêu chí đo lường | Ghi chú

====================================================================
PROMPT 10 - Tổng hợp thành tài liệu SRS hoàn chỉnh
====================================================================
Role:
Bạn vẫn là IT Consultant & System Analyst phụ trách dự án này.

Context:
Tôi đã có đầy đủ: danh sách actor/module, use case, 2 sơ đồ Mermaid
(Use Case + ERD), user stories, functional requirements, và
non-functional requirements từ các bước trước.

Task:
Hãy tổng hợp toàn bộ nội dung trên thành một tài liệu Đặc tả Yêu cầu
Phần mềm (SRS) hoàn chỉnh, có cấu trúc: (1) Giới thiệu & Phạm vi,
(2) Actors, (3) Mô tả Module, (4) Sơ đồ Use Case, (5) User Stories,
(6) Sơ đồ ERD, (7) Yêu cầu chức năng, (8) Yêu cầu phi chức năng,
(9) Kết luận.

Constraints:
- Không thêm các câu mở đầu/kết thúc kiểu "Here is your document" hay
  "I hope this helps"
- Trình bày mạch lạc, đánh số mục rõ ràng, sẵn sàng để format lại
  thành file Word

Output Format:
Markdown đầy đủ theo đúng 9 mục nêu trên, sơ đồ Mermaid để nguyên
trong code block (sẽ được render thành ảnh ở bước sau)

====================================================================
PROMPT 11 - Rà soát lần cuối trước khi xuất file
====================================================================
Task:
Rà soát lại toàn bộ tài liệu SRS: kiểm tra tính nhất quán tên bảng/
trường giữa phần ERD và phần Functional Requirements, kiểm tra không
có use case nào bị bỏ sót so với danh sách actor, và loại bỏ mọi câu
văn dư thừa không thuộc nội dung chuyên môn.

Output Format:
Xác nhận ngắn gọn các điểm đã kiểm tra và đưa ra bản SRS markdown cuối
cùng, sẵn sàng render sang .docx với 2 sơ đồ Mermaid được nhúng thành
hình ảnh PNG.
