# VocaLearn — Đặc tả Backend đầy đủ

**Ngày:** 06/12/2026 · **Bản thiết kế:** 1.0 · **Đầu vào:** 9 màn hình VocaLearn và tài liệu công nghệ FE đã thống nhất.

> Đây là đặc tả để triển khai BE, chưa phải kết quả một backend đã được lập trình hoặc kiểm thử. Website hiện chạy React + Refine với dữ liệu cục bộ. Các công nghệ BE bên dưới là stack được chọn cho việc triển khai; không mô tả chúng là package đã cài trong website.

## Mục lục và số lượng

- 1–4: phạm vi, stack BE, Onion/Clean, HTTP/transaction.
- 5: từ điển đầy đủ 29 bảng, khóa/FK/index/null/default/vòng đời.
- 6–7: Identity, JWT 15 phút, refresh/session, role–resource–action.
- 8: 28 controller, 118 endpoint, mỗi endpoint có input/flow/response/error/transaction.
- 9–10: thuật toán ôn/thống kê/gợi ý, DTO/JSON, nối Refine.
- 11–14: vận hành, kiểm thử, triển khai và nguồn chính thức.

Danh sách controller để tra nhanh:

| STT | Controller | Phạm vi route (đều dưới /api/v1) | Số endpoint |
|---|---|---|---|
| 1 | AuthController | /auth | 10 |
| 2 | AccountController | /me | 5 |
| 3 | PreferencesController | /me/preferences | 2 |
| 4 | DashboardController | /me/dashboard | 1 |
| 5 | TopicsController | /topics | 1 |
| 6 | VocabulariesController | /vocabularies | 3 |
| 7 | SavedVocabulariesController | /me/vocabularies | 6 |
| 8 | CustomVocabulariesController | /me/custom-vocabularies | 8 |
| 9 | PersonalGroupsController | /me/groups | 8 |
| 10 | SystemGroupsController | /system-groups | 2 |
| 11 | StudySessionsController | /study-sessions | 6 |
| 12 | ReviewsController | /me/reviews | 1 |
| 13 | AnalyticsController | /me/analytics | 2 |
| 14 | RecommendationsController | /recommendations và /me/recommendation-feedback | 4 |
| 15 | ComparisonsController | /comparisons | 1 |
| 16 | DataExportController | /me/export | 1 |
| 17 | AdminTopicsController | /admin/topics | 6 |
| 18 | AdminVocabulariesController | /admin/vocabularies | 7 |
| 19 | AdminMeaningsController | /admin/vocabularies/{vocabularyId}/meanings | 4 |
| 20 | AdminPronunciationsController | /admin/vocabularies/{vocabularyId}/pronunciations | 3 |
| 21 | AdminSystemGroupsController | /admin/system-groups | 9 |
| 22 | AdminComparisonNotesController | /admin/comparison-notes | 7 |
| 23 | AdminDailyWordsController | /admin/daily-words | 5 |
| 24 | AdminUsersController | /admin/users | 5 |
| 25 | AdminRolesController | /admin/roles | 7 |
| 26 | AdminPermissionsController | /admin/permissions | 1 |
| 27 | AdminAuditLogsController | /admin/audit-logs | 1 |
| 28 | HealthController | /health | 2 |

Hai endpoint Health là API vận hành; các API quản trị mở rộng không đồng nghĩa FE hiện đã có màn hình tương ứng.



## 1. Phạm vi và các quyết định nền tảng

### 1.1 Phạm vi chức năng

Lưu nghĩa từ hệ thống hoặc do người dùng nhập; ghi nguồn ngoài; kho và ghi chú riêng; nhóm cá nhân/nhóm hệ thống; phát âm; flashcard và lịch ôn; so sánh từ; tổng quan/thống kê/gợi ý; cài đặt; xuất dữ liệu; biên tập nội dung; xác thực và quản lý quyền.

| Màn hình FE | Chức năng BE tương ứng | Controller chính |
|---|---|---|
| Tổng quan | Số đã lưu/đã nhớ/đến hạn, mục tiêu ngày, streak, hoạt động 7 ngày, preview, từ trong ngày | DashboardController |
| Từ của tôi | Danh sách/lọc/chi tiết, lưu/bỏ lưu, note, tạo/sửa từ riêng | SavedVocabulariesController, CustomVocabulariesController |
| Khám phá | Nội dung Published, topic, trạng thái đã lưu, lưu nghĩa | VocabulariesController, TopicsController, RecommendationsController |
| Bộ từ vựng | CRUD nhóm cá nhân, membership, đọc bộ hệ thống | PersonalGroupsController, SystemGroupsController |
| Học flashcard | Tạo/tiếp tục/dừng/kết thúc phiên, ghi review, tính lịch | StudySessionsController |
| So sánh từ | Hai nghĩa được phép đọc và ghi chú khác biệt | ComparisonsController |
| Tiến độ học | Summary, hoạt động theo ngày, phân bố, lịch sử review | AnalyticsController, ReviewsController |
| Cài đặt | Goal, voice, profile/quyền, export | PreferencesController, AuthController, DataExportController |
| Quản trị nội dung | CRUD nội dung hệ thống, archive/publish | Các controller Admin về từ/nghĩa/phiên âm/nhóm/chủ đề/ghi chú/từ ngày |

Các endpoint tài khoản, phân quyền và audit là chức năng BE cần có hoặc phần mở rộng quản trị đã phân tích; FE hiện chưa có đủ các trang quản lý chúng. Tài liệu ghi rõ các endpoint hỗ trợ đó, không khẳng định 9 màn hình đã có nút tương ứng.

### 1.2 Quyết định thống nhất

1. Đơn vị học là **một Meaning**, không phải toàn bộ Vocabulary. Một từ nhiều nghĩa có thể có nhiều lịch học.
2. Ba ID khác nhau: VocabularyId = từ gốc; MeaningId = nghĩa; UserVocabularyId = mục người dùng đã lưu. API không hoán đổi chúng.
3. Một người lưu một Meaning một lần: unique(UserId, MeaningId), kể cả khi mục đã bỏ lưu và được khôi phục.
4. Scope quyết định quyền riêng tư. Trạng thái xuất bản không được biến từ riêng thành từ chung.
5. Group dùng chung mô hình có Scope; hai bảng liên kết tách bộ hệ thống và bộ cá nhân để kiểm soát ownership.
6. Xóa bộ chỉ archive/bỏ liên kết, giữ kho và ReviewLog. Bỏ lưu không xóa từ hệ thống.
7. Controller mỏng → MediatR → Handler → repository/query service → EF Core → SQL Server. Mapping không thay thế domain rule.
8. Một SQL Server, một database VocaLearn, hai schema identity và app, một ApplicationDbContext hạ tầng kế thừa IdentityDbContext. Quyết định này giữ transaction nguyên tử giữa tài khoản/preferences và các nghiệp vụ trong một database.
9. Lưu sự kiện UTC; tổng hợp ngày theo IANA timezone của tài khoản, mặc định Asia/Ho_Chi_Minh.
10. Access token JWT 15 phút. Role có trong payload theo yêu cầu, nhưng FE lấy /auth/me để hiển thị quyền hiện hành; API tự kiểm tra permission + owner.
11. MVP dùng thuật toán ôn minh bạch, không tuyên bố là FSRS/SM-2 đầy đủ hoặc AI cá nhân hóa.
12. Nghe hiện do Web Speech API ở FE. BE cung cấp từ/IPA và metadata audio nếu có; không bắt buộc có dịch vụ TTS hoặc MinIO mới hoạt động.

### 1.3 Phân loại phạm vi triển khai

| Nhóm | Nội dung |
|---|---|
| Cốt lõi phục vụ 9 màn hình | Auth, preferences, dashboard, catalog, saved/custom words, groups, study/review, comparison, analytics, recommendations, export và quản trị từ |
| Hoàn thiện quản trị/nội dung | Chủ đề, nghĩa/phiên âm, bộ hệ thống, ComparisonNote, DailyWord; người dùng/role/permission/audit |
| Chưa chọn cho MVP | AI sinh nghĩa, scraping URL, import CSV/JSON, chia sẻ bộ cá nhân, reminder push, offline sync, microservices |

## 2. Công nghệ và thư viện BE

### 2.1 Stack được chọn

| Thành phần | Công nghệ/package | Đặt ở đâu | Vai trò / giới hạn |
|---|---|---|---|
| Runtime/web | .NET 10 LTS, ASP.NET Core Web API | WebApi | HTTP controllers, middleware, DI và host |
| Ngôn ngữ | C# theo SDK .NET 10 | Toàn solution | Domain, use case, infrastructure |
| Kiến trúc | Onion/Clean, modular monolith | Solution | Tách dependency và trách nhiệm; không cần nhiều service triển khai |
| CQRS/mediator | MediatR | Application + đăng ký DI | Command/query/handler, pipeline behaviors; in-process, không phải message broker |
| Mapping | AutoMapper, bọc IObjectMapper nếu cần | Application mapping profiles | Entity/query projection → DTO; không map tùy ý các trường owner/lịch/quyền |
| Validation | FluentValidation + DependencyInjectionExtensions | Application | ValidateAsync trong ValidationBehavior; không lệ thuộc auto-validation MVC cũ |
| ORM | EF Core 10, Microsoft.EntityFrameworkCore.SqlServer | Infrastructure | Mapping, LINQ, transaction, concurrency |
| Migration | Microsoft.EntityFrameworkCore.Design, dotnet-ef tương thích | Infrastructure/CI | Sinh và áp schema có kiểm soát |
| CSDL | SQL Server, bản được EF provider hỗ trợ và môi trường cấp phép | Hạ tầng | Business + Identity trong cùng database; chốt edition khi triển khai |
| Identity | Microsoft.AspNetCore.Identity.EntityFrameworkCore | Infrastructure.Identity | User/role, password hasher, lockout và token xác nhận/reset |
| JWT validation | Microsoft.AspNetCore.Authentication.JwtBearer | WebApi | Kiểm tra token, claims, issuer/audience/lifetime/signature |
| Ký token | Microsoft.IdentityModel.Tokens / System.IdentityModel.Tokens.Jwt tương thích | Infrastructure.Identity | Access token RS256, khóa riêng phía server |
| JSON | System.Text.Json | WebApi/Infrastructure | Serialization có sẵn trong stack ASP.NET Core, cấu hình enum/date nhất quán |
| API contract | Microsoft.AspNetCore.OpenApi | WebApi | OpenAPI của các controller; UI tài liệu chỉ bật dev/nội bộ nếu chọn |
| Lỗi HTTP | ProblemDetails + IExceptionHandler | WebApi | Chuẩn hóa validation/domain/concurrency errors |
| Giờ hệ thống | TimeProvider + TimeZoneInfo | Application qua abstraction | Kiểm thử lịch ôn/ngày; không dùng đồng hồ FE làm nguồn quyết định |
| HTTP ngoài | IHttpClientFactory | Infrastructure | Chỉ dùng khi thực sự tích hợp nhà cung cấp audio/từ điển |
| Email tài khoản | IEmailSender adapter, MailKit nếu chọn SMTP | Infrastructure | Xác minh email/reset password; không cần endpoint gửi email tùy ý |
| Gửi email tin cậy | Transactional outbox + BackgroundService | Application/Infrastructure | Ghi yêu cầu email cùng transaction rồi gửi/retry; không cần RabbitMQ |
| Log/health/rate limit | ILogger, ASP.NET Core health checks/rate limiting | WebApi | Quan sát vận hành; log không chứa token/mật khẩu/note riêng |
| Test | xUnit, ASP.NET Core integration testing, SQL Server test database/container | Tests | Test domain, API, transaction, ownership, concurrency trên SQL thật |

Chưa có backend repo để xác nhận package đã cài. .NET/EF/Identity/JwtBearer chọn cùng major 10 và pin patch tương thích tại lúc triển khai. MediatR/AutoMapper/FluentValidation phải chốt phiên bản bằng restore/build thực tế; không ghi một số version giả là đã thử.

Tài liệu chính thức hiện có hướng dẫn license cho AutoMapper và MediatR. Với hai thư viện theo yêu cầu này, kiểm tra điều kiện áp dụng và cấu hình key hợp lệ theo phiên bản/đơn vị sử dụng; không coi việc tắt cảnh báo log là cấp phép. Key lấy từ secret store/env, không hardcode. Đây là điểm triển khai package, không phải yêu cầu thay stack.

### 2.2 Công nghệ không bắt buộc/chưa sử dụng trong thiết kế MVP

| Công nghệ | Trạng thái | Khi nào mới cân nhắc |
|---|---|---|
| Redis | Chưa cần | Có số đo cần cache phân tán; phải chốt độ trễ thu hồi quyền |
| RabbitMQ/MassTransit | Chưa chọn | Có workload giao tiếp nhiều service; email tài khoản dùng outbox worker đơn giản |
| Hangfire/Quartz | Chưa chọn | Cần dashboard/retry/scheduler nghiệp vụ nhiều job; không cần chỉ để tính DueAt |
| MinIO/S3 | Tùy chọn giai đoạn audio/upload | Chỉ khi lưu file có giấy phép; không cần cho speechSynthesis |
| Dapper | Chưa chọn | Query có số đo và EF LINQ không đáp ứng; không thêm mặc định |
| Casbin | Chưa chọn | Policy phức tạp hơn mô hình permission + ownership hiện tại |
| Elasticsearch/vector DB | Chưa chọn | Search ngữ nghĩa/dữ liệu lớn có yêu cầu đo được |
| Kubernetes/microservices | Chưa cần cho MVP | Theo hạ tầng tổ chức và tải; không phải điều kiện để Web API chạy |

## 3. Kiến trúc Onion/Clean và cấu trúc solution

```mermaid
flowchart TD
  W["WebApi: controllers, middleware, DI"] --> A["Application: use cases, interfaces"]
  W --> I["Infrastructure: EF, Identity, email"]
  I --> A
  A --> D["Domain: entities, invariants"]
  I --> D
```

### 3.1 Trách nhiệm từng layer

| Layer | Bao gồm | Không đặt ở đây |
|---|---|---|
| Domain | Vocabulary/Meaning/UserVocabulary/Group/StudySession; enum; điều kiện trạng thái | IdentityUser, JWT, Controller, SQL connection |
| Application | Commands/queries/handlers, DTO, validators, interfaces, scheduler, permission contracts | Concrete DbContext, SMTP client, HttpContext trực tiếp |
| Infrastructure | EF configurations/migrations, repository/query implementation, Identity/token/email/outbox | Logic giao diện và việc tin OwnerId từ client |
| WebApi | Route/model binding, authentication/authorization, exception mapping, OpenAPI, host/DI | Tính lịch ôn, ghép câu SQL tùy ý, sửa entity trực tiếp trong controller |
| Tests | Domain/application/API/integration tests có giá trị | Các assertion chỉ sao chép implementation |

Identity có thể nằm trong thư mục hoặc project Infrastructure.Identity riêng nhưng vẫn là vòng ngoài. Domain chỉ giữ UserId dạng Guid; quan hệ với identity.Users cấu hình ở Infrastructure.

### 3.2 Cấu trúc thư mục đề xuất

```text
src/
  VocaLearn.Domain/
    Entities/  Enums/  Rules/  Events/  Exceptions/
  VocaLearn.Application/
    Auth/ Account/ Preferences/ Dashboard/
    Catalog/ SavedVocabulary/ CustomVocabulary/ Groups/
    Study/ Reviews/ Analytics/ Recommendations/ Comparisons/ Export/
    Administration/
    Common/Interfaces/ Behaviors/ Mapping/ Models/
  VocaLearn.Infrastructure/
    Persistence/ApplicationDbContext.cs
    Persistence/Configurations/ Migrations/ Repositories/ Queries/
    Identity/ Tokens/ Authorization/ Email/ Outbox/ Time/
  VocaLearn.WebApi/
    Controllers/ Controllers/Admin/
    Authorization/ Middleware/ ExceptionHandling/ Configuration/
tests/
  VocaLearn.Domain.Tests/
  VocaLearn.Application.Tests/
  VocaLearn.IntegrationTests/
```

Mỗi feature dùng Commands/<UseCase>/{Command,Handler,Validator} và Queries/<UseCase>/{Query,Handler,Dto}. Đây là cấu trúc đề xuất, chưa phải các file đã sinh.

### 3.3 Các interface chính

| Interface | Vai trò |
|---|---|
| ICurrentUser | UserId, sessionId, claims cần thiết đã xác thực; không lấy từ body |
| IUnitOfWork | SaveChanges/transaction; cùng DbContext với repository ghi |
| IVocabularyRepository, ISavedVocabularyRepository, IGroupRepository, IStudySessionRepository | Đọc/ghi aggregate theo use case |
| ICatalogQueryService, IAnalyticsQueryService, IDashboardQueryService | SQL projection/paging/aggregate; không buộc tải cả entity graph |
| IPermissionService | Permission hiện hành và điều kiện quyền |
| ITokenService, IIdentityService, IAuthSessionService | Phát/refresh/thu hồi token và tác vụ Identity |
| IStudyScheduler | Tính NextState/NextDue/interval theo AlgorithmVersion |
| IObjectMapper | Abstraction mapping nếu cần thay mapper |
| IEmailSender, IOutboxProcessor | Gửi email theo outbox |
| IDateTimeService hoặc TimeProvider abstraction | Nguồn giờ UTC kiểm thử được |

Không vừa dùng generic repository bọc toàn bộ DbContext vừa dùng DbContext trực tiếp lẫn lộn trong cùng handler. Query dùng AsNoTracking/projection, lọc owner trên SQL, không trả IQueryable ra Controller/FE.

## 4. Luồng xử lý chung, HTTP và transaction

### 4.1 Pipeline runtime

```mermaid
flowchart TD
  FE["React + Refine"] --> HTTP["HTTPS /api/v1"]
  HTTP --> AU["JWT, session/version, permission"]
  AU --> C["Controller và model binding"]
  C --> M["MediatR: logging, validation, transaction"]
  M --> H["Handler: owner, trạng thái, nghiệp vụ"]
  H --> DB["Repository/query + EF Core"]
  DB --> SQL[("SQL Server")]
  H --> OUT["Map DTO hoặc ProblemDetails"]
```

Middleware auth chạy trước controller. Permission ở endpoint/behavior chỉ kiểm tra quyền hành động; handler/query vẫn kiểm tra bản ghi và Owner. Kiểm tra đăng nhập không thay thế kiểm tra quyền.

Behavior: Logging an toàn → Validation async → Transaction chỉ cho command được đánh dấu → Handler. Query không mở write transaction mặc định. Mapping DTO có thể dùng projection trong query. Không mass-map UserId/OwnerId/role/status học/audit fields từ body.

### 4.2 Quy ước HTTP

- Base: /api/v1; JSON camelCase; GUID dạng chuỗi chuẩn; enum trả tên ổn định; sự kiện ISO 8601 UTC có Z; ngày lịch YYYY-MM-DD đi kèm timezone.
- List: {data,total,page,pageSize}; page bắt đầu 1, pageSize 1–100 (mặc định 20). Sort/filter chỉ các trường được whitelist, thứ tự có tie-break bằng Id.
- Create: 201 + Location; đọc/cập nhật/idempotent save: 200; xóa/thu hồi idempotent: 204. Một số auth trả 202 để không tiết lộ email tồn tại.
- 400 input/validation; 401 token/session/version không hợp lệ; 403 thiếu permission; 404 không có/không tiết lộ tài nguyên riêng; 409 domain conflict hoặc review concurrency; 412 If-Match cũ; 422 không có thẻ hợp lệ; 428 thiếu precondition khi yêu cầu; 429 rate limit.
- Chi tiết mutable DTO trả rowVersion Base64 và ETag. PATCH/DELETE/publish/restore của một aggregate cần If-Match; EF concurrency conflict của các endpoint này map 412. SubmitReview dùng rowVersion trong body và trả 409 khi xung đột. Không nhầm rowVersion với thời gian sửa.
- Profile/role/user Identity dùng ConcurrencyStamp làm opaque concurrencyToken/ETag, không phải SQL RowVersion. Nested Meaning/Pronunciation write dùng ETag của Vocabulary root; response trả rootRowVersion mới.
- Header Idempotency-Key bắt buộc cho CreatePersonalVocabulary/CreateStudySession và các create business có khả năng retry tạo trùng. Các lệnh save/membership dùng natural unique key. Review dùng ClientReviewId riêng và giữ lịch sử idempotency không phụ thuộc TTL bảng chung.
- Không nhận userId/ownerId từ client cho /me. Endpoint Admin có target user trong route vẫn cần policy riêng.

Ví dụ lỗi:

```json
{
  "type":"https://vocalearn.example/problems/review-conflict",
  "title":"Dữ liệu học đã thay đổi",
  "status":409,
  "code":"review_conflict",
  "detail":"Tải lại trạng thái trước khi đánh giá tiếp.",
  "traceId":"request-correlation-id",
  "errors":{},
  "currentRowVersion":"AAAAAAAAB9I="
}
```

URL type ở ví dụ là hợp đồng dự kiến, không phải website đang được triển khai. Không trả stack trace, SQL, connection string, token hoặc hash mật khẩu.

### 4.3 Transaction và replay

| Use case | Dữ liệu phải commit cùng nhau |
|---|---|
| Register | User, Learner role, preferences, email outbox |
| Tạo từ riêng | Vocabulary, Meaning, Pronunciation nếu có, UserVocabulary, memberships, idempotency receipt |
| Lưu nghĩa vào nhóm | Upsert/restore UserVocabulary + memberships hợp lệ |
| SubmitReview | ReviewLog + lịch UserVocabulary + SessionItem + tiến độ phiên |
| Rotation | Consume token cũ + tạo refresh token mới + trạng thái session |
| Thay quyền | Role/membership/permission mapping + tăng PermissionVersion user liên quan + audit |
| Nội dung quản trị | Entity/children + version/snapshot cần thiết + audit |

Một SaveChanges là nguyên tử; use case có nhiều SaveChanges/UserManager operations phải có transaction chung. Execution strategy retry phải bao toàn transaction phù hợp EF provider; không bọc retry mù quanh SMTP hoặc tự gửi email trong transaction. Audit bắt buộc của thay quyền/nội dung đi cùng transaction, outbox được gửi sau commit.

Nếu trùng Idempotency-Key trong 24 giờ: cùng normalized payload trả receipt cũ, khác payload trả 409. Không dùng idempotency storage chung để lưu response có access/refresh token. Sau TTL 24 giờ không cam kết replay key cũ; FE không tự gửi lại mutation cũ vô hạn.

### 4.4 Quy tắc validation chung

Trim và gộp khoảng trắng theo trường; chuẩn hóa lemma bằng Unicode normalization + case invariant nhưng giữ display gốc, không bỏ dấu hoặc tự gộp mọi từ đồng âm. Độ dài: lemma 100; IPA 150; nghĩa 500; ví dụ/dịch 600; note 1000; group name 80/description 250; URL 2048. Body/query dùng allowlist; không dùng AutoMapper bind toàn entity.

Hai nghĩa cùng lemma được phép. Dedupe “đã lưu” bằng MeaningId; tạo hai nghĩa riêng cùng text có thể là thao tác nghiệp vụ khác, không áp unique lemma toàn hệ thống. Từ riêng mới phải được FE chọn nghĩa đang có nếu phù hợp; backend trả duplicate candidates thay vì tự gộp âm thầm.

Các endpoint phía dưới kế thừa toàn bộ quy ước này. Phần flow của từng API tập trung vào nghiệp vụ riêng, không lặp lại toàn bộ middleware cho mỗi dòng.

## 5. Cơ sở dữ liệu: quy ước, quan hệ và mô tả đầy đủ

### 5.1 Quy ước vật lý

- Database VocaLearn; schema identity và app. Bỏ tiền tố AspNet bằng EF ToTable theo tên bên dưới; vẫn giữ UserManager/RoleManager và cấu trúc Identity chuẩn.
- Khóa nghiệp vụ dùng uniqueidentifier. Identity claim dùng int IDENTITY. Default giờ UTC do server/TimeProvider, SQL default có thể dùng TODATETIMEOFFSET(SYSUTCDATETIME(), '+00:00').
- String dùng nvarchar, enum lưu tinyint và map tên ổn định ra JSON. Enum value đã phát hành không đổi số bằng cách đổi thứ tự code.
- NOT NULL là bắt buộc vật lý; một số cột Identity nullable theo framework nhưng validator local account vẫn bắt buộc email/password.
- Các dòng có dấu “/” và “×2/×3” trong từ điển là nhiều cột độc lập cùng nhóm, không phải một cột lưu chuỗi ghép. Users/Groups/Meanings trong mô tả FK viết gọn lần lượt identity.Users/app.VocabularyGroups/app.VocabularyMeanings; enum CHECK được hiện thực bằng giá trị số ở mục 5.4.
- Tất cả FK mặc định NO ACTION/Restrict để tránh multiple cascade paths và mất lịch sử. Application thực hiện archive/xóa link rõ ràng trong transaction. Không hard delete tài khoản/từ đang có tham chiếu.
- RowVersion là SQL Server rowversion, không phải datetime. Các audit FK nullable cho seed/system. EF model phải khai báo đủ alternate keys/composite FKs.
- Có **29 bảng nghiệp vụ/Identity** trong thiết kế này. __EFMigrationsHistory là bảng kỹ thuật EF tạo thêm, không tính vào danh mục nghiệp vụ.

### 5.2 Danh mục bảng

| Bảng | Ý nghĩa |
|---|---|
| identity.Users | ApplicationUser : IdentityUser<Guid>, thông tin đăng nhập và trạng thái bảo mật. |
| identity.Roles | ApplicationRole : IdentityRole<Guid> và metadata role. |
| identity.UserRoles | Gán nhiều role cho một user. |
| identity.UserClaims | Claims chuẩn của Identity, không dùng thay bảng RolePermissions. |
| identity.RoleClaims | Claims chuẩn gắn với role, giữ cấu trúc Identity. |
| identity.UserLogins | External login mapping chuẩn Identity, giữ sẵn dù MVP dùng local account. |
| identity.UserTokens | Kho token theo cơ chế Identity tiêu chuẩn, không thay bảng refresh token tự thiết kế. |
| identity.Permissions | Danh mục resource–action do ứng dụng định nghĩa và seed. |
| identity.RolePermissions | Mapping role và permission. |
| identity.AuthSessions | Phiên đăng nhập/family refresh; cho phép thu hồi theo phiên. |
| identity.RefreshTokens | Chỉ lưu hash token ngẫu nhiên, quản lý rotation. |
| app.UserPreferences | Tùy chọn học, một bản ghi/tài khoản. |
| app.Topics | Chủ đề hệ thống để filter và biên tập. |
| app.Vocabularies | Từ/cụm từ gốc và scope nội dung. |
| app.VocabularyMeanings | Một nghĩa/từ loại, là đơn vị lưu và ôn. |
| app.VocabularyPronunciations | IPA theo accent; audio là metadata tùy chọn. |
| app.UserVocabularies | Kho và lịch học riêng của người dùng. |
| app.VocabularyGroups | Một mô hình nhóm với hai scope và policy rõ. |
| app.SystemGroupWords | Liên kết bộ hệ thống tới các nghĩa. |
| app.PersonalGroupWords | Liên kết bộ riêng với mục đã lưu của đúng owner. |
| app.StudySessions | Phiên học, có thể tiếp tục qua nhiều lần tải trang. |
| app.StudySessionItems | Danh sách thẻ chốt và snapshot nội dung của phiên. |
| app.ReviewLogs | Sự kiện đánh giá append-only và kết quả lịch đã tính. |
| app.ComparisonNotes | Ghi chú đối chiếu do biên tập, giải thích gắn theo MeaningId. |
| app.RecommendationFeedback | Ẩn gợi ý theo người dùng, không sửa kho chung. |
| app.DailyWords | Nội dung từ trong ngày do biên tập. |
| app.AuditLogs | Dấu vết quản trị/bảo mật, không phải lịch sử review. |
| app.IdempotencyRecords | Receipt cho các lệnh tạo business có thể retry. |
| app.OutboxMessages | Yêu cầu gửi email tài khoản sau transaction. |

