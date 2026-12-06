# 05 — Màn hình Học flashcard

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#learn`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: ôn từ đã lưu bằng hành động nhìn → thử nhớ → mở nghĩa → tự đánh giá. Một route có 3 trạng thái: chọn phiên, đang học và kết quả; không tính thành 3 màn hình menu khác nhau.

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


## 3. Bố cục từng trạng thái

### 3.1 Trước khi học

Vùng học nằm giữa nội dung, max-width khoảng 790px. Từ trên xuống: ô icon Copy lớn → tiêu đề “Một tấm thẻ, một bước nhỏ.” → hướng dẫn 2 dòng → hai thẻ chọn phiên xếp dọc → lời nhắc nhẹ nhàng.

| Phần | Vị trí và thông tin | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| Ôn từ đến hạn | Lựa chọn thứ nhất, icon vòng lặp trái, tên và số từ ở giữa, chevron phải | Ưu tiên những từ cần gặp lại | dueCount từ server; POST session mode=Due |
| Học tất cả từ đã lưu | Lựa chọn thứ hai, icon Layers trái | Ôn tự chọn, không chỉ từ đến hạn | savedCount; mode=AllSaved |
| Ôn từ một bộ | Đi vào từ nút Ôn tập của Bộ từ, không có select bộ riêng ở trang chọn này | Học theo một danh sách cụ thể | mode=Group, groupId |
| Thông báo kho/queue rỗng | Toast sau chọn | Không tạo phiên không có thẻ | Server trả count=0 với lời hướng dẫn, không tạo dữ liệu giả |

### 3.2 Trong phiên

| Thứ tự / vị trí | Hiện có | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| 1. Dòng đầu vùng học | Dừng phiên bên trái; Thẻ N/Tổng ở giữa; Headphones + Anh Anh/Anh Mỹ bên phải | Kiểm soát phiên và biết giọng đọc | sessionId, currentPosition, totalItems; voice từ preference |
| 2. Dưới dòng đầu | Thanh tiến độ ngang | Số thẻ đã đánh giá/tổng thẻ | completedCount/totalItems; không tăng chỉ vì lật thẻ |
| 3. Khung thẻ giữa trang | Panel trắng bo tròn, bóng nhẹ | Nơi tập trung đọc/nhớ | SessionItem snapshot và quyền đọc |
| 4. Đầu trong thẻ | Level trái; MẶT TỪ/MẶT NGHĨA giữa; loa phải | Trạng thái đang xem và nghe | level, word, audioUrl? |
| 5. Thân mặt từ | Từ loại nhỏ, từ lớn, IPA, hướng dẫn chạm/Space | Gợi nhớ trước khi thấy đáp án | word, partOfSpeech, ipa |
| 6. Thân mặt nghĩa | Từ loại, nghĩa lớn, từ tiếng Anh nhỏ, ví dụ và bản dịch | Phản hồi đáp án cho việc tự đánh giá | meaning, example, translation |
| 7. Dưới thẻ khi chưa lật | Nút Lật để xem nghĩa | Chuyển sang đáp án | State FE, không cần ghi review API |
| 8. Dưới thẻ sau lật | Câu hỏi mức nhớ và 4 nút | Chỉ ghi lượt học khi đánh giá | POST review rating, server trả lịch/trạng thái mới |

Mặt từ và mặt nghĩa có cùng container. Lật là đổi state flipped, không tải từ mới hoặc ghi một review. Nếu ví dụ trống, cần fallback phù hợp; không hiển thị một câu tự bịa.

### 3.3 Kết thúc phiên

Ở giữa: ký tự trang trí ✷ lớn → nhãn thành tích → “Hôm nay, bạn đã làm được!” → số từ ôn và lượt nhớ tốt → 4 ô số lượng Again/Hard/Good/Easy → nhắc Chưa nhớ hẹn khoảng 10 phút → nút Về tổng quan / Học bộ khác.

Kết quả hiện dựa ratings của phiên trong bộ nhớ. Sau API dùng summary được server xác nhận, phân biệt completed/skipped/failed, không cộng request thất bại.

