# 09 — Màn hình Quản trị nội dung

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#admin`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu hiện tại: biên soạn từ hệ thống mẫu và thay trạng thái xuất bản/lưu trữ. Chỉ Editor/Admin mô phỏng được thấy menu và nội dung. Trang chưa quản lý người dùng, role, permission, audit hay bộ hệ thống.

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
| 1. Đầu nội dung | Quản trị nội dung, câu mô tả | Định hướng biên tập | Text UI tĩnh, quyền từ /auth/me |
| 2. Dưới tiêu đề | Callout tím có khiên, tên role và chữ mô phỏng | Nhắc dữ liệu chỉ trên trình duyệt | Chuyển thành thông tin role/phạm vi biên tập thực; không giữ nhãn giả khi backend đã có |
| 3. Hàng tiêu đề bảng | Kho từ hệ thống bên trái; Biên soạn từ mới có Plus bên phải | Tác vụ tạo nội dung | Nút theo SystemVocabulary:create |
| 4. Bảng toàn chiều ngang | Header 4 cột và các hàng từ hệ thống | Biên tập tập trung | Danh sách server phân trang; dữ liệu theo quyền |
| 5. Cột 1 bên trái | Từ lớn/đậm; từ loại ở dòng nhỏ bên dưới | Nhận diện mục nội dung | vocabularyId/meaningId,word,partOfSpeech |
| 6. Cột 2 | Nghĩa tiếng Việt | Kiểm tra định nghĩa | meaningText; khi nhiều nghĩa phải có UI xác định nghĩa đang sửa |
| 7. Cột 3 | Tag Đã xuất bản xanh / Lưu trữ xám | Trạng thái nội dung | status enum và quyền publish/archive |
| 8. Cột 4 bên phải | Nút bút chì; nút chữ Lưu trữ hoặc Xuất bản | Biên tập và đổi trạng thái | PATCH nội dung; command publish/archive riêng |
| 9. Dưới bảng | Chú thích quản lý quyền/publish/audit là phần thiết kế đầy đủ | Nêu giới hạn hiện tại | Chỉ bỏ chú thích khi những phần đó thực sự được triển khai |
| 10. Khi mở form | Popup giữa màn hình | Soạn/sửa một từ mẫu | Detail, rowVersion, lỗi field từ API |
| 11. Nếu role không được phép | Empty “Bạn chưa có quyền truy cập” | Chặn UI | API phải tự trả 403, không dựa vào empty FE |

Bảng hiện lấy words.filter(origin===system). Chưa có tìm kiếm, lọc, sort, phân trang, chọn nhiều hàng hoặc export quản trị. Khi danh sách lớn, bổ sung chúng là công việc tiếp theo, chưa phải chức năng hiện có.

## 4. Icon và ý nghĩa

| Icon | Hình dạng / vị trí | Ý nghĩa và hành động |
|---|---|---|
| ShieldCheck | Khiên có dấu kiểm ở menu và callout | Không gian biên tập theo quyền; hiện chỉ mô phỏng |
| Plus | Dấu cộng trái Biên soạn từ mới | Mở form tạo từ hệ thống |
| Pencil | Bút chì ở cột Thao tác mỗi hàng | Mở form sửa từ đó |
| X | Dấu nhân góc phải popup | Đóng form chưa lưu |
| Check | Dấu kiểm trong nút lưu form | Gửi nội dung sau validation |
| Tag trạng thái | Nhãn màu ở cột 3 | Thông tin, không phải nút bấm |
| Nút chữ Lưu trữ/Xuất bản | Cột 4 bên cạnh bút | Hiện **không có icon upload/thùng rác**; đổi published bằng toggle |
| BookOpen | Trạng thái không quyền/rỗng dùng Empty chung | Minh họa empty, không cấp quyền |

Màu xanh ở Đã xuất bản mang nghĩa người học có thể khám phá; xám Lưu trữ nghĩa ẩn khỏi khám phá. Không dùng màu xanh này để biểu thị người học đã nhớ.

## 5. Popup biên soạn và hành vi hiện tại

Popup tối đa khoảng 610px, thứ tự:

| Phần | Vị trí/nội dung | Ý nghĩa |
|---|---|---|
| Tiêu đề và X | Đầu popup | Biên soạn từ hệ thống hoặc Chỉnh sửa từ vựng |
| Nguồn từ vựng | Dòng đầu có tag Nội dung hệ thống | Không cho chọn “Tìm bên ngoài” như người học |
| Word/IPA | Hai cột | Nhận diện và phát âm |
| Từ loại/trình độ | Hai select | Metadata để hiển thị thẻ học |
| Nghĩa | Hàng rộng bắt buộc | Một nghĩa/thẻ của prototype |
| Ví dụ/dịch ví dụ | Hai hàng liên tiếp | Ngữ cảnh song ngữ |
| Chủ đề | Hàng input | Nhóm nội dung minh họa |
| Lỗi validation | Trước các nút | Thông tin cần sửa |
| Để sau và nút lưu | Dưới phải | Hủy/ghi nội dung |

Form hệ thống hiện không có note cá nhân và checkbox nhóm cá nhân. Tạo mới gán origin=system, saved=false và **published=true ngay**. Nút submit vẫn dùng nhãn chung “Thêm vào kho từ”; khi hoàn thiện biên tập cần đổi nhãn để không nhầm với kho người học.