### 5.3 Từ điển dữ liệu theo bảng

#### 5.3.1 identity.Users

ApplicationUser : IdentityUser<Guid>, thông tin đăng nhập và trạng thái bảo mật.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID tài khoản |
| UserName / NormalizedUserName | nvarchar(256) / nvarchar(256) | NULL / NULL | Hai cột chuẩn Identity; username nội bộ dùng email chuẩn hóa theo policy |
| Email / NormalizedEmail | nvarchar(256) / nvarchar(256) | NULL / NULL | Hai cột; tài khoản local bắt buộc có email qua validator |
| EmailConfirmed | bit | NOT NULL | Mặc định false, login cần xác minh trong thiết kế này |
| PasswordHash | nvarchar(max) | NULL | Hash qua Identity; local account phải có, không bao giờ trả FE |
| SecurityStamp / ConcurrencyStamp | nvarchar(max) / nvarchar(max) | NULL / NULL | Hai cột chuẩn Identity: đổi bảo mật và concurrency của Identity |
| PhoneNumber | nvarchar(max) | NULL | Trường chuẩn, chưa mở workflow số điện thoại |
| PhoneNumberConfirmed / TwoFactorEnabled / LockoutEnabled | bit × 3 | NOT NULL | Ba cột chuẩn; MFA chưa có workflow trong MVP, không cho admin sửa tùy ý |
| LockoutEnd | datetimeoffset(3) | NULL | Thời điểm hết lockout |
| AccessFailedCount | int | NOT NULL | Số lần sai theo Identity |
| DisplayName | nvarchar(100) | NOT NULL | Tên hiện trên FE; không dùng UserName làm tên công khai |
| IsActive | bit | NOT NULL | false chặn login/refresh và token đang dùng |
| SecurityVersion / PermissionVersion | bigint × 2 | NOT NULL | Hai cột, mặc định 1; thu hồi bảo mật và làm mới quyền |
| CreatedAtUtc / UpdatedAtUtc | datetimeoffset(3) × 2 | NOT NULL / NULL | Hai cột audit tài khoản |

**Ràng buộc/index/xóa:** Unique NormalizedUserName lọc NOT NULL; cấu hình thêm unique NormalizedEmail lọc NOT NULL vì sản phẩm yêu cầu email duy nhất (không giả định index Email mặc định đã unique). Dùng ConcurrencyStamp cho cập nhật Identity; SecurityVersion/PermissionVersion >0. Không hard delete user có lịch sử.

#### 5.3.2 identity.Roles

ApplicationRole : IdentityRole<Guid> và metadata role.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID role |
| Name / NormalizedName | nvarchar(256) × 2 | NULL / NULL | Tên role và bản chuẩn hóa |
| ConcurrencyStamp | nvarchar(max) | NULL | Concurrency chuẩn Identity |
| Description | nvarchar(500) | NULL | Mô tả role |
| IsSystem | bit | NOT NULL | Role seed Learner/Editor/Admin không được xóa/đổi mã tùy ý |

**Ràng buộc/index/xóa:** Unique NormalizedName lọc NOT NULL; không dùng tên role làm permission wildcard.

#### 5.3.3 identity.UserRoles

Gán nhiều role cho một user.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| UserId | uniqueidentifier | PK, FK Users | Thành phần khóa kép |
| RoleId | uniqueidentifier | PK, FK Roles | Thành phần khóa kép |

**Ràng buộc/index/xóa:** PK(UserId,RoleId); thêm index(RoleId,UserId). Thay membership phải tăng PermissionVersion và ghi audit.

#### 5.3.4 identity.UserClaims

Claims chuẩn của Identity, không dùng thay bảng RolePermissions.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | int IDENTITY | PK | ID claim |
| UserId | uniqueidentifier | NOT NULL, FK Users | Chủ claim |
| ClaimType / ClaimValue | nvarchar(max) × 2 | NULL / NULL | Hai cột chuẩn |

**Ràng buộc/index/xóa:** Index UserId. MVP không cho FE tự ghi claims đặc quyền.

#### 5.3.5 identity.RoleClaims

Claims chuẩn gắn với role, giữ cấu trúc Identity.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | int IDENTITY | PK | ID claim |
| RoleId | uniqueidentifier | NOT NULL, FK Roles | Role liên quan |
| ClaimType / ClaimValue | nvarchar(max) × 2 | NULL / NULL | Hai cột chuẩn |

**Ràng buộc/index/xóa:** Index RoleId. Nguồn permission chính vẫn là Permissions/RolePermissions để tránh hai nguồn sự thật.

#### 5.3.6 identity.UserLogins

External login mapping chuẩn Identity, giữ sẵn dù MVP dùng local account.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| LoginProvider / ProviderKey | nvarchar(128) × 2 | PK kép | Hai cột khóa provider và subject |
| ProviderDisplayName | nvarchar(max) | NULL | Tên provider |
| UserId | uniqueidentifier | NOT NULL, FK Users | Tài khoản được nối |

**Ràng buộc/index/xóa:** PK(LoginProvider,ProviderKey); index UserId. Không có endpoint social login trong MVP.

#### 5.3.7 identity.UserTokens

Kho token theo cơ chế Identity tiêu chuẩn, không thay bảng refresh token tự thiết kế.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| UserId | uniqueidentifier | PK, FK Users | Chủ token |
| LoginProvider / Name | nvarchar(128) × 2 | PK kép với UserId | Hai cột định danh token |
| Value | nvarchar(max) | NULL | Giá trị theo token store Identity; không log/không trả danh sách công khai |

**Ràng buộc/index/xóa:** PK(UserId,LoginProvider,Name). Access JWT không được lưu vào đây theo thiết kế này.

#### 5.3.8 identity.Permissions

Danh mục resource–action do ứng dụng định nghĩa và seed.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID permission |
| Resource | nvarchar(64) | NOT NULL | Ví dụ PersonalGroup, SystemVocabulary |
| Action | nvarchar(40) | NOT NULL | read/create/update/delete/publish/... |
| Description | nvarchar(500) | NULL | Giải thích cho trang quản trị |
| IsActive | bit | NOT NULL | Khóa permission nếu không còn dùng |

**Ràng buộc/index/xóa:** Unique(Resource,Action). Mã permission được version cùng code; Admin phân quyền bằng mapping, không tạo tùy ý một action mà server không hiểu.

#### 5.3.9 identity.RolePermissions

Mapping role và permission.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| RoleId | uniqueidentifier | PK, FK Roles | Role nhận quyền |
| PermissionId | uniqueidentifier | PK, FK Permissions | Quyền được cấp |
| GrantedAtUtc | datetimeoffset(3) | NOT NULL | Giờ gán |
| GrantedByUserId | uniqueidentifier | NULL, FK Users | Admin hoặc seed |

**Ràng buộc/index/xóa:** PK(RoleId,PermissionId); index PermissionId. Thay mapping tăng PermissionVersion của tất cả user mang role đó trong cùng transaction.

#### 5.3.10 identity.AuthSessions

Phiên đăng nhập/family refresh; cho phép thu hồi theo phiên.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | sid trong JWT, cũng là family ID |
| UserId | uniqueidentifier | NOT NULL, FK Users | Chủ phiên |
| CreatedAtUtc / ExpiresAtUtc | datetimeoffset(3) × 2 | NOT NULL / NOT NULL | Hạn tuyệt đối mặc định đề xuất 7 ngày |
| RevokedAtUtc | datetimeoffset(3) | NULL | Có giá trị thì mọi access/refresh của phiên bị từ chối |
| RevocationReason | nvarchar(64) | NULL | Logout, PasswordChanged, ReuseDetected, AdminDisabled... |
| ClientLabel | nvarchar(200) | NULL | Nhãn hiển thị phiên nếu có; không tin là định danh thiết bị an toàn |
| RowVersion | rowversion | NOT NULL | Concurrency khi rotate/revoke |

**Ràng buộc/index/xóa:** Index(UserId,RevokedAtUtc,ExpiresAtUtc); ExpiresAtUtc>CreatedAtUtc. API kiểm tra trạng thái phiên khi xác thực access token, vì thiết kế chọn thu hồi ngay.

#### 5.3.11 identity.RefreshTokens

Chỉ lưu hash token ngẫu nhiên, quản lý rotation.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID bản ghi refresh |
| SessionId | uniqueidentifier | NOT NULL, FK AuthSessions | Family/phiên sở hữu |
| TokenHash | binary(32) | NOT NULL | SHA-256 của token entropy cao; token gốc chỉ gửi cookie |
| ParentTokenId | uniqueidentifier | NULL, FK RefreshTokens | Token bị thay thế trước đó |
| ReplacedByTokenId | uniqueidentifier | NULL, FK RefreshTokens | Token mới thay bản ghi này |
| CreatedAtUtc / ExpiresAtUtc | datetimeoffset(3) × 2 | NOT NULL / NOT NULL | Hạn không vượt hạn AuthSession |
| ConsumedAtUtc / RevokedAtUtc | datetimeoffset(3) × 2 | NULL / NULL | Hai cột: đã rotate / đã thu hồi |
| RevocationReason | nvarchar(64) | NULL | Lý do thu hồi |
| RowVersion | rowversion | NOT NULL | Chặn consume đồng thời |

**Ràng buộc/index/xóa:** Unique TokenHash; unique ParentTokenId lọc NOT NULL để một token chỉ có một nhánh kế tiếp; index SessionId. Expires>Created. Parent/ReplacedBy phải cùng session, kiểm tra handler. Không lưu raw token hoặc access token.

#### 5.3.12 app.UserPreferences

Tùy chọn học, một bản ghi/tài khoản.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| UserId | uniqueidentifier | PK, FK Users | Quan hệ 1–1 |
| DailyGoal | int | NOT NULL | Mặc định 10; CHECK 1..100, FE hiện cho 5/10/15/20/30 |
| PreferredVoiceLocale | nvarchar(16) | NOT NULL | Mặc định en-GB; whitelist en-GB/en-US cho MVP |
| TimeZone | nvarchar(64) | NOT NULL | IANA ID, mặc định Asia/Ho_Chi_Minh |
| LearningLanguage | nvarchar(10) | NOT NULL | Mặc định en |
| RowVersion | rowversion | NOT NULL | Concurrency cài đặt |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần đổi gần nhất |

**Ràng buộc/index/xóa:** Tạo cùng tài khoản trong transaction. GET preferences không tự ghi giá trị mặc định đè dữ liệu đang có.

#### 5.3.13 app.Topics

Chủ đề hệ thống để filter và biên tập.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID chủ đề |
| Code | nvarchar(50) | NOT NULL | Mã ổn định: daily-life, travel... |
| Name / NormalizedName | nvarchar(80) × 2 | NOT NULL / NOT NULL | Tên và chuẩn hóa |
| Description | nvarchar(250) | NULL | Mô tả |
| IsArchived | bit | NOT NULL | Ẩn chủ đề khỏi lựa chọn mới |
| SortOrder | int | NOT NULL | Thứ tự hiển thị |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Giờ tạo UTC, server gán |
| CreatedByUserId | uniqueidentifier | NULL | FK identity.Users; null cho thao tác hệ thống/anonymous |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần sửa gần nhất UTC |
| UpdatedByUserId | uniqueidentifier | NULL | FK identity.Users; không nhận từ body |
| RowVersion | rowversion | NOT NULL | EF concurrency token; trả Base64/ETag |

**Ràng buộc/index/xóa:** Unique Code; unique NormalizedName cho chủ đề chưa archive. Archive không cascade xóa từ; từ còn hiển thị label lịch sử.

#### 5.3.14 app.Vocabularies

Từ/cụm từ gốc và scope nội dung.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | VocabularyId, không phải ID mục đã lưu |
| Lemma / NormalizedLemma | nvarchar(100) × 2 | NOT NULL / NOT NULL | Từ hiển thị và bản tìm kiếm |
| Language | nvarchar(10) | NOT NULL | Mặc định en |
| Scope | tinyint | NOT NULL | 1=System,2=Personal |
| OwnerUserId | uniqueidentifier | NULL, FK Users | Bắt buộc khi Personal; System phải null |
| Status | tinyint | NOT NULL | System: Draft/Published/Archived; Personal: Active/Archived |
| TopicId | uniqueidentifier | NULL, FK Topics | Một chủ đề hệ thống nếu có |
| CustomTopicLabel | nvarchar(80) | NULL | Chỉ cho từ riêng khi chủ đề tự nhập không thuộc taxonomy |
| SourceType | tinyint | NOT NULL | Manual/External/Provider/SystemEditorial |
| SourceUrl | nvarchar(2048) | NULL | Liên kết nguồn http/https; MVP không tự fetch URL |
| SourceLicense | nvarchar(500) | NULL | Metadata nguồn/license nếu có |
| EditorialPriority | tinyint | NOT NULL | 0..100, mặc định 50; chỉ biên tập System dùng để xếp gợi ý |
| PublishedAtUtc / ArchivedAtUtc | datetimeoffset(3) × 2 | NULL / NULL | Mốc xuất bản/ẩn |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Giờ tạo UTC, server gán |
| CreatedByUserId | uniqueidentifier | NULL | FK identity.Users; null cho thao tác hệ thống/anonymous |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần sửa gần nhất UTC |
| UpdatedByUserId | uniqueidentifier | NULL | FK identity.Users; không nhận từ body |
| RowVersion | rowversion | NOT NULL | EF concurrency token; trả Base64/ETag |

**Ràng buộc/index/xóa:** CHECK scope/owner/status khớp; không có đồng thời TopicId và CustomTopicLabel. Không unique lemma toàn hệ thống. Index(Language,NormalizedLemma,Scope,Status), index(OwnerUserId,Status).

#### 5.3.15 app.VocabularyMeanings

Một nghĩa/từ loại, là đơn vị lưu và ôn.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | MeaningId |
| VocabularyId | uniqueidentifier | NOT NULL, FK Vocabularies | Từ gốc |
| PartOfSpeech | tinyint | NOT NULL | Noun/Verb/Adjective/Adverb/Phrase |
| MeaningLanguage | nvarchar(10) | NOT NULL | Mặc định vi |
| MeaningText | nvarchar(500) | NOT NULL | Nghĩa để học |
| NormalizedMeaning | nvarchar(500) | NOT NULL | Tìm ứng viên trùng, không đặt unique khóa quá dài |
| Level | tinyint | NOT NULL | A1/A2/B1/B2/C1/C2 |
| Example / ExampleTranslation | nvarchar(600) × 2 | NULL / NULL | Hai cột, một ví dụ chính trong MVP |
| SortOrder | int | NOT NULL | Thứ tự nghĩa trong chi tiết |
| ContentVersion | int | NOT NULL | >=1, tăng khi sửa nội dung |
| IsArchived / ArchivedAtUtc | bit / datetimeoffset(3) | NOT NULL / NULL | Ẩn một nghĩa |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Giờ tạo UTC, server gán |
| CreatedByUserId | uniqueidentifier | NULL | FK identity.Users; null cho thao tác hệ thống/anonymous |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần sửa gần nhất UTC |
| UpdatedByUserId | uniqueidentifier | NULL | FK identity.Users; không nhận từ body |
| RowVersion | rowversion | NOT NULL | EF concurrency token; trả Base64/ETag |

**Ràng buộc/index/xóa:** Index(VocabularyId,IsArchived,SortOrder). Scope/owner kế thừa Vocabulary. Sửa nghĩa Published cần cả update+publish; thay nghĩa bản chất nên tạo Meaning mới, không ghi đè lịch học của nghĩa khác.

#### 5.3.16 app.VocabularyPronunciations

IPA theo accent; audio là metadata tùy chọn.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID phiên âm |
| VocabularyId | uniqueidentifier | NOT NULL, FK Vocabularies | Từ liên quan |
| Accent | nvarchar(16) | NOT NULL | en, en-GB, en-US theo whitelist MVP |
| Ipa | nvarchar(150) | NULL | IPA của accent |
| AudioUrl | nvarchar(2048) | NULL | URL ổn định từ nguồn đã được duyệt; không lưu URL signed sắp hết hạn |
| AudioProvider / AudioLicense | nvarchar(64) / nvarchar(500) | NULL / NULL | Hai cột metadata provider và license |
| IsPrimary / IsArchived | bit × 2 | NOT NULL / NOT NULL | Phiên âm mặc định / ẩn |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Giờ tạo UTC, server gán |
| CreatedByUserId | uniqueidentifier | NULL | FK identity.Users; null cho thao tác hệ thống/anonymous |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần sửa gần nhất UTC |
| UpdatedByUserId | uniqueidentifier | NULL | FK identity.Users; không nhận từ body |
| RowVersion | rowversion | NOT NULL | EF concurrency token; trả Base64/ETag |

**Ràng buộc/index/xóa:** CHECK có Ipa hoặc AudioUrl. Unique(VocabularyId,Accent) khi chưa archive; unique VocabularyId khi IsPrimary=1 và chưa archive. Không có record vẫn dùng speechSynthesis từ word. GET audio private phải authorize, không biến URL public thành đường lộ từ riêng.

#### 5.3.17 app.UserVocabularies

Kho và lịch học riêng của người dùng.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | UserVocabularyId/savedId |
| UserId | uniqueidentifier | NOT NULL, FK Users | Chủ kho |
| MeaningId | uniqueidentifier | NOT NULL, FK VocabularyMeanings | Nghĩa đã lưu |
| Note | nvarchar(1000) | NULL | Ghi chú cá nhân |
| State | tinyint | NOT NULL | New/Learning/Mastered |
| SavedAtUtc / RestoredAtUtc / RemovedAtUtc | datetimeoffset(3) × 3 | NOT NULL / NULL / NULL | Ba cột: lần đầu lưu / khôi phục / bỏ lưu |
| DueAtUtc | datetimeoffset(3) | NOT NULL | Lịch kế tiếp, server tính |
| IntervalDays | int | NOT NULL | 0..180, từ mới khởi tạo 1 |
| ConsecutiveRecall | int | NOT NULL | Chuỗi Good/Easy, >=0 |
| ReviewCount / LapseCount | bigint × 2 | NOT NULL / NOT NULL | Tổng lượt và Again; không xóa lịch sử khi reset lịch |
| LastReviewedAtUtc | datetimeoffset(3) | NULL | Lần review thành công gần nhất |
| AlgorithmVersion | nvarchar(24) | NOT NULL | Ví dụ mvp-1 |
| ContentVersionAtSave | int | NOT NULL | Phiên bản nghĩa khi lưu/snapshot |
| ContentSnapshotJson | nvarchar(max) | NOT NULL | Snapshot word/meaning/example/IPA để đọc khi nội dung bị archive |
| RowVersion | rowversion | NOT NULL | Concurrency cả note/lịch |

**Ràng buộc/index/xóa:** Unique(UserId,MeaningId) không lọc RemovedAt; alternate unique(Id,UserId) cho FK membership/session. Index(UserId,RemovedAtUtc,DueAtUtc), index(UserId,State,RemovedAtUtc); ISJSON snapshot=1. CanStudy được tính từ RemovedAt và trạng thái nội dung, không tin FE.

#### 5.3.18 app.VocabularyGroups

Một mô hình nhóm với hai scope và policy rõ.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | GroupId |
| Scope | tinyint | NOT NULL | System/Personal |
| OwnerUserId | uniqueidentifier | NULL, FK Users | Personal bắt buộc có; System null |
| Name / NormalizedName | nvarchar(80) × 2 | NOT NULL / NOT NULL | Tên và chuẩn hóa |
| Description | nvarchar(250) | NULL | Mô tả |
| Color | nvarchar(12) | NOT NULL | purple/green/orange/blue |
| Status | tinyint | NOT NULL | System Draft/Published/Archived; Personal Active/Archived |
| PublishedAtUtc / ArchivedAtUtc | datetimeoffset(3) × 2 | NULL / NULL | Mốc trạng thái |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Giờ tạo UTC, server gán |
| CreatedByUserId | uniqueidentifier | NULL | FK identity.Users; null cho thao tác hệ thống/anonymous |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần sửa gần nhất UTC |
| UpdatedByUserId | uniqueidentifier | NULL | FK identity.Users; không nhận từ body |
| RowVersion | rowversion | NOT NULL | EF concurrency token; trả Base64/ETag |

**Ràng buộc/index/xóa:** CHECK scope/owner/status; unique(OwnerUserId,NormalizedName) cho Personal chưa archive, unique NormalizedName cho System chưa archive. Alternate unique(Id,Scope) phục vụ FK scope không nullable. OwnerUserId nullable không dùng làm alternate key tracking của EF. Scope/owner là bất biến sau tạo; mỗi thay membership phải tăng version root.

#### 5.3.19 app.SystemGroupWords

Liên kết bộ hệ thống tới các nghĩa.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| GroupId | uniqueidentifier | PK, FK Groups | Khóa kép |
| MeaningId | uniqueidentifier | PK, FK Meanings | Khóa kép |
| GroupScope | tinyint | NOT NULL | Luôn 1=System |
| Position | int | NOT NULL | Thứ tự hiển thị |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Mốc thêm |

**Ràng buộc/index/xóa:** PK(GroupId,MeaningId), index MeaningId; CHECK GroupScope=System; composite FK(GroupId,GroupScope)->VocabularyGroups(Id,Scope). Handler chỉ nhận Meaning System hợp lệ; publish bộ yêu cầu nghĩa được phép xuất bản.

#### 5.3.20 app.PersonalGroupWords

Liên kết bộ riêng với mục đã lưu của đúng owner.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| GroupId | uniqueidentifier | PK | Khóa kép |
| UserVocabularyId | uniqueidentifier | PK | Khóa kép |
| GroupScope | tinyint | NOT NULL | Luôn 2=Personal, dùng composite FK scope |
| UserId | uniqueidentifier | NOT NULL | Owner dùng cho composite FKs |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Mốc thêm |

**Ràng buộc/index/xóa:** PK(GroupId,UserVocabularyId); CHECK GroupScope=Personal; FK(GroupId,GroupScope)->VocabularyGroups(Id,Scope); FK(UserVocabularyId,UserId)->UserVocabularies(Id,UserId); index UserVocabularyId. SQL giữ đúng scope nhóm và owner của từ; handler phải kiểm tra OwnerUserId của nhóm=UserId trong cùng transaction. Không dùng nullable OwnerUserId làm alternate key EF.

#### 5.3.21 app.StudySessions

Phiên học, có thể tiếp tục qua nhiều lần tải trang.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | SessionId |
| UserId | uniqueidentifier | NOT NULL, FK Users | Chủ phiên |
| Mode | tinyint | NOT NULL | Due/AllSaved/Group/Selected |
| GroupId | uniqueidentifier | NULL, FK Groups | Giữ liên kết nếu tạo từ bộ, không cascade |
| Status | tinyint | NOT NULL | Active/Completed/Abandoned/Expired |
| StartedAtUtc / ExpiresAtUtc | datetimeoffset(3) × 2 | NOT NULL / NOT NULL | Hạn phiên đề xuất 24 giờ |
| CompletedAtUtc / AbandonedAtUtc | datetimeoffset(3) × 2 | NULL / NULL | Hai mốc kết thúc |
| TotalCount / ReviewedCount / SkippedCount | int × 3 | NOT NULL | Ba cột counter, cập nhật nguyên tử |
| AlgorithmVersion | nvarchar(24) | NOT NULL | Chốt thuật toán tại lúc tạo |
| SelectionJson | nvarchar(max) | NULL | Snapshot mode/filter, không dùng làm SQL trực tiếp |
| RowVersion | rowversion | NOT NULL | Concurrency trạng thái phiên |

**Ràng buộc/index/xóa:** Alternate unique(Id,UserId); index(UserId,Status,StartedAtUtc). CHECK total 1..50, reviewed+skipped<=total, counters>=0, Expires>Started.

#### 5.3.22 app.StudySessionItems

Danh sách thẻ chốt và snapshot nội dung của phiên.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | SessionItemId |
| SessionId / UserId / UserVocabularyId | uniqueidentifier × 3 | NOT NULL | Ba cột dùng composite FK bảo đảm cùng owner |
| MeaningId | uniqueidentifier | NOT NULL, FK Meanings | Nghĩa tại thời điểm chốt |
| Position | int | NOT NULL | Thứ tự 1..TotalCount |
| Status | tinyint | NOT NULL | Pending/Reviewed/Skipped |
| ContentVersion | int | NOT NULL | Phiên bản nội dung được học |
| ContentSnapshotJson | nvarchar(max) | NOT NULL | Word/IPA/nghĩa/ví dụ không đổi giữa phiên |
| SkipReason | nvarchar(64) | NULL | ContentArchived, RemovedFromLibrary, UserSkipped... |
| ResolvedAtUtc | datetimeoffset(3) | NULL | Review hoặc skip thành công |

**Ràng buộc/index/xóa:** FK(SessionId,UserId)->StudySessions(Id,UserId); FK(UserVocabularyId,UserId)->UserVocabularies(Id,UserId). Unique(SessionId,UserVocabularyId), unique(SessionId,Position); alternate unique(Id,UserId,SessionId,UserVocabularyId) cho log. ISJSON=1.

#### 5.3.23 app.ReviewLogs

Sự kiện đánh giá append-only và kết quả lịch đã tính.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ReviewId |
| UserId / SessionId / SessionItemId / UserVocabularyId | uniqueidentifier × 4 | NOT NULL | Bốn cột xác định cùng owner và item |
| ClientReviewId | uniqueidentifier | NOT NULL | Idempotency key ổn định do FE tạo |
| RequestHash | binary(32) | NOT NULL | Hash payload chuẩn hóa để phát hiện cùng key khác rating/item |
| Rating | tinyint | NOT NULL | Again/Hard/Good/Easy |
| ReviewedAtUtc | datetimeoffset(3) | NOT NULL | Giờ máy chủ |
| PreviousState / NextState | tinyint × 2 | NOT NULL | Trước và sau |
| PreviousIntervalDays / NextIntervalDays | int × 2 | NOT NULL | Trước và sau |
| PreviousDueAtUtc / NextDueAtUtc | datetimeoffset(3) × 2 | NOT NULL | Trước và sau |
| PreviousConsecutiveRecall / NextConsecutiveRecall | int × 2 | NOT NULL | Chuỗi nhớ trước và sau |
| AlgorithmVersion | nvarchar(24) | NOT NULL | Giải thích kết quả đã tính |
| ContentSnapshotJson | nvarchar(max) | NOT NULL | Nội dung đã thấy, độc lập việc sửa/ẩn từ sau đó |

**Ràng buộc/index/xóa:** Unique(UserId,ClientReviewId), unique SessionItemId (một review/item trong MVP). Composite FK tới StudySessionItems theo cả bốn ID. Index(UserId,ReviewedAtUtc) INCLUDE Rating,UserVocabularyId; ISJSON=1. Không có API sửa/xóa log thông thường.

#### 5.3.24 app.ComparisonNotes

