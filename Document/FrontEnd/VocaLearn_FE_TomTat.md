# VocaLearn — Công nghệ FE theo từng màn hình

Ngày đối chiếu: 06/12/2026. Phạm vi: bản web hiện tại, commit nguồn 5e0a88685b251c95f0fe9746a74b1c8d5c49e17a.

Tài liệu này trả lời: **mỗi màn hình dùng công nghệ gì cho từng phần, phần nào tự viết, framework/thư viện nào đang dùng và chưa dùng.** Không yêu cầu cài thêm những thư viện được ghi “chưa dùng”.

## 1. Nền tảng chung của 9 màn hình

| Công nghệ | Loại | Trạng thái | Vai trò thực tế |
|---|---|---|---|
| JavaScript + JSX | Ngôn ngữ/cú pháp UI | Đang dùng | Logic ở .js và component ở .jsx |
| React / React DOM 19.3.1 | Thư viện giao diện | Đang dùng trực tiếp | Render component; useState, useEffect, useRef và createRoot |
| Refine Core 5.0.12 | Framework cho dữ liệu/CRUD/quyền giao diện | Đang dùng trực tiếp | dataProvider; useList, useCreate, useUpdate, useDelete, useInvalidate; CanAccess |
| TanStack Query 5.108.4 | Thư viện query/cache | Dùng gián tiếp qua Refine | Cơ chế query/mutation/cache bên dưới Refine; app không import trực tiếp useQuery |
| Vite 7.3.8 | Công cụ dev/build | Đang dùng | Dev server và build frontend |
| Lucide React 0.468.0 | Thư viện icon SVG | Đang dùng trực tiếp | Icon menu, loa, dấu cộng, bút chì, thùng rác, khiên… |
| CSS Grid/Flexbox/Media Queries | CSS của trình duyệt | Đang dùng, tự viết stylesheet | Layout, màu, responsive và bố cục thẻ |
| HTML dialog/form/input/select/textarea | Thành phần trình duyệt | Đang dùng | Popup và nhập liệu |
| Web Speech API | API trình duyệt | Đang dùng | speechSynthesis đọc từ theo giọng thiết bị |
| LocalStorage | Lưu trữ trình duyệt | Đang dùng | Kho từ, bộ, review, goal, voice và role mô phỏng |
| location.hash + React state | Định tuyến tự viết | Đang dùng | Chuyển giữa #home, #words, #learn… |
| Be Vietnam Pro | Font | Đang dùng | Chữ tiếng Việt/Anh, có font hệ thống dự phòng |

Các phiên bản lấy từ lockfile của project, không phải khuyến nghị phiên bản mới nhất. **React dựng UI; Refine quản lý dữ liệu/CRUD; Vite phục vụ dev/build.** Các card, bảng, tab và biểu đồ được tự viết, không phải giao diện dựng sẵn do Refine tự sinh.

App hiện gọi 3 useList cho words/groups/reviews tại component App, sau đó truyền hoặc dùng dữ liệu cho từng màn hình. Những bảng dưới mô tả phần dữ liệu và component được mỗi màn hình sử dụng; chưa có một file page/query service riêng cho từng route.

## 2. Khung giao diện dùng ở tất cả màn hình

| Thành phần | Đang dùng / cách triển khai | Framework hoặc thư viện chưa dùng cho phần này |
|---|---|---|
| Sidebar, topbar, footer | JSX + CSS Flexbox; menu là button tự viết | Ant Design Layout/Menu, MUI Drawer/AppBar |
| Thanh điều hướng mobile | CSS media queries + React state đóng/mở menu | Không dùng navigation component của một bộ UI |
| Chuyển trang | location.hash, hashchange, state page | React Router, Next.js Router |
| Nút, tag, trạng thái rỗng | Button, IconButton, Tag, Empty tự viết | Ant Design, MUI, shadcn/ui |
| Icon | Component từ lucide-react | Không dùng Font Awesome hoặc Material Icons trong UI |
| Popup | Component Modal bọc HTML dialog, showModal(), backdrop CSS | Ant Design Modal, MUI Dialog, Radix Dialog |
| Toast | JSX + CSS keyframes toastIn; tự đóng bằng setTimeout | React Toastify, Sonner |
| Màu và khoảng cách | Stylesheet CSS thuần | Tailwind CSS, Bootstrap |
| Animation chung | Transition hover/active 0.16s; toast 0.2s; reduced motion | Framer Motion, GSAP, Lottie |

