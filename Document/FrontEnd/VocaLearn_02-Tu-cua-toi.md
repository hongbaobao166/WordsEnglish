# 02 — Màn hình Từ của tôi

> Phạm vi: mô tả đúng giao diện phiên bản 1 đang xuất bản, đối chiếu mã nguồn ngày 06/12/2026. Commit nguồn: `5e0a88685b251c95f0fe9746a74b1c8d5c49e17a`.
>
> **Hiện tại:** React + Refine gọi dataProvider cục bộ, lưu trong trình duyệt. **Sau khi nối API:** các hợp đồng dưới đây là đề xuất để triển khai, chưa phải endpoint đang hoạt động. Backend .NET/JWT/SQL Server chưa có trong bản giao diện này.

**Đường dẫn hiện tại:** `#words`. **Website:** https://vocalearn-study-studio.lephuoctho25011999.chatgpt.site

## 1. Mục tiêu và phạm vi

Mục tiêu: gom, tìm, tổ chức và học từ đã lưu. Đây là kho cá nhân; tên từ hệ thống vẫn được xem nhưng nội dung học/ghi chú thuộc từng người.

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

| Thứ tự / vị trí | Phần đang có | Ý nghĩa | Sau khi nối API |
|---|---|---|---|
| 1. Đầu trang | Tiêu đề Từ của tôi và mô tả; nút Thêm từ mới ở bên phải | Một lối vào duy nhất để nhập từ | Form tạo từ riêng qua endpoint nghiệp vụ |
| 2. Thanh công cụ dưới tiêu đề | Ô tìm kiếm dài bên trái; chọn chủ đề; chọn bộ cá nhân; nút lưới/danh sách bên phải | Thu hẹp kho theo nhu cầu | search/topicId/groupId/page được gửi query; viewMode vẫn là state FE |
| 3. Dòng tab | Tất cả / Chưa học / Đang học / Đã nhớ; mỗi tab có số | Xem tiến độ theo trạng thái | Các số là tổng theo trạng thái từ server, không phải số trên trang hiện tại |
| 4. Dòng tóm tắt | Số từ khớp và tên bộ nếu đang lọc; nút Học các từ này bên phải | Cho biết phạm vi học hiện tại | total theo filter; tạo session bằng filter đã được server kiểm tra |
| 5. Vùng chính | Lưới thẻ từ, hoặc hàng danh sách | Nội dung kho để tra và chọn học | data là các mục UserVocabulary của current user |
| 6. Trong mỗi thẻ, hàng đầu | Badge trình độ trái; từ loại và nút nghe phải | Metadata nhanh | level, partOfSpeech, audioUrl/word/voice |
| 7. Thân thẻ | Từ lớn bấm được, IPA, nghĩa, ví dụ | Phần nhận diện và học | word, ipa, meaningText, example theo Meaning đã lưu |
| 8. Chân thẻ | Badge trạng thái trái; So sánh và dấu ba chấm phải | Tác vụ phụ và tiến độ | learningState và quyền thao tác trên saved record |
| 9. Lớp nổi giữa màn hình | Popup thêm/sửa/chi tiết/xác nhận bỏ lưu | Hoàn thành tác vụ trong cùng màn | Dữ liệu chi tiết và lỗi theo field từ API |

Bản hiện tại tải toàn bộ words và lọc client. Có 3 trạng thái kỹ thuật: saved→Chưa học, learning→Đang học, mastered→Đã nhớ. Sau backend nên map enum New/Learning/Mastered vào nhãn FE, không lưu chuỗi tiếng Việt làm khóa.

## 4. Icon: hình dạng, vị trí, ý nghĩa

