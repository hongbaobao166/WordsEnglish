# 08 — Màn hình Cài đặt

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#settings`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: điều chỉnh mục tiêu/nghe và xuất dữ liệu bản trải nghiệm. Có phần riêng để xem thử vai trò; đây chưa phải màn hình quản lý tài khoản hoặc cấp quyền thật.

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


## 3. Bố cục và thứ tự từng phần

Desktop chia 2 panel: trái lớn hơn cho thói quen/dữ liệu, phải cho role demo. Mobile xếp panel thói quen trước, panel role sau.

| Thứ tự / vị trí | Hiện có | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| 1. Đầu trang | Cài đặt và câu mô tả | Bối cảnh cá nhân hóa cách học | Text UI tĩnh |
| 2. Panel trái, tiêu đề | Thói quen học của bạn | Gom tùy chọn học | Preference của current user |
| 3. Bên dưới | Select Mục tiêu mỗi ngày: 5/10/15/20/30 | Số từ riêng biệt muốn ôn/ngày | dailyGoal; đổi làm cập nhật vòng mục tiêu Tổng quan |
| 4. Dưới mục tiêu | Select Giọng đọc ưu tiên: Anh Anh en-GB / Anh Mỹ en-US | Chọn ngôn ngữ/giọng ưu tiên khi nghe | preferredVoiceLocale; không bảo đảm thiết bị có đúng voice |
| 5. Dưới select giọng | Chú thích phụ thuộc thiết bị và nút Nghe thử | Tự kiểm tra môi trường phát âm | Phát câu mẫu; không tạo ReviewLog |
| 6. Sau đường phân cách trong panel trái | Dữ liệu học tập, mô tả lưu cục bộ | Nêu vị trí dữ liệu trong prototype | Thay bằng mô tả đúng khi có đồng bộ server |
| 7. Dưới phần dữ liệu | Xuất dữ liệu JSON | Tải bản sao dữ liệu đang có | Muốn xuất đầy đủ dữ liệu server phải có nghiệp vụ export, không chỉ export một trang đã tải |
| 8. Panel phải, trên | Ô ShieldCheck lớn, tiêu đề Xem thử vai trò, giải thích mô phỏng | Giúp duyệt giao diện demo | Production bỏ selector tự cấp role; hiển thị role do /auth/me trả về |
| 9. Panel phải, dưới | Select Learner/Editor/Admin | Thay menu/trang theo role cục bộ | Không đổi thành API tự cấp Admin từ trang cài đặt |
| 10. Cuối panel phải | Khối CircleHelp nói quyền thật từ /auth/me và API | Nhấn mạnh giới hạn mô phỏng | Dùng permission/version thực, server kiểm tra độc lập |

Hiện chọn là lưu ngay; **không có nút Lưu cài đặt chung**. Cũng chưa có chỉnh tên/avatar, đổi mật khẩu, timezone, thông báo, theme tối, ngôn ngữ hoặc đăng xuất.

## 4. Icon và ý nghĩa

| Icon | Hình dạng / vị trí | Ý nghĩa và hành động |
|---|---|---|
| Settings | Bánh răng ở menu | Mở tùy chọn học |
| ChevronDown | Nét góc xuống ở mỗi select | Mở giá trị có sẵn, không nhập tùy ý |
| Volume2 | Loa có sóng, trước Nghe thử | Phát câu mẫu “A little, every day.” |
| Download | Mũi tên xuống và đáy khay, trước Xuất dữ liệu JSON | Tải file xuống máy, không import |
| ShieldCheck | Khiên có dấu kiểm, ô lớn ở panel phải | Chủ đề quyền/role; không có nghĩa đang bật bảo mật thật |
| CircleHelp | Vòng tròn dấu hỏi ở thông tin role | Giải thích quyền backend; không mở một popup riêng |
| Avatar chữ T ở topbar | Góc phải thanh trên | Bấm vào đây cũng mở Cài đặt; chưa phải ảnh profile động |

Các field mục tiêu và giọng đọc không có icon trang trí riêng; nhãn text chính là dấu hiệu nhận diện.

## 5. Hành vi đang có

### 5.1 Đổi mục tiêu

Select đổi state goal, ghi localStorage key voca-goal, hiện toast. Vòng mục tiêu Tổng quan dùng số mới. Chọn 10 từ không tự chọn 10 từ mới hoặc tạo phiên 10 thẻ; đó là mục tiêu hoạt động trong ngày.

### 5.2 Giọng đọc và nghe thử

Select ghi voca-voice. Khi nghe, code gọi speechSynthesis.cancel() để dừng câu trước, tạo SpeechSynthesisUtterance với lang=en-GB hoặc en-US, rate=0.82 rồi speak(). Đây là Web Speech API của trình duyệt, không gọi dịch vụ audio .NET.

Code chưa chọn voice cụ thể từ danh sách giọng thiết bị, chưa tải file phát âm UK/US chuẩn. Nếu thiết bị thiếu voice hoặc lỗi phát, hiện thông báo; không tự mua hoặc gọi TTS API.