## 4. Icon và các tín hiệu hình ảnh

| Icon | Hình dạng / vị trí | Ý nghĩa |
|---|---|---|
| Copy | Hai thẻ chồng, ô intro và menu | Flashcard, không có nghĩa sao chép clipboard |
| RotateCcw | Mũi tên vòng, lựa chọn đến hạn và nút lật | Ôn lại / đổi mặt thẻ, tùy nút đang đặt |
| Layers | Lớp chồng, lựa chọn học tất cả | Kho từ đã lưu |
| ChevronRight | Cuối lựa chọn phiên | Bấm để vào phiên |
| X | Bên trái Dừng phiên, và góc popup | Dừng có xác nhận / đóng popup |
| Headphones | Tai nghe ở dòng đầu phiên | Chỉ giọng đọc đang ưu tiên, không cho biết đang phát audio |
| Volume2 | Loa trong thẻ, góc trên phải | Nghe từ hiện tại |
| Kbd Space, 1–4 | Ký hiệu phím trong hướng dẫn/nút | Gợi ý phím tắt trên desktop, không phải dữ liệu API |
| Check | Nút Về tổng quan ở kết quả | Hoàn thành phiên đã ghi nhận |
| Ký tự ✷ | Trên kết quả | Trang trí khích lệ; không phải ảnh có animation pháo hoa |
| Thanh tiến độ | Dưới session header | Tiến độ xử lý thẻ, không biểu thị phần trăm nhớ đúng |

## 5. Đánh giá, màu sắc và lịch ôn hiện tại

| Rating | Vị trí nút desktop từ trái | Màu/gợi ý hiện tại | Xử lý prototype |
|---|---|---|---|
| Again — Chưa nhớ | 1 | Hồng nhạt, “10 phút” | DueAt=now+10 phút, chuỗi nhớ=0, Learning |
| Hard — Hơi khó | 2 | Cam nhạt, “Gần hơn” | max(1,round(interval×1.2)) ngày, chuỗi=0 |
| Good — Đã nhớ | 3 | Xanh nhạt, “Giãn lịch” | max(1,round(interval×2)) ngày, chuỗi+1 |
| Easy — Rất dễ | 4 | Tím nhạt, “Xa hơn” | max(3,round(interval×3)) ngày, chuỗi+1 |

Từ mới có interval=1; đạt 3 Good/Easy liên tiếp thì State=Mastered. Đây là quy tắc sản phẩm mẫu, không phải triển khai đầy đủ FSRS/SM-2 và không phải bài kiểm tra khách quan. Nhãn trên nút chưa hiển thị ngày/interval chính xác ngoại trừ Again.

Rating chỉ hiện sau khi lật và disable khi busy. Dừng phiên mở xác nhận, giữ các lượt đã ghi. Chuyển trang trong cùng App còn có thể giữ phiên; reload hoặc remount do đổi role sẽ mất phiên chưa hoàn tất, dù lượt đã ghi vẫn tồn tại.

Phím Space và 1–4 dùng khi focus không nằm trên input/textarea/select/button và không có modal; không ghi đè thao tác gõ trong form.

## 6. API, DTO và luồng ghi review

| Endpoint đề xuất | Khi gọi | Dữ liệu |
|---|---|---|
| POST /api/v1/study-sessions | Chọn mode hoặc học bộ | mode,groupId?,limit?; server lọc owner và nội dung hợp lệ |
| GET /api/v1/study-sessions/{id} | Tiếp tục phiên sau tải lại | Meta, items chưa/đã học, trạng thái |
| POST /api/v1/study-sessions/{id}/reviews | Sau rating | sessionItemId,clientReviewId,rating,rowVersion |
| POST /api/v1/study-sessions/{id}/complete | Kết thúc | Summary server tính từ log |
| Cơ chế dừng/bỏ phiên nếu cần | Khi xác nhận Dừng | Cần chốt endpoint riêng hoặc trạng thái session; hiện chưa có API này trong prototype |

Ví dụ tạo phiên và nhận thẻ:

```json
{
  "sessionId":"session-1",
  "mode":"Due",
  "totalItems":12,
  "completedCount":0,
  "items":[{
    "sessionItemId":"item-1",
    "userVocabularyId":"saved-1",
    "meaningId":"meaning-1",
    "word":"borrow",
    "ipa":"/ˈbɒr.əʊ/",
    "partOfSpeech":"verb",
    "level":"A2",
    "meaning":"mượn",
    "example":"Can I borrow your book?",
    "translation":"Tôi có thể mượn sách của bạn không?",
    "rowVersion":"AAAAAAAAB9E="
  }]
}
```

Request một lượt:

```json
{
  "sessionItemId":"item-1",
  "clientReviewId":"review-client-stable-uuid",
  "rating":"Good",
  "rowVersion":"AAAAAAAAB9E="
}
```

Response dùng để cập nhật hiển thị và cache:

```json
{
  "reviewId":"review-1",
  "sessionItemId":"item-1",
  "rating":"Good",
  "nextDueAtUtc":"2026-12-08T03:00:00Z",
  "intervalDays":2,
  "learningState":"Learning",
  "rowVersion":"AAAAAAAAB9I=",
  "completedCount":1,
  "totalItems":12
}
```

Sau tích hợp, FE không gửi interval/DueAt/state như dữ liệu đáng tin. Server tính lịch và ghi ReviewLog cùng UserVocabulary trong một transaction. ClientReviewId giữ nguyên khi retry sau timeout; key trùng nhưng payload khác trả 409. Với RowVersion conflict, tải lại trạng thái và hướng người dùng xử lý, không tự phát lại đánh giá.

## 7. Trách nhiệm, responsive và lỗi

FE: lật mặt, focus/phím tắt, đọc audio, pending và render kết quả. BE: chọn queue, snapshot, owner, thuật toán, idempotency, transaction, phiên tiếp tục.

Prototype hiện dùng 2 mutation rời: update từ rồi create review; chưa có transaction/idempotency server. Đây là điểm cần thay trước dùng đa thiết bị. Chỉ chuyển thẻ khi API review xác nhận; lỗi phải giữ đúng thẻ/rating để gửi lại.

Desktop 4 rating trên một hàng; mobile 2×2. Thẻ và chữ lớn co lại theo chiều rộng, câu dài xuống dòng; không để nghĩa/ví dụ bị cắt. Audio không hỗ trợ chỉ hiện thông báo, không cấm học.

Loading: tải phiên trước khi hiện thẻ; chưa có dữ liệu không hiển thị mặt từ trống. 404 phiên mất, 403 owner khác, 409 xung đột, lỗi mạng và token hết hạn phải có hành vi riêng. Sau review invalidate dashboard, analytics, due badge và từ vừa học.

## 8. Animation thực tế và ý nghĩa

- **Chưa có lật 3D:** không có rotateY/backface hoặc motion library. React thay nội dung và class flipped; class chủ yếu đổi cỡ chữ mặt nghĩa.
- Thanh tiến độ dùng transition width 0.4s, thể hiện hoàn tất thẻ.
- Rating hover nhấc lên 2px, hơi đổi độ sáng; active có feedback 1px.
- Nút chung transition 0.16s; toast vào 0.2s và đóng 3.5s.
- Ký tự hoàn thành tĩnh; chưa có confetti, Lottie hay animation thưởng.
- Reduced motion đã có. Nếu thêm lật 3D sau, đó là cải tiến riêng, không ghi như tính năng hiện có.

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

- Không gọi lật/nghe là một lượt ôn; chỉ rating được ghi.
- Again không tự chèn lại vào phiên hiện tại; đến hạn cho lần học sau.
- Ngày đến hạn cần giờ server, không phụ thuộc đồng hồ máy người học.
- Sau reload phải tiếp tục phiên bằng sessionId nếu triển khai API; hiện chưa có.
- Kiểm tra double click, timeout sau commit, retry, hai thiết bị, rating chưa lật, phím tắt khi đang nhập note, dừng khi đang pending và nghĩa rất dài.