| Icon | Hình dạng / vị trí | Ý nghĩa và hành động |
|---|---|---|
| Plus | Dấu cộng, trái Thêm từ mới | Mở form tạo từ cá nhân |
| Search | Kính lúp, đầu ô tìm | Tìm theo từ hoặc nghĩa; hiện không phải nút gọi từ điển ngoài |
| X | Dấu nhân ở cuối ô tìm / góc phải popup | Xóa nội dung tìm / đóng popup |
| ChevronDown | Nét góc xuống trong select | Mở lựa chọn chủ đề, nhóm, từ loại hoặc trình độ |
| Grid2X2 / List | Bốn ô / ba hàng, cuối toolbar | Chọn cách trình bày, không thay dữ liệu kho |
| Copy | Hai thẻ chồng ở Học các từ này | Bắt đầu ôn danh sách đang lọc |
| Volume2 | Loa có sóng, góc phải thẻ/chi tiết | Nghe từ, độc lập việc ghi nhận lượt học |
| ArrowLeftRight | Hai mũi tên ngược hướng, chân thẻ | Chuyển từ này vào cặp so sánh |
| MoreHorizontal | Ba chấm ngang, chân thẻ | Hiện **mở popup chi tiết ngay**, không mở một menu dropdown nhiều mục |
| Pencil | Bút chì trong popup chi tiết | Sửa từ riêng hoặc chỉ sửa ghi chú của từ hệ thống |
| Trash2 | Thùng rác ở Bỏ lưu | Bỏ liên kết kho cá nhân; không xóa từ hệ thống |
| ExternalLink | Ô vuông có mũi tên ra ngoài, cạnh nguồn | Mở URL tham khảo tab mới |
| Check | Dấu kiểm ở nút lưu form | Gửi dữ liệu; chưa đồng nghĩa server đã lưu trước khi có response |
| BookOpen | Quyển sách ở trạng thái rỗng | Kho trống hoặc không có kết quả, kèm lời hướng dẫn |

## 5. Các popup và nội dung từng phần

### 5.1 Thêm hoặc sửa từ riêng

Form đặt giữa màn hình, rộng tối đa khoảng 610px, cuộn dọc khi cần; nền trang tối và mờ. Thứ tự:

| Thứ tự | Trường / điều khiển | Vị trí và mô tả | Dữ liệu/validation |
|---|---|---|---|
| 1 | Nguồn từ vựng | Dòng đầu; hai nút Tự nhập / Tìm bên ngoài | SourceType=Custom/External; không tự crawl URL |
| 2 | Từ/cụm từ + IPA | Hai cột cạnh nhau | word bắt buộc ≤100; ipa ≤150 |
| 3 | Từ loại + Trình độ | Hai select cạnh nhau | noun/verb/adjective/adverb/phrase; A1–C2 |
| 4 | Nghĩa tiếng Việt | Hàng rộng | Bắt buộc ≤500, một nghĩa trên thẻ hiện tại |
| 5 | Ví dụ tiếng Anh | Hàng rộng | ≤600 |
| 6 | Dịch ví dụ | Ngay dưới ví dụ | ≤600 |
| 7 | Chủ đề | Input tự nhập | ≤80; toolbar hiện chỉ có 4 chủ đề cố định |
| 8 | Đường dẫn nguồn | Chỉ hiện khi chọn Tìm bên ngoài | URL http/https, ≤1000 |
| 9 | Ghi chú cá nhân | Textarea | ≤1000 |
| 10 | Thêm vào bộ của bạn | Nhóm checkbox, chọn nhiều | Chỉ bộ cá nhân; sau API kiểm tra cùng owner |
| 11 | Nút Để sau / Thêm vào kho hoặc Lưu thay đổi | Góc dưới phải | Disable khi đang gửi, giữ form nếu API lỗi |

Lỗi trùng hiện kiểm tra word+meaning với từ đã lưu, không phân biệt hoa thường. Native required chưa đủ chặn chuỗi chỉ có khoảng trắng; cần thêm validation FE/BE khi tích hợp.

### 5.2 Chi tiết từ

Trên cùng: từ và loa; dưới đó IPA, tag từ loại và tag nguồn System/External/Custom. Tiếp theo là nghĩa, khối ví dụ + dịch, liên kết nguồn nếu có. Phần cuối có ghi chú cá nhân và checkbox bộ.

Ghi chú hiện lưu khi blur (rời ô); checkbox đổi là lưu ngay. Cuối popup: Sửa ghi chú/Sửa từ và Bỏ lưu. Sau API cần hiển thị trạng thái Đang lưu/Đã lưu/Lỗi thay vì chỉ dựa thao tác blur; quản lý request cũ/mới để không ghi đè ghi chú.

### 5.3 Bỏ lưu

Mở hộp xác nhận ở giữa. Hiện tên từ, giải thích gỡ khỏi kho và bộ cá nhân nhưng giữ lịch sử. Nút Giữ lại và Xác nhận đặt cuối hộp; chưa xác nhận thì không đổi kho.

## 6. API và dữ liệu hiển thị sau tích hợp

