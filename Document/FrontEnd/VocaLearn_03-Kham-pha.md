# 03 — Màn hình Khám phá

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#explore`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: đọc nội dung hệ thống đã xuất bản và chọn lưu vào kho. Bản hiện tại là danh sách mẫu theo chủ đề, chưa chạy hệ thống gợi ý cá nhân hóa.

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


## 3. Thứ tự, vị trí và nội dung

| Thứ tự / vị trí | Hiện có | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| 1. Đầu trang, trái | Khám phá và câu mô tả | Bối cảnh tìm từ mới | Giữ UI tĩnh |
| 2. Đầu trang, phải | Thêm từ mới | Cho nhập từ riêng nếu không thấy từ cần tìm | Tạo từ cá nhân, không tự tạo nội dung hệ thống |
| 3. Toolbar | Search trái, chủ đề ở giữa, lưới/list phải | Điều hướng kho nội dung chung | Query search/topicId/page; viewMode ở FE |
| 4. Dưới toolbar | Callout tím nhạt có Sparkles và lời hướng dẫn | Giải thích bấm Lưu từ để học sau | Có thể đổi câu nếu có reason thực; không khẳng định biết sở thích khi chưa có dữ liệu |
| 5. Dòng trước kết quả | Tổng số từ khớp | Quy mô danh sách | total của query, không chỉ length trang |
| 6. Vùng kết quả | Các WordCard: level, từ loại, loa, từ, IPA, nghĩa, ví dụ | Đủ thông tin để quyết định lưu | Chỉ Meaning được quyền đọc, kèm saved flags |
| 7. Chân thẻ chưa lưu | Chủ đề trái, So sánh và Lưu từ phải | Tác vụ đưa từ vào kho | POST lưu Meaning; server trả savedId và trạng thái |
| 8. Chân thẻ đã lưu | Trạng thái học, So sánh, dấu ba chấm chi tiết | Tránh nhầm từ đã có trong kho | isSaved/userVocabularyId/state chính xác theo current user |
| 9. Popup chi tiết | Từ/nghĩa/ví dụ; nút Lưu vào kho nếu chưa lưu | Xem kỹ trước quyết định | Detail DTO và permission; nếu đã lưu có thêm note/bộ |
| 10. Empty/loading | Thông báo không có từ khớp hoặc đang tải | Hướng người dùng thử tìm khác/tự nhập | Phân biệt không có kết quả với request lỗi |

**Hiện tại danh sách vẫn có từ đã lưu**, không tự loại tất cả từ đã có. Từ hệ thống chỉ hiện khi origin=system và published=true. Sau API cần chốt chế độ “tất cả kho chung” và “gợi ý chưa lưu”; không âm thầm đổi semantics.

## 4. Icon, đặc điểm và vị trí

| Icon | Hình dạng / vị trí | Ý nghĩa |
|---|---|---|
| Compass | La bàn ở menu trái | Khám phá nội dung chung, không phải định vị GPS |
| Search | Kính lúp ở đầu input | Tìm trong kho ứng dụng; chưa gọi từ điển bên ngoài |
| X | Cuối input hoặc góc phải popup | Xóa tìm kiếm / đóng lớp nổi |
| Grid2X2 / List | Toolbar phải | Đổi lưới và danh sách |
| ChevronDown | Trong select chủ đề | Chọn chủ đề, không phải trình độ |
| Sparkles | Cụm tia sao ở callout | Gợi hứng thú khám phá; hiện **không chỉ ra tính năng AI** |
| Volume2 | Loa ở đầu phải thẻ và chi tiết | Đọc từ bằng giọng thiết bị |
| Plus | Nút Lưu từ cuối thẻ; Thêm từ mới đầu trang | Một cái lưu nghĩa có sẵn, một cái mở form tạo từ riêng |
| ArrowLeftRight | Chân thẻ | Chọn đối tượng cho màn So sánh |
| MoreHorizontal | Ba chấm ở từ đã lưu | Mở chi tiết ngay, chưa phải dropdown |
| Bookmark | Nút Lưu vào kho trong popup | Xác nhận đưa nghĩa vào kho cá nhân |
| CheckCircle2 | Toast sau lưu | Phản hồi đã lưu cục bộ; sau API chỉ báo thành công khi server xác nhận |
| BookOpen | Empty state | Không có kết quả phù hợp |

## 5. Luồng tương tác đang có

1. Mở trang, tìm bằng từ/nghĩa hoặc chọn một trong 4 chủ đề cố định.
2. Nghe không làm phát sinh review; mở chi tiết không tự lưu.
3. Bấm Lưu từ: cập nhật saved=true, state ban đầu và dueAt cục bộ; giữ nội dung hệ thống.
4. Sau lưu, nút lưu đổi thành trạng thái học và nút chi tiết; không biến mất khỏi trang.
5. Chọn So sánh để chuyển sang trang đối chiếu hai từ.
6. Thêm từ mới mở form cá nhân giống Từ của tôi; từ tạo riêng không xuất hiện trong danh sách hệ thống của Khám phá.

