# 04 — Màn hình Bộ từ vựng

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#groups`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: tổ chức kho theo cách cá nhân và duyệt các bộ nội dung hệ thống. Bộ từ là cách sắp xếp; tạo/xóa bộ không đồng nghĩa học/xóa từ.

## 2. Khung giao diện và ngôn ngữ thiết kế dùng chung

| Khu vực | Vị trí hiện tại | Nội dung, icon và ý nghĩa | Khi nối API |
|---|---|---|---|
| Logo | Trên cùng sidebar trái desktop | `BookOpen`: quyển sách mở trong ô tím; chữ VocaLearn. Bấm về Tổng quan | Logo/thương hiệu tĩnh, không cần request riêng |
| Điều hướng | Dưới logo | 7 mục học; mục đang chọn nền tím nhạt. `LayoutDashboard` bảng tổng quan, `Bookmark` dấu trang, `Compass` la bàn khám phá, `Layers` lớp bộ từ, `Copy` hai thẻ flashcard, `ArrowLeftRight` đối chiếu, `ChartNoAxesCombined` tiến độ | Khả năng truy cập dựa permission từ `GET /auth/me`; badge flashcard nhận số đến hạn |
| Phần dưới sidebar | Dưới menu học | Lời nhắc có `Lightbulb` bóng đèn, nút học nhanh; mục Cài đặt có `Settings` bánh răng; Quản trị có `ShieldCheck` khiên dấu kiểm nếu role mô phỏng phù hợp | Dùng quyền hiện hành, không suy ra quyền API chỉ từ menu |
| Hồ sơ | Chân sidebar | Avatar chữ T, tên Thọ Lê và nhãn vai trò đang là dữ liệu mẫu | Thay bằng displayName, avatar/initials và roles của tài khoản đăng nhập |
| Thanh trên | Trên vùng nội dung | Breadcrumb; `Flame` ngọn lửa và streak bên phải; avatar bấm mở Cài đặt | Streak từ thống kê; hồ sơ từ /auth/me; breadcrumb do FE định tuyến |
| Tiêu đề trang | Dưới thanh trên | Dòng nhỏ “MỘT CHÚT MỖI NGÀY”, tên màn hình, câu mô tả | Nội dung UI tĩnh; chỉ phần tên người dùng/các số động mới lấy dữ liệu |
| Chân trang | Cuối nội dung | `BookOpen` và thông điệp; nhãn bản trải nghiệm/dữ liệu trên trình duyệt | Chỉ đổi nhãn đồng bộ khi thật sự có trạng thái đồng bộ từ hệ thống |
| Điện thoại | Chiều rộng ≤800px | Sidebar đóng thành menu `Menu` ba nét; thanh dưới có 5 mục Tổng quan/Từ của tôi/Khám phá/Bộ từ/Học từ. So sánh, Tiến độ, Cài đặt và Quản trị đi qua menu mở rộng | Giữ quyền và tài khoản đồng nhất với desktop; không cần API bố cục riêng |

**Màu và hình ảnh:** nền trang `#f8f9fc`, panel trắng `#ffffff`, viền chủ đạo `#edecf2`, nút chính tím `#8256c6`, nhiều tiêu đề `#705181`. Trạng thái nhớ dùng xanh, nhắc ôn dùng cam, hành động học dùng tím. Font Be Vietnam Pro, có fallback hệ thống. Icon là SVG nét mảnh từ Lucide, nét mặc định 1.75; nút icon thường 19px, icon menu khoảng 20px. Các minh họa thẻ/sách hiện được dựng bằng CSS, SVG và ký tự trang trí, không phải bộ PNG/ảnh chụp.


## 3. Bố cục, vị trí và thứ tự