Ghi chú đối chiếu do biên tập, giải thích gắn theo MeaningId.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID note |
| LeftMeaningId / RightMeaningId | uniqueidentifier × 2 | NOT NULL, FK Meanings | Hai nghĩa khác nhau |
| PairMinId / PairMaxId | uniqueidentifier computed persisted × 2 | Computed | CASE so sánh GUID theo SQL Server, không trộn Guid.CompareTo của C# |
| Title | nvarchar(200) | NOT NULL | Tiêu đề |
| LeftExplanation / RightExplanation | nvarchar(1000) × 2 | NOT NULL / NOT NULL | Giải thích ứng với ID, không mặc định vị trí FE sau swap |
| Pattern / Tip / Limitation | nvarchar(1000) × 3 | NULL / NULL / NULL | Cấu trúc, mẹo, giới hạn |
| Status | tinyint | NOT NULL | Draft/Published/Archived |
| PublishedAtUtc | datetimeoffset(3) | NULL | Lần xuất bản |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Giờ tạo UTC, server gán |
| CreatedByUserId | uniqueidentifier | NULL | FK identity.Users; null cho thao tác hệ thống/anonymous |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần sửa gần nhất UTC |
| UpdatedByUserId | uniqueidentifier | NULL | FK identity.Users; không nhận từ body |
| RowVersion | rowversion | NOT NULL | EF concurrency token; trả Base64/ETag |

**Ràng buộc/index/xóa:** CHECK Left!=Right; unique(PairMinId,PairMaxId) chống cặp đảo trùng. CASE computed dùng cùng thứ tự SQL ở cả hai cột; query OR hai hướng vẫn đúng. Publish yêu cầu nội dung nguồn được phép công khai.

#### 5.3.25 app.RecommendationFeedback

Ẩn gợi ý theo người dùng, không sửa kho chung.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| UserId | uniqueidentifier | PK, FK Users | Chủ feedback |
| MeaningId | uniqueidentifier | PK, FK Meanings | Nghĩa bị ẩn |
| HiddenUntilUtc | datetimeoffset(3) | NOT NULL | Có thể chọn khoảng giới hạn; không dùng sentinel vô hạn tùy tiện |
| Reason | nvarchar(200) | NULL | Phản hồi ngắn |
| UpdatedAtUtc | datetimeoffset(3) | NOT NULL | Lần đổi |
| RowVersion | rowversion | NOT NULL | Concurrency |

**Ràng buộc/index/xóa:** PK(UserId,MeaningId); index(UserId,HiddenUntilUtc). Xóa feedback làm ứng viên có thể được gợi ý lại nếu đủ điều kiện.

#### 5.3.26 app.DailyWords

Nội dung từ trong ngày do biên tập.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID lịch biên tập |
| Language | nvarchar(10) | NOT NULL | Mặc định en |
| LocalDate | date | NOT NULL | Ngày lịch người học để chọn nội dung |
| MeaningId | uniqueidentifier | NOT NULL, FK Meanings | Nghĩa hệ thống |
| Caption | nvarchar(250) | NULL | Lời dẫn tùy chọn |
| IsEnabled | bit | NOT NULL | Cho phép hiển thị |
| CreatedAtUtc | datetimeoffset(3) | NOT NULL | Giờ tạo UTC, server gán |
| CreatedByUserId | uniqueidentifier | NULL | FK identity.Users; null cho thao tác hệ thống/anonymous |
| UpdatedAtUtc | datetimeoffset(3) | NULL | Lần sửa gần nhất UTC |
| UpdatedByUserId | uniqueidentifier | NULL | FK identity.Users; không nhận từ body |
| RowVersion | rowversion | NOT NULL | EF concurrency token; trả Base64/ETag |

**Ràng buộc/index/xóa:** Unique(Language,LocalDate). GET dashboard dùng local date theo timezone user; chỉ trả Meaning còn Published. Không có lịch hợp lệ thì dùng fallback biên tập được mô tả hoặc null, không giả dữ liệu cá nhân hóa.

#### 5.3.27 app.AuditLogs

Dấu vết quản trị/bảo mật, không phải lịch sử review.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID audit |
| ActorUserId | uniqueidentifier | NULL, FK Users | Actor hoặc hệ thống |
| Action / Resource | nvarchar(64) × 2 | NOT NULL / NOT NULL | Mã nghiệp vụ |
| ResourceId | nvarchar(128) | NULL | ID mục bị tác động |
| AtUtc | datetimeoffset(3) | NOT NULL | Giờ sự kiện |
| TraceId | nvarchar(64) | NOT NULL | Liên kết request |
| Outcome | nvarchar(32) | NOT NULL | Succeeded/Denied/... |
| ChangesJson | nvarchar(max) | NULL | Whitelist field được ghi; không token/password/note riêng |

**Ràng buộc/index/xóa:** Index(AtUtc), (ActorUserId,AtUtc), (Resource,ResourceId,AtUtc); ISJSON khi không null. Append-only; log denied ở channel vận hành có thể ngoài transaction thất bại, audit thành công đặc quyền phải cùng transaction.

#### 5.3.28 app.IdempotencyRecords

Receipt cho các lệnh tạo business có thể retry.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID receipt |
| UserId | uniqueidentifier | NOT NULL, FK Users | Phạm vi tài khoản |
| Operation | nvarchar(100) | NOT NULL | Tên use case + phạm vi resource |
| IdempotencyKey | nvarchar(100) | NOT NULL | Key từ header |
| RequestHash | binary(32) | NOT NULL | Hash payload đã chuẩn hóa |
| Status | tinyint | NOT NULL | Pending/Completed |
| ResponseStatus | smallint | NULL | 201/200... |
| ResourceId | uniqueidentifier | NULL | Aggregate được tạo |
| ResponseJson | nvarchar(max) | NULL | Snapshot response business giới hạn kích thước, không chứa auth token |
| CreatedAtUtc / ExpiresAtUtc | datetimeoffset(3) × 2 | NOT NULL / NOT NULL | TTL receipt đề xuất 24 giờ |

**Ràng buộc/index/xóa:** Unique(UserId,Operation,IdempotencyKey); index ExpiresAtUtc; ISJSON nếu response có. Receipt và aggregate commit cùng transaction. Request đang xử lý trả 409/in-progress với retry guidance.

#### 5.3.29 app.OutboxMessages

Yêu cầu gửi email tài khoản sau transaction.

| Cột / nhóm cột độc lập | Kiểu SQL Server | Null / khóa | Mô tả |
|---|---|---|---|
| Id | uniqueidentifier | PK | ID message và dedupe nhận diện gửi |
| Type | nvarchar(64) | NOT NULL | VerifyEmail/ResetPassword/... |
| UserId | uniqueidentifier | NULL, FK Users | Tài khoản liên quan |
| ProtectedPayload | varbinary(max) | NOT NULL | Payload email/token được Data Protection bảo vệ; không log |
| Status | tinyint | NOT NULL | Pending/Processing/Sent/DeadLetter |
| AttemptCount | int | NOT NULL | Số lần thử |
| CreatedAtUtc / NextAttemptAtUtc | datetimeoffset(3) × 2 | NOT NULL / NOT NULL | Lịch retry |
| LockedUntilUtc / SentAtUtc | datetimeoffset(3) × 2 | NULL / NULL | Lease của worker / mốc đã gửi |
| LastErrorCode | nvarchar(100) | NULL | Mã lỗi đã làm sạch, không raw SMTP payload |
| RowVersion | rowversion | NOT NULL | Claim/update concurrency |

**Ràng buộc/index/xóa:** Index(Status,NextAttemptAtUtc,LockedUntilUtc). Gửi at-least-once, SMTP có thể gửi lại nếu crash sau send trước mark Sent; email/token phải chịu được replay. Không tuyên bố exactly-once.

### 5.4 Enum và trạng thái

| Enum | Giá trị ổn định đề xuất |
|---|---|
| ContentScope | 1 System; 2 Personal |
| ContentStatus | 0 Draft; 1 Published; 2 Archived; 3 Active (chỉ Personal) |
| LearningState | 0 New; 1 Learning; 2 Mastered |
| ReviewRating | 0 Again; 1 Hard; 2 Good; 3 Easy |
| StudyMode | 0 Due; 1 AllSaved; 2 Group; 3 Selected |
| StudySessionStatus | 0 Active; 1 Completed; 2 Abandoned; 3 Expired |
| StudyItemStatus | 0 Pending; 1 Reviewed; 2 Skipped |
| SourceType | 0 Manual; 1 External; 2 Provider; 3 SystemEditorial |
| PartOfSpeech | 0 Noun; 1 Verb; 2 Adjective; 3 Adverb; 4 Phrase |
| Level | 0 A1; 1 A2; 2 B1; 3 B2; 4 C1; 5 C2 |

CHECK trạng thái theo scope: System chỉ Draft/Published/Archived; Personal chỉ Active/Archived. Private Active không phải Published, và không được xuất hiện trong danh sách công khai.

### 5.5 Sơ đồ quan hệ học từ

```mermaid
erDiagram
  USERS ||--|| USER_PREFERENCES : has
  USERS ||--o{ USER_VOCABULARIES : saves
  VOCABULARIES ||--o{ VOCABULARY_MEANINGS : contains
  VOCABULARIES ||--o{ PRONUNCIATIONS : pronounced_as
  VOCABULARY_MEANINGS ||--o{ USER_VOCABULARIES : learned_as
  VOCABULARY_GROUPS ||--o{ SYSTEM_GROUP_WORDS : contains
  VOCABULARY_MEANINGS ||--o{ SYSTEM_GROUP_WORDS : included
  VOCABULARY_GROUPS ||--o{ PERSONAL_GROUP_WORDS : contains
  USER_VOCABULARIES ||--o{ PERSONAL_GROUP_WORDS : organized
  USERS ||--o{ STUDY_SESSIONS : starts
  STUDY_SESSIONS ||--o{ SESSION_ITEMS : contains
  USER_VOCABULARIES ||--o{ SESSION_ITEMS : studied
  SESSION_ITEMS ||--o| REVIEW_LOGS : recorded
```

### 5.6 Sơ đồ quan hệ xác thực/quyền

```mermaid
erDiagram
  USERS ||--o{ USER_ROLES : assigned
  ROLES ||--o{ USER_ROLES : includes
  ROLES ||--o{ ROLE_PERMISSIONS : grants
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : defines
  USERS ||--o{ AUTH_SESSIONS : signs_in
  AUTH_SESSIONS ||--o{ REFRESH_TOKENS : rotates
```

### 5.7 Chính sách vòng đời dữ liệu

- Bỏ lưu: đặt RemovedAt, xóa PersonalGroupWords của mục đó, giữ ID, lịch cũ và logs. Lưu lại cùng Meaning khôi phục cùng UserVocabulary; DueAt = min(lịch cũ,now) để không giữ một lịch tương lai không hợp lý sau thời gian bỏ lưu.
- Archive nhóm Personal: ẩn nhóm và gỡ membership, giữ từ/log; restore không tự dựng lại links. Archive nhóm System: giữ SystemGroupWords để biên tập/restore về Draft; publish lại phải kiểm tra thành viên. FE phải nêu đúng hai hành vi này.
- Archive từ/nghĩa hệ thống: không hiện cho người chưa lưu; mục đã lưu có thể đọc snapshot với contentAvailable=false, nhưng không đưa vào queue học mới. Phiên đang học có item bị ảnh hưởng phải skip/xử lý rõ.
- Sửa nội dung Published: yêu cầu cả update và publish trong MVP xuất bản trực tiếp; tăng ContentVersion và audit. Draft có thể sửa bằng update. Thay nghĩa bản chất tạo Meaning mới, không chuyển ý nghĩa của MeaningId cũ.
- Từ riêng: chủ sở hữu có thể sửa nội dung; nếu thay nghĩa bản chất, tạo nghĩa/mục học mới có xác nhận, không reset/ghi đè âm thầm.
- Saved count và mastered count đếm mục chưa RemovedAt; due count chỉ đếm mục chưa RemovedAt và CanStudy=true. Nếu nội dung archive vẫn còn trong kho thì FE hiện nhãn không khả dụng.
- ReviewLog và snapshot không bị cascade xóa. Việc xóa dữ liệu theo yêu cầu tài khoản nếu bổ sung phải có thiết kế retention/anonymization riêng; không nằm trong lệnh bỏ lưu từ.
- Hết hạn refresh/session và idempotency/outbox được cleanup theo retention vận hành đã cấu hình; không xóa chứng cứ reuse trước thời hạn điều tra đã chọn.



### 5.8 Cấu trúc các trường JSON/payload

| Trường | Nội dung phải lưu có version | Giới hạn |
|---|---|---|
| UserVocabulary.ContentSnapshotJson | schemaVersion, vocabularyId, meaningId, word, language, ipa?, partOfSpeech, level, meaning, example?, translation?, contentVersion, capturedAtUtc | Snapshot cá nhân, không chứa auth token; không deserialize tùy ý thành type từ input |
| SessionItem/ReviewLog.ContentSnapshotJson | Cùng nội dung trên, đúng lúc chốt/học; source IDs và contentVersion | Không sửa theo catalog về sau |
| StudySession.SelectionJson | schemaVersion, mode, groupId?, selectedSavedIds?, filters, limit | IDs đã authorize; không thực thi như SQL |
| AuditLog.ChangesJson | schemaVersion, before/after của các field whitelist, reason? | Không mật khẩu, cookie, token, ghi chú hoặc toàn bộ body riêng |
| IdempotencyRecord.ResponseJson | DTO business đã commit/resource reference và schemaVersion | Giới hạn kích thước; tuyệt đối không AuthResponse chứa token |
| Outbox.ProtectedPayload | Payload trước khi bảo vệ có schemaVersion,toAddress,userId,templateCode,callbackUrl/token nếu cần,expiresAtUtc,locale | Data Protection bảo vệ theo purpose/version và môi trường; không log bản rõ |

## 6. Xác thực, JWT 15 phút và phiên đăng nhập

### 6.1 Băm mật khẩu và ký JWT

Mật khẩu được băm/xác minh qua ASP.NET Core Identity PasswordHasher. JWT access token dạng JWS có ba phần header.payload.signature; Base64URL của payload không che nội dung. Ký token không phải “băm mật khẩu thành JWT”.

Chọn RS256; khóa riêng ở secret store/volume bảo vệ, public key dùng xác minh, header có kid để xoay khóa. API whitelist algorithm, kiểm tra signature, issuer, audience, expiry; ClockSkew=0 nếu yêu cầu hết hạn đúng 900 giây. RoleClaimType phải map đúng roles, MapInboundClaims được cấu hình có chủ đích và test mảng nhiều role.

Payload minh họa:

```json
{
  "sub":"b5274c53-e3f7-46ca-a74b-d3366a2a0011",
  "sid":"f7213aba-4dc8-427a-9950-11004455aa11",
  "roles":["Learner"],
  "iss":"https://vocalearn.example",
  "aud":"vocalearn-api",
  "iat":1796515200,
  "exp":1796516100,
  "jti":"8afca31c-2070-4fd1-84b2-152010aa0011",
  "sv":1,
  "pv":4
}
```

exp-iat=900 giây. Không đưa password/hash, refresh token, note, lịch sử học hoặc license key vào payload. FE không coi decode payload là xác minh chữ ký. roles phục vụ yêu cầu giao diện nhưng /auth/me mới là hợp đồng profile/permissions hiện hành.

### 6.2 Cookie, khởi động FE và refresh

Thiết kế sản phẩm thật ưu tiên FE và API cùng origin/site qua reverse proxy, ví dụ FE ở / và API ở /api/v1. Bản Sites hiện tại dùng để trải nghiệm UI; nếu giữ FE/API khác site phải chốt domain/BFF và cookie theo trình duyệt, không mặc định cookie bên thứ ba sẽ hoạt động trên Safari.

- Access token giữ trong memory FE, gửi Authorization: Bearer. Không chọn LocalStorage để lưu token trong hợp đồng này.
- Refresh token ngẫu nhiên tối thiểu 256-bit, cookie HttpOnly; Secure; __Host-vocalearn-refresh yêu cầu Path=/ và không có Domain. SameSite=Lax cho triển khai cùng site; đổi kiến trúc phải đánh giá lại SameSite/CORS/CSRF.
- Session có hạn tuyệt đối đề xuất 7 ngày. Rotation không kéo dài vượt hạn AuthSessions.ExpiresAtUtc. Đây là cấu hình sản phẩm, không phải yêu cầu bắt buộc của JWT.
- GET /auth/csrf dùng ASP.NET antiforgery để trả request token; các POST auth dùng cookie/đăng nhập gửi X-CSRF-TOKEN. GET csrf và các action public/cookie của AuthController dùng HTTP client không gắn Bearer để giữ antiforgery principal anonymous nhất quán; riêng GET /auth/me thuộc client Bearer. Refresh cookie không được đăng ký thành cookie authentication mặc định. Test login→refresh/logout cả trước/sau access expiry để không lỗi bind antiforgery identity. API Bearer không dựa trên cookie làm authentication nghiệp vụ, nhưng vẫn giới hạn CORS và Origin phù hợp.
- Reload FE: lấy csrf token → refresh cookie → nhận access mới → /auth/me → dựng menu. Không lấy role từ select demo để tự cấp quyền.
- 401: refresh single-flight, retry request tối đa một lần, giữ ClientReviewId/Idempotency-Key của mutation. 403 không refresh vô hạn. Refresh thất bại thì xóa state/caches của người dùng và về login.

Cấu hình token tài khoản đề xuất: xác nhận email 24 giờ, reset password 30 phút; dùng token provider/options riêng nếu muốn hai hạn khác nhau, không vô tình dùng một TokenLifespan chung. Outbox không gửi token đã hết hạn.

### 6.3 Rotation, cạnh tranh và thu hồi

1. Đọc hash refresh cookie → tìm token/session/user còn hợp lệ.
2. Trong transaction, consume token cũ bằng conditional update/rowversion, tạo một token con, cập nhật ReplacedById.
3. Commit xong mới Set-Cookie token mới và trả access token. Không gửi mail hoặc gọi dịch vụ ngoài trong transaction này.
4. Token cũ đã consumed: nếu là request song song trong cửa sổ tối đa 5 giây theo policy MVP, trả 409 refresh_in_progress, không phát token, không xóa cookie. FE phối hợp refresh giữa các tab và chờ trạng thái hiện hành.
5. Reuse ngoài cửa sổ đó: thu hồi cả AuthSession/family, ghi audit, trả 401. Cửa sổ 5 giây là lựa chọn sản phẩm để tránh nhầm cạnh tranh thành đánh cắp, không phải giá trị do OAuth quy định.
6. Logout phiên hiện tại đặt RevokedAt; logout phiên khác/đổi password/khóa user thu hồi theo policy. Trong JwtBearerEvents.OnTokenValidated (hoặc validator server tương đương), kiểm tra sub/sid, User.IsActive, sv/pv, session owner/revoke/expiry ở mỗi request; Identity SecurityStamp không tự thay việc kiểm tra này cho JWT.

Hiệu lực thu hồi ngay được hiểu là các request kiểm tra auth sau khi transaction revoke commit. Request đã được cấp quyền trước đó có thể đang chạy; command quản trị nhạy cảm cần recheck/khóa trạng thái user/version trong transaction để thứ tự cấp quyền và thu hồi rõ ràng.

Vì chọn tra trạng thái phiên/version trên server, thiết kế **không cam kết xác thực hoàn toàn stateless** dù JWT tự chứa claims. MVP không cache check này để tránh chậm thu hồi; nếu thêm cache phải chốt invalidation và độ trễ hiệu lực.

Password reset/change thành công cập nhật SecurityStamp theo Identity, tăng SecurityVersion, thu hồi các session; token reset/confirm có expiry cấu hình. Data Protection keys phải bền vững/chung giữa replica để các token/outbox payload còn đọc được sau restart.

### 6.4 Email và chống lộ tài khoản

Register, forgot-password, resend-confirmation trả phản hồi generic 202 phù hợp để không cung cấp danh sách email tồn tại. Login không tiết lộ email sai hay password sai; áp lockout Identity và rate limit theo account/IP phù hợp. Confirm/reset trả lỗi invalid_or_expired_token thay vì thông tin tài khoản.

Register/forgot ghi OutboxMessages cùng transaction nếu có việc cần gửi. Worker lấy lease, gửi SMTP rồi mark Sent; retry backoff có giới hạn, dead-letter có giám sát. Không tuyên bố gửi email exactly-once, không log token hoặc URL chứa token. Callback chỉ về origin FE đã whitelist, không nhận returnUrl tùy ý.

### 6.5 Hệ thống đóng và mở rộng SSO

Luồng local Identity + JWT ở tài liệu này dành cho ứng dụng đóng theo yêu cầu. Nếu có SSO, nhiều client hoặc ủy quyền bên thứ ba, chuyển sang identity provider và OAuth/OIDC chuẩn, không coi các endpoint local là một authorization server hoàn chỉnh.

## 7. Phân quyền role–resource–action và ownership

### 7.1 Quy tắc đánh giá

Policy = người dùng hợp lệ + permission Resource:Action hiện hành + điều kiện scope/owner/trạng thái. Ví dụ PersonalGroup:update không cho sửa nhóm người khác. Query list phải lọc owner trên SQL; không lấy tất cả về rồi lọc ở FE.

Danh sách quyền do code/seed xác định, RolePermissions chỉ gán quyền có thật. /auth/me trả quyền hiện hành. UserClaims/RoleClaims chuẩn Identity không được trở thành nguồn permission ngầm thứ hai.

| Resource | Action dùng trong hợp đồng | Scope / điều kiện |
|---|---|---|
| Catalog | read | Nội dung System Published hoặc Personal do mình sở hữu; admin catalog riêng có policy khác |
| Topic / PublishedGroup | read | Chủ đề active/bộ Published |
| UserVocabulary | create,read,update,delete,resetLearning | Chỉ UserId=sub; không cho FE tự gán Mastered |
| CustomVocabulary | create,read,update,archive,restore | Owner=sub; scope Personal |
| PersonalGroup | create,read,update,delete,restore,addWord,removeWord | Owner=sub; membership từ cùng owner |
| StudySession | create,read,complete,abandon,skip | Session/item của mình, hợp lệ trạng thái |
| ReviewLog | create,read | Item và user-word cùng owner; không update/delete log |
| Analytics / Dashboard / Recommendation / Comparison | read | Dữ liệu cá nhân hoặc nội dung được phép đọc |
| Recommendation | update | Feedback ẩn của mình |
| Preferences / Profile | read,update tương ứng | Tài khoản hiện tại |
| AuthSession | read,revoke | Phiên của tài khoản hiện tại |
| DataExport | read | Dữ liệu cá nhân được phép xuất |
| SystemTopic | read,create,update,archive,restore | Biên tập chủ đề |
| SystemVocabulary | read,create,update,archive,restore,publish | Bao gồm sửa nghĩa/phiên âm của từ hệ thống |
| SystemGroup | read,create,update,archive,restore,publish,addWord,removeWord | Bộ System, không nhóm cá nhân |
| ComparisonNote | read,create,update,archive,restore,publish | Nội dung đối chiếu System |
| DailyWord | read,create,update,delete | Lịch biên tập; delete là tắt lịch |
| User | read,updateStatus,revokeSessions | Profile quản trị, không trả notes/reviews riêng |
| UserRole / RolePermission | manage | Thao tác đặc quyền, version và audit |
| Role | read,create,update,delete | Role system bị bảo vệ |
| Permission / AuditLog | read | Danh mục quyền/audit theo policy |

Mọi controller Admin về Vocabulary/Meaning/Pronunciation phải kiểm tra Scope=System; Admin không dùng đường biên tập này để đọc/sửa nội dung Personal của người khác.

Catalog:read không cấp SystemVocabulary:read; PublishedGroup:read không cấp SystemGroup:read. Vì vậy Learner không thể dùng API đọc quản trị để xem Draft chỉ nhờ có quyền đọc nội dung công khai.

### 7.2 Seed role minh bạch

- Learner: quyền học/cá nhân, đọc Catalog/Topic/PublishedGroup/Comparison, profile/preferences/session/export của mình.
- Editor: seed rõ các quyền của Learner cộng biên tập SystemTopic/SystemVocabulary/SystemGroup/ComparisonNote/DailyWord. Publish có thể tách bằng cách bỏ permission tương ứng; code không dựa tên Editor để tự cấp.
- Admin: seed rõ các quyền Editor cộng quản lý tài khoản/role/permission mapping/audit. Không có permission mặc định đọc toàn bộ notes hoặc ReviewLog riêng của người khác.
- Không có role inheritance tự động trong mô hình; nếu muốn Editor học, gán permission học trong seed hoặc thêm role Learner.
- Thao tác ảnh hưởng Admin cuối cùng (khóa user, gỡ role, xóa role hoặc mất quyền manage) phải bị chặn. Dùng transaction/khóa quản trị thống nhất để hai request đồng thời không cùng vô hiệu người quản trị cuối.

### 7.3 Mapping sang Refine

| Refine | Action BE |
|---|---|
| list/show | read |
| create | create |
| edit | update |
| delete | delete hoặc archive tùy resource |
| publish/addWord/removeWord/complete | Action nghiệp vụ cùng tên đã khai báo |

Mỗi resource FE map sang resource BE cụ thể; không cho mọi trang có chữ read dùng chung policy. allowedActions trên DTO chỉ giúp UX; FE sửa JavaScript không làm API bỏ kiểm tra quyền.

Ví dụ /auth/me:

```json
{
  "id":"b5274c53-e3f7-46ca-a74b-d3366a2a0011",
  "displayName":"Thọ",
  "initials":"T",
  "roles":["Learner"],
  "permissionVersion":4,
  "permissions":[
    {"resource":"UserVocabulary","action":"read"},
    {"resource":"UserVocabulary","action":"create"},
    {"resource":"PersonalGroup","action":"update"}
  ],
  "preferences":{"dailyGoal":10,"preferredVoiceLocale":"en-GB","timeZone":"Asia/Ho_Chi_Minh"}
}
```

Danh sách trên rút gọn để minh họa, không phải đủ permission của Learner. Login/refresh/me và query cache phải cùng tài khoản; logout/đổi account xóa cache. Thu hồi role tăng pv nên token cũ phải refresh/đăng nhập lại theo lỗi, không chờ FE tự ẩn menu.

## 8. Danh mục controller và luồng API chi tiết

Mọi route bên dưới có prefix /api/v1. Token mặc định bắt buộc, trừ action ghi Public hoặc cookie+CSRF. Input không liệt kê userId nghĩa là lấy từ ICurrentUser. Write có If-Match/Idempotency-Key theo quy ước mục 4.2 và ghi cụ thể ở từng action.

Các bảng liên quan trong controller liệt kê bảng nghiệp vụ chính; mọi action vẫn kế thừa đọc user/session/permission và các bảng kỹ thuật audit/idempotency theo flow tương ứng.

Tên Handler/Command/Query là tên đề xuất để lập trình, không phải class đã tồn tại. Permission ghi Resource:Action là quyền máy chủ; owner và trạng thái trong phần flow là điều kiện bổ sung.

### 8.1 AuthController

**Route gốc:** /auth. **Phục vụ:** Đăng nhập/đăng ký, bootstrap FE, refresh/logout và token tài khoản. Các form auth chưa có trong 9 màn hình prototype.