Popup thêm từ có Tự nhập/Tìm bên ngoài, word/IPA, từ loại/trình độ, nghĩa, ví dụ/dịch, chủ đề, URL nếu nguồn ngoài, note và checkbox bộ. Đây vẫn là form nhập thủ công, không tự tải nghĩa/audio từ URL.

## 6. API và dữ liệu sau tích hợp

| Endpoint đề xuất | Dùng cho | Các trường |
|---|---|---|
| GET /api/v1/vocabularies | Duyệt/tìm nội dung chung | search, topicId, level?, page/pageSize; chỉ nội dung Published |
| GET /api/v1/recommendations | Nếu bật gợi ý cá nhân hóa | data/queue riêng, reasonCode/reasonText, không giả lý do |
| GET /api/v1/vocabularies/{id} | Popup từ và các nghĩa | vocabularyId, meanings[], ipa, examples, source, audio |
| POST /api/v1/me/vocabularies | Lưu một nghĩa | meaningId, groupIds?; trả userVocabularyId/state/note/rowVersion |
| POST /api/v1/me/custom-vocabularies | Nút tự nhập đầu trang | Tạo riêng, current user là owner |
| GET /api/v1/me/groups | Nhóm trong popup khi từ đã lưu | Chỉ personal groups của tài khoản |

```json
{
  "data": [{
    "vocabularyId":"vocab-1",
    "meaningId":"meaning-1",
    "word":"itinerary",
    "ipa":"/aɪˈtɪn.ər.ər.i/",
    "partOfSpeech":"noun",
    "meaning":"lịch trình chuyến đi",
    "example":"Our itinerary includes two days in Hue.",
    "translation":"Lịch trình có hai ngày ở Huế.",
    "level":"B2",
    "topic":{"id":"travel","name":"Du lịch"},
    "isSaved":false,
    "userVocabularyId":null,
    "learningState":null,
    "audioUrl":null,
    "source":{"type":"System","label":"Nội dung biên tập"},
    "recommendationReason":null
  }],
  "total":120,
  "page":1,
  "pageSize":20
}
```

Một từ nhiều nghĩa: API trả MeaningId riêng. Cần thêm lựa chọn nghĩa trong popup nếu muốn giữ một card/từ, hoặc render mỗi nghĩa một card; chưa có UI chọn nhiều nghĩa trong bản hiện tại. Không lưu tự động mọi nghĩa khi bấm một lần.

## 7. Xử lý FE, dữ liệu, responsive và lỗi

FE render thẻ, search/view state, loading và việc phát audio. BE lọc Published, current user's saved flags, quyền đọc, loại từ riêng người khác, phân trang và tính gợi ý khi có.

Sau lưu, invalidate list Khám phá, kho cá nhân, dashboard và số đến hạn. Nút Lưu cần pending theo từng meaningId; retry không tạo hai UserVocabulary. Nếu API báo đã lưu, dùng bản ghi trả về thay vì hiện lỗi chung.

Lưới 3 cột desktop, 2 cột ở màn vừa, 1 cột mobile. Toolbar tìm kiếm lên một hàng riêng trên mobile, các select/view xuống dưới. Form có vùng cuộn. Trường IPA/example thiếu có placeholder; phải escape nội dung, không render HTML từ nguồn ngoài.

Hiện không có filter level, tìm kiếm từ điển trực tuyến, tải audio chuẩn hoặc nút Ẩn gợi ý dù dữ liệu level đã hiện trên card.

## 8. Animation hiện có và ý nghĩa

- Hover/active của nút dùng CSS 0.16s, feedback chạm/bấm.
- Card đổi viền/bóng khi hover, không lật mặt ở Khám phá.
- Toast 0.2s, tự đóng khoảng 3.5s sau phản hồi lưu.
- Đổi lưới/list là render/layout, không có thư viện animate-layout.
- Audio chỉ phát do người dùng bấm; không có hoạt ảnh sóng âm chạy theo âm thanh.
- prefers-reduced-motion tắt transition/keyframes. Các sao của callout tĩnh, không có Lottie.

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

- Không gọi kho tĩnh hiện tại là AI gợi ý hoặc personalized recommendation.
- Khi dữ liệu đã lưu ở thiết bị khác, lần tải mới phải cập nhật đúng saved flag.
- Làm rõ nút Plus: lưu nghĩa hệ thống khác với thêm từ cá nhân.
- Từ archive không xuất hiện cho người học mới nhưng lịch sử/kho cũ không được mất âm thầm.
- Kiểm tra double click Lưu, API 401/403/409, không có nghĩa, tên dài, không có audio, tìm không ra và chọn hai nghĩa của cùng từ.

