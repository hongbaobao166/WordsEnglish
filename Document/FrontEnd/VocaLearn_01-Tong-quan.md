# 01 — Màn hình Tổng quan

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#home`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: người học thấy ngay việc nên làm hôm nay và bắt đầu ôn mà không phải tìm trong nhiều menu. Đây là trang mở mặc định; người dùng học và các role mô phỏng khác đều thấy.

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


## 3. Thứ tự và chi tiết các phần đang hiển thị

| Thứ tự / vị trí desktop | Phần hiện có | Ý nghĩa | Sau khi nối API sẽ hiển thị |
|---|---|---|---|
| 1. Đầu nội dung, trái | “Chào Thọ, học chút nhé!”, ký tự ngôi sao và mô tả | Cá nhân hóa, tạo cảm giác nhẹ nhàng | Tên hiển thị từ /auth/me; câu mô tả giữ tĩnh |
| 2. Cùng hàng tiêu đề, phải | Ngày/tháng với icon lịch | Bối cảnh ngày học hiện tại | Ngày theo timezone tài khoản; không lấy ngày của server để hiển thị trực tiếp |
| 3. Hero toàn chiều ngang | Nhãn động viên, tiêu đề hai dòng, số từ chờ ôn, nút Bắt đầu ôn tập, ước tính phút | Hành động quan trọng nhất: quay lại ôn | dueCount và số thẻ dự kiến từ thống kê/phiên; thời lượng là ước tính sản phẩm |
| 4. Bên phải hero | Hai thẻ chồng nghiêng, chữ bloom, IPA/nghĩa, vòng quỹ đạo, loa trang trí và nhãn tích cực | Minh họa flashcard và thông điệp tiến bộ | Không cần API; đây là minh họa tĩnh, không phải thẻ từ đang được học |
| 5. Hàng 4 ô dưới hero | Từ đã lưu / Từ đã nhớ / Cần ôn hôm nay / Mục tiêu hôm nay | Phân biệt kho cá nhân, mức nhớ, công việc đến hạn và tiến độ ngày | savedCount, masteredCount, dueCount, reviewedDistinctToday, dailyGoal |
| 6. Cột trái hàng kế | “Gặp lại những từ quen”, badge số đến hạn, Xem tất cả, tối đa 3 dòng từ | Cho xem trước việc cần ôn | duePreview có savedId, meaningId, word, meaning, ipa |
| 7. Chân panel trái | Nút Ôn bằng flashcard | Lối vào học thứ hai | Tạo phiên từ queue hợp lệ, lấy thẻ do server chọn |
| 8. Cột phải cùng hàng | “Nhịp học của bạn”, nhãn Tuần này, 7 cột, số lượt và nhãn ngày | Nhìn sự đều đặn của việc ôn | 7 điểm ngày từ analytics/activity; ngày trống có count=0 |
| 9. Phía dưới hai panel | “Một bộ từ, một thế giới”, nút Khám phá bộ từ, các bộ hệ thống | Khám phá theo chủ đề | id, name, description, color, publishedMeaningCount và số đã lưu trong bộ |
| 10. Gần cuối trang | “Một từ cho ngày hôm nay”, serendipity, IPA, nghĩa, nút nghe | Một nội dung ngắn để gợi hứng thú | Có thể trả dailyWord; nếu chưa làm API này thì giữ nội dung biên tập tĩnh, không giả là cá nhân hóa |
| 11. Cuối trang | Footer chung | Thương hiệu và trạng thái bản trải nghiệm | Nhãn môi trường/đồng bộ đúng thực tế |

Ô mục tiêu là vòng tròn CSS conic-gradient; diện tích vòng chặn ở 100%, nhưng số phần trăm hiện tại vẫn có thể lớn hơn 100 nếu vượt mục tiêu. Khi nối API nên thống nhất cách trình bày: vòng tối đa 100%, giữ số từ thực tế đã ôn.

## 4. Icon, hình dạng, vị trí và ý nghĩa