**Bảng liên quan:** identity.Users, identity.UserRoles, identity.AuthSessions, identity.RefreshTokens, app.UserPreferences, app.OutboxMessages.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| AUTH-01 | GET /auth/csrf | GetCsrfTokenQuery | Public |
| AUTH-02 | POST /auth/register | RegisterUserCommand | Public + CSRF |
| AUTH-03 | POST /auth/login | LoginCommand | Public + CSRF |
| AUTH-04 | POST /auth/refresh | RotateRefreshTokenCommand | Refresh cookie + CSRF, không cần access token còn hạn |
| AUTH-05 | POST /auth/logout | LogoutCommand | Refresh cookie + CSRF |
| AUTH-06 | GET /auth/me | GetCurrentIdentityQuery | Authenticated |
| AUTH-07 | POST /auth/forgot-password | RequestPasswordResetCommand | Public + CSRF |
| AUTH-08 | POST /auth/reset-password | ResetPasswordCommand | Public + CSRF |
| AUTH-09 | POST /auth/confirm-email | ConfirmEmailCommand | Public + CSRF |
| AUTH-10 | POST /auth/resend-confirmation | ResendConfirmationCommand | Public + CSRF |

#### AUTH-01 — GET /auth/csrf

- **Input:** Không body; browser giữ antiforgery cookie.
- **Luồng nghiệp vụ:**
  1. IAntiforgery phát cookie/request token
  2. Trả request token cho FE, không phát credential đăng nhập.
- **Response:** 200 {csrfToken}; response no-store.
- **Lỗi riêng:** 429 rate_limit.
- **Transaction / replay:** Không ghi business DB; không cache công khai.

#### AUTH-02 — POST /auth/register

- **Input:** email, password, displayName; không nhận roles/permissions.
- **Luồng nghiệp vụ:**
  1. Validate email/password và chuẩn hóa
  2. Nếu email đã có, trả phản hồi generic, không sửa tài khoản cũ
  3. Nếu mới, UserManager tạo user chưa EmailConfirmed
  4. Gán Learner, tạo preferences mặc định
  5. Tạo token xác nhận và outbox được bảo vệ
  6. Commit và trả generic.
- **Response:** 202 {message}; không trả password/token/role tự cấp.
- **Lỗi riêng:** 400 validation; 429 rate_limit; lỗi hạ tầng không lộ tài khoản.
- **Transaction / replay:** Transaction User+role+preferences+outbox. Unique email là hàng rào cuối; cạnh tranh tạo trùng cũng trả generic.

#### AUTH-03 — POST /auth/login

- **Input:** email,password; clientLabel? giới hạn độ dài.
- **Luồng nghiệp vụ:**
  1. Rate limit và kiểm tra credentials qua Identity
  2. Kiểm tra IsActive, EmailConfirmed, lockout
  3. Đọc role/permission hiện hành
  4. Tạo AuthSession + hash refresh token
  5. Commit, ký JWT 900 giây và Set-Cookie refresh
  6. Trả access token và profile.
- **Response:** 200 AuthResponse {accessToken,tokenType:Bearer,expiresIn:900,profile}. Refresh chỉ trong cookie.
- **Lỗi riêng:** 400 validation; 401 invalid_credentials; 403 email_confirmation_required khi credentials đúng; 429 locked_or_rate_limited.
- **Transaction / replay:** Transaction session+refresh; không lưu access token. Response no-store.

#### AUTH-04 — POST /auth/refresh

- **Input:** Cookie __Host-vocalearn-refresh; không nhận userId.
- **Luồng nghiệp vụ:**
  1. Hash cookie và đọc token/session/user
  2. Kiểm tra hạn, trạng thái, version hiện hành
  3. Conditional consume một lần, tạo token con
  4. Phát access mới với role/version mới, thay cookie sau commit.
- **Response:** 200 AuthResponse; no-store.
- **Lỗi riêng:** 401 invalid_or_revoked_refresh/account_inactive; 409 refresh_in_progress; reuse ngoài cửa sổ thu hồi family.
- **Transaction / replay:** Transaction rotation. Không retry mù token consumed; policy cạnh tranh 5 giây tại mục 6.

#### AUTH-05 — POST /auth/logout

- **Input:** Cookie của phiên hiện tại; không cho body chỉ định family người khác.
- **Luồng nghiệp vụ:**
  1. Tìm session qua refresh token hợp lệ hoặc token đã rotate của cùng family
  2. Đặt RevokedAt nếu chưa có
  3. Xóa cookie đúng attributes
  4. FE xóa token/query cache.
- **Response:** 204 cả khi cookie không còn hợp lệ.
- **Lỗi riêng:** 400 CSRF; 429 rate_limit.
- **Transaction / replay:** Idempotent, transaction revoke. Không thu hồi tất cả phiên khi chỉ logout một phiên.

#### AUTH-06 — GET /auth/me

- **Input:** Không body.
- **Luồng nghiệp vụ:**
  1. JWT/session/version đã hợp lệ
  2. Đọc profile, role, permission hiện hành và preferences
  3. Map IdentityMeDto cho menu và header.
- **Response:** 200 IdentityMeDto, không cache shared.
- **Lỗi riêng:** 401 stale_or_revoked_session; 403 account_not_allowed nếu policy yêu cầu.
- **Transaction / replay:** Read-only; không tăng LastSeen hoặc ghi lịch sử học chỉ vì FE tải trang.

#### AUTH-07 — POST /auth/forgot-password

- **Input:** email.
- **Luồng nghiệp vụ:**
  1. Validate/rate limit
  2. Nếu user phù hợp, tạo reset token và outbox
  3. Nếu không có vẫn phản hồi cùng thông điệp
  4. Commit trước khi worker gửi.
- **Response:** 202 generic message.
- **Lỗi riêng:** 400 invalid_input; 429 rate_limit.
- **Transaction / replay:** Transaction outbox. Không trả việc email tồn tại.

#### AUTH-08 — POST /auth/reset-password

- **Input:** email,token,newPassword.
- **Luồng nghiệp vụ:**
  1. Tìm tài khoản và validate token Identity/expiry
  2. ResetPasswordAsync
  3. Tăng SecurityVersion, thu hồi mọi AuthSession
  4. Ghi audit/outbox thông báo theo policy
  5. Commit.
- **Response:** 200 {message}; yêu cầu login lại.
- **Lỗi riêng:** 400 invalid_or_expired_token/password_validation; 429 rate_limit.
- **Transaction / replay:** Transaction thay password+versions+sessions+audit; token dùng lại sau đổi stamp không còn hợp lệ.

#### AUTH-09 — POST /auth/confirm-email

- **Input:** userId,token.
- **Luồng nghiệp vụ:**
  1. Tìm user mà không lộ chi tiết
  2. ConfirmEmailAsync xác nhận token
  3. Đánh dấu EmailConfirmed
  4. Commit, không tự cấp Admin hoặc phát login token.
- **Response:** 200 {message}.
- **Lỗi riêng:** 400 invalid_or_expired_token; 429 rate_limit.
- **Transaction / replay:** Update Identity; thao tác xác nhận lại email đã xác nhận có thể trả 200 theo policy, không đổi role.

#### AUTH-10 — POST /auth/resend-confirmation

- **Input:** email.
- **Luồng nghiệp vụ:**
  1. Rate limit
  2. User chưa xác nhận thì tạo token/outbox mới
  3. User không tồn tại/đã xác nhận vẫn generic
  4. Commit.
- **Response:** 202 generic message.
- **Lỗi riêng:** 400 validation; 429 rate_limit.
- **Transaction / replay:** Transaction outbox; không gửi đồng thời quá quota tài khoản.

**Lưu ý controller:** CSRF lỗi trả 400 csrf_validation_failed thống nhất. Các response chứa token dùng Cache-Control: no-store. Không cấu hình authProvider FE hiện tại nghĩa là các endpoint này cần được lập trình mới.

### 8.2 AccountController

**Route gốc:** /me. **Phục vụ:** Profile và phiên đăng nhập cá nhân; các phần quản lý tài khoản này là hỗ trợ BE, chưa có đủ control FE.

**Bảng liên quan:** identity.Users, identity.AuthSessions, identity.RefreshTokens, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| ACC-01 | PATCH /me/profile | UpdateMyProfileCommand | Profile:update |
| ACC-02 | POST /me/change-password | ChangeMyPasswordCommand | Profile:update |
| ACC-03 | GET /me/sessions | GetMyAuthSessionsQuery | AuthSession:read |
| ACC-04 | DELETE /me/sessions/{sessionId} | RevokeMyAuthSessionCommand | AuthSession:revoke |
| ACC-05 | POST /me/sessions/revoke-others | RevokeOtherSessionsCommand | AuthSession:revoke |

#### ACC-01 — PATCH /me/profile

- **Input:** displayName; If-Match từ Identity ConcurrencyStamp.
- **Luồng nghiệp vụ:**
  1. Load user=current sub
  2. Validate tên, kiểm tra concurrency
  3. Chỉ sửa DisplayName
  4. Commit và map profile/ETag.
- **Response:** 200 ProfileDto.
- **Lỗi riêng:** 400 validation; 412 profile_conflict; 428 missing_precondition.
- **Transaction / replay:** Identity ConcurrencyStamp, không dùng SQL RowVersion giả; không sửa email/role/password bằng DTO này.

#### ACC-02 — POST /me/change-password

- **Input:** currentPassword,newPassword; cần session hợp lệ.
- **Luồng nghiệp vụ:**
  1. Xác minh password hiện tại
  2. ChangePasswordAsync
  3. Tăng SecurityVersion và thu hồi mọi session, kể cả hiện tại
  4. Audit
  5. Commit.
- **Response:** 200 {reauthenticationRequired:true}; xóa refresh cookie.
- **Lỗi riêng:** 400 invalid_current_password/password_validation; 429 rate_limit.
- **Transaction / replay:** Transaction Identity+session+audit. FE về login sau thành công.

#### ACC-03 — GET /me/sessions

- **Input:** page,pageSize; includeRevoked=false mặc định.
- **Luồng nghiệp vụ:**
  1. Query Session.UserId=sub
  2. Lọc/paging
  3. Trả nhãn, hạn và isCurrent theo sid.
- **Response:** 200 List<AuthSessionDto>.
- **Lỗi riêng:** 400 invalid_paging.
- **Transaction / replay:** Read-only; không trả tokenHash/raw token.

#### ACC-04 — DELETE /me/sessions/{sessionId}

- **Input:** sessionId; owner bắt buộc.
- **Luồng nghiệp vụ:**
  1. Tìm session của sub
  2. Revoke nếu chưa revoke
  3. Audit
  4. Nếu current session, xóa cookie và FE logout.
- **Response:** 204.
- **Lỗi riêng:** 404 session_not_found_or_not_owned.
- **Transaction / replay:** Idempotent revoke theo session; không yêu cầu If-Match để vẫn thu hồi được phiên bị thay đổi.

#### ACC-05 — POST /me/sessions/revoke-others

- **Input:** Không body; sid hiện tại lấy từ token.
- **Luồng nghiệp vụ:**
  1. Query session của sub khác sid hiện tại
  2. Revoke tất cả còn active
  3. Audit và commit.
- **Response:** 200 {revokedCount}.
- **Lỗi riêng:** 401 current_session_invalid.
- **Transaction / replay:** Transaction; gọi lại trả count=0, không logout phiên đang dùng.

### 8.3 PreferencesController

**Route gốc:** /me/preferences. **Phục vụ:** Cài đặt mục tiêu, giọng đọc và timezone cho thống kê.

**Bảng liên quan:** app.UserPreferences.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| PREF-01 | GET /me/preferences | GetMyPreferencesQuery | Preferences:read |
| PREF-02 | PATCH /me/preferences | UpdateMyPreferencesCommand | Preferences:update |

#### PREF-01 — GET /me/preferences

- **Input:** Không body.
- **Luồng nghiệp vụ:**
  1. Query theo UserId=sub
  2. Map preferences và rowVersion
  3. Nếu thiếu do dữ liệu cũ, xử lý repair migration/use case riêng, không ghi default đè cài đặt âm thầm.
- **Response:** 200 PreferencesDto + ETag.
- **Lỗi riêng:** 409 preferences_missing nếu dữ liệu không được seed đúng.
- **Transaction / replay:** Read-only.

#### PREF-02 — PATCH /me/preferences

- **Input:** dailyGoal?,preferredVoiceLocale?,timeZone?; If-Match.
- **Luồng nghiệp vụ:**
  1. Load của sub
  2. Validate goal/locale/IANA timezone trên server
  3. Update các field được phép
  4. Commit và trả giá trị đã lưu.
- **Response:** 200 PreferencesDto + ETag.
- **Lỗi riêng:** 400 validation; 412 preferences_conflict; 428 missing_precondition.
- **Transaction / replay:** Transaction một row. Đổi timezone không sửa timestamp review; FE invalidate ngày/streak/chart.

**Lưu ý controller:** UI hiện chỉ sửa goal/voice. timeZone là khả năng API thêm, cần control FE nếu cho người dùng chỉnh; giá trị locale không đảm bảo thiết bị có voice tương ứng.

### 8.4 DashboardController

**Route gốc:** /me/dashboard. **Phục vụ:** Một request phục vụ toàn bộ màn Tổng quan và badge đến hạn.

**Bảng liên quan:** app.UserVocabularies, app.ReviewLogs, app.VocabularyGroups, app.SystemGroupWords, app.DailyWords, app.UserPreferences.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| DASH-01 | GET /me/dashboard | GetMyDashboardQuery | Dashboard:read |

#### DASH-01 — GET /me/dashboard

- **Input:** activityDays=7 cố định MVP; UI language/timezone lấy preferences.
- **Luồng nghiệp vụ:**
  1. Tính local day và now từ TimeProvider
  2. Aggregate saved/mastered/due/today distinct/streak cho sub
  3. Lấy tối đa 3 due preview, 3 bộ Published và daily word hợp lệ
  4. Map DTO, fill ngày trống và nguồn dữ liệu nhất quán.
- **Response:** 200 DashboardDto gồm summary,activity,duePreview,systemGroups,dailyWord.
- **Lỗi riêng:** 400 invalid_query; không có daily word trả null, không 404 toàn trang.
- **Transaction / replay:** Read-only SQL projection; nếu cần nhất quán đa query dùng snapshot transaction ngắn, không gọi SMTP/provider ngoài.

**Lưu ý controller:** DailyWord ưu tiên lịch theo language/localDate; không có lịch thì chọn một Meaning Published theo fallback biên tập ổn định trong ngày hoặc trả null. estimatedMinutes chỉ là ước tính theo số thẻ, không kết quả AI.

### 8.5 TopicsController

**Route gốc:** /topics. **Phục vụ:** Taxonomy đọc cho bộ lọc/chọn chủ đề; không cho Learner tạo chủ đề chung.

**Bảng liên quan:** app.Topics.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| TOP-01 | GET /topics | GetActiveTopicsQuery | Topic:read |

#### TOP-01 — GET /topics

- **Input:** search?,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Lọc IsArchived=false
  2. Search whitelist theo tên/code
  3. Sort SortOrder,Id
  4. Trả danh mục.
- **Response:** 200 List<TopicDto>.
- **Lỗi riêng:** 400 invalid_paging.
- **Transaction / replay:** Read-only. CustomTopicLabel của từ riêng không tự tạo một Topic chung.

### 8.6 VocabulariesController

**Route gốc:** /vocabularies. **Phục vụ:** Đọc/tìm catalog cho Khám phá, chi tiết và lựa chọn So sánh.

**Bảng liên quan:** app.Vocabularies, app.VocabularyMeanings, app.VocabularyPronunciations, app.Topics, app.UserVocabularies.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| VOC-01 | GET /vocabularies | SearchVocabularyQuery | Catalog:read |
| VOC-02 | GET /vocabularies/{vocabularyId} | GetVocabularyDetailQuery | Catalog:read |
| VOC-03 | GET /vocabularies/{vocabularyId}/meanings/{meaningId} | GetMeaningDetailQuery | Catalog:read |

#### VOC-01 — GET /vocabularies

- **Input:** search?,topicId?,level?,scope=system|accessible,page,pageSize,sort.
- **Luồng nghiệp vụ:**
  1. System chỉ Published + Meaning chưa archive; accessible cộng Personal Active của sub
  2. Áp filters trong SQL
  3. Left join saved status của chính sub
  4. Projection theo từng Meaning và paging ổn định.
- **Response:** 200 List<CatalogMeaningDto>; total tính sau visibility/filter.
- **Lỗi riêng:** 400 invalid_filter/sort; không có kết quả data=[]/total=0.
- **Transaction / replay:** Read-only; không trả Draft của hệ thống chỉ vì user là chủ một nhóm.

#### VOC-02 — GET /vocabularies/{vocabularyId}

- **Input:** vocabularyId.
- **Luồng nghiệp vụ:**
  1. Kiểm tra scope/status/owner
  2. Lấy meanings/IPA được đọc và flags kho của sub
  3. Map chi tiết từ, không lộ child bị archive cho người chưa lưu.
- **Response:** 200 VocabularyDetailDto.
- **Lỗi riêng:** 404 vocabulary_not_readable.
- **Transaction / replay:** Read-only; đọc snapshot của mục archive đã lưu đi qua SavedVocabulariesController.

#### VOC-03 — GET /vocabularies/{vocabularyId}/meanings/{meaningId}

- **Input:** Cả vocabularyId và meaningId.
- **Luồng nghiệp vụ:**
  1. Load parent được đọc
  2. Xác nhận Meaning thuộc parent, chưa archive
  3. Lấy ví dụ/IPA và savedId của sub
  4. Map MeaningDetailDto.
- **Response:** 200 MeaningDetailDto.
- **Lỗi riêng:** 404 meaning_not_readable/parent_mismatch.
- **Transaction / replay:** Read-only. Không nhận một meaningId của từ khác rồi trả như thuộc parent.

**Lưu ý controller:** IPA ưu tiên locale account, fallback IsPrimary, rồi một accent còn hợp lệ; thiếu IPA trả null và FE vẫn đọc word bằng speechSynthesis. Catalog trả Scope và SourceType riêng để FE không lẫn System với External.

### 8.7 SavedVocabulariesController

**Route gốc:** /me/vocabularies. **Phục vụ:** Kho cá nhân, popup chi tiết/note, lưu/bỏ lưu và reset lịch.

**Bảng liên quan:** app.UserVocabularies, app.VocabularyMeanings, app.Vocabularies, app.PersonalGroupWords, app.VocabularyGroups, app.ReviewLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| SAVE-01 | GET /me/vocabularies | GetMySavedVocabulariesQuery | UserVocabulary:read |
| SAVE-02 | GET /me/vocabularies/{savedId} | GetMySavedVocabularyQuery | UserVocabulary:read |
| SAVE-03 | POST /me/vocabularies | SaveMeaningCommand | UserVocabulary:create |
| SAVE-04 | PATCH /me/vocabularies/{savedId} | UpdateMySavedVocabularyCommand | UserVocabulary:update |
| SAVE-05 | DELETE /me/vocabularies/{savedId} | RemoveMySavedVocabularyCommand | UserVocabulary:delete |
| SAVE-06 | POST /me/vocabularies/{savedId}/reset-learning | ResetLearningCommand | UserVocabulary:resetLearning |

#### SAVE-01 — GET /me/vocabularies

- **Input:** search?,state?,topicId?,customTopicLabel?,groupId?,source?,due?,page,pageSize,sort.
- **Luồng nghiệp vụ:**
  1. Bắt buộc UserId=sub và RemovedAt=null
  2. Join Meaning/parent hoặc snapshot nếu unavailable
  3. Kiểm tra groupFilter thuộc sub
  4. Lọc, sort, paging SQL và tính stateCounts độc lập trang
  5. Map SavedVocabularyDto.
- **Response:** 200 List<SavedVocabularyDto> + stateCounts, total.
- **Lỗi riêng:** 400 invalid_filter/sort; 404 group_not_owned nếu lọc nhóm không được đọc.
- **Transaction / replay:** Read-only; due=true chỉ CanStudy và DueAt<=now.

#### SAVE-02 — GET /me/vocabularies/{savedId}

- **Input:** savedId.
- **Luồng nghiệp vụ:**
  1. Load theo Id+UserId, không lộ record người khác
  2. Lấy note, groups và nội dung hiện hành
  3. Nếu source archive thì dùng snapshot + contentAvailable=false
  4. Map DTO/ETag.
- **Response:** 200 SavedVocabularyDto + ETag.
- **Lỗi riêng:** 404 saved_word_not_found_or_removed.
- **Transaction / replay:** Read-only; view snapshot không cho sửa nội dung hệ thống.

#### SAVE-03 — POST /me/vocabularies

- **Input:** meaningId,groupIds? tối đa 100; không nhận state/due/userId.
- **Luồng nghiệp vụ:**
  1. Kiểm tra Meaning được phép lưu (System Published hoặc private Active của sub)
  2. Kiểm tra mọi group Personal Active cùng owner
  3. Upsert theo unique(UserId,MeaningId)
  4. Mới: New,interval=1,due=now,snapshot; đã có: trả hiện có; removed: khôi phục cùng ID và lịch đến hạn phù hợp
  5. Upsert membership, touch versions cần thiết
  6. Commit.
- **Response:** 201 nếu tạo mới; 200 nếu đã có/khôi phục; SavedVocabularyDto.
- **Lỗi riêng:** 404 meaning_not_savable/group_not_owned; 409 group_archived; 400 invalid_ids.
- **Transaction / replay:** Transaction saved+memberships. Unique key xử lý hai request đồng thời; không tạo hai log hoặc hai lịch.

#### SAVE-04 — PATCH /me/vocabularies/{savedId}

- **Input:** note?; groupIds? (nếu gửi là replace membership cho mục này); If-Match saved.
- **Luồng nghiệp vụ:**
  1. Load active saved record của sub
  2. Validate note và groups cùng owner
  3. Chỉ sửa field cá nhân đã gửi
  4. Diff/add/remove membership, khóa/touch group roots và saved version
  5. Commit, map DTO.
- **Response:** 200 SavedVocabularyDto + ETag.
- **Lỗi riêng:** 400 validation; 404 saved/group_not_owned; 412 saved_conflict; 428 missing_precondition.
- **Transaction / replay:** Transaction note+memberships; không sửa lemma/meaning/state qua endpoint này.

#### SAVE-05 — DELETE /me/vocabularies/{savedId}

- **Input:** savedId; If-Match khi mục còn active.
- **Luồng nghiệp vụ:**
  1. Load theo owner
  2. Nếu active, kiểm tra version, đặt RemovedAt và gỡ memberships
  3. Giữ UserVocabularyId, snapshot, DueAt và ReviewLogs
  4. Commit.
- **Response:** 204; nếu đã Removed thì trả 204 idempotent, không làm lại hiệu ứng.
- **Lỗi riêng:** 404 not_owned; 412 conflict khi active; 428 missing_precondition.
- **Transaction / replay:** Transaction saved+membership+group versions. Không xóa từ chung.

#### SAVE-06 — POST /me/vocabularies/{savedId}/reset-learning

- **Input:** savedId; If-Match; Idempotency-Key; confirmed=true.
- **Luồng nghiệp vụ:**
  1. Kiểm tra active/owner và xác nhận
  2. Giữ toàn bộ ReviewLog/counters lifetime
  3. State=New,interval=1,ConsecutiveRecall=0,due=now
  4. Audit reset và commit receipt.
- **Response:** 200 SavedVocabularyDto.
- **Lỗi riêng:** 400 confirmation_required; 404 not_owned; 412 conflict; 409 idempotency_payload_mismatch.
- **Transaction / replay:** Transaction reset+audit+receipt; đây là endpoint hỗ trợ, FE hiện chưa có nút reset.

**Lưu ý controller:** Membership thay đổi phải làm mới version của user-word và các group root bị tác động; query DTO trả allowedActions/contentAvailable. GroupIds vắng mặt nghĩa là giữ nguyên, [] nghĩa là gỡ khỏi mọi bộ cá nhân.

### 8.8 CustomVocabulariesController

**Route gốc:** /me/custom-vocabularies. **Phục vụ:** CRUD từ riêng/từ bên ngoài; scope luôn Personal, owner luôn sub.

**Bảng liên quan:** app.Vocabularies, app.VocabularyMeanings, app.VocabularyPronunciations, app.UserVocabularies, app.PersonalGroupWords, app.IdempotencyRecords.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| CUSTOM-01 | GET /me/custom-vocabularies | GetMyCustomVocabularyListQuery | CustomVocabulary:read |
| CUSTOM-02 | GET /me/custom-vocabularies/{vocabularyId} | GetMyCustomVocabularyQuery | CustomVocabulary:read |
| CUSTOM-03 | POST /me/custom-vocabularies | CreatePersonalVocabularyCommand | CustomVocabulary:create |
| CUSTOM-04 | PATCH /me/custom-vocabularies/{vocabularyId} | UpdatePersonalVocabularyCommand | CustomVocabulary:update |
| CUSTOM-05 | DELETE /me/custom-vocabularies/{vocabularyId} | ArchivePersonalVocabularyCommand | CustomVocabulary:archive |
| CUSTOM-06 | POST /me/custom-vocabularies/{vocabularyId}/restore | RestorePersonalVocabularyCommand | CustomVocabulary:restore |
| CUSTOM-07 | POST /me/custom-vocabularies/{vocabularyId}/meanings | AddPersonalMeaningCommand | CustomVocabulary:update |
| CUSTOM-08 | DELETE /me/custom-vocabularies/{vocabularyId}/meanings/{meaningId} | ArchivePersonalMeaningCommand | CustomVocabulary:update |

#### CUSTOM-01 — GET /me/custom-vocabularies

- **Input:** search?,includeArchived=false,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Query Scope=Personal AND OwnerUserId=sub
  2. Lọc trạng thái/search
  3. Trả catalog riêng và saved flags của mình.
- **Response:** 200 List<PersonalVocabularyDto>.
- **Lỗi riêng:** 400 invalid_paging.
- **Transaction / replay:** Read-only; không lẫn danh sách private của user khác.

#### CUSTOM-02 — GET /me/custom-vocabularies/{vocabularyId}

- **Input:** vocabularyId.
- **Luồng nghiệp vụ:**
  1. Load scope/owner
  2. Lấy meanings/pronunciations/source và saved data của mình
  3. Map aggregate/ETag.
- **Response:** 200 PersonalVocabularyDto.
- **Lỗi riêng:** 404 custom_vocabulary_not_owned.
- **Transaction / replay:** Read-only.

#### CUSTOM-03 — POST /me/custom-vocabularies

- **Input:** lemma,language=en,meaning{partOfSpeech,text,level,example,translation},ipa?,accent?,sourceType,sourceUrl?,topicId? hoặc customTopicLabel?,note?,groupIds?; Idempotency-Key. allowDuplicateMeaning=false mặc định; true chỉ sau xác nhận chủ động.
- **Luồng nghiệp vụ:**
  1. Validate input/URL/owner groups
  2. Chuẩn hóa và tìm duplicate candidates; không auto gộp cùng lemma khác nghĩa
  3. Tạo Personal Active Vocabulary + Meaning + Pronunciation nếu có IPA
  4. Tạo UserVocabulary New và snapshot
  5. Gắn groups, commit receipt.
- **Response:** 201 {vocabulary:PersonalVocabularyDto,savedVocabulary:SavedVocabularyDto} + Location.
- **Lỗi riêng:** 400 validation; 404 group_not_owned; 409 idempotency_payload_mismatch/meaning_duplicate_confirm_required.
- **Transaction / replay:** Transaction toàn bộ; rollback nếu một group sai. Không tự fetch URL.

#### CUSTOM-04 — PATCH /me/custom-vocabularies/{vocabularyId}

- **Input:** If-Match Vocabulary; metadata?,targetMeaningId?,meaningPatch?,pronunciationPatch?; personalChanges?={savedId,rowVersion,note?,groupIds?}.
- **Luồng nghiệp vụ:**
  1. Load Personal owned aggregate và targetMeaning thuộc parent
  2. Validate nội dung; thay nghĩa bản chất yêu cầu tạo Meaning mới
  3. Nếu personalChanges có, kiểm tra savedId của sub đúng targetMeaning và version body
  4. Sửa content, tăng ContentVersion, cập nhật note/memberships đã gửi
  5. Touch root/group/saved versions
  6. Commit nguyên tử.