| Thứ tự / vị trí | Nội dung hiện có | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| 1. Đầu nội dung trái | Tiêu đề Bộ từ vựng, mô tả | Bối cảnh quản lý chủ đề riêng/chung | Nội dung UI tĩnh |
| 2. Đầu nội dung phải | Tạo bộ từ với dấu cộng | Tạo bộ cá nhân | POST /me/groups, current user là owner |
| 3. Dưới tiêu đề | Tab Bộ của tôi / Bộ hệ thống, mỗi tab có count | Tách nhóm cá nhân khỏi nội dung chung | personalTotal và systemTotal; không đếm riêng trang hiện tại |
| 4. Vùng chính | Lưới thẻ bộ, theo tab đang chọn | Duyệt nhóm bằng hình/tên | Danh sách nhóm và count server |
| 5. Đầu mỗi thẻ | Minh họa hai flashcard nghiêng, sách mở, các chấm trang trí | Nhận diện một bộ học; không phải ảnh từ API | Có thể giữ CSS; nếu có cover thì là cải tiến cần bổ sung, chưa có trường ảnh trong UI hiện tại |
| 6. Dưới minh họa | Tag Bộ của bạn / Bộ hệ thống, dấu ba chấm chỉ ở bộ cá nhân | Cho biết scope và quyền sửa | Scope + allowedActions, không đoán quyền từ màu |
| 7. Giữa phần chữ | Tên bộ bấm được, mô tả | Nhận diện nội dung và mở danh sách | id,name,description |
| 8. Chân thẻ | Số từ trái; Ôn tập và icon thẻ phải | Quy mô bộ và hành động học | totalSavedWords cho bộ cá nhân; publishedMeaningCount cho bộ hệ thống |
| 9. Cuối lưới tab cá nhân | Thẻ viền nét đứt “Tạo một bộ từ của riêng bạn” | Lối tạo nhóm thứ hai | Cùng nghiệp vụ với nút đầu trang |
| 10. Dưới lưới | Khối thông tin về một từ nhiều bộ và xóa bộ giữ dữ liệu | Giải thích tác động nghiệp vụ | Text tĩnh nhưng phải khớp hành vi API |

Mẫu ban đầu có 3 bộ cá nhân và 3 bộ hệ thống. Những số này chỉ là seed, thay đổi theo dữ liệu người dùng và nội dung xuất bản.

## 4. Icon, hình ảnh và ý nghĩa

| Icon | Hình dạng / vị trí | Ý nghĩa và thao tác |
|---|---|---|
| Layers | Các lớp xếp chồng ở menu | Một tập nội dung học được tổ chức |
| Plus | Dấu cộng ở đầu trang và giữa thẻ tạo mới | Tạo bộ cá nhân, không tạo từ mới |
| BookOpen | Sách mở ở mặt thẻ minh họa | Đại diện bộ kiến thức; SVG Lucide |
| Hai thẻ nghiêng | CSS phía trên card | Trang trí có lớp trước/sau; không có file PNG |
| MoreHorizontal | Ba chấm ngang, góc phải phần tag bộ cá nhân | Mở thẳng form sửa bộ, không mở menu trung gian |
| Copy | Hai thẻ nhỏ ở cuối Ôn tập | Học những từ đã lưu thuộc bộ |
| CircleHelp | Vòng tròn có dấu hỏi, trái khối cuối trang | Lưu ý dữ liệu được giữ khi xóa bộ; không mở trang trợ giúp |
| Pencil | Không có nút bút riêng trên thẻ bộ hiện tại | Sửa được truy cập qua dấu ba chấm; không mô tả sai là có Pencil ngoài thẻ |
| Trash2 | Thùng rác trong form sửa | Mở xác nhận xóa bộ |
| Check / X | Nút Lưu / góc phải popup | Lưu form / đóng popup |

Bộ có theme purple/green/orange/blue. Màu áp cho vùng ảnh nền và thẻ minh họa; màu là tùy chọn nhận diện, không biểu thị đạt/chưa đạt hoặc public/private.

## 5. Form, thao tác và luồng

### 5.1 Tạo/sửa bộ

Popup giữa màn hình, rộng tối đa khoảng 490px. Thứ tự: tiêu đề và X → tên bộ bắt buộc ≤80 → mô tả textarea ≤250 → select màu (Tím dịu/Xanh lá/Cam ấm/Xanh trời) → lỗi nếu có → hàng nút cuối.

