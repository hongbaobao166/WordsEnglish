# 07 — Màn hình Tiến độ học

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#insights`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: nhìn lại mức độ đều đặn, lịch sử ôn và phân bố trạng thái kho từ. Các chỉ số phản ánh tự đánh giá của người học, không phải điểm thi hay đánh giá năng lực chuẩn hóa.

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


## 3. Bố cục và nội dung theo thứ tự

| Thứ tự / vị trí | Hiện có | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| 1. Đầu nội dung | Tiêu đề Tiến độ học và mô tả | Định hướng xem lại quá trình | Text UI giữ tĩnh |
| 2. Hàng 4 ô | Lượt ôn đã ghi nhận; Từ từng ôn; Tỷ lệ tự đánh giá nhớ; Ngày học liên tiếp | 4 góc nhìn khác nhau về việc học | summary gồm reviewCount, distinctReviewedWordCount, selfReportedRecallRate, streakDays |
| 3. Panel lớn bên trái | Nhìn lại 7 ngày học, tag Lượt ôn, 7 cột số/ngày | Hoạt động gần đây | Dữ liệu từng ngày đúng timezone; không suy ra từ tổng all-time |
| 4. Panel bên phải | Kho từ đang lớn lên, 3 dòng trạng thái và thanh ngang | Thành phần kho hiện tại | newCount, learningCount, masteredCount, activeSavedCount |
| 5. Toàn chiều ngang dưới hai panel | Những lần gặp từ gần đây; Giờ Việt Nam góc phải | Lịch sử để tự xem lại | Danh sách tối đa 8 lượt gần nhất, giữ snapshot từ |
| 6. Trong từng dòng lịch sử | Sách nhỏ + từ bên trái; rating ở giữa; thời gian và nhãn mẫu bên phải | Biết đã gặp từ nào, tự đánh giá ra sao, khi nào | reviewId,wordSnapshot,rating,reviewedAtUtc,isSample? |
| 7. Cuối nội dung | Chú thích lịch sử mẫu và giới hạn tỷ lệ nhớ | Không làm người dùng hiểu nhầm dữ liệu demo | Production không trộn sample với dữ liệu thật; chỉ giữ chú thích tự đánh giá |

**Khoảng thống kê hiện tại:** 4 ô đầu được tính từ toàn bộ review đang lưu; biểu đồ chỉ là 7 ngày gần nhất; phân bố là kho đang lưu ở thời điểm hiện tại; lịch sử là 8 lượt gần nhất. Chưa có nút chọn tháng/khoảng ngày. Khi nối API phải giữ nhãn kỳ nhất quán hoặc bổ sung điều khiển kỳ riêng.

## 4. Icon, hình dạng và ý nghĩa

| Icon / hình | Vị trí | Ý nghĩa |
|---|---|---|
| ChartNoAxesCombined — các cột/đường tiến độ | Menu trái | Xem thống kê học |
| Copy — hai thẻ chồng | Ô Lượt ôn đã ghi nhận | Một lượt đánh giá thẻ, không nhất thiết một từ khác nhau |
| BookOpen — sách mở | Ô Từ từng ôn và đầu mỗi dòng lịch sử | Số mục học riêng biệt / nhận diện từ trong lịch sử |
| Target — bia mục tiêu | Ô Tỷ lệ tự đánh giá nhớ | Tỷ lệ rating Good/Easy; không phải độ chính xác bài thi |
| Flame — ngọn lửa | Ô Ngày học liên tiếp và topbar | Chuỗi ngày có hoạt động |
| Các cột đứng màu tím nhạt | Panel 7 ngày | Chiều cao thể hiện lượt ôn; cột hôm nay tím đậm hơn |
| Dấu vuông nhỏ ở legend | Chân biểu đồ | Giải thích màu cho lượt ôn |
| Thanh ngang 3 màu | Panel trạng thái | Tỷ trọng kho Chưa học tím, Đang học cam nhạt, Đã nhớ xanh |
| Tag Lượt ôn | Góc phải panel biểu đồ | Nhãn đơn vị, không phải dropdown |

Các dòng lịch sử hiện không có nút mở chi tiết/sửa/xóa. Không thêm mô tả về thao tác chưa tồn tại.

## 5. Định nghĩa chỉ số và dữ liệu hiển thị

| Chỉ số | Công thức hiện tại | Sau API cần chú ý |
|---|---|---|
| Lượt ôn | reviews.length | Count ReviewLog trong kỳ được ghi rõ |
| Từ từng ôn | Số wordId khác nhau trong reviews | Count distinct UserVocabularyId/Meaning đã học; chốt đơn vị “từ” khi một từ nhiều nghĩa |
| Tỷ lệ tự đánh giá nhớ | (Good+Easy)/tổng lượt ×100, làm tròn; không có lượt hiện — | Null khi chưa có dữ liệu; không đổi thành 0% giả |
| Ngày liên tiếp | Ngày có review liên tiếp, nếu hôm nay chưa học thì bắt đầu từ hôm qua | Timezone và ranh giới ngày do server thống nhất |
| 7 cột | Count review theo 7 ngày từ cũ đến hôm nay | Không phải chỉ các ngày của tuần lịch; ngày trống=0 |
| Trạng thái kho | Count saved=true theo saved/learning/mastered | Chỉ active UserVocabulary; từ đã bỏ lưu không còn trong phân bố |
| Thanh trạng thái | count từng trạng thái / tổng saved ×100 | Tổng bằng 0 thì tất cả thanh 0, không chia 0 |
| Lịch sử gần đây | Sort at giảm dần, lấy 8 | Giữ log dù từ bị bỏ lưu; dùng snapshot để vẫn đọc được tên/nghĩa cũ |