- **Response:** 200 {vocabulary,savedVocabulary?} với các version mới.
- **Lỗi riêng:** 400 invalid_patch; 404 owner/meaning_mismatch; 412 root_conflict; 409 personal_data_conflict; 428 missing_precondition.
- **Transaction / replay:** Một transaction cho form FE sửa nội dung+note+nhóm; không cần ghép nhiều PATCH rồi báo thành công khi chỉ lưu một phần.

#### CUSTOM-05 — DELETE /me/custom-vocabularies/{vocabularyId}

- **Input:** vocabularyId; If-Match khi chưa archive.
- **Luồng nghiệp vụ:**
  1. Kiểm tra owner/version
  2. Parent=Archived
  3. Đặt RemovedAt cho các UserVocabulary của chính owner thuộc từ, gỡ memberships
  4. Giữ snapshot và review logs
  5. Commit.
- **Response:** 204, archive lại không tạo thêm hiệu ứng.
- **Lỗi riêng:** 404 not_owned; 412 conflict; 428 missing_precondition.
- **Transaction / replay:** Transaction content+saved+membership. Khác bỏ lưu: endpoint này archive chính nội dung riêng.

#### CUSTOM-06 — POST /me/custom-vocabularies/{vocabularyId}/restore

- **Input:** If-Match Vocabulary.
- **Luồng nghiệp vụ:**
  1. Load archived Personal của sub
  2. Đặt Active, xóa ArchivedAt
  3. Giữ các Meaning đã archive riêng ở trạng thái cũ
  4. Không tự khôi phục các saved links đã Removed
  5. Commit.
- **Response:** 200 PersonalVocabularyDto.
- **Lỗi riêng:** 404 not_owned; 409 invalid_restore_state; 412 conflict.
- **Transaction / replay:** Transaction; người học lưu lại Meaning để khôi phục cùng savedId nếu muốn.

#### CUSTOM-07 — POST /me/custom-vocabularies/{vocabularyId}/meanings

- **Input:** If-Match parent; meaning fields,note?,groupIds?; Idempotency-Key. allowDuplicateMeaning=false mặc định; true chỉ sau xác nhận chủ động.
- **Luồng nghiệp vụ:**
  1. Load parent Active owned
  2. Tạo một Meaning mới cho nghĩa thực sự khác
  3. Tạo UserVocabulary New và membership đã validate
  4. Tăng version parent và commit receipt.
- **Response:** 201 {meaning:MeaningDetailDto,savedVocabulary}.
- **Lỗi riêng:** 404 parent/group_not_owned; 400 validation; 412 conflict; 409 duplicate/idempotency_conflict.
- **Transaction / replay:** Transaction child+saved+groups. API hỗ trợ nhiều nghĩa; FE hiện cần bổ sung control chọn nghĩa.

#### CUSTOM-08 — DELETE /me/custom-vocabularies/{vocabularyId}/meanings/{meaningId}

- **Input:** If-Match parent; meaningId.
- **Luồng nghiệp vụ:**
  1. Xác nhận parent/child/owner
  2. Archive đúng Meaning
  3. Bỏ lưu mục của owner và gỡ memberships
  4. Giữ logs
  5. Touch parent và commit.
- **Response:** 204.
- **Lỗi riêng:** 404 parent_or_meaning_not_owned; 412 conflict.
- **Transaction / replay:** Transaction; không archive các nghĩa khác cùng từ.

**Lưu ý controller:** Không nhận OwnerUserId/Scope/Published từ client. Từ riêng không chuyển thành nội dung chung qua PATCH; muốn đóng góp công khai cần workflow biên tập riêng ngoài MVP. Các child writes dùng version root Vocabulary.

### 8.9 PersonalGroupsController

**Route gốc:** /me/groups. **Phục vụ:** CRUD nhóm riêng và membership; phục vụ tab Bộ của tôi và checkbox trong popup từ.

**Bảng liên quan:** app.VocabularyGroups, app.PersonalGroupWords, app.UserVocabularies.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| GROUP-01 | GET /me/groups | GetMyGroupsQuery | PersonalGroup:read |
| GROUP-02 | GET /me/groups/{groupId} | GetMyGroupDetailQuery | PersonalGroup:read |
| GROUP-03 | POST /me/groups | CreatePersonalGroupCommand | PersonalGroup:create |
| GROUP-04 | PATCH /me/groups/{groupId} | UpdatePersonalGroupCommand | PersonalGroup:update |
| GROUP-05 | DELETE /me/groups/{groupId} | ArchivePersonalGroupCommand | PersonalGroup:delete |
| GROUP-06 | POST /me/groups/{groupId}/restore | RestorePersonalGroupCommand | PersonalGroup:restore |
| GROUP-07 | POST /me/groups/{groupId}/words | AddWordsToPersonalGroupCommand | PersonalGroup:addWord |
| GROUP-08 | DELETE /me/groups/{groupId}/words/{savedId} | RemoveWordFromPersonalGroupCommand | PersonalGroup:removeWord |

#### GROUP-01 — GET /me/groups

- **Input:** search?,includeArchived=false,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Lọc Scope=Personal,Owner=sub
  2. Sort tên/created theo whitelist
  3. Aggregate số mục chưa bỏ lưu
  4. Trả counts và versions.
- **Response:** 200 List<PersonalGroupDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only.

#### GROUP-02 — GET /me/groups/{groupId}

- **Input:** groupId,page,pageSize,word search?
- **Luồng nghiệp vụ:**
  1. Load group của sub
  2. Join membership tới active UserVocabulary cùng sub
  3. Paging nội dung
  4. Map group meta và words.
- **Response:** 200 PersonalGroupDetailDto + ETag nhóm.
- **Lỗi riêng:** 404 group_not_owned/archived.
- **Transaction / replay:** Read-only; không lấy mọi từ trong cùng Topic thay cho membership.

#### GROUP-03 — POST /me/groups

- **Input:** name,description?,color; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Chuẩn hóa tên
  2. Tạo Scope Personal Active với owner=sub
  3. Unique tên trong owner
  4. Commit receipt.
- **Response:** 201 PersonalGroupDto + Location.
- **Lỗi riêng:** 400 validation; 409 group_name_exists/idempotency_conflict.
- **Transaction / replay:** Transaction group+receipt; không tự gắn từ.

#### GROUP-04 — PATCH /me/groups/{groupId}

- **Input:** name?,description?,color?; If-Match.
- **Luồng nghiệp vụ:**
  1. Load owner/active/version
  2. Validate tên trùng và màu
  3. Sửa metadata
  4. Commit.
- **Response:** 200 PersonalGroupDto + ETag.
- **Lỗi riêng:** 404 not_owned; 409 name_exists; 412 conflict; 428 missing_precondition.
- **Transaction / replay:** Transaction một group.

#### GROUP-05 — DELETE /me/groups/{groupId}

- **Input:** If-Match khi active.
- **Luồng nghiệp vụ:**
  1. Load owner/version
  2. Archive nhóm
  3. Xóa membership của nhóm và touch version user-words liên quan
  4. Không bỏ lưu từ, không xóa logs
  5. Commit.
- **Response:** 204; đã archive trả 204.
- **Lỗi riêng:** 404 not_owned; 412 conflict.
- **Transaction / replay:** Transaction group+links+versions.

#### GROUP-06 — POST /me/groups/{groupId}/restore

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Kiểm tra owner và tên chưa bị nhóm active khác dùng
  2. Restore Active
  3. Không tự dựng lại membership đã xóa
  4. Commit.
- **Response:** 200 PersonalGroupDto.
- **Lỗi riêng:** 404 not_owned; 409 group_name_exists; 412 conflict.
- **Transaction / replay:** Transaction; hành vi restore membership phải được FE giải thích.

#### GROUP-07 — POST /me/groups/{groupId}/words

- **Input:** savedVocabularyIds[1..100]; If-Match group.
- **Luồng nghiệp vụ:**
  1. Lock/load group Personal Active của sub
  2. Validate tất cả saved records cùng owner, chưa Removed
  3. Insert các link chưa có, bỏ qua link đã có
  4. Touch group và saved versions thật sự thay đổi
  5. Commit.
- **Response:** 200 {addedCount,existingCount,group:PersonalGroupDto}.
- **Lỗi riêng:** 404 group_or_word_not_owned; 409 removed_word/group_archived; 412 group_conflict.
- **Transaction / replay:** All-or-nothing batch; PK chống trùng. Thứ tự khóa group/saved IDs ổn định để giảm deadlock.

#### GROUP-08 — DELETE /me/groups/{groupId}/words/{savedId}

- **Input:** If-Match group khi link còn tồn tại.
- **Luồng nghiệp vụ:**
  1. Kiểm tra group và saved cùng owner
  2. Xóa đúng link nếu có
  3. Touch versions
  4. Giữ kho và các bộ khác.
- **Response:** 204; link đã vắng trả 204.
- **Lỗi riêng:** 404 not_owned; 412 group_conflict khi cần mutation.
- **Transaction / replay:** Transaction membership+versions; không bỏ lưu từ.

### 8.10 SystemGroupsController

**Route gốc:** /system-groups. **Phục vụ:** Đọc bộ chung đã xuất bản; không cho người học sửa bộ.

**Bảng liên quan:** app.VocabularyGroups, app.SystemGroupWords, app.VocabularyMeanings, app.UserVocabularies.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| SYSG-01 | GET /system-groups | GetPublishedGroupsQuery | PublishedGroup:read |
| SYSG-02 | GET /system-groups/{groupId} | GetPublishedGroupDetailQuery | PublishedGroup:read |

#### SYSG-01 — GET /system-groups

- **Input:** search?,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Lọc System Published
  2. Đếm Meaning thực sự Published/chưa archive
  3. Left join kho sub để tính saved/mastered coverage
  4. Paging.
- **Response:** 200 List<SystemGroupDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only; wordCount không lấy cứng từ số link có cả nội dung archive.

#### SYSG-02 — GET /system-groups/{groupId}

- **Input:** groupId,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Kiểm tra group Published
  2. Lấy thành viên là Meaning đọc được theo Position/Id
  3. Thêm isSaved/savedId/state của sub
  4. Trả bộ và các nghĩa.
- **Response:** 200 SystemGroupDetailDto.
- **Lỗi riêng:** 404 system_group_not_published.
- **Transaction / replay:** Read-only; học bộ dùng StudySessionsController và chỉ các từ user đã lưu.

### 8.11 StudySessionsController

**Route gốc:** /study-sessions. **Phục vụ:** Toàn bộ vòng đời flashcard và ghi kết quả học.

**Bảng liên quan:** app.StudySessions, app.StudySessionItems, app.ReviewLogs, app.UserVocabularies, app.VocabularyGroups, app.IdempotencyRecords.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| STUDY-01 | POST /study-sessions | CreateStudySessionCommand | StudySession:create |
| STUDY-02 | GET /study-sessions/{sessionId} | GetMyStudySessionQuery | StudySession:read |
| STUDY-03 | POST /study-sessions/{sessionId}/reviews | SubmitReviewCommand | ReviewLog:create |
| STUDY-04 | POST /study-sessions/{sessionId}/items/{itemId}/skip | SkipStudyItemCommand | StudySession:skip |
| STUDY-05 | POST /study-sessions/{sessionId}/complete | CompleteStudySessionCommand | StudySession:complete |
| STUDY-06 | POST /study-sessions/{sessionId}/abandon | AbandonStudySessionCommand | StudySession:abandon |

#### STUDY-01 — POST /study-sessions

- **Input:** mode Due/AllSaved/Group/Selected; groupId?; savedIds? tối đa 50; limit 1..50; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Validate mode và tham số không mâu thuẫn
  2. Query UserVocabulary của sub, chưa bỏ lưu, CanStudy=true; Due dùng giờ server
  3. Chốt tối đa limit thẻ theo DueAt/SavedAt/Id và snapshot nội dung
  4. Tạo session/items/counters/expiry+receipt
  5. Commit.
- **Response:** 201 StudySessionDto + Location.
- **Lỗi riêng:** 400 invalid_mode/filter; 404 group_not_owned; 422 no_eligible_cards; 409 idempotency_conflict.
- **Transaction / replay:** Transaction session+items+receipt. Không tự lưu từ hệ thống chưa có trong kho.

#### STUDY-02 — GET /study-sessions/{sessionId}

- **Input:** sessionId.
- **Luồng nghiệp vụ:**
  1. Load owner
  2. Đánh giá status/expiry; trả trạng thái Expired khi quá hạn
  3. Map snapshot từng item, kết quả đã có và current saved version cho item pending
  4. Trả counters/next item.
- **Response:** 200 StudySessionDto.
- **Lỗi riêng:** 404 session_not_owned.
- **Transaction / replay:** Read-only; không ghi review khi tải. Có thể cho resume qua reload bằng sessionId.

#### STUDY-03 — POST /study-sessions/{sessionId}/reviews

- **Input:** sessionItemId,clientReviewId,rating,rowVersion của saved record.
- **Luồng nghiệp vụ:**
  1. Xác nhận owner/route session/item liên quan
  2. Tìm ReviewLog theo UserId+ClientReviewId trước check RowVersion; cùng request trả receipt cũ, khác payload 409
  3. Với request mới: session Active/chưa hết hạn, item Pending, saved active/CanStudy, version đúng
  4. Scheduler tính kết quả theo AlgorithmVersion
  5. Ghi log, cập nhật lịch/counters user-word, item Reviewed và tăng counter session nguyên tử
  6. Commit rồi trả outcome và current state.
- **Response:** 201 ReviewResultDto mới; 200 isReplay=true nếu gửi lại cùng sự kiện.
- **Lỗi riêng:** 404 not_owned/item_mismatch; 409 review_conflict/item_already_reviewed/session_closed/content_unavailable/payload_mismatch.
- **Transaction / replay:** Một transaction; unique client key và unique SessionItemId là hàng rào cuối. Replay không được ghi thêm log hoặc tăng count.

#### STUDY-04 — POST /study-sessions/{sessionId}/items/{itemId}/skip

- **Input:** reason=UserSkipped hoặc nguyên nhân do server; If-Match session.
- **Luồng nghiệp vụ:**
  1. Load active owned session và item
  2. Nếu đã resolved trả trạng thái hiện có
  3. Với Pending, xác định reason (server tự quyết ContentArchived/Removed)
  4. Item Skipped, tăng counter skipped
  5. Commit.
- **Response:** 200 StudySessionDto hoặc {itemStatus,skippedCount}.
- **Lỗi riêng:** 404 not_owned; 409 session_closed/item_already_reviewed; 412 session_conflict.
- **Transaction / replay:** Transaction; skip không tạo ReviewLog, không tăng tỷ lệ nhớ. FE hiện chưa có nút skip, API cần cho nội dung mất khả dụng.

#### STUDY-05 — POST /study-sessions/{sessionId}/complete

- **Input:** If-Match session nếu chưa Completed.
- **Luồng nghiệp vụ:**
  1. Load owner
  2. Nếu đã Completed trả summary
  3. Kiểm tra mọi item đã Reviewed/Skipped
  4. Đặt CompletedAt và Status
  5. Summary lấy logs thật trong session
  6. Commit.
- **Response:** 200 StudySessionSummaryDto.
- **Lỗi riêng:** 404 not_owned; 409 session_unfinished/abandoned/expired; 412 conflict.
- **Transaction / replay:** Idempotent sau Completed; không tự tạo review cho thẻ chưa học.

#### STUDY-06 — POST /study-sessions/{sessionId}/abandon

- **Input:** If-Match session khi Active.
- **Luồng nghiệp vụ:**
  1. Load owner
  2. Active thì đặt AbandonedAt/status
  3. Giữ reviews, không đổi lịch item chưa học
  4. Commit; đã Abandoned trả hiện trạng.
- **Response:** 200 {sessionId,status,reviewedCount}.
- **Lỗi riêng:** 404 not_owned; 409 already_completed; 412 conflict.
- **Transaction / replay:** Transaction trạng thái; abandon khác complete và khác xóa lịch sử.

**Lưu ý controller:** Again không được chèn lại ngay trong cùng session MVP vì một review/item; nó đến hạn sau 10 phút cho phiên khác. Review snapshot cố định; nếu nguồn archive/bỏ lưu giữa phiên thì xử lý skip, không lặng lẽ đổi thẻ. Counter session tăng bằng SQL update nguyên tử hoặc cơ chế tương đương trong transaction.

### 8.12 ReviewsController

**Route gốc:** /me/reviews. **Phục vụ:** Lịch sử cá nhân cho Tiến độ học; read-only ngoài endpoint SubmitReview.

**Bảng liên quan:** app.ReviewLogs, app.StudySessions.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| REV-01 | GET /me/reviews | GetMyReviewHistoryQuery | ReviewLog:read |

#### REV-01 — GET /me/reviews

- **Input:** from?,to?,rating?,page,pageSize (dashboard dùng 8).
- **Luồng nghiệp vụ:**
  1. Lọc UserId=sub và khoảng UTC chuyển từ local dates nếu cần
  2. Sort ReviewedAtUtc DESC,Id
  3. Projection snapshot word/meaning/rating/nextDue
  4. Paging.
- **Response:** 200 List<ReviewHistoryDto>.
- **Lỗi riêng:** 400 invalid_date_range/rating.
- **Transaction / replay:** Read-only, không trả log người khác và không mất tên từ khi catalog archive.

### 8.13 AnalyticsController

**Route gốc:** /me/analytics. **Phục vụ:** Các chỉ số và biểu đồ Tiến độ; phân biệt kỳ review với kho hiện tại.

**Bảng liên quan:** app.ReviewLogs, app.UserVocabularies, app.UserPreferences.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| ANA-01 | GET /me/analytics/summary | GetMyLearningSummaryQuery | Analytics:read |
| ANA-02 | GET /me/analytics/activity | GetMyDailyActivityQuery | Analytics:read |

#### ANA-01 — GET /me/analytics/summary

- **Input:** from?,to? theo local date; không có = all-time; có cả hai thì tối đa 366 ngày.
- **Luồng nghiệp vụ:**
  1. Đổi biên local date thành UTC theo timezone user
  2. Count reviews, distinct UserVocabularyId, Good/Easy trong kỳ
  3. Tính streak hiện tại với anchor riêng
  4. Tính phân bố kho hiện tại không giả là snapshot lịch sử
  5. Trả period/timezone/asOf rõ ràng.
- **Response:** 200 AnalyticsSummaryDto; recallRate=null nếu không có lượt.
- **Lỗi riêng:** 400 invalid_date_range/timezone.
- **Transaction / replay:** Read-only aggregate SQL, không tải toàn bộ logs về FE.

#### ANA-02 — GET /me/analytics/activity

- **Input:** days=7 mặc định hoặc from/to, tối đa 366 ngày; không gửi cả hai chế độ.
- **Luồng nghiệp vụ:**
  1. Xác định các ngày local và khoảng UTC
  2. Query logs của sub trong range
  3. Group theo ngày đúng timezone
  4. Fill ngày trống=0 và sort tăng dần.
- **Response:** 200 {timeZone,from,to,days:[{date,reviewCount,distinctWordCount}]}.
- **Lỗi riêng:** 400 invalid_range.
- **Transaction / replay:** Read-only; UI hiện dùng 7 ngày, chọn kỳ khác là control cần bổ sung.

### 8.14 RecommendationsController

**Route gốc:** /recommendations và /me/recommendation-feedback. **Phục vụ:** Gợi ý có lý do và phản hồi ẩn; không gọi AI.

**Bảng liên quan:** app.Vocabularies, app.VocabularyMeanings, app.UserVocabularies, app.RecommendationFeedback, app.ReviewLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| REC-01 | GET /recommendations | GetRecommendationsQuery | Recommendation:read |
| REC-02 | PUT /me/recommendation-feedback/{meaningId} | HideRecommendationCommand | Recommendation:update |
| REC-03 | DELETE /me/recommendation-feedback/{meaningId} | ClearRecommendationFeedbackCommand | Recommendation:update |
| REC-04 | GET /me/recommendation-feedback | GetMyRecommendationFeedbackQuery | Recommendation:read |

#### REC-01 — GET /recommendations

- **Input:** mode=discovery|due; limit 1..100; topicId?,level?.
- **Luồng nghiệp vụ:**
  1. Mode due: lấy saved CanStudy đến hạn và lý do due
  2. Mode discovery: chỉ System Published, nghĩa chưa lưu active và không bị ẩn
  3. Tính điểm rule-based theo topic/level/editorialPriority, dùng cold-start minh bạch
  4. Sort score/tie-break, giới hạn
  5. Map reason không suy diễn dữ liệu chưa có.
- **Response:** 200 {mode,data,totalEligible,generatedAtUtc}; thiếu ứng viên thì trả ít hơn limit.
- **Lỗi riêng:** 400 invalid_mode/filter.
- **Transaction / replay:** Read-only; tính điểm gợi ý đề xuất ở mục 9, không phải ML đã huấn luyện.

#### REC-02 — PUT /me/recommendation-feedback/{meaningId}

- **Input:** hiddenUntilUtc trong khoảng now..now+365 ngày,reason?; If-None-Match:* khi tạo hoặc If-Match khi sửa.
- **Luồng nghiệp vụ:**
  1. Kiểm tra Meaning System đang đọc được
  2. Dùng key(UserId,MeaningId)
  3. Upsert feedback đúng owner với precondition
  4. Trả thời hạn đã lưu.
- **Response:** 201 khi tạo; 200 khi sửa/đúng state hiện có; FeedbackDto + ETag.
- **Lỗi riêng:** 404 meaning_not_readable; 400 invalid_expiry; 412 precondition_failed; 428 missing_precondition.
- **Transaction / replay:** Natural-key idempotent cho cùng desired state. Không làm thay trạng thái đã học.

#### REC-03 — DELETE /me/recommendation-feedback/{meaningId}

- **Input:** If-Match khi feedback tồn tại.
- **Luồng nghiệp vụ:**
  1. Load key của sub
  2. Nếu vắng trả 204
  3. Kiểm tra version và xóa feedback
  4. Nội dung có thể được gợi ý lại nếu còn đủ điều kiện.
- **Response:** 204.
- **Lỗi riêng:** 412 feedback_conflict; 428 missing_precondition khi cần xóa.
- **Transaction / replay:** Idempotent; không xóa Meaning hay saved word.

#### REC-04 — GET /me/recommendation-feedback

- **Input:** meaningId?,activeOnly=true,page,pageSize.
- **Permission:** Recommendation:read.
- **Luồng nghiệp vụ:** lọc feedback UserId=sub → lọc ID/hạn → lấy nhãn từ được đọc và version → paging.
- **Response:** 200 List<FeedbackDto>, kèm word/meaning để nhận diện.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only. API này cung cấp rowVersion để sửa/xóa feedback sau khi reload; không bắt FE giữ record đã ẩn vĩnh viễn trong bộ nhớ.

**Lưu ý controller:** FE hiện chưa có nút ẩn gợi ý hoặc hiển thị reason cá nhân hóa; cần thêm control khi dùng REC-02/03. TimeProvider quyết định now, FE không được đặt DueAt của lịch học qua feedback.

### 8.15 ComparisonsController

**Route gốc:** /comparisons. **Phục vụ:** Hai panel So sánh từ và ghi chú biên tập.

**Bảng liên quan:** app.VocabularyMeanings, app.Vocabularies, app.ComparisonNotes, app.UserVocabularies.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| COMP-01 | GET /comparisons | CompareMeaningsQuery | Comparison:read |

#### COMP-01 — GET /comparisons

- **Input:** leftMeaningId,rightMeaningId khác nhau.
- **Luồng nghiệp vụ:**
  1. Validate hai ID
  2. Authorize từng nghĩa: System Published hoặc Personal owned; mục archive đã lưu chỉ đọc snapshot theo policy
  3. Tải hai DTO và saved flags
  4. Tìm note Published hai hướng bằng cặp MeaningId, note chỉ trả khi nguồn còn hợp lệ
  5. Map explanations gắn MeaningId để swap đúng.
- **Response:** 200 ComparisonDto; note=null nếu chưa biên soạn.
- **Lỗi riêng:** 400 same_meaning; 404 meaning_not_readable.
- **Transaction / replay:** Read-only; không auto-save và không tạo giải thích AI.

### 8.16 DataExportController

**Route gốc:** /me/export. **Phục vụ:** Xuất dữ liệu cá nhân đầy đủ thay vì chỉ các trang FE đang tải.

**Bảng liên quan:** app.UserPreferences, app.UserVocabularies, app.Vocabularies, app.VocabularyMeanings, app.VocabularyGroups, app.PersonalGroupWords, app.ReviewLogs, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| EXPORT-01 | GET /me/export | ExportMyDataQuery | DataExport:read |

#### EXPORT-01 — GET /me/export

- **Input:** format=json; includeReviews=true mặc định.
- **Luồng nghiệp vụ:**
  1. Authorize current user và quota export
  2. Dùng snapshot nhất quán, đọc preferences/kho/từ riêng/nhóm/membership/reviews của sub
  3. Map schemaVersion và loại secrets/role grants
  4. Kiểm tra giới hạn kích thước; sinh file
  5. Ghi audit Generated theo metadata, không ghi payload
  6. Trả attachment no-store.
- **Response:** 200 application/json attachment, ExportDto; filename chứa ngày.
- **Lỗi riêng:** 400 unsupported_format; 422 export_too_large; 429 export_rate_limit.
- **Transaction / replay:** Không tạo business entity; snapshot transaction ngắn. MVP giới hạn cấu hình, ví dụ 20MB; quá giới hạn phải dùng export async thiết kế sau, không cắt dữ liệu âm thầm.

**Lưu ý controller:** Chỉ xuất dữ liệu tài khoản và snapshot cá nhân được phép; không export toàn bộ catalog chung/quyền quản trị/credential. Import không nằm trong MVP và file JSON không được dùng để tự cấp role.

### 8.17 AdminTopicsController

**Route gốc:** /admin/topics. **Phục vụ:** Biên tập taxonomy; FE hiện chưa có trang riêng.

**Bảng liên quan:** app.Topics, app.Vocabularies, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| ATOP-01 | GET /admin/topics | GetAdminTopicsQuery | SystemTopic:read |
| ATOP-02 | GET /admin/topics/{topicId} | GetAdminTopicQuery | SystemTopic:read |
| ATOP-03 | POST /admin/topics | CreateSystemTopicCommand | SystemTopic:create |
| ATOP-04 | PATCH /admin/topics/{topicId} | UpdateSystemTopicCommand | SystemTopic:update |
| ATOP-05 | DELETE /admin/topics/{topicId} | ArchiveSystemTopicCommand | SystemTopic:archive |
| ATOP-06 | POST /admin/topics/{topicId}/restore | RestoreSystemTopicCommand | SystemTopic:restore |

#### ATOP-01 — GET /admin/topics

- **Input:** search?,includeArchived?,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Kiểm tra quyền biên tập
  2. Query cả active/archive theo filter
  3. Paging và map DTO.
- **Response:** 200 List<AdminTopicDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only.

#### ATOP-02 — GET /admin/topics/{topicId}

- **Input:** topicId.
- **Luồng nghiệp vụ:**
  1. Load topic kể cả archived
  2. Map metadata/version và số nội dung tham chiếu.
- **Response:** 200 AdminTopicDto + ETag.
- **Lỗi riêng:** 404 topic_not_found.
- **Transaction / replay:** Read-only.

#### ATOP-03 — POST /admin/topics