| Icon / hình dạng | Nơi đặt | Ý nghĩa và tương tác hiện tại |
|---|---|---|
| CalendarDays — lịch có ô ngày | Bên trái ngày/tháng góc phải tiêu đề | Chỉ thông tin ngày, không mở bộ chọn ngày |
| Sparkles — cụm tia sao | Trước nhãn nhỏ trong hero | Trang trí thông điệp học tích lũy; không phải dấu hiệu AI đang hoạt động |
| Copy — hai hình chữ nhật chồng | Trái nút Bắt đầu ôn tập và Ôn bằng flashcard | Đại diện các thẻ học; bấm tạo phiên cục bộ |
| Bookmark — dấu trang | Ô Từ đã lưu | Từ được lưu trong kho cá nhân |
| CheckCircle2 — vòng tròn có dấu kiểm | Ô Từ đã nhớ | Mốc tự đánh giá đã nhớ, không phải chứng nhận thi đỗ |
| RotateCcw — mũi tên tròn ngược | Ô Cần ôn hôm nay | Nhắc gặp lại từ đến hạn |
| Chữ cái lớn trong ô màu | Đầu từng dòng từ cần ôn | Lấy ký tự đầu của từ; dấu hiệu nhận diện, không phải ảnh đại diện từ |
| Volume2 — loa có sóng | Cuối dòng từ và cuối khối từ trong ngày | Phát giọng đọc thiết bị; loa bên trong tranh hero chỉ trang trí |
| ChevronRight — nét góc sang phải | Các liên kết mở kho/bộ/học | Báo có điều hướng hoặc hành động tiếp theo |
| ChevronDown — nét góc xuống | Nhãn Tuần này trên biểu đồ | Hiện chỉ là nhãn tĩnh; chưa có dropdown đổi tuần |
| BookOpen — quyển sách mở | Minh họa bộ từ | Tượng trưng một bộ học; các thẻ nghiêng là CSS tĩnh |
| Các dấu ✦, ✧, ✷ | Hero, khối từ ngày | Trang trí; không lấy từ API và không đại diện trạng thái |

## 5. Thao tác và điều kiện hiện tại

- Bắt đầu ôn tập: chọn toàn bộ từ đến hạn; nếu không có thì dùng tất cả từ đã lưu. Nếu kho trống thì hiện thông báo.
- Ôn một chút nhé ở ô Cần ôn: chỉ dùng danh sách đến hạn; không tự chuyển sang kho nếu danh sách rỗng.
- Bấm từ trong preview: mở popup chi tiết; không sang một màn hình mới.
- Xem tất cả: mở Từ của tôi, hiện chưa tự bật bộ lọc riêng “đến hạn”.
- Nút Đều đặn là được dưới mục tiêu: mở Cài đặt để đổi dailyGoal.
- Khám phá bộ từ: mở tab Bộ hệ thống của màn hình Bộ từ.
- Bấm tên bộ hệ thống: hiện mở Khám phá và lọc chủ đề được gắn cứng theo mã bộ mẫu; sau API phải mở đúng groupId.
- Ôn tập trên thẻ bộ: chỉ ôn những từ của bộ mà người dùng đã lưu.

## 6. Dữ liệu và hợp đồng API đề xuất

Tất cả endpoint bên dưới có prefix /api/v1; không có endpoint dashboard riêng đang chạy trong prototype.

| Endpoint | Phục vụ phần nào | Trường cần thiết |
|---|---|---|
| GET /auth/me | Lời chào, avatar, quyền menu | id, displayName, avatarUrl hoặc initials, roles, permissions, timeZone |
| GET /me/analytics/summary | 4 ô và streak | savedCount, masteredCount, dueCount, reviewedDistinctToday, dailyGoal, streakDays |
| GET /me/vocabularies?due=true&pageSize=3 | Preview cần ôn | data chứa userVocabularyId/meaningId, word, meaning, ipa, total |
| GET /me/analytics/activity?days=7 | Biểu đồ | timeZone, days chứa date và reviewCount |
| GET /system-groups?pageSize=3 | Thẻ bộ hệ thống | id, name, description, color, publishedMeaningCount, savedMeaningCount |
| POST /study-sessions | Hành động bắt đầu học | mode=Due/AllSaved/Group; server trả sessionId và items |
| dailyWord trong DTO tổng quan hoặc endpoint biên tập mới | Khối từ trong ngày nếu muốn dữ liệu động | meaningId, word, ipa, meaning, audioUrl?, editorialDate |