Chỉnh sửa giữ tiến độ/group cá nhân hiện có. Nút Lưu trữ/Xuất bản trong bảng hiện đổi boolean ngay, không có bước duyệt, xác nhận hoặc nhập lý do. Không có trạng thái Draft thật trong bản này.

## 6. API, quyền và dữ liệu khi nối backend

| Endpoint đề xuất | Hành động | Quyền |
|---|---|---|
| GET /api/v1/admin/vocabularies | Danh sách | SystemVocabulary:read |
| GET /api/v1/admin/vocabularies/{id} | Điền form đầy đủ, nếu bổ sung detail endpoint | SystemVocabulary:read |
| POST /api/v1/admin/vocabularies | Tạo nội dung | SystemVocabulary:create |
| PATCH /api/v1/admin/vocabularies/{id} | Sửa nội dung có version | SystemVocabulary:update |
| DELETE /api/v1/admin/vocabularies/{id} | Archive, không hard delete nội dung đã dùng | SystemVocabulary:archive |
| POST /api/v1/admin/vocabularies/{id}/publish | Xuất bản | SystemVocabulary:publish |
| GET /api/v1/auth/me | Quyền menu/nút | Profile và permissions hiện hành |

Để create và publish độc lập, API có thể tạo Draft rồi yêu cầu Publish. Đây là **thay đổi nghiệp vụ cần triển khai**, khác hành vi tạo Published ngay trong prototype. Nếu giữ auto-publish, server phải yêu cầu cả create+publish, không cấp publish ngầm.

DTO danh sách đề xuất:

```json
{
  "data":[{
    "id":"vocab-1",
    "word":"borrow",
    "ipa":"/ˈbɒr.əʊ/",
    "status":"Published",
    "meanings":[{
      "id":"meaning-1",
      "partOfSpeech":"verb",
      "meaning":"mượn",
      "level":"A2",
      "example":"Can I borrow your book?",
      "translation":"Tôi có thể mượn sách của bạn không?"
    }],
    "topic":{"id":"daily","name":"Hằng ngày"},
    "rowVersion":"AAAAAAAAB9E=",
    "allowedActions":["read","update","archive"]
  }],
  "total":1600,
  "page":1,
  "pageSize":20
}
```

Sau API: bảng hiện từ/nghĩa/trạng thái thực; quyền publish quyết định có nút Xuất bản hay không. Khi một từ có nhiều nghĩa, không lấy ngẫu nhiên meanings[0] rồi sửa cả từ; cần chọn nghĩa hoặc trình bày nhiều hàng có meaningId rõ ràng.

Form gửi content fields và rowVersion; không cho client đặt OwnerUserId, CreatedBy, user role, progress hoặc quyền. Audit và điều kiện xuất bản do server thực hiện. Archive giữ lịch sử học, không cascade xóa ReviewLog.

## 7. FE/BE, responsive và các trạng thái

FE dùng Refine data hooks và permission map để ẩn/disable từng nút; hiện CanAccess chỉ bảo vệ mục admin theo role mô phỏng, chưa có action-level permissions thực. BE kiểm tra từng policy riêng, không cấp mọi quyền chỉ vì tên role Admin/Editor.

Sau mutation, invalidate bảng quản trị và nội dung liên quan ở Khám phá/bộ/chi tiết. Bổ sung pending theo hàng khi archive/publish, chặn double submit, hiển thị 409 RowVersion conflict thay vì ghi đè. Validation lỗi giữ popup và field errors.

Desktop bảng 4 cột. Mobile giữ bảng, có cuộn ngang để xem đủ cột; chưa có layout chuyển mỗi hàng thành card. Form vẫn là dialog co theo viewport, có cuộn dọc.

Trạng thái cần thêm khi nối API: skeleton/table loading, lỗi có Retry, empty không có nội dung, 403 sau thu hồi quyền, 404 mục bị archive/xóa, 409 nội dung đã sửa nơi khác. Không tự thay lỗi thành một bảng rỗng.

## 8. Animation thực tế

Nút bút/tạo mới/đổi trạng thái có CSS transition hover/active 0.16s. Tag trạng thái đổi nội dung ngay khi cập nhật; không có hoạt ảnh duyệt/xuất bản. Dialog/backdrop là native HTML/CSS, không có drawer slide. Toast vào 0.2s và đóng 3.5s. Icon khiên không nhấp nháy và không đại diện trạng thái xác thực máy chủ. Reduced motion đã có.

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

## 10. Giới hạn và kiểm tra quan trọng

- Hiện chỉ quản lý từ hệ thống, chưa có màn người dùng/role/permission/audit/bộ hệ thống/ComparisonNote CRUD.
- Editor có thể được cấp update nhưng không publish; FE và API phải phản ánh đúng.
- Archive từ không làm mất kho/lịch sử; cần chốt xử lý nội dung đã lưu trước khi ẩn.
- Không để sửa nội dung hệ thống ghi đè note, membership hoặc due date cá nhân.
- Kiểm tra create không có publish, JSON giả role, direct request dù menu ẩn, quyền bị thu hồi, xung đột edit, nhiều nghĩa, URL/audio không hợp lệ và dữ liệu bảng lớn.