- **Input:** code,name,description?,sortOrder; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Validate code/name
  2. Unique code và tên active
  3. Tạo Topic
  4. Ghi audit/receipt
  5. Commit.
- **Response:** 201 AdminTopicDto.
- **Lỗi riêng:** 400 validation; 409 code_or_name_exists/idempotency_conflict.
- **Transaction / replay:** Transaction topic+audit+receipt.

#### ATOP-04 — PATCH /admin/topics/{topicId}

- **Input:** name?,description?,sortOrder?; If-Match.
- **Luồng nghiệp vụ:**
  1. Load/version
  2. Code đã dùng giữ ổn định
  3. Sửa allowlist
  4. Audit
  5. Commit.
- **Response:** 200 AdminTopicDto.
- **Lỗi riêng:** 404 not_found; 409 name_exists; 412 conflict.
- **Transaction / replay:** Transaction; đổi tên không đổi ID hoặc membership.

#### ATOP-05 — DELETE /admin/topics/{topicId}

- **Input:** If-Match khi active.
- **Luồng nghiệp vụ:**
  1. Archive topic
  2. Giữ Vocabulary.TopicId để không mất label lịch sử
  3. Audit và commit.
- **Response:** 204.
- **Lỗi riêng:** 404 not_found; 412 conflict.
- **Transaction / replay:** Idempotent archive; không cascade từ.

#### ATOP-06 — POST /admin/topics/{topicId}/restore

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Kiểm tra tên active không trùng
  2. Restore topic
  3. Audit và commit.
- **Response:** 200 AdminTopicDto.
- **Lỗi riêng:** 404 not_found; 409 name_exists; 412 conflict.
- **Transaction / replay:** Transaction.

### 8.18 AdminVocabulariesController

**Route gốc:** /admin/vocabularies. **Phục vụ:** Màn quản trị từ hệ thống hiện có; biên tập root và xuất bản.

**Bảng liên quan:** app.Vocabularies, app.VocabularyMeanings, app.VocabularyPronunciations, app.AuditLogs, app.IdempotencyRecords.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| AVOC-01 | GET /admin/vocabularies | GetAdminVocabularyListQuery | SystemVocabulary:read |
| AVOC-02 | GET /admin/vocabularies/{vocabularyId} | GetAdminVocabularyDetailQuery | SystemVocabulary:read |
| AVOC-03 | POST /admin/vocabularies | CreateSystemVocabularyCommand | SystemVocabulary:create |
| AVOC-04 | PATCH /admin/vocabularies/{vocabularyId} | UpdateSystemVocabularyCommand | SystemVocabulary:update; thêm SystemVocabulary:publish nếu đang Published |
| AVOC-05 | DELETE /admin/vocabularies/{vocabularyId} | ArchiveSystemVocabularyCommand | SystemVocabulary:archive |
| AVOC-06 | POST /admin/vocabularies/{vocabularyId}/restore | RestoreSystemVocabularyCommand | SystemVocabulary:restore |
| AVOC-07 | POST /admin/vocabularies/{vocabularyId}/publish | PublishSystemVocabularyCommand | SystemVocabulary:publish |

#### AVOC-01 — GET /admin/vocabularies

- **Input:** search?,status?,topicId?,level?,page,pageSize,sort.
- **Luồng nghiệp vụ:**
  1. Query Scope=System, cho phép Draft/Published/Archived theo quyền
  2. Projection parent + tóm tắt meanings/version
  3. Paging.
- **Response:** 200 List<AdminVocabularyDto>.
- **Lỗi riêng:** 400 invalid_filter/sort.
- **Transaction / replay:** Read-only; Learner Catalog:read không vào được route này.

#### AVOC-02 — GET /admin/vocabularies/{vocabularyId}

- **Input:** vocabularyId.
- **Luồng nghiệp vụ:**
  1. Load System aggregate kể cả archive
  2. Lấy children và version đúng từng đối tượng
  3. Map DTO/allowedActions.
- **Response:** 200 AdminVocabularyDetailDto + ETag root.
- **Lỗi riêng:** 404 system_vocabulary_not_found.
- **Transaction / replay:** Read-only; không trả note/progress của users.

#### AVOC-03 — POST /admin/vocabularies

- **Input:** lemma,language,topicId?,source metadata,editorialPriority?,meanings[1..20],pronunciations?; Idempotency-Key. allowDuplicateMeaning=false mặc định; true chỉ sau xác nhận chủ động.
- **Luồng nghiệp vụ:**
  1. Validate taxonomy và child payload
  2. Tạo Scope=System,Owner=null,Status=Draft
  3. Tạo meanings/pronunciations có kiểm soát
  4. Audit và receipt
  5. Commit.
- **Response:** 201 AdminVocabularyDetailDto + Location.
- **Lỗi riêng:** 400 validation; 404 topic_not_found; 409 idempotency_conflict/duplicate_candidate_requires_confirmation.
- **Transaction / replay:** Transaction aggregate+audit+receipt. Không Published ngay và không tạo UserVocabulary.

#### AVOC-04 — PATCH /admin/vocabularies/{vocabularyId}

- **Input:** If-Match root; lemma?,topicId?,sourceUrl?,sourceLicense?,editorialPriority?.
- **Luồng nghiệp vụ:**
  1. Load System root/version
  2. Nếu live Published, kiểm tra cả update+publish để không vượt quyền xuất bản
  3. Sửa metadata whitelist; thay lemma làm tăng version nội dung liên quan
  4. Audit before/after an toàn
  5. Commit.
- **Response:** 200 AdminVocabularyDetailDto.
- **Lỗi riêng:** 404 not_found; 403 publish_required_for_live_edit; 400 validation; 412 conflict.
- **Transaction / replay:** Transaction root+version children+audit. Meanings/IPA dùng controller con, không xóa child vì thiếu field trong PATCH.

#### AVOC-05 — DELETE /admin/vocabularies/{vocabularyId}

- **Input:** If-Match khi chưa Archived.
- **Luồng nghiệp vụ:**
  1. Load System
  2. Archive và audit
  3. Giữ Meanings, UserVocabulary snapshots, logs và links hệ thống
  4. Query public bỏ nguồn này khỏi khám phá/queue.
- **Response:** 204.
- **Lỗi riêng:** 404 not_found; 412 conflict.
- **Transaction / replay:** Transaction; không xóa kho/lịch sử người học. Phiên có nguồn mất khả dụng phải skip rõ.

#### AVOC-06 — POST /admin/vocabularies/{vocabularyId}/restore

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Load Archived
  2. Restore về Draft, không tự xuất bản
  3. Không tự unarchive Meaning đã archive riêng
  4. Audit và commit.
- **Response:** 200 AdminVocabularyDetailDto.
- **Lỗi riêng:** 404 not_found; 409 invalid_state; 412 conflict.
- **Transaction / replay:** Transaction; cần Publish riêng để trở lại catalog.

#### AVOC-07 — POST /admin/vocabularies/{vocabularyId}/publish

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Load/version
  2. Kiểm tra ít nhất một Meaning active, text/level hợp lệ, nguồn và URL hợp lệ
  3. Không tự đánh dấu có license khi chưa có nguồn
  4. Đặt Published/PublishedAt, audit
  5. Commit.
- **Response:** 200 AdminVocabularyDetailDto.
- **Lỗi riêng:** 404 not_found; 409 no_active_meaning/invalid_state; 400 publish_validation; 412 conflict.
- **Transaction / replay:** Transaction; Published rồi cùng desired state có thể trả 200, không tạo bản ghi học.

**Lưu ý controller:** Thiết kế chọn draft create và publish command riêng, khác prototype tạo published=true ngay. Sửa live Published đòi thêm publish; editor chỉ có update có thể sửa Draft. Chưa có workflow revision duyệt nhiều cấp; không giả rằng sửa Draft song song một bản Published đã có version staging.

### 8.19 AdminMeaningsController

**Route gốc:** /admin/vocabularies/{vocabularyId}/meanings. **Phục vụ:** CRUD nghĩa con của từ hệ thống; hỗ trợ một từ nhiều nghĩa.

**Bảng liên quan:** app.VocabularyMeanings, app.Vocabularies, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| AMEAN-01 | POST /admin/vocabularies/{vocabularyId}/meanings | CreateSystemMeaningCommand | SystemVocabulary:update; thêm publish nếu parent Published |
| AMEAN-02 | PATCH /admin/vocabularies/{vocabularyId}/meanings/{meaningId} | UpdateSystemMeaningCommand | SystemVocabulary:update; thêm publish nếu parent Published |
| AMEAN-03 | DELETE /admin/vocabularies/{vocabularyId}/meanings/{meaningId} | ArchiveSystemMeaningCommand | SystemVocabulary:archive |
| AMEAN-04 | POST /admin/vocabularies/{vocabularyId}/meanings/{meaningId}/restore | RestoreSystemMeaningCommand | SystemVocabulary:restore; thêm publish nếu parent Published |

#### AMEAN-01 — POST /admin/vocabularies/{vocabularyId}/meanings

- **Input:** If-Match Vocabulary; partOfSpeech,text,meaningLanguage,level,example?,translation?,sortOrder; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Load System parent/version
  2. Kiểm tra quyền thay nội dung live
  3. Validate nghĩa
  4. Insert ContentVersion=1, touch root
  5. Audit/receipt và commit.
- **Response:** 201 MeaningDetailDto + rootRowVersion.
- **Lỗi riêng:** 404 parent_not_found; 403 publish_required; 400 validation; 412 conflict; 409 idempotency_conflict.
- **Transaction / replay:** Transaction child+root+audit+receipt.

#### AMEAN-02 — PATCH /admin/vocabularies/{vocabularyId}/meanings/{meaningId}

- **Input:** If-Match Vocabulary; field nghĩa/ví dụ/trình độ được phép.
- **Luồng nghiệp vụ:**
  1. Kiểm tra Meaning thuộc System parent
  2. Validate version/quyền
  3. Nếu đổi nghĩa bản chất, yêu cầu Meaning mới thay vì tái dùng ID
  4. Sửa và tăng ContentVersion, touch root
  5. Audit và commit.
- **Response:** 200 MeaningDetailDto + rootRowVersion.
- **Lỗi riêng:** 404 parent_child_mismatch; 403 publish_required; 409 meaning_identity_change_requires_new; 412 conflict.
- **Transaction / replay:** Transaction; các session snapshot cũ không bị rewrite.

#### AMEAN-03 — DELETE /admin/vocabularies/{vocabularyId}/meanings/{meaningId}

- **Input:** If-Match Vocabulary.
- **Luồng nghiệp vụ:**
  1. Load đúng parent/child
  2. Nếu là Meaning active cuối của parent Published, từ chối để phải archive parent trước
  3. Archive Meaning, touch root
  4. Audit và commit.
- **Response:** 204.
- **Lỗi riêng:** 404 mismatch; 409 last_published_meaning; 412 conflict.
- **Transaction / replay:** Idempotent child archive; không xóa saved/logs.

#### AMEAN-04 — POST /admin/vocabularies/{vocabularyId}/meanings/{meaningId}/restore

- **Input:** If-Match Vocabulary.
- **Luồng nghiệp vụ:**
  1. Load archived child của System parent
  2. Kiểm tra quyền vì restore có thể lộ nội dung live
  3. Unarchive child, tăng ContentVersion và root version
  4. Audit/commit.
- **Response:** 200 MeaningDetailDto + rootRowVersion.
- **Lỗi riêng:** 404 mismatch; 403 publish_required; 412 conflict.
- **Transaction / replay:** Transaction; không tự khôi phục mục đã bỏ lưu.

**Lưu ý controller:** Đọc nghĩa quản trị đã có trong AVOC-02. Mọi write con dùng If-Match của Vocabulary root, không dùng nhầm ETag của saved item.

### 8.20 AdminPronunciationsController

**Route gốc:** /admin/vocabularies/{vocabularyId}/pronunciations. **Phục vụ:** CRUD IPA/audio metadata của từ hệ thống; không sinh TTS.

**Bảng liên quan:** app.VocabularyPronunciations, app.Vocabularies, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| APRON-01 | POST /admin/vocabularies/{vocabularyId}/pronunciations | CreatePronunciationCommand | SystemVocabulary:update; thêm publish nếu parent Published |
| APRON-02 | PATCH /admin/vocabularies/{vocabularyId}/pronunciations/{pronunciationId} | UpdatePronunciationCommand | SystemVocabulary:update; thêm publish nếu parent Published |
| APRON-03 | DELETE /admin/vocabularies/{vocabularyId}/pronunciations/{pronunciationId} | ArchivePronunciationCommand | SystemVocabulary:archive |

#### APRON-01 — POST /admin/vocabularies/{vocabularyId}/pronunciations

- **Input:** If-Match Vocabulary; accent,ipa?,audioUrl?,audioProvider?,audioLicense?,isPrimary; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Load parent và validate accent
  2. URL chỉ nguồn hợp lệ/được duyệt, không server fetch tùy ý
  3. Đảm bảo IPA hoặc audio; unique accent
  4. Nếu primary mới thì hạ primary cũ trong transaction
  5. Touch root, audit/receipt và commit.
- **Response:** 201 PronunciationDto + rootRowVersion.
- **Lỗi riêng:** 400 invalid_accent/url; 404 parent; 409 accent_exists; 403 publish_required; 412 conflict.
- **Transaction / replay:** Transaction children+root; không trả URL riêng tư công khai.

#### APRON-02 — PATCH /admin/vocabularies/{vocabularyId}/pronunciations/{pronunciationId}

- **Input:** If-Match Vocabulary; ipa?,audio metadata?,isPrimary?.
- **Luồng nghiệp vụ:**
  1. Xác nhận child thuộc parent
  2. Validate version/quyền và dữ liệu
  3. Sửa/đổi primary có kiểm soát
  4. Touch root, audit, commit.
- **Response:** 200 PronunciationDto + rootRowVersion.
- **Lỗi riêng:** 404 mismatch; 400 validation; 403 publish_required; 412 conflict.
- **Transaction / replay:** Transaction; không thay lịch học chỉ vì đổi accent ưu tiên.

#### APRON-03 — DELETE /admin/vocabularies/{vocabularyId}/pronunciations/{pronunciationId}

- **Input:** If-Match Vocabulary.
- **Luồng nghiệp vụ:**
  1. Load đúng parent/child
  2. Archive phiên âm; nếu primary thì chọn fallback hợp lệ hoặc không có
  3. Touch root/audit
  4. Commit.
- **Response:** 204.
- **Lỗi riêng:** 404 mismatch; 412 conflict.
- **Transaction / replay:** Idempotent archive; không cấm học khi IPA/audio không còn, FE dùng word/TTS.

**Lưu ý controller:** MVP không có upload audio tự do hoặc public endpoint tạo TTS. Audio ngoài cần license/allowlist; nếu dùng private object storage sau này cần endpoint authorize/signed URL riêng.

### 8.21 AdminSystemGroupsController

**Route gốc:** /admin/system-groups. **Phục vụ:** Biên tập bộ từ hệ thống, nội dung và xuất bản; FE quản trị bộ chưa dựng.

**Bảng liên quan:** app.VocabularyGroups, app.SystemGroupWords, app.VocabularyMeanings, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| ASG-01 | GET /admin/system-groups | GetAdminSystemGroupsQuery | SystemGroup:read |
| ASG-02 | GET /admin/system-groups/{groupId} | GetAdminSystemGroupQuery | SystemGroup:read |
| ASG-03 | POST /admin/system-groups | CreateSystemGroupCommand | SystemGroup:create |
| ASG-04 | PATCH /admin/system-groups/{groupId} | UpdateSystemGroupCommand | SystemGroup:update; thêm publish nếu Published |
| ASG-05 | DELETE /admin/system-groups/{groupId} | ArchiveSystemGroupCommand | SystemGroup:archive |
| ASG-06 | POST /admin/system-groups/{groupId}/restore | RestoreSystemGroupCommand | SystemGroup:restore |
| ASG-07 | POST /admin/system-groups/{groupId}/publish | PublishSystemGroupCommand | SystemGroup:publish |
| ASG-08 | POST /admin/system-groups/{groupId}/words | AddSystemGroupWordsCommand | SystemGroup:addWord; thêm publish nếu group Published |
| ASG-09 | DELETE /admin/system-groups/{groupId}/words/{meaningId} | RemoveSystemGroupWordCommand | SystemGroup:removeWord; thêm publish nếu group Published |

#### ASG-01 — GET /admin/system-groups

- **Input:** search?,status?,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Query Scope System theo quyền
  2. Count total/eligible members
  3. Map list và versions.
- **Response:** 200 List<AdminSystemGroupDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only.

#### ASG-02 — GET /admin/system-groups/{groupId}

- **Input:** groupId; paging members.
- **Luồng nghiệp vụ:**
  1. Load System group mọi trạng thái
  2. Lấy members và availability
  3. Map details.
- **Response:** 200 AdminSystemGroupDetailDto + ETag.
- **Lỗi riêng:** 404 group_not_found.
- **Transaction / replay:** Read-only.

#### ASG-03 — POST /admin/system-groups

- **Input:** name,description?,color; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Validate/unique tên System
  2. Tạo Draft Owner=null
  3. Audit/receipt
  4. Commit.
- **Response:** 201 AdminSystemGroupDto.
- **Lỗi riêng:** 400 validation; 409 name_exists/idempotency_conflict.
- **Transaction / replay:** Transaction group+audit+receipt.

#### ASG-04 — PATCH /admin/system-groups/{groupId}

- **Input:** If-Match; name?,description?,color?.
- **Luồng nghiệp vụ:**
  1. Load System/version
  2. Kiểm tra quyền live
  3. Sửa metadata
  4. Audit/commit.
- **Response:** 200 AdminSystemGroupDto.
- **Lỗi riêng:** 404 not_found; 403 publish_required; 409 name_exists; 412 conflict.
- **Transaction / replay:** Transaction.

#### ASG-05 — DELETE /admin/system-groups/{groupId}

- **Input:** If-Match khi active.
- **Luồng nghiệp vụ:**
  1. Archive System group
  2. Giữ links phục vụ biên tập/restore, không đụng UserVocabulary
  3. Audit/commit.
- **Response:** 204.
- **Lỗi riêng:** 404 not_found; 412 conflict.
- **Transaction / replay:** Idempotent archive; khác nhóm cá nhân: links System giữ lại.

#### ASG-06 — POST /admin/system-groups/{groupId}/restore

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Kiểm tra tên chưa bị nhóm khác dùng
  2. Restore Draft với links cũ
  3. Audit/commit.
- **Response:** 200 AdminSystemGroupDto.
- **Lỗi riêng:** 404 not_found; 409 name_exists; 412 conflict.
- **Transaction / replay:** Transaction; publish riêng kiểm tra lại toàn bộ thành viên.

#### ASG-07 — POST /admin/system-groups/{groupId}/publish

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Load version
  2. Yêu cầu ít nhất một member; mọi member được chọn phải là Meaning System active thuộc Vocabulary Published
  3. Đặt Published, audit và commit.
- **Response:** 200 AdminSystemGroupDto.
- **Lỗi riêng:** 404 group; 409 empty_group/ineligible_members; 412 conflict.
- **Transaction / replay:** Transaction; nếu nội dung bị archive sau đó, public query lọc lại, không giữ count giả.

#### ASG-08 — POST /admin/system-groups/{groupId}/words

- **Input:** If-Match group; meanings[{meaningId,position}] 1..100.
- **Luồng nghiệp vụ:**
  1. Load System group/version
  2. Validate nghĩa System và quyền live
  3. Upsert link theo PK, cập nhật vị trí có chủ đích
  4. Touch group/audit
  5. Commit.
- **Response:** 200 {addedCount,updatedCount,group}.
- **Lỗi riêng:** 404 group/meaning; 409 private_or_ineligible_meaning; 403 publish_required; 412 conflict.
- **Transaction / replay:** All-or-nothing batch; không tạo UserVocabulary.

#### ASG-09 — DELETE /admin/system-groups/{groupId}/words/{meaningId}

- **Input:** If-Match group.
- **Luồng nghiệp vụ:**
  1. Load đúng group
  2. Nếu Published và xóa thành viên hợp lệ cuối thì yêu cầu archive nhóm trước
  3. Remove link nếu có
  4. Touch root/audit
  5. Commit.
- **Response:** 204.
- **Lỗi riêng:** 404 group; 409 last_published_member; 403 publish_required; 412 conflict.
- **Transaction / replay:** Idempotent khi link không còn; không bỏ lưu từ của bất kỳ user nào.

### 8.22 AdminComparisonNotesController

**Route gốc:** /admin/comparison-notes. **Phục vụ:** Biên soạn nội dung khác biệt cho So sánh; FE CRUD phần này chưa có.

**Bảng liên quan:** app.ComparisonNotes, app.VocabularyMeanings, app.Vocabularies, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| ACOMP-01 | GET /admin/comparison-notes | GetAdminComparisonNotesQuery | ComparisonNote:read |
| ACOMP-02 | GET /admin/comparison-notes/{noteId} | GetAdminComparisonNoteQuery | ComparisonNote:read |
| ACOMP-03 | POST /admin/comparison-notes | CreateComparisonNoteCommand | ComparisonNote:create |
| ACOMP-04 | PATCH /admin/comparison-notes/{noteId} | UpdateComparisonNoteCommand | ComparisonNote:update; thêm publish nếu đang Published |
| ACOMP-05 | DELETE /admin/comparison-notes/{noteId} | ArchiveComparisonNoteCommand | ComparisonNote:archive |
| ACOMP-06 | POST /admin/comparison-notes/{noteId}/restore | RestoreComparisonNoteCommand | ComparisonNote:restore |
| ACOMP-07 | POST /admin/comparison-notes/{noteId}/publish | PublishComparisonNoteCommand | ComparisonNote:publish |

#### ACOMP-01 — GET /admin/comparison-notes

- **Input:** status?,search?,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Query note theo filter
  2. Lấy tên hai nghĩa để quản trị nhận diện
  3. Paging.
- **Response:** 200 List<AdminComparisonNoteDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only.

#### ACOMP-02 — GET /admin/comparison-notes/{noteId}

- **Input:** noteId.
- **Luồng nghiệp vụ:**
  1. Load note/version và metadata hai nghĩa
  2. Map đầy đủ giải thích gắn MeaningId.
- **Response:** 200 AdminComparisonNoteDto + ETag.
- **Lỗi riêng:** 404 note_not_found.
- **Transaction / replay:** Read-only.

#### ACOMP-03 — POST /admin/comparison-notes

- **Input:** leftMeaningId,rightMeaningId,title,leftExplanation,rightExplanation,pattern?,tip?,limitation?; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Validate hai Meaning System khác nhau
  2. Kiểm tra unique cặp canonical SQL kể cả cặp đảo/đã archive
  3. Tạo Draft
  4. Audit/receipt và commit.
- **Response:** 201 AdminComparisonNoteDto.
- **Lỗi riêng:** 400 same_meaning/validation; 404 source_not_found; 409 pair_exists/idempotency_conflict.
- **Transaction / replay:** Transaction. Cặp tồn tại archive thì restore/sửa thay vì tạo bản trùng.

#### ACOMP-04 — PATCH /admin/comparison-notes/{noteId}

- **Input:** If-Match; title/explanations/pattern/tip/limitation; không đổi cặp bằng PATCH.
- **Luồng nghiệp vụ:**
  1. Load/version
  2. Check quyền live
  3. Sửa text theo MeaningId gốc
  4. Audit/commit.
- **Response:** 200 AdminComparisonNoteDto.
- **Lỗi riêng:** 404 not_found; 403 publish_required; 400 validation; 412 conflict.
- **Transaction / replay:** Transaction; muốn cặp khác tạo note khác.

#### ACOMP-05 — DELETE /admin/comparison-notes/{noteId}

- **Input:** If-Match khi chưa archive.
- **Luồng nghiệp vụ:**
  1. Archive note
  2. Ghi audit
  3. Public comparison trả note=null nếu không còn note Published.
- **Response:** 204.
- **Lỗi riêng:** 404 not_found; 412 conflict.
- **Transaction / replay:** Idempotent archive.

#### ACOMP-06 — POST /admin/comparison-notes/{noteId}/restore

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Load archive
  2. Restore Draft
  3. Audit/commit.
- **Response:** 200 AdminComparisonNoteDto.
- **Lỗi riêng:** 404 not_found; 409 invalid_state; 412 conflict.
- **Transaction / replay:** Transaction; không tự publish.

#### ACOMP-07 — POST /admin/comparison-notes/{noteId}/publish

- **Input:** If-Match.
- **Luồng nghiệp vụ:**
  1. Validate note đủ nội dung
  2. Cả hai Meaning System active thuộc Vocabulary Published
  3. Set Published/time
  4. Audit/commit.
- **Response:** 200 AdminComparisonNoteDto.
- **Lỗi riêng:** 404 not_found; 409 source_not_published/invalid_state; 412 conflict.
- **Transaction / replay:** Transaction; không xuất bản lời giải thích từ dữ liệu riêng của người dùng.

### 8.23 AdminDailyWordsController

**Route gốc:** /admin/daily-words. **Phục vụ:** Lịch nội dung từ trong ngày; thay phần serendipity gắn cứng ở Tổng quan.

**Bảng liên quan:** app.DailyWords, app.VocabularyMeanings, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| ADAY-01 | GET /admin/daily-words | GetDailyWordSchedulesQuery | DailyWord:read |
| ADAY-02 | GET /admin/daily-words/{dailyWordId} | GetDailyWordScheduleQuery | DailyWord:read |
| ADAY-03 | POST /admin/daily-words | CreateDailyWordScheduleCommand | DailyWord:create |
| ADAY-04 | PATCH /admin/daily-words/{dailyWordId} | UpdateDailyWordScheduleCommand | DailyWord:update |
| ADAY-05 | DELETE /admin/daily-words/{dailyWordId} | DisableDailyWordScheduleCommand | DailyWord:delete |

#### ADAY-01 — GET /admin/daily-words

- **Input:** from,to,language=en,page,pageSize; cửa sổ tối đa 366 ngày.
- **Luồng nghiệp vụ:**
  1. Query lịch theo local date/language
  2. Join thông tin nghĩa và availability
  3. Paging.
- **Response:** 200 List<DailyWordDto>.
- **Lỗi riêng:** 400 invalid_range.
- **Transaction / replay:** Read-only.

#### ADAY-02 — GET /admin/daily-words/{dailyWordId}

- **Input:** dailyWordId.
- **Luồng nghiệp vụ:**
  1. Load lịch và source state
  2. Map version.
- **Response:** 200 DailyWordDto + ETag.
- **Lỗi riêng:** 404 schedule_not_found.
- **Transaction / replay:** Read-only.

#### ADAY-03 — POST /admin/daily-words

- **Input:** language,localDate,meaningId,caption?,isEnabled=true; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Validate ngày/ngôn ngữ và Meaning System Published
  2. Unique language+date
  3. Tạo lịch và audit/receipt
  4. Commit.
- **Response:** 201 DailyWordDto.
- **Lỗi riêng:** 400 validation; 404 meaning; 409 date_exists/idempotency_conflict.
- **Transaction / replay:** Transaction; nếu đã có lịch disabled thì sửa lại, không tạo trùng.

#### ADAY-04 — PATCH /admin/daily-words/{dailyWordId}

- **Input:** If-Match; meaningId?,caption?,isEnabled?; giữ language/date ổn định.
- **Luồng nghiệp vụ:**
  1. Load/version
  2. Nếu đổi source hoặc bật lịch, validate source Published
  3. Sửa allowlist
  4. Audit/commit.