| Endpoint đề xuất | Mục đích | Dữ liệu |
|---|---|---|
| GET /api/v1/me/vocabularies | Danh sách và tìm/lọc | search, state, topicId, groupId, page, pageSize → data,total,stateCounts |
| GET /api/v1/me/vocabularies/{savedId} | Popup chi tiết | Nội dung từ/nghĩa, note, source, groups, rowVersion, allowedActions |
| POST /api/v1/me/custom-vocabularies | Từ tự nhập/bên ngoài | word + meaning + metadata + groupIds; server tạo từ riêng và liên kết kho nguyên tử |
| PATCH /api/v1/me/custom-vocabularies/{vocabularyId} | Sửa nội dung từ riêng | Whitelist trường, owner và version |
| PATCH /api/v1/me/vocabularies/{savedId} | Ghi chú cá nhân | note,rowVersion; không gửi lại toàn bộ từ hệ thống |
| DELETE /api/v1/me/vocabularies/{savedId} | Bỏ lưu | Giữ lịch sử, xử lý liên kết nhóm |
| GET /api/v1/me/groups | Danh sách checkbox/filter | id,name,scope và owner ngầm từ token |
| POST/DELETE /api/v1/me/groups/{groupId}/words[/savedId] | Gắn/gỡ bộ | savedId cùng owner; không PUT lại toàn bộ nhóm nếu có request đồng thời |
| POST /api/v1/study-sessions | Học danh sách lọc | Server nhận filter/mode, không tin mọi ID FE tự gửi |

```json
{
  "data": [{
    "id":"saved-1",
    "vocabularyId":"vocab-1",
    "meaningId":"meaning-1",
    "word":"borrow",
    "ipa":"/ˈbɒr.əʊ/",
    "partOfSpeech":"verb",
    "level":"A2",
    "meaning":"mượn",
    "example":"Can I borrow your book?",
    "translation":"Tôi có thể mượn sách của bạn không?",
    "source":{"type":"System","url":null},
    "state":"Learning",
    "note":"Nhận từ người khác",
    "groups":[{"id":"group-1","name":"Từng chút mỗi ngày"}],
    "dueAtUtc":"2026-12-06T03:00:00Z",
    "rowVersion":"AAAAAAAAB9E="
  }],
  "total":128,
  "stateCounts":{"all":128,"new":29,"learning":63,"mastered":36},
  "page":1,
  "pageSize":20
}
```

**Quan trọng về ID:** prototype dùng w.id cho cả thẻ từ và lưu kho. Sau API, nút bỏ lưu/sửa note phải dùng savedId; sửa nội dung dùng vocabularyId/meaningId đúng endpoint. Không tái sử dụng một id cho ba entity.

## 7. FE/BE, responsive, loading và lỗi

FE giữ search/view/modal, map enum sang nhãn, render dữ liệu. Sau API tìm kiếm nên debounce và hủy request cũ; phân trang/sort/filter thực hiện trên server. BE kiểm tra quyền, current user, trùng Meaning và ownership nhóm.

Desktop lưới 3 cột, khoảng ≤1050px 2 cột, ≤600px 1 cột. Dạng list chuyển thành các hàng theo cột trên desktop, xếp gọn lại trên mobile. Popup không thoát khỏi chiều cao viewport.

Hiện có dòng Đang tải kho từ và Empty, nhưng chưa có phân trang hay lỗi API theo panel. Bổ sung lỗi giữ filter và nút thử lại; đừng đổi API lỗi thành “kho trống”. Sau save/unsave cập nhật counts, groups, dashboard, due badge. Không optimistic remove nếu chưa có cách rollback.

## 8. Animation thực tế và ý nghĩa

Nút đổi nền/bóng khi hover 0.16s, active dịch xuống 1px. Thẻ đổi viền/bóng khi hover; không có hiệu ứng bay liên tục. Popup dùng dialog native + backdrop blur, không có animation trượt từ cạnh màn hình. Toast vào trong 0.2s và tự đóng 3.5s. Đổi tab/lưới là React render và CSS đổi bố cục; không có animation chuyển layout bằng Framer Motion. Reduced motion đã tắt transition/animation.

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

- Một nghĩa đã lưu chỉ có một UserVocabulary; server bảo đảm khi nhiều request đồng thời.
- Nhóm mới có tên tùy ý; chủ đề tùy ý hiện chưa tự xuất hiện trong filter chủ đề cố định, cần nối taxonomy từ API hoặc cho filter động.
- Từ hệ thống không cho learner sửa nghĩa; note và bộ thuộc cá nhân.
- Ghi chú blur thất bại phải giữ nội dung và có retry.
- Kiểm tra save/unsave, tên dài, thiếu IPA/ví dụ, trùng nghĩa, lỗi URL, hai thiết bị sửa cùng note, group của người khác.

