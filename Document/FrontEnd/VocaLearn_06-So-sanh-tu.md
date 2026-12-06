# 06 — Màn hình So sánh từ

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#compare`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: đặt hai từ/nghĩa cạnh nhau để hiểu sự khác nhau về nghĩa, từ loại và ví dụ. Không bắt buộc lưu hai từ vào kho trước khi so sánh.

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


## 3. Bố cục và thứ tự hiển thị

| Thứ tự / vị trí | Hiện có | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| 1. Đầu nội dung | Tiêu đề So sánh từ và câu mô tả | Bối cảnh đối chiếu | Text UI tĩnh |
| 2. Dòng bên dưới | Gợi ý bóng đèn bên trái; nút Đổi vị trí bên phải | Hướng đọc và đổi hai cột | State FE; không cần tạo dữ liệu mới |
| 3. Vùng giữa desktop | Hai panel trắng bằng nhau, từ 1 trái và từ 2 phải | Đối chiếu trực tiếp | Hai Meaning được quyền đọc |
| 4. Đầu từng panel | Nhãn CHỌN TỪ 1/2 và select | Chọn đối tượng | Danh sách ứng viên/search từ server; chưa có combobox tìm từ remote hiện tại |
| 5. Trong panel | Từ lớn và loa cùng hàng; IPA dưới từ; tag từ loại; nghĩa | Nhận diện chính xác từ đang xem | word,ipa,partOfSpeech,meaning |
| 6. Dưới nghĩa | Nhãn câu ví dụ, ví dụ tiếng Anh, bản dịch | Thấy từ được dùng trong ngữ cảnh | example,translation |
| 7. Cuối panel nếu chưa lưu | Nút Lưu từ này | Đưa nghĩa vào kho | isSaved/userVocabularyId; POST lưu Meaning |
| 8. Dưới hai panel | Hộp tím “ĐIỂM KHÁC BIỆT · NỘI DUNG BIÊN SOẠN MẪU” | Hướng dẫn biên tập về sự khác nhau | ComparisonNote Published với nguồn/phiên bản nếu có |
| 9. Trong hộp khác biệt | Tiêu đề, hai dòng giải thích, cấu trúc, Mẹo nhớ, ghi chú giới hạn | Cách dùng và mẹo phân biệt | title, leftExplanation, rightExplanation, pattern, tip, limitation |
| 10. Nếu chưa có ghi chú | Khối dấu hỏi và thông báo | Không bịa phân tích cho cặp bất kỳ | comparisonNote=null; vẫn render dữ liệu hai nghĩa |
| 11. Cuối nội dung | Nút cặp nhanh borrow/lend, affect/effect, quiet/quite | Ví dụ phổ biến để thử | Có thể giữ cặp biên tập với MeaningId thực; không cần AI |

## 4. Icon và ý nghĩa

| Icon | Hình dạng / vị trí | Ý nghĩa và thao tác |
|---|---|---|
| ArrowLeftRight | Hai mũi tên đối hướng ở menu và Đổi vị trí | Đối chiếu/swap hai bên; không sửa nội dung từ |
| Lightbulb | Bóng đèn trước câu gợi ý và đầu hộp ghi chú | Mẹo hiểu/cách dùng, không biểu thị AI trả lời |
| ChevronDown | Cuối select chọn từ | Mở lựa chọn; bản hiện tại native select |
| Volume2 | Loa phải mỗi từ lớn | Phát âm riêng từ của cột đó |
| Bookmark | Dấu trang ở Lưu từ này | Lưu một nghĩa vào kho; chỉ hiện khi chưa lưu |
| CircleHelp | Vòng tròn dấu hỏi khi thiếu ghi chú | Chưa có nội dung đối chiếu biên tập, không phải lỗi tìm thấy từ |

Hai panel dùng nền trắng/viền nhạt, hộp giải thích nền tím nhạt để tách dữ liệu gốc khỏi lời hướng dẫn. Tag từ loại là metadata, không phải nút lọc.

## 5. Tương tác và dữ liệu mẫu

Mặc định hiển thị borrow và lend. Select hiện chứa các từ có published=true hoặc đã lưu trong dữ liệu cục bộ. Không cho chọn cùng một id ở hai bên; báo toast nếu trùng.

Nút Đổi vị trí chỉ đổi thứ tự hai panel. Ghi chú mẫu vẫn diễn giải theo tên borrow/lend cố định; chưa gắn từng explanation vào vị trí cột. Sau API nên map explanation theo MeaningId để swap không làm hiểu nhầm.

Ba cặp mẫu:
- borrow/lend: nhận mượn và đưa cho mượn; pattern borrow...from / lend...to.
- affect/effect: cách dùng phổ biến động từ và danh từ.
- quiet/quite: khác từ loại và nghĩa.

Đây là nội dung biên soạn mẫu, không bao quát mọi nghĩa ngoại lệ. Bản hiện tại tra ComparisonNote bằng chuỗi word ghép, chưa bằng MeaningId. Không có nút sinh giải thích AI.