- **Response:** 200 DailyWordDto.
- **Lỗi riêng:** 404 not_found; 409 source_not_published; 412 conflict.
- **Transaction / replay:** Transaction; ngày khác là lịch khác.

#### ADAY-05 — DELETE /admin/daily-words/{dailyWordId}

- **Input:** If-Match khi đang enabled.
- **Luồng nghiệp vụ:**
  1. Set IsEnabled=false
  2. Audit/commit
  3. Dashboard dùng fallback/null theo policy.
- **Response:** 204.
- **Lỗi riêng:** 404 not_found; 412 conflict.
- **Transaction / replay:** Idempotent tắt lịch, không xóa Meaning.

### 8.24 AdminUsersController

**Route gốc:** /admin/users. **Phục vụ:** Quản lý profile tài khoản, trạng thái, role và thu hồi phiên; không đọc kho cá nhân.

**Bảng liên quan:** identity.Users, identity.UserRoles, identity.Roles, identity.AuthSessions, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| AUSER-01 | GET /admin/users | GetAdminUsersQuery | User:read |
| AUSER-02 | GET /admin/users/{userId} | GetAdminUserQuery | User:read |
| AUSER-03 | PATCH /admin/users/{userId}/status | SetUserStatusCommand | User:updateStatus |
| AUSER-04 | PUT /admin/users/{userId}/roles | SetUserRolesCommand | UserRole:manage |
| AUSER-05 | POST /admin/users/{userId}/revoke-sessions | AdminRevokeUserSessionsCommand | User:revokeSessions |

#### AUSER-01 — GET /admin/users

- **Input:** search?,isActive?,roleId?,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Query user theo filter
  2. Projection profile/status/roles cần thiết
  3. Paging, loại passwordHash/stamps/tokens khỏi DTO.
- **Response:** 200 List<AdminUserDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only; không join note/review riêng.

#### AUSER-02 — GET /admin/users/{userId}

- **Input:** target userId.
- **Luồng nghiệp vụ:**
  1. Load user và roles/status cần quản trị
  2. Map DTO với concurrencyToken an toàn, không lộ secret.
- **Response:** 200 AdminUserDto + ETag Identity ConcurrencyStamp.
- **Lỗi riêng:** 404 user_not_found.
- **Transaction / replay:** Read-only.

#### AUSER-03 — PATCH /admin/users/{userId}/status

- **Input:** isActive,reason; If-Match user concurrency stamp.
- **Luồng nghiệp vụ:**
  1. Khóa điều phối thay đổi quản trị
  2. Kiểm tra không làm mất quản trị cuối
  3. Đổi IsActive, tăng SecurityVersion và ConcurrencyStamp
  4. Nếu khóa: revoke mọi session
  5. Audit và commit.
- **Response:** 200 AdminUserDto.
- **Lỗi riêng:** 404 not_found; 409 last_administrator; 412 conflict; 400 reason_required.
- **Transaction / replay:** Transaction user+sessions+audit; mở khóa không tự khôi phục token đã thu hồi.

#### AUSER-04 — PUT /admin/users/{userId}/roles

- **Input:** roleIds là tập desired state; If-Match user.
- **Luồng nghiệp vụ:**
  1. Khóa điều phối
  2. Validate role tồn tại và chính sách quản trị cuối
  3. Diff UserRoles
  4. Tăng PermissionVersion/ConcurrencyStamp của user nếu thay đổi
  5. Audit và commit.
- **Response:** 200 AdminUserDto với roles/version mới.
- **Lỗi riêng:** 404 user_or_role; 409 last_administrator; 412 conflict.
- **Transaction / replay:** Transaction; không nhận role tại register hoặc profile PATCH.

#### AUSER-05 — POST /admin/users/{userId}/revoke-sessions

- **Input:** reason; If-Match user.
- **Luồng nghiệp vụ:**
  1. Load/version
  2. Revoke mọi session của target
  3. Tăng SecurityVersion/ConcurrencyStamp
  4. Audit
  5. Commit.
- **Response:** 200 {revokedCount,reauthenticationRequired:true}.
- **Lỗi riêng:** 404 user; 400 reason_required; 412 conflict.
- **Transaction / replay:** Transaction; tác vụ bảo mật không sửa password hoặc dữ liệu học.

**Lưu ý controller:** Quản trị cuối được xác định bằng tài khoản active có quyền quản trị hiệu lực cần thiết, không chỉ kiểm tra chuỗi role tên Admin. Khóa điều phối có thể là transaction serializable hoặc database application lock cho các write đặc quyền liên quan.

### 8.25 AdminRolesController

**Route gốc:** /admin/roles. **Phục vụ:** CRUD role tùy biến và thay tập permission.

**Bảng liên quan:** identity.Roles, identity.UserRoles, identity.Permissions, identity.RolePermissions, identity.RoleClaims, identity.Users, app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| AROLE-01 | GET /admin/roles | GetRolesQuery | Role:read |
| AROLE-02 | GET /admin/roles/{roleId} | GetRoleDetailQuery | Role:read |
| AROLE-03 | POST /admin/roles | CreateRoleCommand | Role:create |
| AROLE-04 | PATCH /admin/roles/{roleId} | UpdateRoleCommand | Role:update |
| AROLE-05 | DELETE /admin/roles/{roleId} | DeleteUnusedCustomRoleCommand | Role:delete |
| AROLE-06 | GET /admin/roles/{roleId}/permissions | GetRolePermissionsQuery | Role:read |
| AROLE-07 | PUT /admin/roles/{roleId}/permissions | SetRolePermissionsCommand | RolePermission:manage |

#### AROLE-01 — GET /admin/roles

- **Input:** page,pageSize,search?.
- **Luồng nghiệp vụ:**
  1. List role và số user được gán
  2. Map metadata, không trả thông tin học riêng.
- **Response:** 200 List<RoleDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only.

#### AROLE-02 — GET /admin/roles/{roleId}

- **Input:** roleId.
- **Luồng nghiệp vụ:**
  1. Load role và permission IDs/codes
  2. Map concurrencyToken và isSystem.
- **Response:** 200 RoleDetailDto + ETag Identity ConcurrencyStamp.
- **Lỗi riêng:** 404 role_not_found.
- **Transaction / replay:** Read-only.

#### AROLE-03 — POST /admin/roles

- **Input:** name,description?; Idempotency-Key.
- **Luồng nghiệp vụ:**
  1. Validate tên không dùng tên reserved
  2. RoleManager tạo role custom IsSystem=false
  3. Audit/receipt
  4. Commit.
- **Response:** 201 RoleDto.
- **Lỗi riêng:** 400 validation/reserved_name; 409 role_name_exists/idempotency_conflict.
- **Transaction / replay:** Transaction; tạo role không tự cấp mọi permission.

#### AROLE-04 — PATCH /admin/roles/{roleId}

- **Input:** name?,description?; If-Match role.
- **Luồng nghiệp vụ:**
  1. Load/version
  2. Role system không đổi mã/tên reserved
  3. Sửa metadata, ConcurrencyStamp
  4. Audit/commit; nếu đổi tên role đang có user thì tăng PermissionVersion user liên quan để roles claim mới đúng.
- **Response:** 200 RoleDto.
- **Lỗi riêng:** 404 role; 409 system_role_protected/name_exists; 412 conflict.
- **Transaction / replay:** Transaction role+user versions+audit khi cần.

#### AROLE-05 — DELETE /admin/roles/{roleId}

- **Input:** If-Match role.
- **Luồng nghiệp vụ:**
  1. Load/version, khóa điều phối
  2. Từ chối role system hoặc còn UserRoles
  3. Xóa RolePermissions/RoleClaims được phép rồi role custom
  4. Audit giữ tên/id trước xóa
  5. Commit.
- **Response:** 204.
- **Lỗi riêng:** 404 role; 409 system_role_protected/role_in_use; 412 conflict.
- **Transaction / replay:** Hard delete chỉ role custom chưa được gán; không tự gỡ hàng loạt user.

#### AROLE-06 — GET /admin/roles/{roleId}/permissions

- **Input:** roleId.
- **Luồng nghiệp vụ:**
  1. Load role
  2. Join RolePermissions và catalog active
  3. Map danh sách cùng role concurrencyToken.
- **Response:** 200 {roleId,permissions,concurrencyToken}.
- **Lỗi riêng:** 404 role.
- **Transaction / replay:** Read-only.

#### AROLE-07 — PUT /admin/roles/{roleId}/permissions

- **Input:** permissionIds là tập desired state; If-Match role.
- **Luồng nghiệp vụ:**
  1. Khóa điều phối
  2. Validate permissions được code hỗ trợ, active, không làm mất quyền quản trị cuối
  3. Diff mappings
  4. Tăng PermissionVersion/ConcurrencyStamp mọi user có role này và đổi role stamp
  5. Audit trước/sau
  6. Commit.
- **Response:** 200 RoleDetailDto + affectedUserCount.
- **Lỗi riêng:** 404 role_or_permission; 409 last_administrator/unsupported_permission; 412 conflict.
- **Transaction / replay:** Transaction toàn bộ. JWT pv cũ bị từ chối và refresh lấy quyền mới.

### 8.26 AdminPermissionsController

**Route gốc:** /admin/permissions. **Phục vụ:** Đọc danh mục permission seed để cấu hình role.

**Bảng liên quan:** identity.Permissions.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| APERM-01 | GET /admin/permissions | GetPermissionCatalogQuery | Permission:read |

#### APERM-01 — GET /admin/permissions

- **Input:** resource?,search?,page,pageSize.
- **Luồng nghiệp vụ:**
  1. Query danh mục active và nhóm theo resource nếu FE cần
  2. Trả mã/miêu tả ổn định.
- **Response:** 200 List<PermissionDto>.
- **Lỗi riêng:** 400 invalid_filter.
- **Transaction / replay:** Read-only; không có API tạo permission tùy ý không được code thực thi.

### 8.27 AdminAuditLogsController

**Route gốc:** /admin/audit-logs. **Phục vụ:** Tra cứu thao tác quản trị/bảo mật; không phải đọc dữ liệu học cá nhân.

**Bảng liên quan:** app.AuditLogs.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| AUDIT-01 | GET /admin/audit-logs | GetAuditLogQuery | AuditLog:read |

#### AUDIT-01 — GET /admin/audit-logs

- **Input:** from,to,actorId?,resource?,action?,outcome?,traceId?,page,pageSize; mặc định 30 ngày, tối đa 366 ngày.
- **Luồng nghiệp vụ:**
  1. Authorize
  2. Validate range/filters
  3. Query index phù hợp
  4. Map whitelist audit fields, redaction nếu cần
  5. Paging.
- **Response:** 200 List<AuditLogDto>.
- **Lỗi riêng:** 400 invalid_range/filter.
- **Transaction / replay:** Read-only; không có endpoint sửa/xóa audit trong CRUD ứng dụng.

### 8.28 HealthController

**Route gốc:** /health. **Phục vụ:** API vận hành tối thiểu; không phải chức năng mới của 9 màn hình.

**Bảng liên quan:** Không đọc bảng nghiệp vụ; health probe kết nối DB.

| Mã | Method / route | Command hoặc Query | Permission |
|---|---|---|---|
| HEALTH-01 | GET /health/live | HealthCheckService (không CQRS nghiệp vụ) | Public, chỉ status |
| HEALTH-02 | GET /health/ready | HealthCheckService (không CQRS nghiệp vụ) | Public status tối thiểu; ingress có thể giới hạn probe |

#### HEALTH-01 — GET /health/live

- **Input:** Không input business.
- **Luồng nghiệp vụ:**
  1. Kiểm tra tiến trình host còn sống
  2. Không truy vấn dữ liệu học
  3. Trả status tối thiểu.
- **Response:** 200 {status:Healthy}.
- **Lỗi riêng:** 503 nếu host không phục vụ được.
- **Transaction / replay:** Không ghi dữ liệu.

#### HEALTH-02 — GET /health/ready

- **Input:** Không input business.
- **Luồng nghiệp vụ:**
  1. Kiểm tra kết nối DB/schema cần thiết theo health check
  2. Trả ready/unavailable không kèm connection string/schema chi tiết.
- **Response:** 200 ready hoặc 503 unavailable.
- **Lỗi riêng:** 503 dependency_unavailable.
- **Transaction / replay:** Read-only SELECT/probe tối thiểu, không chạy migration trong health check.

**Lưu ý controller:** Toàn route vẫn dưới /api/v1 theo quy ước tài liệu; infrastructure có thể map lại health ở ingress với cấu hình rõ ràng. Health không bắt buộc qua MediatR vì không phải use case nghiệp vụ.

## 9. Thuật toán và các luồng phân tích

### 9.1 Scheduler MVP version mvp-1

Đây là quy tắc sản phẩm đề xuất, không phải kết quả đánh giá khoa học hoặc triển khai đầy đủ một thuật toán spaced repetition có tên.

| Rating | NextIntervalDays | NextDueAtUtc | ConsecutiveRecall | NextState |
|---|---|---|---|---|
| Again | 0 | now + 10 phút | 0 | Learning |
| Hard | min(180,max(1,roundPositive(oldInterval×1.2))) | now + interval ngày | 0 | Learning |
| Good | min(180,max(1,roundPositive(oldInterval×2))) | now + interval ngày | old+1 | Mastered nếu chuỗi≥3, còn lại Learning |
| Easy | min(180,max(3,roundPositive(oldInterval×3))) | now + interval ngày | old+1 | Mastered nếu chuỗi≥3, còn lại Learning |

roundPositive(x)=floor(x+0.5) cho số không âm; khi dùng Math.Round C# phải chọn rounding tương ứng, không mặc định banker's rounding. Từ mới interval=1, due=now. ReviewedAt dùng một giá trị TimeProvider.UtcNow cho toàn transaction. ReviewCount tăng 1, LapseCount tăng khi Again, LastReviewedAt=now.

State Mastered là mốc tự đánh giá, có thể quay lại Learning khi Again/Hard; không khẳng định nhớ vĩnh viễn. AllSaved/Selected cho phép ôn sớm và tính lịch lại từ now, không đẩy DueAt trực tiếp từ FE. Từ bị bỏ lưu/archive không đủ CanStudy; phiên cũ phải xử lý rõ.

### 9.2 Luồng SubmitReview chi tiết và idempotency

```mermaid
flowchart TD
  A["SubmitReview: auth và owner"] --> B{"ClientReviewId đã có?"}
  B -->|Có| C{"Payload giống?"}
  C -->|Có| D["Trả receipt, không ghi thêm"]
  C -->|Không| E["409 payload mismatch"]
  B -->|Chưa| F["Kiểm tra session, item, CanStudy, version"]
  F --> G["Tính lịch và ghi log trong transaction"]
  G --> H{"Commit thành công?"}
  H -->|Có| I["Trả outcome và state hiện tại"]
  H -->|Xung đột| J["Rollback, đọc receipt hoặc trả conflict"]
```

- Auth/owner luôn kiểm tra trước khi trả receipt; không cho biết ReviewId của người khác.
- Replay hợp lệ được xử lý trước RowVersion/session state để retry sau khi đã hoàn thành phiên vẫn nhận đúng receipt.
- ClientReviewId đã có với item/rating khác trả 409; cùng item nhưng key khác trả 409 item_already_reviewed. RequestHash review gồm user/session/item/rating đã chuẩn hóa, không gồm rowVersion, access token hoặc CSRF header: concurrency token mới không làm biến đổi ý nghĩa cùng một sự kiện.
- Nếu race unique key ở DB, rollback toàn transaction, bỏ tracked state thất bại và đọc receipt bằng unit of work/context sạch; không commit lịch đã cập nhật dở.
- Kết quả gốc của review là immutable. Nếu retry một review cũ sau nhiều review mới, trả originalOutcome riêng và currentSavedVocabulary mới nhất; FE không ghi DueAt cũ lên cache như trạng thái hiện tại.
- Sửa note cũng đổi RowVersion của UserVocabulary trong mô hình này; review cũ có thể conflict dù lịch chưa đổi. Đây là optimistic concurrency bảo thủ, FE tải lại version và không tự ghi đè. Tách bảng schedule/version có thể cân nhắc sau nếu xung đột thực tế nhiều.

### 9.3 Thống kê

| Metric | Định nghĩa BE |
|---|---|
| savedCount | Count UserVocabularies UserId=sub và RemovedAt=null |
| masteredCount | Saved active có State=Mastered, không phải số từ toàn catalog |
| dueCount | Saved active, CanStudy=true, DueAt<=now; bao gồm từ New vừa lưu |
| reviewCount | Số ReviewLogs hợp lệ trong kỳ; skip không phải review |
| distinctReviewedWordCount | Distinct UserVocabularyId trong kỳ; nhãn FE cần nói rõ thực chất là mục nghĩa đã học |
| reviewedDistinctToday | Distinct mục đã review trong ngày local hiện tại |
| goalProgress | min(1,reviewedDistinctToday/dailyGoal) cho vòng; số thực tế giữ nguyên nếu vượt mục tiêu |
| selfReportedRecallRate | (Good+Easy)/reviewCount; reviewCount=0 trả null |
| streakDays | Chuỗi ngày có review kết thúc hôm nay hoặc hôm qua nếu hôm nay chưa học |
| groupSavedCoverage | Số Meaning hợp lệ trong bộ được user lưu / tổng Meaning Published hợp lệ trong bộ |
| groupMasteredCoverage | Tương tự nhưng chỉ State=Mastered; không gộp với saved coverage |

Local day: lấy timezone từ preferences → tạo biên ngày local [start,nextStart) → chuyển mỗi biên sang UTC. Nếu timezone có DST, ngày có thể không đủ 24 giờ; không luôn dùng start+24h để tạo ngày kế. Database query theo các bucket UTC đã tính/SQL timezone mapping được whitelist, không đưa tên timezone tùy ý vào SQL động.

7 ngày của FE hiện là rolling 7 local dates, không phải tuần lịch thứ Hai–Chủ nhật. Fill ngày trống bằng 0. Lịch sử của từ đã bỏ lưu vẫn được tính. Phân bố kho là hiện tại, không giả là snapshot của tháng cũ chỉ vì người dùng lọc khoảng review cũ.

### 9.4 Gợi ý

Tách hai queue: Due (đã lưu/đến hạn) và Discovery (chưa lưu/Published/không ẩn).

- Due: sort DueAt tăng dần, sau đó độ khó từ Again/Hard gần đây và SavedAt/Id để tie-break; không trộn với từ mới thành một điểm khó giải thích.
- Discovery: loại Meaning đã lưu active hoặc feedback còn hạn. Từ đã từng bỏ lưu có thể xuất hiện lại nếu không còn feedback ẩn, theo policy sản phẩm; không tạo hai UserVocabulary khi lưu lại.
- Điểm đề xuất: 0.5×TopicAffinity + 0.3×LevelMatch + 0.2×EditorialPriorityNormalized. Mỗi thành phần [0,1]; EditorialPriority từ Vocabularies/100.
- TopicAffinity lấy từ chủ đề user thực sự lưu/học; không có dữ liệu dùng prior cố định, không khẳng định sở thích. LevelMatch ưu tiên level được user chọn trong query, nếu suy từ nội dung đã lưu phải nói “gần nhóm từ bạn đang học”, không kết luận trình độ thi.
- Cold start dùng nội dung biên tập và filter tự chọn. Giới hạn đa dạng topic; trả reasonCode/reasonText có thể giải thích.
- Nếu limit=100 nhưng chỉ có 28 ứng viên, trả 28 và totalEligible=28, không nhân bản cho đủ.
- Không triển khai model AI trong MVP; các trọng số trên là cấu hình thử nghiệm sản phẩm.

### 9.5 Nội dung, snapshot và audio

- Catalog source là System Published hoặc Personal Active do mình sở hữu. SourceType mô tả xuất xứ, không thay Scope trong phân quyền.
- SessionItem snapshot giữ nội dung lúc tạo; ReviewLog giữ nội dung lúc review. Chỉnh sửa catalog không viết lại log.
- GET saved archive có thể đọc snapshot của mình, nhưng CanStudy=false để không tiếp tục dạy nội dung đã bị rút.
- Pronunciation response chọn accent preference rồi primary/fallback. Không có IPA/audio không chặn lưu/học; FE speechSynthesis dùng word.
- AudioUrl chỉ là metadata từ nguồn được duyệt. Không server fetch URL người dùng tùy ý; không lưu signed URL ngắn hạn vào database. Provider/license/rate limit/cache được chốt riêng khi tích hợp ngoài.

## 10. DTO, ví dụ request/response và nối Refine

### 10.1 Quy ước DTO

- JSON keys camelCase; enum values dùng tên ổn định PascalCase như New, Learning, Published, Verb. FE có adapter sang các khóa lowercase hiện tại.
- Guid là chuỗi, timestamp UTC ISO 8601, local date YYYY-MM-DD; dấu ? trong bảng dưới là field có thể null/optional.
- Business DTO mutable có rowVersion và allowedActions khi cần; Identity DTO dùng concurrencyToken từ ConcurrencyStamp, không giả là SQL rowversion. Các write con của Vocabulary dùng ETag root.
- Common list wrapper chứa data,total,page,pageSize; các counts toàn bộ filter là field riêng, không tính từ một trang data.

### 10.2 Danh mục DTO trả về

| DTO | Trường cần trả và mục đích |
|---|---|
| AuthResponse | accessToken:string, tokenType:Bearer, expiresIn:900, profile:IdentityMeDto; refresh chỉ cookie |
| IdentityMeDto | id,displayName,initials,roles[],permissionVersion,permissions[{resource,action}],preferences |
| ProfileDto | id,displayName,initials,concurrencyToken; không chứa password/stamp bảo mật |
| AuthSessionDto | id,clientLabel?,createdAtUtc,expiresAtUtc,revokedAtUtc?,isCurrent |
| PreferencesDto | dailyGoal,preferredVoiceLocale,timeZone,learningLanguage,rowVersion |
| DashboardDto | summary,duePreview[],activity[],systemGroups[],dailyWord?,timeZone,asOfUtc |
| TopicDto | id,code,name,description?,sortOrder |
| CatalogMeaningDto | vocabularyId,meaningId,word,ipa?,partOfSpeech,level,meaning,example?,translation?,topic?,scope,sourceType,sourceUrl?,audioUrl?,isSaved,userVocabularyId?,learningState? |
| VocabularyDetailDto | vocabularyId,word,language,topic?,source,pronunciations[],meanings[]; mỗi nghĩa có MeaningId và saved flags riêng |
| MeaningDetailDto | meaningId,vocabularyId,word,meaning,partOfSpeech,level,example?,translation?,contentVersion,ipa?,isSaved,userVocabularyId?; quản trị có version metadata phù hợp |
| SavedVocabularyDto | id=userVocabularyId,vocabularyId,meaningId,word,ipa?,meaning,partOfSpeech,level,example?,translation?,source,topic?,customTopicLabel?,note?,state,groups[],savedAtUtc,dueAtUtc,intervalDays,contentAvailable,rowVersion,allowedActions |
| PersonalVocabularyDto | vocabularyId,word,language,status,source,topic?/customTopicLabel?,meanings[],pronunciations[],rowVersion; dữ liệu của owner |
| PersonalGroupDto | id,name,description?,color,scope=Personal,status,wordCount,rowVersion,allowedActions |
| PersonalGroupDetailDto | group:PersonalGroupDto,words:List<SavedVocabularyDto> |
| SystemGroupDto | id,name,description?,color,scope=System,publishedMeaningCount,savedMeaningCount,masteredMeaningCount |
| SystemGroupDetailDto | group:SystemGroupDto,words:List<CatalogMeaningDto> |
| StudySessionDto | sessionId,mode,status,startedAtUtc,expiresAtUtc,totalCount,reviewedCount,skippedCount,items[],rowVersion; item có sessionItemId,savedId,meaningId,position,status,snapshot,currentSavedRowVersion,contentAvailable |
| ReviewResultDto | reviewId,isReplay,originalOutcome{rating,reviewedAtUtc,previous/next state/interval/due},currentSavedVocabulary{state,dueAtUtc,rowVersion},sessionProgress |
| StudySessionSummaryDto | sessionId,status,totalCount,reviewedCount,skippedCount,ratings{Again,Hard,Good,Easy},selfReportedRecallRate?,startedAtUtc,completedAtUtc? |
| ReviewHistoryDto | id,sessionId,userVocabularyId,wordSnapshot,meaningSnapshot,rating,reviewedAtUtc,nextDueAtUtc; dùng snapshot, không bắt buộc join nguồn còn active |
| AnalyticsSummaryDto | period,timeZone,reviewCount,distinctReviewedWordCount,selfReportedRecallRate?,streakDays,streakAsOfLocalDate,currentDistribution,distributionAsOfUtc |
| FeedbackDto | meaningId,hiddenUntilUtc,reason?,rowVersion |
| ComparisonDto | left:MeaningDetailDto,right:MeaningDetailDto,comparisonNote?{id,title,explanations[{meaningId,text}],pattern?,tip?,limitation?} |
| ExportDto | schemaVersion,exportedAtUtc,profile tối thiểu,preferences,savedVocabularies[],customVocabularies[],groups[],memberships[],reviewLogs[]; không role grants/credential |
| AdminTopicDto | TopicDto + isArchived,rowVersion,allowedActions,usageCount? |
| AdminVocabularyDto | id,word,language,status,topic?,meaningsSummary[],rowVersion,allowedActions |
| AdminVocabularyDetailDto | id,word,language,status,topic?,sourceType/sourceUrl/sourceLicense,editorialPriority,meanings[],pronunciations[],rowVersion,allowedActions |
| PronunciationDto | id,vocabularyId,accent,ipa?,audioUrl?,audioProvider?,audioLicense?,isPrimary,isArchived,rowVersion; write response kèm rootRowVersion |
| AdminSystemGroupDto | id,name,description?,color,status,totalMemberCount,eligibleMemberCount,rowVersion,allowedActions |
| AdminSystemGroupDetailDto | group:AdminSystemGroupDto,members[{meaningId,word,meaning,position,contentAvailable}],paging |
| AdminComparisonNoteDto | id,leftMeaningId,rightMeaningId,title,leftExplanation,rightExplanation,pattern?,tip?,limitation?,status,rowVersion,allowedActions |
| DailyWordDto | id,language,localDate,meaningId,word,meaning,caption?,isEnabled,contentAvailable,rowVersion |
| AdminUserDto | id,displayName,email,emailConfirmed,isActive,roles[],createdAtUtc,concurrencyToken; không hash/note/review |
| RoleDto | id,name,description?,isSystem,userCount,concurrencyToken |
| RoleDetailDto | RoleDto + permissions[{id,resource,action,description?}] |
| PermissionDto | id,resource,action,description?,isActive |
| AuditLogDto | id,actorUserId?,actorDisplayName?,resource,resourceId?,action,atUtc,outcome,traceId,changes đã whitelist |

DTO là hợp đồng API phải đưa vào OpenAPI/contract tests. Field không phục vụ FE/quyền không tự đưa hết entity ra JSON; không serialize navigation gây vòng lặp.

### 10.3 Ví dụ tạo từ bên ngoài

POST /api/v1/me/custom-vocabularies, header Idempotency-Key là một key ổn định cho lần bấm lưu.

```json
{
  "lemma":"consistent",
  "language":"en",
  "meaning":{
    "partOfSpeech":"Adjective",
    "text":"đều đặn, nhất quán",
    "level":"B1",
    "example":"Consistent practice helps me learn.",
    "translation":"Luyện tập đều đặn giúp tôi học tốt hơn."
  },
  "ipa":"/kənˈsɪs.tənt/",
  "accent":"en-GB",
  "sourceType":"External",
  "sourceUrl":"https://example.com/reference",
  "customTopicLabel":"Từ trong sách",
  "note":"Nhớ qua thói quen học mỗi ngày.",
  "groupIds":["8edc4238-4e15-4e16-aabe-bb0000000001"]
}
```