Minh họa thẻ/sách chủ yếu là các div CSS, icon SVG và ký tự trang trí. Chưa có bộ ảnh PNG hoặc animation Lottie được tích hợp vào bản này.

## 3. Màn hình Tổng quan — #home

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Lời chào, ngày, streak | React, JavaScript Date/Intl, Lucide | Tên mẫu; format ngày; tính streak từ reviews | Không có component dashboard/analytics dựng sẵn |
| Hero và tranh thẻ bloom | JSX + CSS transform/gradient | Các thẻ xoay tĩnh, bóng và icon; không phải video hoặc ảnh động | Lottie, GSAP |
| 4 ô thống kê | React + array filter/Set | Tính saved/mastered/due và số từ ôn hôm nay từ dữ liệu cục bộ | Không dùng Statistic/Card của Ant Design hoặc MUI |
| Vòng mục tiêu ngày | CSS conic-gradient | Tô phần trăm bằng gradient, số ở giữa vòng | Không dùng thư viện circular progress |
| Preview từ cần ôn | React map + Refine data đã tải + Lucide | Tối đa 3 từ; mở chi tiết và nghe | Không dùng List component của bộ UI |
| Biểu đồ 7 ngày | Component Activity tự viết; div + CSS height | 7 cột theo count; số trên cột, nhãn ngày dưới | Recharts, Chart.js, ApexCharts, ECharts |
| Bộ từ và từ trong ngày | GroupCard tự viết, CSS, Web Speech API | Bộ hệ thống mẫu; từ trong ngày đang là nội dung tĩnh | Không có recommendation/AI UI engine |

**Hiệu ứng hiện tại:** nút hover/active, toast. Tranh thẻ nghiêng là tĩnh; cột chart chưa có animation mọc cột riêng; chưa có count-up cho số.

**Sau API:** giữ React/CSS hiện tại; lấy summary/activity/due preview từ backend qua provider/query phù hợp. Refine không thay thế việc BE tính thống kê và lịch ôn.

## 4. Màn hình Từ của tôi — #words

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Danh sách từ | React WordCard + Refine useList | Đọc words cục bộ rồi lọc saved=true | Không dùng Refine Ant Design List hoặc MUI Card |
| Search, filter, tab trạng thái | useState + native input/select + array filter | Lọc client, tab/nút tự viết | Ant Design Select/Tabs, React Select |
| Chế độ lưới/danh sách | CSS Grid và class list-view | Đổi class theo state view | Không dùng thư viện data grid |
| Thêm/sửa từ | WordForm tự viết + HTML FormData | required, maxLength, type=url và kiểm tra trùng thủ công | React Hook Form, Formik, Zod, Yup |
| Ghi dữ liệu | Refine useCreate/useUpdate | Gọi local dataProvider; tạo/sửa bản ghi cục bộ | Axios/HTTP API nghiệp vụ chưa có |
| Chi tiết và xác nhận bỏ lưu | Modal + HTML dialog | Popup native; sửa note khi blur; checkbox gắn bộ | Ant Design Modal, Radix Dialog |
| Icon và nghe từ | Lucide + speechSynthesis | Loa, so sánh, bút, thùng rác, liên kết nguồn | Không dùng audio player/TTS SDK bên ngoài |

**Lưu ý triển khai:** nút Bỏ lưu hiện dùng useUpdate để đổi saved=false và gỡ groups; không gọi useDelete để xóa từ hệ thống. Dấu ba chấm mở chi tiết ngay, không mở dropdown menu.

**Sau API:** đổi dataProvider sang HTTP; search/filter/pagination cần query server. Validation native vẫn có thể giữ nhưng BE phải kiểm tra lại; không bắt buộc thêm một thư viện form chỉ để ghép API.