Lưu từ bên cột nào thì chỉ lưu từ đó, giữ cặp đang xem. Nút so sánh từ WordCard ở trang khác có thể đưa từ đã chọn vào cặp rồi chuyển đến đây.

## 6. API và dữ liệu sau tích hợp

| Endpoint đề xuất | Mục đích | Dữ liệu |
|---|---|---|
| GET /api/v1/comparisons?left={meaningId}&right={meaningId} | Hai panel và ghi chú | left,right,comparisonNote?,allowedActions |
| GET /api/v1/vocabularies?search=... | Ứng viên từ hệ thống | Trả nghĩa được đọc; chọn MeaningId |
| Endpoint tìm nội dung được phép xem trong kho riêng | Nếu muốn chọn từ riêng | Dùng query kho hiện có hoặc API tổng hợp được thiết kế rõ; không trả từ riêng người khác |
| POST /api/v1/me/vocabularies | Lưu nghĩa từ một panel | meaningId; trả savedId và state |
| GET /api/v1/admin/comparison-notes hoặc API biên tập riêng | Chỉ quản lý nội dung sau này | Chưa có màn CRUD ComparisonNote trong bản hiện tại |

```json
{
  "left": {
    "meaningId":"meaning-borrow",
    "vocabularyId":"vocab-borrow",
    "word":"borrow",
    "ipa":"/ˈbɒr.əʊ/",
    "partOfSpeech":"verb",
    "meaning":"mượn",
    "example":"Can I borrow your book?",
    "translation":"Tôi có thể mượn sách của bạn không?",
    "isSaved":true,
    "userVocabularyId":"saved-1"
  },
  "right": {
    "meaningId":"meaning-lend",
    "vocabularyId":"vocab-lend",
    "word":"lend",
    "ipa":"/lend/",
    "partOfSpeech":"verb",
    "meaning":"cho mượn",
    "example":"I can lend you my bicycle.",
    "translation":"Tôi có thể cho bạn mượn xe đạp.",
    "isSaved":false,
    "userVocabularyId":null
  },
  "comparisonNote": {
    "id":"note-1",
    "title":"Cùng một món đồ, hai hướng khác nhau.",
    "explanations":[
      {"meaningId":"meaning-borrow","text":"Nhận hoặc mượn từ ai đó"},
      {"meaningId":"meaning-lend","text":"Đưa cho ai đó mượn"}
    ],
    "pattern":"borrow something from someone; lend something to someone",
    "tip":"Bạn nhận: borrow. Bạn đưa: lend.",
    "status":"Published"
  }
}
```

Khi comparisonNote=null, dùng khối Chưa có ghi chú thay vì dữ liệu cặp trước. Hai từ đều phải qua visibility/ownership kiểm tra trên BE. Hai MeaningId khác nhau có thể cùng lemma; nếu mở rộng trường hợp này cần ghi rõ “hai nghĩa của cùng từ”, vì prototype hiện chỉ có một nghĩa/thẻ.

## 7. FE/BE, responsive và lỗi

FE quản lý hai lựa chọn, swap, render song song, giữ saved flags và audio. BE kiểm tra quyền hai Meaning, chọn đúng note Published và current user's saved status. Không chuẩn hóa cặp bằng tên hiển thị; dùng ID cặp chuẩn hóa.

Desktop 2 panel trái/phải; ≤600px panel 1 ở trên, panel 2 ở dưới; ghi chú luôn dưới cả hai. Nút swap giữ ở đầu nội dung. Câu dài xuống dòng; không cắt ví dụ quan trọng.

Sau API cần loading từng cặp hoặc cả khu đối chiếu, chặn response cũ ghi đè khi đổi chọn nhanh. 404/403 phải bỏ dữ liệu không được xem; note thiếu là empty hợp lệ, không phải lỗi mạng. Select hiện native không phù hợp hàng chục nghìn từ; remote autocomplete là cải tiến cần dựng nếu catalog lớn.

## 8. Animation hiện tại

Đổi vị trí thay state React ngay, **không có animation hai card bay đổi chỗ**. Các nút có CSS transition 0.16s, active 1px. Popup/toast nếu gọi dùng thành phần chung. Hộp bóng đèn tĩnh, không có typing animation/AI streaming. Reduced motion đã có; không cài thư viện animation riêng.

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

## 10. Lưu ý và kiểm tra

- Cặp chưa biên soạn không được hiện lời giải thích giả.
- Không suy ra hai từ gần nghĩa thay thế được trong mọi câu.
- Nội dung riêng chỉ được chọn bởi người có quyền đọc.
- Saved flag cập nhật ở cả So sánh, Kho từ và Khám phá sau lưu.
- Kiểm tra cùng ID, swap nhiều lần, đổi cặp khi API chậm, note=null, từ nhiều nghĩa, cặp archive, thiếu IPA/audio và màn hình hẹp.