Tạo mới có Để sau và Lưu bộ từ. Sửa có thêm Xóa bộ với icon thùng rác. Form hiện không có danh sách checkbox từ; gắn/gỡ từ thực hiện trong popup chi tiết từ ở Từ của tôi.

Tên mới trim và gộp khoảng trắng, kiểm tra không trùng tên bộ cá nhân trong dữ liệu cục bộ. Backend phải chuẩn hóa tên, giới hạn owner và unique index, không chỉ tin kiểm tra FE.

### 5.2 Mở và học bộ

- Bấm tên bộ cá nhân → mở Từ của tôi với groupFilter=id.
- Bấm tên bộ hệ thống → hiện mở Khám phá theo chủ đề ánh xạ cứng từ 3 mã seed. Sau API phải mở/lọc đúng groupId, vì một bộ không nhất thiết bằng cả chủ đề.
- Ôn tập → lấy các từ đang lưu thuộc bộ; bộ hệ thống không tự lưu cả bộ trước khi học.
- Nếu chưa có từ đã lưu trong bộ, hiện toast; không mở phiên rỗng.
- Bấm tạo bộ ở đầu trang hoặc thẻ nét đứt đều tạo bộ cá nhân, kể cả đang xem tab hệ thống.

### 5.3 Xóa bộ

Nút Xóa bộ trong form mở hộp xác nhận, giải thích từ và lịch sử vẫn giữ. Xác nhận xóa nhóm và membership; cập nhật list, counts và filter nhóm ở các trang liên quan. Đây không phải lệnh bỏ lưu mọi từ.

## 6. API và dữ liệu sau tích hợp

| Endpoint đề xuất | Phần sử dụng | Dữ liệu và điều kiện |
|---|---|---|
| GET /api/v1/me/groups | Tab Bộ của tôi | data,total; chỉ current user |
| POST /api/v1/me/groups | Tạo bộ | name,description,color |
| PATCH /api/v1/me/groups/{id} | Sửa bộ | name,description,color,rowVersion |
| DELETE /api/v1/me/groups/{id} | Xóa/ẩn bộ | Giữ UserVocabulary và ReviewLog |
| GET /api/v1/me/groups/{id} | Mở nội dung bộ riêng | Meta nhóm + từ phân trang |
| GET /api/v1/system-groups | Tab hệ thống | Chỉ Published, data,total |
| GET /api/v1/system-groups/{id} | Mở bộ chung | Meta + Meaning Published, flags saved/mastered |
| POST /api/v1/study-sessions | Nút Ôn tập | mode=Group, groupId; server lọc các từ đã lưu cùng owner |

```json
{
  "data": [{
    "id":"group-1",
    "scope":"Personal",
    "name":"Từ trong sách",
    "description":"Gom từ hay khi đọc",
    "color":"purple",
    "wordCount":24,
    "savedMeaningCount":24,
    "masteredMeaningCount":7,
    "rowVersion":"AAAAAAAAB9E=",
    "allowedActions":["read","update","delete","addWord","removeWord"]
  }],
  "total":4
}
```

Bộ hệ thống dùng scope=System, publishedMeaningCount, savedMeaningCount; không trả OwnerUserId của người khác cho FE để làm kiểm soát truy cập. allowedActions là gợi ý UX; API vẫn kiểm tra quyền thật.

Sau khi nối API, tên/mô tả/count xuất hiện đúng trên từng thẻ; không tải tất cả từ chỉ để tính wordCount trên FE. Nếu muốn hiển thị tỷ lệ đã nhớ trên thẻ, đó là phần UI bổ sung sau, hiện thẻ chưa có thanh tiến độ.

## 7. FE/BE, responsive, loading và lỗi

FE quản lý tab, modal và màu. BE xử lý ownership, unique tên, transaction membership và số lượng. Delete thành công phải invalidate group list, group filter ở kho và chi tiết từ; không xóa ReviewLog.