## 5. Màn hình Khám phá — #explore

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Kho từ hệ thống | React + Refine data đã tải | Lọc origin=system, published=true | Không có thư viện recommendation |
| Search/chủ đề | Native input/select + React state | Tìm chuỗi và lọc trong trình duyệt | React Select, component tìm kiếm remote |
| Thẻ từ, lưới/list | WordCard dùng chung + CSS | Hiện nghĩa, IPA, level, từ loại, ví dụ | Không dùng card/list của bộ UI |
| Nút Lưu từ | Refine useUpdate qua hàm saveWord | Đổi saved/state/dueAt trên bản ghi cục bộ | Chưa gọi API POST lưu Meaning |
| Popup và nhập từ riêng | Modal/WordForm tự viết | Tái sử dụng form của kho cá nhân | Formik, React Hook Form, Ant Design Form |
| Callout và nút nghe | Lucide Sparkles/Volume2 + Web Speech API | Trang trí và đọc từ | Không dùng AI SDK hay TTS dịch vụ ngoài |

**Hiệu ứng:** CSS hover/card/toast; không có lật card, typing AI hoặc animation sóng âm.

**Sau API:** tải nội dung Published và saved flags theo current user. Nếu có cá nhân hóa, reason phải do hệ thống thật trả về; icon Sparkles hiện không chứng minh ứng dụng có AI.

## 6. Màn hình Bộ từ vựng — #groups

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Hai tab cá nhân/hệ thống | React state + button/CSS | Đổi scope đang xem | Ant Design Tabs, MUI Tabs |
| Lưới bộ từ | GroupCard tự viết + CSS Grid | Tên, mô tả, số từ, tag và nút ôn | Không dùng thư viện collection/grid UI |
| Hình hai thẻ nghiêng | CSS transform + Lucide BookOpen | Minh họa tĩnh, màu theo bộ | Không dùng PNG động hoặc Lottie |
| Form tạo/sửa bộ | GroupForm + native form/select/dialog | Tên, mô tả, màu; kiểm tra tên trùng thủ công | React Hook Form, Formik, Ant Design Form |
| CRUD bộ | Refine useCreate/useUpdate/useDelete | Local provider; useInvalidate làm mới words sau xóa nhóm | Chưa có HTTP API nghiệp vụ |
| Gắn/gỡ từ | React checkbox trong popup chi tiết từ | Ghi membership cục bộ; không có màn kéo thả | Không dùng drag-and-drop library |

**Hiệu ứng:** nút/toast CSS, các thẻ nghiêng tĩnh; đổi tab chưa có animation chuyển layout.

**Sau API:** lấy counts, groups và memberships từ BE; không ánh xạ groupId sang chủ đề bằng mã seed cố định. Xóa bộ giữ kho từ và ReviewLog.

## 7. Màn hình Học flashcard — #learn

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Chọn phiên học | React state và danh sách từ đã tải | Snapshot danh sách Due/AllSaved/Group | Chưa có study-session SDK/API |
| Mặt từ/mặt nghĩa | JSX đổi theo state flipped | Cùng container đổi nội dung và cỡ chữ | react-card-flip, Framer Motion |
| Thanh tiến độ | Div + CSS width transition 0.4s | Số thẻ đã đánh giá/tổng thẻ | Không dùng progress component của bộ UI |
| Phím Space và 1–4 | useEffect + window keydown | Lật/đánh giá khi focus phù hợp | Không dùng hotkey library |
| Nghe phát âm | speechSynthesis + SpeechSynthesisUtterance | Locale en-GB/en-US, rate=0.82 | Không dùng TTS SDK/Howler cho phần nghe này |
| 4 mức nhớ và lịch ôn | JavaScript tự viết + React state | Again/Hard/Good/Easy và interval mẫu | Không cài thư viện FSRS/SM-2 |
| Ghi review | Refine useUpdate + useCreate | Update word rồi thêm review bằng hai mutation cục bộ | Chưa có transaction/idempotency API |
| Tổng kết phiên | React map/filter + CSS | Đếm rating; biểu tượng hoàn thành tĩnh | Không dùng confetti hoặc Lottie |

**Điểm quan trọng:** hiện chưa có lật 3D. “Lật thẻ” đang là hành vi đổi nội dung bằng React. Chưa có animation bay thẻ hoặc xoay rotateY.

**Sau API:** BE tạo phiên, chọn thẻ, tính lịch và ghi review nguyên tử. FE giữ việc lật mặt, phím tắt, nghe và trình bày kết quả; chỉ sang thẻ khi server xác nhận.