### 5.3 Xuất dữ liệu

Nút tạo Blob JSON từ db hiện tại (words,groups,reviews), dùng Object URL, tải file tên VocaLearn_DuLieu.json và thu hồi URL sau đó. Export hiện không gói goal/voice/role vì chúng nằm ở các localStorage key khác. Chưa có import JSON hoặc đồng bộ file ngược lên server.

### 5.4 Vai trò mô phỏng

Đổi select ghi voca-role, remount Refine theo key role để tính lại menu/quyền giao diện. Các role hợp lệ Learner/Editor/Admin. Learner không thấy mục quản trị; Editor/Admin thấy trang biên tập mẫu.

Do remount App, phiên flashcard chưa hoàn tất có thể mất khỏi bộ nhớ; từ và log đã lưu vẫn giữ. Không được đưa cơ chế localStorage này thành bảo mật production.

## 6. API và thông tin sau tích hợp

| Endpoint / cơ chế đề xuất | Dùng cho | Dữ liệu và lưu ý |
|---|---|---|
| GET /api/v1/me/preferences | Điền select khi tải | dailyGoal,preferredVoiceLocale; có thể thêm rowVersion |
| PATCH /api/v1/me/preferences | Lưu thay đổi | Chỉ field thay đổi và rowVersion; current user từ token |
| GET /api/v1/auth/me | Hồ sơ/quyền | displayName,roles,permissions,permissionVersion |
| Export cá nhân bằng endpoint mới nếu chọn triển khai | Xuất toàn bộ dữ liệu hợp lệ | Cần phân trang/server export, schemaVersion và timestamp; đây là đề xuất bổ sung, chưa có endpoint hiện tại |
| SpeechSynthesis hoặc audioUrl từ kho từ | Phát nghe | Tách preference locale khỏi file audio thực tế |

Ví dụ dữ liệu cài đặt:

```json
{
  "dailyGoal":10,
  "preferredVoiceLocale":"en-GB",
  "timeZone":"Asia/Ho_Chi_Minh",
  "rowVersion":"AAAAAAAAB9E="
}
```

timeZone có thể nằm trong profile/preference backend nhưng **UI hiện chưa có control sửa timezone**. Trả field không có nghĩa đã có nút chỉnh trên màn hình.

Ví dụ PATCH cho một thay đổi:

```json
{
  "dailyGoal":15,
  "rowVersion":"AAAAAAAAB9E="
}
```

Ví dụ envelope export **đề xuất mới**, khác raw db của prototype:

```json
{
  "schemaVersion":1,
  "exportedAtUtc":"2026-12-06T03:00:00Z",
  "preferences":{"dailyGoal":15,"preferredVoiceLocale":"en-GB"},
  "vocabularies":[],
  "groups":[],
  "reviewLogs":[]
}
```

Không export token, password hash, khóa ký hoặc dữ liệu của người dùng khác. Không để các trường role/permission trong file export tự thay quyền khi import về sau.

## 7. FE/BE, responsive và lỗi

FE giữ select controlled, phát audio và tạo download. Khi có API, nên đợi load preferences trước khi cho sửa; pending riêng từng field; rollback hoặc báo lỗi khi request fail. Nếu đổi nhanh, phải xử lý last-write/RowVersion, tránh response cũ ghi đè lựa chọn mới.

BE validate mục tiêu, locale được hỗ trợ, owner, version và policy export. Cài đặt cá nhân không cần chờ Admin duyệt. Role production nhận từ server; chức năng cấp role thuộc trang quản trị riêng, hiện chưa dựng.

Desktop 2 cột, ≤1050px panel xếp dọc. Hàng select đủ rộng để không cắt nhãn; nút Nghe thử và Xuất dữ liệu dưới từng phần. Trên điện thoại không ép toàn panel vào chiều cao màn hình.

Loading: không để default 10/en-GB ghi đè giá trị server khi tải chậm. Errors: giữ lựa chọn người dùng để retry, nêu rõ chưa đồng bộ. Voice lỗi chỉ ảnh hưởng nghe. Export fail không báo đã tải trước khi hoàn tất.

## 8. Animation thực tế và ý nghĩa

Select native có cách mở theo trình duyệt, không dùng custom dropdown animation library. Nút hover/active CSS 0.16s. Toast vào 0.2s, tồn tại khoảng 3.5s. Đổi role remount trang ngay, chưa có transition màn hình. ShieldCheck tĩnh, không có hiệu ứng bảo mật đang chạy. Reduced motion tắt animation/transition.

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

- Giọng ưu tiên không đồng nghĩa có audio chuẩn UK/US trên mọi máy.
- Không có API tự cấp Admin từ cài đặt; role demo cần bỏ hoặc khóa ở môi trường demo khi production.
- Export danh sách đã tải một trang không được gọi là xuất toàn bộ kho.
- Khi đổi goal, kiểm tra vòng mục tiêu và dữ liệu preference nhất quán.
- Kiểm tra reload giữ cài đặt, offline, PATCH lỗi, locale thiếu voice, export đủ dữ liệu và remount khi đang học.