Nếu groupId sai owner, rollback cả từ/nghĩa/saved; không tạo dở. Không nhận Scope, OwnerUserId, State, DueAt trong request.

### 10.4 Ví dụ lưu nghĩa hệ thống và list cho Refine

```json
{
  "meaningId":"8edc4238-4e15-4e16-aabe-bb0000000011",
  "groupIds":["8edc4238-4e15-4e16-aabe-bb0000000001"]
}
```

```json
{
  "data":[{
    "id":"8edc4238-4e15-4e16-aabe-bb0000000021",
    "vocabularyId":"8edc4238-4e15-4e16-aabe-bb0000000031",
    "meaningId":"8edc4238-4e15-4e16-aabe-bb0000000011",
    "word":"borrow",
    "ipa":"/ˈbɒr.əʊ/",
    "partOfSpeech":"Verb",
    "level":"A2",
    "meaning":"mượn",
    "example":"Can I borrow your book?",
    "translation":"Tôi có thể mượn sách của bạn không?",
    "source":{"scope":"System","type":"SystemEditorial","url":null},
    "state":"Learning",
    "note":null,
    "groups":[{"id":"8edc4238-4e15-4e16-aabe-bb0000000001","name":"Từng chút mỗi ngày"}],
    "dueAtUtc":"2026-12-06T03:00:00Z",
    "contentAvailable":true,
    "rowVersion":"AAAAAAAAB9E=",
    "allowedActions":["read","update","delete"]
  }],
  "total":128,
  "page":1,
  "pageSize":20,
  "stateCounts":{"all":128,"new":29,"learning":63,"mastered":36}
}
```

### 10.5 Ví dụ review và replay

```json
{
  "sessionItemId":"8edc4238-4e15-4e16-aabe-bb0000000041",
  "clientReviewId":"8edc4238-4e15-4e16-aabe-bb0000000051",
  "rating":"Good",
  "rowVersion":"AAAAAAAAB9E="
}
```

```json
{
  "reviewId":"8edc4238-4e15-4e16-aabe-bb0000000061",
  "isReplay":false,
  "originalOutcome":{
    "rating":"Good",
    "reviewedAtUtc":"2026-12-06T03:00:00Z",
    "previousState":"Learning",
    "nextState":"Learning",
    "previousIntervalDays":1,
    "nextIntervalDays":2,
    "previousDueAtUtc":"2026-12-05T03:00:00Z",
    "nextDueAtUtc":"2026-12-08T03:00:00Z"
  },
  "currentSavedVocabulary":{
    "state":"Learning",
    "dueAtUtc":"2026-12-08T03:00:00Z",
    "rowVersion":"AAAAAAAAB9I="
  },
  "sessionProgress":{"reviewedCount":1,"skippedCount":0,"totalCount":12}
}
```

Replay trả isReplay=true, originalOutcome không đổi; currentSavedVocabulary có thể mới hơn ví dụ nếu đã có lượt khác. FE ưu tiên current state hoặc invalidate query.

### 10.6 Map từ FE hiện tại sang BE

| FE prototype | Hợp đồng BE / adapter |
|---|---|
| w.id đang dùng cho nhiều mục đích | Dùng vocabularyId cho nội dung, meaningId cho chọn/lưu/so sánh, id=userVocabularyId cho note/bỏ lưu/học |
| origin=system/custom/external | Map Scope=System thành system; Personal+External thành external; Personal còn lại thành custom |
| state=saved/learning/mastered | New→saved; Learning→learning; Mastered→mastered |
| pos=noun/verb/... | Map enum PartOfSpeech về key UI lowercase |
| groups là mảng ID | API trả objects hoặc IDs theo DTO; adapter chuẩn hóa UI và giữ version |
| dueAt số milliseconds | API dueAtUtc ISO; FE parse để hiển thị, BE quyết định đến hạn |
| published boolean | Status enum; Admin adapter Published=true, các trạng thái khác false; không dùng boolean để phân quyền |
| useList tất cả words/groups/reviews | Resource HTTP chuyên biệt, paging/filter đúng phạm vi; không tải mọi log để tính chart |

| Resource FE dự kiến | Đường dẫn/provider action |
|---|---|
| saved-vocabularies | getList/getOne/update/deleteOne → /me/vocabularies; create nhận MeaningId |
| custom-vocabularies | create/update/archive/restore theo controller riêng; form nội dung+note/groups dùng composite command đã mô tả |
| personal-groups | CRUD /me/groups; add/removeWord dùng custom mutation |
| system-groups | Read /system-groups; quản trị dùng /admin/system-groups |
| study-sessions | Custom create/review/skip/complete/abandon, không PATCH cả entity từ FE |
| admin-vocabularies | CRUD/publish qua các controller Admin và ETag root |
| dashboard/analytics/recommendations | Query chuyên biệt, key cache gồm user/filter/timezone/kỳ |

Refine dataProvider cần gán id ổn định cho mỗi record: MeaningId cho catalog, VocabularyId cho custom/admin catalog, UserVocabularyId cho kho đã lưu. Nếu DTO gốc dùng tên ID khác, adapter tạo alias id; không dùng index của mảng.

HTTP client gắn Bearer, If-Match và key ổn định, refresh single-flight, map ProblemDetails. 412/409 không tự ghi đè; FE giữ form và cho tải lại/so sánh dữ liệu. Validation errors map đúng field. API lỗi không được hiện dữ liệu 0/empty giả. Query cache phải xóa khi logout/đổi tài khoản.

### 10.7 Các thay đổi FE nhỏ nhưng bắt buộc để nối đúng

- Thêm authProvider và màn auth; bỏ cơ chế tự chọn role demo ở production.
- WordCard phải biết các ID khác nhau; popup sửa từ riêng lấy ETag root và saved rowVersion đúng.
- Thêm contentAvailable/skip handling cho nguồn archive, pending riêng trên nút Save/Publish/Rating.
- Nút đổi trạng thái quản trị gọi command Publish/Archive, không PATCH boolean published tùy ý.
- Xem bộ hệ thống theo groupId thật, không ánh xạ mã seed sang topic cố định.
- Hoàn thành phiên gọi complete; Dừng gọi abandon, không chỉ xóa state component.
- Export lấy toàn bộ dữ liệu từ endpoint, không chỉ db/list trang hiện tại.
- Giữ UI React/CSS/Refine hiện tại được; nối API không buộc thay bằng một UI framework khác.

### 10.8 Schema request dùng chung

| Request/nested object | Field chính xác và quy tắc |
|---|---|
| MeaningInput | partOfSpeech, text, level; meaningLanguage mặc định vi; example?, translation?, sortOrder?; request text map DB MeaningText và response meaning |
| PronunciationInput | accent, ipa?, audioUrl?, audioProvider?, audioLicense?, isPrimary; ít nhất IPA/audio; metadata không phải upload file |
| CreatePersonalVocabularyRequest | lemma, language, meaning:MeaningInput, ipa?/accent? cho form hiện tại, sourceType, sourceUrl?, topicId? hoặc customTopicLabel?, note?, groupIds?, allowDuplicateMeaning=false |
| CreateSystemVocabularyRequest | lemma, language, topicId?, sourceType/sourceUrl?/sourceLicense?, editorialPriority?, meanings:MeaningInput[1..20], pronunciations:PronunciationInput[]?, allowDuplicateMeaning=false; Scope/Owner/Status do server |
| UpdatePersonalVocabularyRequest | metadata?, targetMeaningId khi có meaningPatch; meaningPatch là các field MeaningInput cần đổi; pronunciationPatch?; personalChanges?={savedId,rowVersion,note?,groupIds?}; header If-Match root |
| UpdateSavedVocabularyRequest | note?, groupIds?; field vắng giữ nguyên, note=null xóa note, groupIds=[] gỡ hết bộ cá nhân; If-Match saved |
| GroupInput | name,description?,color; không nhận Scope/Owner từ FE |
| CreateSessionRequest | mode,groupId?,savedIds?,limit; các tham số phải khớp mode, server quyết định queue |
| ReviewRequest | sessionItemId,clientReviewId,rating,rowVersion; sessionId từ route, userId từ token |
| RolesRequest / PermissionsRequest | roleIds[] / permissionIds[] là desired state, không cộng ngầm; có If-Match Identity stamp tương ứng |

PATCH JSON null chỉ được dùng với field nullable đã khai báo; không gửi null để xóa lemma/nghĩa/owner. Field lạ hoặc field bảo mật bị từ chối theo contract, không silently mass-assign. allowDuplicateMeaning=true chỉ bỏ cảnh báo trùng text sau xác nhận, không bỏ kiểm tra permission/owner hoặc unique UserId+MeaningId.

## 11. Yêu cầu triển khai hạ tầng, EF và API

### 11.1 Database mapping và concurrency cần làm đúng

- OnModelCreating gọi base của IdentityDbContext rồi áp ToTable cho 7 bảng Identity và schema. Không dùng package Microsoft.AspNet.Identity của ASP.NET MVC cũ.
- Khai báo RowVersion bằng IsRowVersion cho entity business có concurrency; Identity dùng ConcurrencyStamp. Audit chỉ gán từ current user/TimeProvider, không overwrite CreatedAt khi update.
- Mọi enum tinyint có CHECK tập giá trị hợp lệ; scope/status/owner có CHECK phối hợp; text bắt buộc có validator chặn toàn khoảng trắng. Các field JSON có ISJSON check.
- Alternate key phục vụ FK phải có property không nullable ở model EF. Vì OwnerUserId của System group null, không dùng (Id,OwnerUserId) làm alternate key tracking. Chọn FK scope không nullable và kiểm tra owner nhóm trong handler như từ điển dữ liệu đã ghi.
- Query và command đều xác minh group/user-word cùng owner. DB giữ FK scope và owner của user-word, không tự thay thế mọi business validation.
- Khi chuyển IsPrimary giữa hai Pronunciation đang active, thực hiện hạ primary cũ rồi đặt primary mới theo thứ tự SaveChanges phù hợp trong cùng transaction để không va filtered unique index; không trông chờ thứ tự UPDATE tự phát.
- RowVersion group/user-word phải thay khi membership đổi. Scope/owner là bất biến, không cho PATCH chuyển ownership.
- Với two-request save/review race, bắt đúng unique/concurrency exception, rollback, đọc state sạch và map domain response; không trả raw SqlException 500 hoặc để transaction mất một nửa dữ liệu.

Các unique index quan trọng phải được migration tạo, không chỉ kiểm tra bằng if trong code:

```sql
CREATE UNIQUE INDEX UX_UserVocabularies_User_Meaning
ON app.UserVocabularies(UserId, MeaningId);

CREATE UNIQUE INDEX UX_ReviewLogs_User_ClientReview
ON app.ReviewLogs(UserId, ClientReviewId);

CREATE UNIQUE INDEX UX_ReviewLogs_SessionItem
ON app.ReviewLogs(SessionItemId);

CREATE UNIQUE INDEX UX_DailyWords_Language_Date
ON app.DailyWords(Language, LocalDate);
```

Đây là ví dụ ràng buộc của migration, không phải toàn bộ script tạo 29 bảng để chạy riêng sau EF. Tên index thực tế thống nhất trong migration/model snapshot và test.

### 11.2 Query và hiệu năng

| Vấn đề | Cách xử lý thiết kế |
|---|---|
| N+1 khi load card | Projection theo page, chọn một pronunciation phù hợp; batch groups cho page nếu cần |
| Một từ có nhiều group làm lặp list | Filter bằng EXISTS/Any, count distinct đúng identity; không join rồi paging sai |
| Nhiều pronunciation làm nhân số nghĩa | Chọn locale/primary trước khi projection hoặc query/batch rõ |
| Count UI sai vì page length | total/stateCounts/group counts là query aggregate, không lấy length trang |
| Search chuỗi | NormalizedLemma có index; search chứa nghĩa có thể scan khi nhỏ, đo query plan trước khi thêm full text |
| Split query | Chỉ dùng AsSplitQuery cho graph cần thiết sau đo, không bật toàn cục thay mọi projection |
| DoS query/export | pageSize/range/limit có trần; cancellation token; timeout; quota export; không chấp nhận sort SQL tự do |
| Analytics lớn | Aggregate SQL theo user/range; có thể thêm daily aggregate khi có số đo, chưa thêm bảng aggregate giả định |
| Cache | MVP ưu tiên đúng dữ liệu; nếu cache analytics thì key có user/filter/timezone/kỳ, invalidate sau review |
| Thu hồi quyền | Không cache session/version ở MVP; cache sau này phải có invalidation và SLA hiệu lực rõ |

Default sort có tie-break Id; system groups có thể ưu tiên PublishedAtUtc DESC,Id. Query response không lộ note/owner riêng qua catalog/admin. Không trả toàn entity/navigation ra JSON.

### 11.3 Worker outbox và housekeeping

OutboxWorker là BackgroundService hạ tầng, tạo DI scope mỗi batch, gọi Application IOutboxProcessor. Claim message bằng lease/conditional update có transaction; commit lease trước khi SMTP. Nếu instance chết, message hết LockedUntil có thể được instance khác claim. Lỗi SMTP không làm process API dừng vì exception chưa bắt.

Retry cấu hình backoff, ví dụ 1/5/15/60 phút rồi dead-letter; không cố gửi vô hạn hoặc tuyên bố email đã giao chỉ vì SMTP nhận. Metrics có pending/dead-letter/oldest-age. Message Sent chỉ giữ metadata/retention phù hợp, không giữ token payload lâu hơn cần thiết.

Housekeeping xóa/ẩn records refresh hết hạn sau retention bảo mật, idempotency hết TTL, xử lý session học quá hạn và outbox cũ. Có thể chạy worker trong cùng host ở MVP hoặc host riêng cùng code; cần lease nếu nhiều replica. Tính DueAt không cần một job chạy để “đánh dấu đến hạn”: query so DueAt<=now là đủ.

### 11.4 Cấu hình, secret và hosting

| Cấu hình | Giá trị/ý nghĩa |
|---|---|
| ConnectionStrings:VocaLearn | Secret kết nối SQL; account runtime không có quyền thay schema production |
| Jwt:Issuer/Audience/AccessTokenSeconds/ClockSkewSeconds | Issuer, audience; 900 giây; skew=0 theo yêu cầu thời hạn chính xác |
| Jwt:SigningKeyReference | Tham chiếu khóa RS256; không để private key trong FE/repository |
| Refresh:AbsoluteLifetimeDays | Mặc định đề xuất 7; rotation không vượt session expiry |
| Antiforgery:HeaderName | X-CSRF-TOKEN cho browser auth/cookie endpoints |
| Cors:AllowedOrigins | Origin cụ thể khi cross-origin; không wildcard cùng credentials |
| Identity:Password/Lockout | Chính sách password/lockout được cấu hình và test; ví dụ minimum 12 ký tự theo sản phẩm |
| Smtp / EmailCallbackBaseUrl | Secret SMTP và origin callback whitelist; TLS xác minh chứng chỉ |
| DataProtection:KeyRing | Lưu bền và dùng chung giữa replicas; tách quyền truy cập |
| AutoMapper/MediatR license | Cấu hình theo tài liệu/điều kiện phiên bản; secret không log |
| Export limits / Rate limit | Trần dữ liệu và request theo use case; 429 có Retry-After phù hợp |
| Logging | Structured metadata; không request body mật khẩu/token/note, không EF sensitive data logging production |

.NET Configuration dùng môi trường kiểu ConnectionStrings__VocaLearn khi triển khai; dấu __ map thành :. FE chỉ có API base URL công khai, không mang connection string, SMTP password hoặc khóa ký.

Hosting cần hỗ trợ ASP.NET Core + SQL Server: VM/container/app service phù hợp. FE có thể static export và API .NET host riêng, nhưng auth cookie phải theo thiết kế origin/site đã chọn. Không chạy .NET trong Cloudflare Worker. Kubernetes không phải điều kiện bắt buộc.

### 11.5 Logging, health, backup và release

- Mỗi request có traceId/correlationId; log route, status, duration và mã lỗi, không serialize DTO nhạy cảm. Audit ứng dụng độc lập với log kỹ thuật.
- OpenAPI mô tả auth, If-Match, Idempotency-Key, ProblemDetails, list wrappers và response codes. UI tài liệu chỉ mở dev/nội bộ theo nhu cầu.
- Readiness kiểm tra phụ thuộc tối thiểu và schema, liveness không chạy business query nặng. Health trả status, không lộ secret.
- CI restore/build/test; chạy migration bằng một bước triển khai có quyền schema, không mỗi replica cùng tự migrate. Review migration phá dữ liệu trước apply; rollback code không thay thế kế hoạch restore DB.
- Backup SQL và Data Protection key ring, kiểm thử restore. Nếu mất key ring thì token reset/confirm và payload outbox được bảo vệ có thể không đọc được.
- Bootstrap roles/permissions/topics qua seed idempotent. Admin đầu tiên tạo theo quy trình vận hành bằng secret một lần, không có password mặc định hoặc endpoint public cấp Admin.
- Xoay signing key có kid, giữ public key cũ qua thời hạn token đã phát. Đồng bộ clock hạ tầng vì ClockSkew=0.

## 12. Kiểm thử và tiêu chí nghiệm thu

Các mục dưới là kế hoạch test phải chạy sau khi BE được viết; file đặc tả không khẳng định các test backend đã pass.

| Nhóm | Tình huống | Kết quả cần đạt |
|---|---|---|
| Register | Hai request cùng email | Một user, không gán role lạ, phản hồi không lộ tài khoản |
| Register | Gửi roles=Admin/ownerId từ body | Bị từ chối/bỏ qua theo contract, chỉ Learner do server gán |
| Login | Sai email/sai password | Response generic, có rate limit/lockout phù hợp |
| JWT | Sai chữ ký/algorithm/issuer/audience/exp | 401, không chấp nhận role đã sửa ở FE |
| JWT | exp-iat | Chính xác 900 giây; skew có chủ đích |
| Session | Logout/khóa user khi token còn hạn | API từ chối ngay theo session/version lookup |
| Refresh | Hai request cùng token | Một rotate, request cạnh tranh có policy rõ, không hai token con |
| Refresh | Reuse ngoài cửa sổ cạnh tranh | Revoke family, audit, 401 |
| Refresh | Reload tab/token memory mất | CSRF+refresh+me bootstrap đúng tài khoản |
| Quyền | Thu hồi permission khi JWT role cũ | pv/version không còn hợp lệ; refresh lấy quyền mới, API không cho thao tác cũ |
| Quyền | Gọi trực tiếp API Admin dù menu ẩn | 403 theo action thật |
| Quản trị | Hai request cùng gỡ quản trị cuối | Một/both bị chặn theo trạng thái, không mất toàn quyền quản trị |
| Profile | Sửa password/email bằng profile DTO | Không được mass-assign |
| Save | Hai request cùng Meaning | Một UserVocabulary, đúng savedId và lịch |
| Save | Save lại mục đã bỏ lưu | Khôi phục cùng ID, giữ logs, due hợp lệ |
| Private | Tạo từ ngoài với group người khác | Từ chối và rollback mọi entity đã tạo trong use case |
| Private | Dò ID từ riêng qua catalog/compare/export | Không lộ nội dung người khác |
| Private | Form sửa content+note+group có lỗi cuối | Rollback toàn composite command, không báo đã lưu một phần |
| Nghĩa | Một lemma có hai Meaning | Hai saved item/lịch riêng, không tự gộp |
| Group | Cùng tên khác hoa/khoảng trắng | Unique/validator hoạt động đúng trong owner |
| Group | System group ghi vào PersonalGroupWords | Scope FK/check ngăn, API cũng kiểm tra |
| Group | User-word sai owner | Composite FK/handler đúng; owner nhóm kiểm tra handler rõ |
| Group | Xóa nhóm cá nhân | Giữ từ và logs, gỡ đúng links |
| Group | Archive/restore nhóm hệ thống | Links giữ lại; restore về Draft, publish kiểm tra nguồn |
| Review | Nghe/lật thẻ không rating | Không tạo ReviewLog |
| Review | Double submit cùng ClientReviewId | Một log, một lần đổi lịch/counter |
| Review | Cùng key khác rating/item | 409 payload mismatch |
| Review | Item đã review nhưng key khác | 409, không tăng count |
| Review | Timeout sau commit rồi retry | Trả receipt, không ghi lần hai |
| Review | Retry cũ sau nhiều review mới | originalOutcome giữ nguyên, currentState mới, FE không ghi DueAt cũ |
| Concurrency | Hai thiết bị học cùng saved version | Một thành công, một conflict có xử lý rõ |
| Session | Nội dung archive/bỏ lưu giữa phiên | Không review nội dung không khả dụng; skip/resume rõ |
| Session | Complete còn Pending | 409 unfinished, không tạo review giả |
| Session | Abandon và Complete khác nhau | Giữ log đã ghi, không ép hoàn thành |
| Scheduler | Again/Hard/Good/Easy, interval=0, cap 180, chuỗi=3 | Các công thức/rounding đúng version |
| Timezone | Qua nửa đêm, tháng/năm, DST của timezone được hỗ trợ | Nhóm ngày/streak đúng; không luôn cộng 24 giờ |
| Analytics | Không có review | Tỷ lệ null, chart ngày=0, không chia 0 |
| Analytics | Từ bỏ lưu | Logs vẫn tính; phân bố kho chỉ mục active |
| Catalog | Draft/archive/user riêng | Không xuất hiện ngoài phạm vi được đọc |
| Biên tập | Có update nhưng không publish | Không sửa nội dung Published bằng đường vòng |
| Pronunciation | Đổi primary đồng thời | Không hai primary, không unique lỗi dở transaction |
| Compare | Cặp đảo/giải thích sau swap | Một note canonical, mapping đúng MeaningId |
| Recommendation | Cold start, chỉ 28 ứng viên, mục đã ẩn | Lý do minh bạch, trả đúng số, không nhân bản |
| Export | Nhiều trang dữ liệu, vượt giới hạn | Xuất đủ hoặc báo lớn; không cắt âm thầm, không credential |
| Outbox | Worker crash trước/sau SMTP | Lease/retry đúng, có thể duplicate email nhưng không mất trạng thái/khẳng định exactly-once |
| DB | Migration trắng + upgrade dữ liệu seed cũ | Khóa/index/FK/check đúng SQL Server thật |
| HTTP | If-Match cũ, thiếu header, idempotency payload khác | 412/428/409 được phân biệt theo contract |
| FE | Logout/đổi account | Query cache cũ không hiện sang user mới |

Unit test Domain/Scheduler dùng TimeProvider giả. Integration test dùng SQL Server thật/container để kiểm tra rowversion, filtered indexes, transactions, GUID pair ordering và FK; EF InMemory không chứng minh được các hành vi đó. Contract tests đối chiếu OpenAPI với Refine adapters.

## 13. Trình tự triển khai và chuẩn hoàn thành

| Bước | Nội dung | Điều kiện hoàn thành |
|---|---|---|
| 1 | Solution/layers, enum/invariant, EF model, 29 bảng và migrations | Build và migration đúng SQL; seed idempotent; không hardcode secret |
| 2 | Identity/Auth/CSRF/session/refresh, /auth/me và permissions | Token/version/revoke/owner tests đạt; FE authProvider bootstrap được |
| 3 | Catalog/topic, saved/custom word, nhóm và memberships | Form FE gọi đúng ID/version; transaction và duplicate save đúng |
| 4 | StudySession/ReviewLog/scheduler | Replay, concurrency, complete/abandon/resume đạt integration tests |
| 5 | Dashboard/analytics/recommendations/compare/preferences/export | Số liệu đúng timezone; chỉ dữ liệu owner; FE không tự tổng hợp toàn log |
| 6 | Admin content/publish/taxonomy/roles/users/audit | Permission action và last-admin guard đúng; audit bắt buộc |
| 7 | Outbox/health/CI/backup, kiểm thử toàn luồng | Không mất email yêu cầu; readiness/restore/release có quy trình |

MVP UI 9 màn hình không tự có thêm trang role/audit/topic chỉ vì BE có endpoint. Khi nối, triển khai các screen/control tương ứng theo thứ tự. Các thông số chọn trong tài liệu (50 thẻ/phiên, 24 giờ session học, 7 ngày auth session, 24 giờ idempotency, cap 180 ngày) là baseline sản phẩm cấu hình được, không phải giới hạn framework.

Tài liệu này chốt mô hình, HTTP và use case đủ để chia task backend và viết migration/OpenAPI/test. Chưa kèm source C# chạy được hoặc script DDL toàn schema; đó là bước hiện thực dựa trên đặc tả, không phải phần đã được thực thi.

## 14. Nguồn kỹ thuật chính thức đã đối chiếu

Đối chiếu ngày 06/12/2026. Tên bảng, controller, DTO, policy, thuật toán, TTL và trọng số là thiết kế riêng cho VocaLearn; các nguồn bên dưới xác nhận cơ chế framework/chuẩn, không quy định mô hình sản phẩm này.

1. [.NET 10 overview — Microsoft](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/overview): nền tảng .NET 10 LTS.
2. [EF Core 10 — Microsoft](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-10.0/whatsnew): ORM major phù hợp runtime.
3. [JWT bearer authentication — Microsoft](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-10.0): validation và phân biệt OAuth/OIDC với token tự phát hệ thống đóng.
4. [Resource-based authorization — Microsoft](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resource-based?view=aspnetcore-10.0): quyền dựa trên resource/owner.
5. [Identity model customization — Microsoft](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/customize-identity-model?view=aspnetcore-10.0): IdentityDbContext và tùy chỉnh mapping bảng.
6. [EF Core concurrency — Microsoft](https://learn.microsoft.com/en-us/ef/core/saving/concurrency): concurrency token/rowversion.
7. [EF Core transactions — Microsoft](https://learn.microsoft.com/en-us/ef/core/saving/transactions): transaction và SaveChanges.
8. [FluentValidation ASP.NET Core](https://docs.fluentvalidation.net/en/latest/aspnet.html): lựa chọn validation, dùng validator async có chủ đích.
9. [AutoMapper licensing](https://docs.automapper.io/en/latest/License-configuration.html): điều kiện/cấu hình license theo phiên bản.
10. [MediatR repository chính thức](https://github.com/LuckyPennySoftware/MediatR): mediator, handlers/behaviors và cấu hình license.
11. [OpenAPI trong ASP.NET Core — Microsoft](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/overview?view=aspnetcore-10.0): tài liệu endpoint và schema.
12. [Antiforgery — Microsoft](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery?view=aspnetcore-10.0): browser cookie và CSRF.
13. [MailKit repository chính thức](https://github.com/jstedfast/MailKit): adapter SMTP nếu chọn gửi mail bằng SMTP.
14. [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html): conditional request, If-Match và 412.
15. [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/info/rfc9700/): tham khảo refresh-token security; policy local cụ thể trong tài liệu vẫn là thiết kế sản phẩm.
16. [Health checks — Microsoft](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-10.0): health/readiness/liveness.

Nguồn nghiệp vụ nội bộ đã dùng: VocaLearn_DacTa_MVP.md, VocaLearn_FE_TomTat.md và mô tả 9 màn hình. Nếu một endpoint/enum từng được mô tả ngắn trước đó khác với quy ước hợp nhất ở đây, dùng file BE này làm hợp đồng cần duyệt để hiện thực, cập nhật OpenAPI/FE adapter tương ứng, không triển khai đồng thời hai quy ước mâu thuẫn.