## 8. Màn hình So sánh từ — #compare

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Hai panel đối chiếu | React + CSS Grid | Hai cột desktop, xếp dọc mobile | Không dùng comparison widget dựng sẵn |
| Chọn hai từ | Native select + useState | Danh sách cục bộ, ngăn trùng id | React Select/remote autocomplete |
| Đổi vị trí | React đổi mảng compareIds | Swap nội dung ngay | Framer Motion/layout animation |
| Nghĩa, IPA, ví dụ | JSX và dữ liệu words | Render text có sẵn | Không có dịch tự động/AI SDK |
| Điểm khác biệt/mẹo | Object comparisons trong data.js | Ghi chú biên soạn mẫu theo cặp từ | Không có AI generation/streaming |
| Nghe và lưu | Lucide + Web Speech API + Refine mutation | Nghe từng bên và lưu từ chưa có | Không dùng audio player hoặc form framework riêng |

**Hiệu ứng:** hover/active/toast chung; swap chưa có animation hai panel bay đổi chỗ.

**Sau API:** trả hai Meaning và ComparisonNote được quyền đọc. Chưa có ghi chú thì giữ thông báo thiếu nội dung; không sinh lời giải thích giả ở FE.

## 9. Màn hình Tiến độ học — #insights

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| 4 chỉ số | React + JavaScript filter/Set | Tính lượt, số từ riêng biệt, tỷ lệ và streak | Không dùng analytics dashboard framework |
| Biểu đồ 7 ngày | Activity tự viết + CSS height | 7 cột và nhãn số/ngày | Recharts, Chart.js, ApexCharts, ECharts |
| Thanh phân bố trạng thái | CSS width + transition 0.4s | Chưa học/Đang học/Đã nhớ | Không dùng thư viện progress/chart |
| Lịch sử 8 lượt | React sort/slice/map | Các dòng JSX tự viết | Ant Design Table, TanStack Table |
| Format ngày/giờ | JavaScript Intl.DateTimeFormat | Hiển thị theo Asia/Ho_Chi_Minh | Không dùng date library trong app |
| Nguồn dữ liệu | Refine useList reviews/words | Tổng hợp trong trình duyệt | Chưa gọi API analytics |

**Hiệu ứng:** thanh ngang có transition, chart không có animation mọc cột riêng; số thống kê chưa có count-up.

**Sau API:** BE tổng hợp theo user/timezone/kỳ; FE vẽ số và chart. Không cần thay thư viện chart để nối API. Nếu thay CSS chart bằng thư viện, đó là thay đổi riêng về giao diện.

## 10. Màn hình Cài đặt — #settings

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Mục tiêu và giọng đọc | Native select + React state | Đổi là lưu LocalStorage ngay | Ant Design Form/Select, MUI Select |
| Nghe thử | Web Speech API | Đọc câu mẫu bằng giọng thiết bị | Không dùng dịch vụ TTS ngoài |
| Xuất dữ liệu | JSON.stringify + Blob + URL.createObjectURL | Tạo file tải xuống bằng thẻ a | Không dùng FileSaver.js hoặc export SDK |
| Đổi vai trò mẫu | LocalStorage + state + Refine key/CanAccess | Remount theo role để thử menu | authProvider đăng nhập thật chưa cấu hình |
| Panel thông tin | CSS Grid + Lucide ShieldCheck/CircleHelp | Hai panel desktop, xếp dọc mobile | Không dùng settings/account component dựng sẵn |

**Hiệu ứng:** select theo hành vi trình duyệt; nút/toast CSS. Đổi role chưa có page transition.

**Sau API:** GET/PATCH preferences; /auth/me trả roles/permissions thật. Selector role mô phỏng không được biến thành chức năng tự cấp Admin cho tài khoản.

## 11. Màn hình Quản trị nội dung — #admin