Ví dụ DTO tổng hợp **đề xuất**, có thể triển khai bằng một dashboard endpoint sau này hoặc ghép từ các endpoint trên:

```json
{
  "profile": {"displayName":"Thọ","initials":"T","timeZone":"Asia/Ho_Chi_Minh"},
  "summary": {"savedCount":128,"masteredCount":36,"dueCount":12,"reviewedDistinctToday":4,"dailyGoal":10,"streakDays":6},
  "duePreview": [
    {"userVocabularyId":"saved-1","meaningId":"meaning-1","word":"borrow","meaning":"mượn","ipa":"/ˈbɒr.əʊ/"}
  ],
  "activity": [{"date":"2026-12-06","reviewCount":4}],
  "systemGroups": [{"id":"group-1","name":"Du lịch & khám phá","description":"Từ cho chuyến đi","color":"blue","publishedMeaningCount":30,"savedMeaningCount":8}],
  "dailyWord": {"meaningId":"meaning-2","word":"serendipity","ipa":"/ˌser.ənˈdɪp.ə.ti/","meaning":"sự tình cờ may mắn"}
}
```

## 7. FE/BE, responsive và trạng thái

**FE hiện tại:** tải words/groups/reviews một lần qua Refine useList rồi tự tính toàn bộ count, streak, 7 ngày và 3 từ preview. Đồng hồ đến hạn không có interval cập nhật tự động; số có thể chỉ đổi khi có render mới.

**Sau API:** BE lọc theo current user, tính timezone và tổng hợp; FE format ngày, vẽ biểu đồ và điều hướng. Không tải toàn bộ ReviewLog chỉ để vẽ 7 cột. Sau review/save/remove, invalidate tổng quan, due preview, thống kê và badge menu.

Desktop rộng có 4 ô trên một hàng và 2 panel bên dưới. ≤1050px ô thống kê thành 2 cột, panel xếp dọc. ≤600px ẩn tranh hero, ẩn ngày cạnh tiêu đề; thẻ bộ ở Tổng quan thành hàng có hình trái/nội dung phải. Khoảng 601–1050px CSS hiện ẩn thẻ bộ thứ ba tại riêng khu giới thiệu Tổng quan; đó là hành vi bố cục, không phải thiếu dữ liệu API.

**Loading/error cần bổ sung khi nối API:** skeleton đúng từng khối; lỗi một panel không làm mất toàn trang; lỗi tải không hiển thị số 0 như dữ liệu thật. Empty due hiển thị đã ôn xong; kho rỗng hướng thêm từ. Nút nghe lỗi không làm hỏng phiên học.

## 8. Animation đang có và ý nghĩa

- Nút hover đổi nền/bóng và active dịch xuống 1px bằng CSS transition 0.16s: phản hồi việc bấm.
- Thẻ và minh họa nghiêng dùng transform rotate tĩnh: gợi hình các flashcard; **không có animation bay/lơ lửng**.
- Biểu đồ cột dùng chiều cao phần trăm CSS; không có thư viện chart hoặc animation vẽ biểu đồ riêng.
- Toast dùng keyframes toastIn 0.2s, tự đóng khoảng 3.5s; xác nhận hành động đã xử lý.
- Vòng mục tiêu đổi theo CSS gradient; chưa có animation đếm số.
- prefers-reduced-motion tắt animation/transition. Không phát audio tự động khi mở trang.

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

## 10. Điểm lưu ý trước khi ghép API

- Không cố định các số mẫu 8/3/3 hoặc tên Thọ trong response thật.
- Phân biệt lượt ôn với số từ riêng biệt; không gọi “đã lưu” là “đã học”.
- Chữ Tuần này chưa phải bộ lọc; không mô tả là đã chọn kỳ thống kê.
- Từ trong ngày và minh họa bloom đang là hai nội dung tĩnh khác nhau.
- Kiểm tra sau review: số từ đến hạn, mục tiêu ngày, biểu đồ và streak thay đổi theo cùng một nguồn dữ liệu.
- Kiểm tra dữ liệu không có, lỗi API, tên dài, số lớn, mobile và giọng đọc không khả dụng.