Seed ban đầu tạo 29 lượt trong sáu ngày trước, có sample=true. Các lượt mới do rating tạo sample=false. Đây là dữ liệu minh họa của trình duyệt, không phải dữ liệu học của tài khoản thật.

## 6. API và DTO sau tích hợp

| Endpoint đề xuất | Phục vụ phần nào | Trường tối thiểu |
|---|---|---|
| GET /api/v1/me/analytics/summary | Hàng chỉ số | period/timeZone, reviewCount, distinctReviewedWordCount, selfReportedRecallRate, streakDays |
| GET /api/v1/me/analytics/activity?days=7 | Biểu đồ | date,reviewCount; trả đủ ngày |
| Summary mở rộng hoặc query kho có counts | Phân bố trạng thái | activeSavedCount,newCount,learningCount,masteredCount |
| GET /api/v1/me/reviews?pageSize=8 | Lịch sử cá nhân nếu bổ sung endpoint | id,savedId,wordSnapshot,rating,reviewedAtUtc; endpoint này là đề xuất thêm, chưa có trong prototype |

```json
{
  "timeZone":"Asia/Ho_Chi_Minh",
  "summaryPeriod":{"type":"AllTime","from":null,"to":null},
  "summary":{
    "reviewCount":240,
    "distinctReviewedWordCount":68,
    "selfReportedRecallRate":0.75,
    "streakDays":6
  },
  "activity":[
    {"date":"2026-11-30","reviewCount":0},
    {"date":"2026-12-01","reviewCount":12},
    {"date":"2026-12-02","reviewCount":7},
    {"date":"2026-12-03","reviewCount":18},
    {"date":"2026-12-04","reviewCount":10},
    {"date":"2026-12-05","reviewCount":8},
    {"date":"2026-12-06","reviewCount":4}
  ],
  "distribution":{"activeSavedCount":128,"newCount":29,"learningCount":63,"masteredCount":36},
  "recentReviews":[{
    "id":"review-1",
    "userVocabularyId":"saved-1",
    "wordSnapshot":"borrow",
    "rating":"Good",
    "reviewedAtUtc":"2026-12-06T03:00:00Z"
  }]
}
```

Hợp đồng trên dùng tỷ lệ 0..1: FE nhân 100 để hiện 75%; nếu chọn API trả 0..100 thì phải đổi hợp đồng rõ ràng, không nhân lần hai. Tất cả timestamp sự kiện là UTC, ngày nhóm là local date đi kèm timeZone.

## 7. FE/BE, responsive, loading và lỗi

FE chỉ format số/ngày, render chart/thanh và labels. BE tính tổng hợp bằng query đã giới hạn current user và kỳ; không tải mọi ReviewLog về FE khi dữ liệu lớn. Sau review mới invalidate summary/activity/recent và phân bố từ nếu state thay đổi.

Desktop hàng chỉ số 4 ô, dưới là chart trái + phân bố phải. Màn vừa chỉ số 2 cột, 2 panel xếp dọc; mobile history xuống dòng để không cắt tên/rating/thời gian. Cột ngày có nhãn và số để không chỉ dùng màu.

Current Activity dựng CSS div, không có trục Y, hover tooltip, click drilldown hoặc export chart. Dữ liệu count=0 vẫn có vạch nền rất thấp để giữ hình cột; con số phải luôn là 0. Không hiểu nhầm thanh đó là có lượt.

Chưa có error boundary/skeleton riêng cho analytics; sau API bổ sung loading từng panel, trạng thái chưa có dữ liệu, lỗi và retry. Nếu tải thất bại không dùng sample như kết quả thật. Thời gian hiện tại ghi cố định Giờ Việt Nam; nếu hỗ trợ timezone khác phải đổi nhãn theo preference.

## 8. Animation hiện có

Thanh phân bố dùng transition width 0.4s. Các cột chart dùng chiều cao CSS, chưa có animation mọc cột riêng hoặc thư viện chart. Hàng số không có count-up. Các nút chung hover/active 0.16s; icon lửa không nhấp nháy. Reduced motion tắt transition/animation.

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

- Không gộp all-time cards với last-7-days chart rồi gọi tất cả là thống kê tuần.
- Không dùng tỷ lệ tự đánh giá để kết luận năng lực người học.
- Kiểm tra ngày không học, qua nửa đêm Việt Nam, chuỗi dừng/hôm nay chưa học, từ bị bỏ lưu nhưng log còn, không có review và API trả null.
- Nếu thêm chọn kỳ sau này, tất cả phần chịu kỳ phải đổi cùng query/cache key.