Desktop lưới 3 cột, màn vừa 2 cột, mobile ≤600px 1 cột. Minh họa ở trên, chữ/nút ở dưới; thẻ tạo mới đứng sau những bộ đã có. Khi ít thẻ không cần chèn nội dung giả để đủ lưới.

Hiện chưa có skeleton hay phân trang nhóm; sau API bổ sung loading, empty riêng cho mỗi scope, 403 chỉ đọc, 404 nhóm vừa bị xóa, 409 tên trùng/RowVersion cũ và giữ form khi lỗi. Màu enum không hợp lệ fallback tím.

## 8. Animation thực tế

Nút có hover/active CSS 0.16s. Hai thẻ minh họa xoay cố định khoảng -9°/+13°; đó là transform tĩnh, không phải animation xáo bài. Đổi tab thay danh sách ngay bằng React. Popup dùng dialog/backdrop blur, chưa có hiệu ứng slide drawer. Toast vào 0.2s rồi đóng 3.5s. Reduced motion tắt transition/keyframes.

## 9. Framework, thư viện và thành phần tự viết

Phiên bản cài trong lockfile của bản được kiểm tra: **React/React DOM 19.3.1; @refinedev/core 5.0.12; Vite 7.3.8; lucide-react 0.468.0**. Đây là phiên bản của project, không phải tuyên bố bản mới nhất.

| Hạng mục | Thực tế đang dùng | Vai trò |
|---|---|---|
| Giao diện | React | Render component và state tương tác |
| Dữ liệu | Refine useList/useCreate/useUpdate/useDelete/useInvalidate | Gọi dataProvider và quản lý query/mutation; hiện provider ghi dữ liệu cục bộ |
| Quyền giao diện | Refine accessControlProvider + CanAccess; checks trong App | Mô phỏng ẩn menu/trang; sau API phải dùng permission thực và API kiểm tra độc lập |
| Layout, thẻ, nút, tab, biểu đồ | Component tự viết + CSS Grid/Flexbox | Refine không tự vẽ toàn bộ giao diện này |
| Icon | lucide-react | SVG có thể đổi size/màu; ý nghĩa icon được quy định trong file này |
| Popup/form | HTML dialog, form, input, select, textarea + React | Không dùng bộ modal/form của Ant Design hay MUI |
| Animation | CSS transition/keyframes và React đổi nội dung | Không cài Framer Motion, GSAP hoặc Lottie |
| Tool phát triển | Vite | Dev server và build frontend; không phải backend .NET |
| Định tuyến hiện tại | location.hash và state App | Chưa cấu hình React Router/Next.js router |

**Không có trong bản này:** Next.js, Tailwind, Bootstrap, Ant Design, MUI, Recharts hoặc Chart.js. Có thể thay/bổ sung sau theo nhu cầu, nhưng tài liệu không giả định các thư viện ấy đã được cài.

Nguồn đối chiếu: project `package.json`, `package-lock.json`, `src/main.jsx`, `src/styles.css`, `src/data.js`. Tài liệu tham khảo: [Refine Data Provider](https://refine.dev/core/docs/data/data-provider/), [Refine Access Control](https://refine.dev/core/docs/authorization/access-control-provider/), [Lucide React](https://lucide.dev/guide/react), [HTML dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog), [SpeechSynthesis](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis).

## 10. Lưu ý và tiêu chí kiểm tra

- Tạo bộ không đánh dấu từ đã học và không tự gom từ.
- Xóa bộ giữ kho từ và lịch sử; gỡ một membership không ảnh hưởng bộ khác.
- Bản hiện tại không sửa bộ hệ thống từ trang này; chưa có luồng chia sẻ bộ cá nhân.
- Không hardcode mã bộ→chủ đề khi dữ liệu từ server.
- Kiểm tra tên trùng khác hoa/thường/khoảng trắng, nhóm trống, nhóm bị xóa ở thiết bị khác, người khác đoán groupId, mobile và mô tả dài.