| Phần đang hiển thị | Công nghệ đang dùng | Cách triển khai hiện tại | FW/thư viện chưa dùng cho phần đó |
|---|---|---|---|
| Menu/trang quản trị | Refine CanAccess + accessControlProvider + hàm can tự viết | Kiểm tra role mô phỏng Editor/Admin | Chưa có quyền action/owner tại server |
| Bảng nội dung | HTML table/thead/tbody/tr/td + CSS | 4 cột: từ, nghĩa, trạng thái, thao tác | Ant Design Table, MUI DataGrid, TanStack Table |
| Biên soạn/sửa từ | WordForm/Modal dùng chung + native validation | Form hệ thống, không có note/nhóm cá nhân | Refine Ant Design Form, React Hook Form |
| Tạo/sửa dữ liệu | Refine useCreate/useUpdate | Ghi local provider | Chưa gọi CRUD API .NET |
| Lưu trữ/xuất bản | Refine useUpdate, boolean published | Toggle ngay trong dữ liệu cục bộ | Chưa có workflow engine/phê duyệt |
| Icon và trạng thái | Lucide Pencil/Plus/ShieldCheck, Tag tự viết | Nút biên tập và nhãn trạng thái | Không dùng UI kit quản trị dựng sẵn |

**Hiệu ứng:** nút/tag/toast theo CSS; popup native, chưa có drawer slide hay animation phê duyệt.

**Sau API:** kiểm tra permission từng hành động create/update/archive/publish, RowVersion và audit. Bảng hiện chưa có phân trang/tìm kiếm/sort; cần bổ sung khi dữ liệu tăng. Trang này chưa có giao diện quản lý người dùng/role/permission.

## 12. Framework và thư viện chưa áp dụng trong mã ứng dụng

| Nhóm | Chưa dùng | Giải pháp đang dùng thay cho vai trò đó |
|---|---|---|
| Framework web | Next.js | React SPA + Vite |
| Ngôn ngữ ứng dụng | TypeScript | JavaScript/JSX |
| Router | React Router, Next.js Router | location.hash + React state |
| Bộ UI | Ant Design, MUI, shadcn/ui | Component React + HTML/CSS tự viết |
| CSS framework | Tailwind CSS, Bootstrap | Stylesheet CSS thuần |
| Chart | Recharts, Chart.js, ApexCharts, ECharts | Div và CSS cho các chart đơn giản hiện tại |
| Animation | Framer Motion, GSAP, Lottie | CSS transition/keyframes |
| Form/validation library | React Hook Form, Formik, Zod, Yup | HTML validation + kiểm tra JavaScript |
| Table library | TanStack Table, Ant Design Table, MUI DataGrid | HTML table hoặc list JSX |
| Global state | Redux, Zustand | React state; cache dữ liệu gián tiếp qua Refine/TanStack Query |
| HTTP client nghiệp vụ | Axios | Chưa gọi HTTP API nghiệp vụ; provider đang cục bộ |
| Xuất file | FileSaver.js | Blob + Object URL |
| Auth | Refine authProvider/session JWT thật | Hiện chỉ role mô phỏng; phải triển khai khi ghép API |

“Chưa dùng” nghĩa là chưa áp dụng trong mã giao diện đã đối chiếu; không phải khẳng định một dependency gián tiếp bất kỳ tuyệt đối không tồn tại trong node_modules. **TanStack Query đang dùng qua Refine; TanStack Table chưa dùng** — đây là hai thư viện có vai trò khác nhau.

## 13. Tình trạng khi nối API

- Giữ React, Refine, Vite, Lucide và CSS hiện tại; nối API không bắt buộc thay bằng một UI framework khác.
- Thay local dataProvider bằng HTTP provider; map đúng vocabularyId, meaningId và userVocabularyId.
- Bổ sung authProvider, khôi phục phiên, xử lý token và quyền từ /auth/me.
- BE kiểm tra quyền/owner, tính lịch, tổng hợp thống kê; FE trình bày, giữ state tương tác, loading/error/pending và cập nhật cache.
- API .NET, JWT và SQL Server hiện chưa được kết nối. Các thay đổi nêu trên là việc cần triển khai, chưa phải chức năng đang chạy.

## 14. Nguồn đối chiếu

package.json và package-lock.json xác nhận dependency/phiên bản; src/main.jsx xác nhận component/hooks theo màn hình; src/styles.css xác nhận layout/animation; src/data.js xác nhận provider, lưu trữ và dữ liệu mẫu. Phạm vi đối chiếu là phiên bản nguồn nêu ở đầu tài liệu.
