# Kiến trúc hệ thống — Xiangqi PVP

**Phiên bản:** 0.1 — Bản thiết kế để review

**Ngày:** 22/12/2026

**Nguồn:** [PRD](PRD.md), [OJT Plan](OJT%20Plan.md)

> Các sơ đồ mô tả hệ thống dự kiến xây dựng, chưa phải hệ thống đã triển khai. Go, Vite, Centrifugo, service realtime riêng và Docker Compose là yêu cầu của đề. Gin, PostgreSQL, session và các cơ chế triển khai dưới đây là đề xuất để review. Những quy ước sản phẩm còn mở trong PRD vẫn cần được xác nhận.

## 1. Phạm vi và quyết định chính

| Nội dung | Thiết kế bản đầu | Lý do và giới hạn |
|---|---|---|
| Game backend | Go, modular monolith, Clean Architecture | Auth, room, matchmaking và match cùng một tiến trình; giảm vận hành trong 5 tuần. |
| HTTP | Đề xuất Gin | Chỉ dùng ở adapter HTTP; domain và application không import Gin. |
| Realtime | Service Go riêng tích hợp Centrifugo | Tái sử dụng cho nhiều app; không chứa nghiệp vụ cờ. |
| Frontend | Vite, thư viện UI chưa chốt | Gửi thao tác qua HTTP, nhận cập nhật qua client JS chung. |
| Dữ liệu bền | Đề xuất PostgreSQL | Lưu tài khoản, session, metadata và kết quả trận. |
| Ván đang chơi | Bộ nhớ của một game backend | Bàn cờ, đồng hồ, hàng chờ và phòng chưa lưu bền; restart làm gián đoạn ván. |
| Xác thực game | Đề xuất session phía server | Dễ đăng xuất và thu hồi quyền; trình duyệt dùng cookie HttpOnly, cấu hình Secure khi có HTTPS. |
| Kết thúc trận | Một đường xử lý chung, transaction DB | Chốt đúng một kết quả; chưa báo đã lưu khi transaction chưa thành công. |
| Phát sự kiện | Retry; outbox cho sự kiện kết thúc | Nước đi đang chơi có thể đồng bộ lại bằng snapshot; kết quả đã lưu có hàng đợi phát bền. |
| Triển khai | Docker Compose, một instance mỗi service | Chưa thiết kế scale ngang game backend hoặc phục hồi bàn cờ sau restart. |

## 2. Sơ đồ tổng quan hệ thống

Mũi tên trong sơ đồ này mô tả giao tiếp khi chạy. Browser gọi HTTP tới game backend; WebSocket tới Centrifugo chỉ phục vụ truyền sự kiện và trạng thái kết nối.

```mermaid
flowchart TB
    PLAYER["Người chơi A và B"]
    CHATUSER["Người dùng app chat demo"]

    subgraph CLIENT["Phía trình duyệt"]
        FE["Game frontend - Vite"]
        CHATFE["Chat demo frontend"]
        SDK["Client JS realtime dùng chung"]
    end

    subgraph SERVER["Các service phía server"]
        GAME["Game backend Go<br/>Auth - Room - Matchmaking - Match"]
        CHATAPI["Chat demo backend<br/>Nghiệp vụ và quyền của app chat"]
        RT["Realtime service Go<br/>App - Quyền - Sự kiện - Kết nối"]
        CF["Centrifugo<br/>WebSocket và pub/sub"]
        DB[("PostgreSQL<br/>Tài khoản - Session - Trận - Outbox")]
        CONF["Cấu hình app<br/>Namespace - Credentials - Quyền"]
    end

    PLAYER --> FE
    CHATUSER --> CHATFE
    FE -->|"HTTP: auth, phòng, nước đi, snapshot"| GAME
    CHATFE -->|"HTTP: thao tác chat"| CHATAPI
    FE --> SDK
    CHATFE --> SDK
    SDK <-->|"WebSocket: subscribe và nhận tin"| CF
    GAME -->|"SQL"| DB
    GAME -->|"API nội bộ: cấp quyền, publish, đọc kết nối"| RT
    CHATAPI -->|"Cùng API, app và quyền riêng"| RT
    CONF --> RT
    RT -->|"API quản trị và publish"| CF
```

- Backend game không gọi trực tiếp API quản trị hoặc publish của Centrifugo.
- Frontend không có API key backend và không được tự publish trạng thái trận.
- App chat có UI/backend riêng. Thêm app chỉ thay đổi cấu hình phía realtime, không sửa source realtime service hoặc client JS chung.
- Mỗi frontend có một instance của thư viện JS chung trong trình duyệt của nó; node SDK biểu diễn cùng thư viện được tái sử dụng.

## 3. Clean Architecture và chiều phụ thuộc code

Khác sơ đồ tổng quan, các mũi tên bên dưới có nghĩa là **package nguồn được phép import hoặc triển khai interface của package đích**. Application gọi adapter qua interface được định nghĩa ở phía application.

```mermaid
flowchart TB
    MAIN["cmd/game/main.go<br/>Khởi tạo và nối dependency"]

    subgraph ADAPTER["Adapter bên ngoài"]
        HTTP["HTTP adapter<br/>Gin, DTO, middleware"]
        PG["PostgreSQL adapter<br/>SQL và transaction"]
        MEM["Memory adapter<br/>Kho trận và khóa truy cập"]
        RTC["Realtime adapter<br/>HTTP client gọi service realtime"]
        JOB["Worker adapter<br/>Timer, presence polling, outbox"]
    end

    subgraph APPLICATION["Application"]
        UC["Use cases<br/>CreateRoom, JoinRoom, MakeMove, FinishMatch"]
        PORT["Ports do application định nghĩa<br/>Repository, Publisher, PresenceReader, Clock"]
    end

    DOMAIN["Domain<br/>Board, Piece, Move, Match, luật và kết quả"]

    MAIN --> HTTP
    MAIN --> PG
    MAIN --> MEM
    MAIN --> RTC
    MAIN --> JOB
    MAIN --> UC
    HTTP --> UC
    JOB --> UC
    UC --> PORT
    UC --> DOMAIN
    PORT --> DOMAIN
    PG -.->|"Triển khai"| PORT
    MEM -.->|"Triển khai"| PORT
    RTC -.->|"Triển khai"| PORT
```

| Lớp | Được làm | Ràng buộc |
|---|---|---|
| Domain | Kiểm tra luật, cập nhật bàn cờ, tính kết quả từ trạng thái và thời gian được truyền vào | Không import Gin, SQL driver, SDK Centrifugo; không đọc đồng hồ hệ thống trực tiếp. |
| Application | Phân quyền nghiệp vụ, điều phối domain, xử lý thứ tự thao tác và gọi các port | Không dùng `gin.Context`, database row hoặc HTTP response làm dữ liệu nghiệp vụ. |
| Adapter | Chuyển đổi HTTP/SQL/sự kiện thành dữ liệu application và ngược lại | Không tự xác định nước đi hợp lệ hoặc người thắng. |
| Main | Đọc cấu hình, tạo adapter/use case, chạy server và worker | Không chứa luật cờ. |

Ví dụ: `MakeMove` sử dụng `MatchStore` và `EventPublisher`; memory adapter quản lý trận, realtime adapter triển khai việc phát sự kiện. Unit test có thể thay các adapter bằng fake và truyền thời gian cố định.

## 4. Module game và trạng thái trong bộ nhớ

```mermaid
flowchart LR
    AUTH["Auth<br/>Tài khoản và session"]
    ROOM["Room<br/>Tạo, vào, rời phòng"]
    QUEUE["Matchmaking<br/>Tìm và hủy tìm trận"]
    START["StartMatch<br/>Tạo đúng một trận, gán màu"]
    MATCH["Match use cases<br/>Đi quân, hòa, đầu hàng, kết thúc"]
    ENGINE["Engine cờ<br/>7 loại quân, chiếu, hết nước đi"]
    LOBBY["Lobby coordinator<br/>Phòng, hàng chờ, trạng thái bận của user"]
    STORE["Match store<br/>Bàn cờ, version, clock, command receipts"]
    TIMER["Timer và presence worker"]

    AUTH -->|"Danh tính đã xác thực"| ROOM
    AUTH -->|"Danh tính đã xác thực"| QUEUE
    ROOM --> LOBBY
    QUEUE --> LOBBY
    LOBBY --> START
    START --> STORE
    MATCH --> STORE
    MATCH --> ENGINE
    TIMER --> MATCH
```

- Lobby coordinator dùng chung một cơ chế đồng bộ cho tạo/vào phòng, ghép/hủy và trạng thái bận của user. Hai module không được quản lý hai danh sách bận độc lập.
- Bản đầu có thể dùng một mutex ngắn cho lobby và một mutex cho mỗi trận. Quy tắc thứ tự khóa phải được ghi khi triển khai, tránh khóa chéo lobby và trận.
- Mọi thao tác làm thay đổi cùng một trận, kể cả hết giờ, mất kết nối và đầu hàng, đi qua cùng cơ chế tuần tự hóa.
- Giữ khóa trận trong bước phân xử và cập nhật cần thiết; publish mạng chạy sau khi đã có snapshot bất biến và nhả khóa. Snapshot và tra cứu kết quả cũng phải đọc nhất quán.
- `StartMatch` có trạng thái giữ chỗ khi chờ lưu metadata; chỉ đưa trận vào chơi sau khi DB xác nhận. Lưu lỗi thì trả hai người về trạng thái hợp lệ, không để họ bị kẹt ở hai trận.

## 5. Luồng xác thực và cấp quyền realtime

Session đăng nhập game và token kết nối realtime có mục đích khác nhau. Đề xuất dùng session cho API game; realtime service cấp token kết nối/subscription ngắn hạn tương thích phiên bản Centrifugo sẽ chọn.

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend và client JS
    participant G as Game backend
    participant DB as PostgreSQL
    participant R as Realtime service
    participant C as Centrifugo

    FE->>G: Đăng nhập bằng username/password
    G->>DB: Đọc password hash, lưu session sau khi xác minh
    G-->>FE: Cookie session và thông tin người dùng
    FE->>G: Xin quyền realtime cho kênh cá nhân hoặc trận
    G->>DB: Kiểm tra session còn hiệu lực
    G->>G: Kiểm tra user là người tham gia trận nếu xin kênh trận
    alt Không đủ quyền
        G-->>FE: Từ chối cấp quyền
    else Đủ quyền
        G->>R: App credential và grant user/channel có thời hạn
        R->>R: Xác thực app, kiểm tra namespace và phạm vi grant
        R-->>G: Token kết nối và token subscription phù hợp
        G-->>FE: Quyền kết nối có thời hạn
        FE->>C: Kết nối và subscribe bằng token
        C-->>FE: Xác nhận hoặc từ chối theo token
        FE->>G: Lấy snapshot sau khi subscribe thành công
        G-->>FE: Trạng thái và version mới nhất
    end
```

- Game backend quyết định ai được xem trận; realtime service thực thi grant nằm trong phạm vi app được phép cấp. Realtime không đọc bảng trận hoặc import module game.
- Trước khi có trận, client subscribe kênh cá nhân để nhận thông báo phòng/ghép trận. Sau khi có trận, xin quyền kênh trận, subscribe rồi lấy snapshot để tránh khoảng trống lúc chuyển kênh.
- Tên kênh ở mức thiết kế: `xiangqi:user:<user_id>`, `xiangqi:match:<match_id>`, `chat:room:<room_id>`. Mapping namespace và cú pháp cấu hình thực tế được chốt theo phiên bản Centrifugo khi dựng khung.
- Không tin `app_id`, `user_id` hoặc channel do browser tự khai. `user_id` của thao tác game lấy từ session; app credential chỉ nằm phía server.
- Cookie dùng HttpOnly, SameSite phù hợp; API thay đổi dữ liệu kiểm tra CSRF/Origin. Nếu frontend khác origin, chỉ cho phép origin đã cấu hình và cấu hình credentials rõ ràng.
- Đăng xuất vô hiệu hóa session ngay; API và việc gia hạn quyền realtime bị từ chối. Cơ chế thu hồi kết nối realtime đang mở phải được triển khai và kiểm thử; chỉ dựa vào token ngắn hạn vẫn có khoảng trễ đến khi hết hạn.

## 6. Luồng tạo phòng và bắt đầu trận

```mermaid
sequenceDiagram
    autonumber
    participant A as Người chơi A
    participant G as Game backend
    participant L as Lobby coordinator
    participant DB as PostgreSQL
    participant R as Realtime service
    participant C as Centrifugo
    participant B as Người chơi B

    A->>G: Tạo phòng với session hợp lệ
    G->>L: Kiểm tra A rảnh, tạo phòng một người
    L-->>G: Room ID và mã mời
    G-->>A: Phòng chờ và link mời
    B->>G: Vào phòng bằng mã và session
    G->>L: Kiểm tra phòng còn chỗ, B rảnh, giữ chỗ cho A/B
    G->>DB: Ghi metadata trận đang bắt đầu
    alt DB lỗi
        G->>L: Hủy giữ chỗ và khôi phục trạng thái lobby
        G-->>B: Thông báo chưa bắt đầu được trận
    else DB thành công
        G->>G: Khởi tạo board, màu quân, clock và version
        G->>L: Chuyển A/B sang đang chơi
        G-->>B: Match ID và snapshot ban đầu
        G->>R: Phát match.started tới kênh cá nhân A và B
        R->>C: Publish theo quyền app xiangqi
        C-->>A: match.started
        C-->>B: match.started
        Note over A,B: Xin quyền kênh trận, subscribe rồi lấy snapshot
    end
```

Ghép trận ngẫu nhiên gọi cùng use case `StartMatch`. Nếu sự kiện bắt đầu bị lỡ, API trạng thái hiện tại của user trả về phòng/trận đang tham gia để client có thể lấy lại thông tin; retry tạo/vào không sinh trận thứ hai.

## 7. Luồng xử lý một nước đi

```mermaid
sequenceDiagram
    autonumber
    participant A as Frontend A
    participant H as HTTP adapter
    participant U as MakeMove use case
    participant M as Match store và khóa trận
    participant D as Domain engine
    participant P as Worker phát sự kiện game
    participant R as Realtime service
    participant C as Centrifugo
    participant B as Frontend B

    A->>H: POST move, command_id, expected_version, from/to
    H->>H: Xác thực session và kiểm tra định dạng request
    H->>U: User ID đã xác thực và MoveCommand
    U->>M: Khóa trận, kiểm tra quyền tham gia, tra command_id
    alt Command đã xử lý và nội dung khớp
        U-->>H: Trả lại kết quả đã ghi nhận, không áp dụng lại
        H-->>A: Kết quả của lần xử lý trước
    else Command mới
        U->>U: Kiểm tra trạng thái, hạn giờ, version và lượt
        U->>D: Kiểm tra luật trên trạng thái hiện tại
        alt Sai luật hoặc điều kiện không hợp lệ
            U-->>H: Lỗi nghiệp vụ, không áp dụng nước đi
            H-->>A: Lỗi và version hiện tại
        else Nước hợp lệ, trận còn tiếp tục
            D-->>U: Trạng thái mới
            U->>M: Cập nhật board/clock/version, lưu receipt, nhả khóa
            U->>P: Xếp snapshot bất biến vào hàng đợi bộ nhớ
            U-->>H: Snapshot đã được chấp nhận
            H-->>A: Snapshot và version
            P->>R: Publish match.updated qua adapter
            R->>C: Publish event
            C-->>A: Snapshot và version
            C-->>B: Snapshot và version
        else Nước hợp lệ dẫn đến kết thúc
            D-->>U: Kết quả dự kiến
            U->>M: Chuyển sang FINALIZING, không nhận nước tiếp
            Note over U,M: Chuyển sang quy trình chốt kết quả ở mục 8
            U-->>H: Kết quả sau commit hoặc trạng thái đang lưu
            H-->>A: Snapshot cuối hoặc trạng thái đang lưu
        end
    end
```

- Khóa được nhả ở mọi nhánh; phần kiểm tra và thay đổi trạng thái diễn ra trong cùng vùng tuần tự hóa.
- `command_id` được ràng buộc với user, trận và nội dung yêu cầu. Cùng ID nhưng payload khác phải bị từ chối. Cache receipt của ván chỉ ở bộ nhớ trong P0, không hứa chống lặp qua restart.
- Thời gian lấy từ server sau khi giành được quyền xử lý trận. Nếu đã hết giờ thì ưu tiên kết thúc do hết giờ; worker cũng tự kích hoạt khi không có request.
- Response HTTP và event là hai đường đến client, có thể tới khác thứ tự. Client chỉ áp dụng version mới hơn; version cũ/trùng bị bỏ qua.
- Client gặp khoảng trống version thì lấy snapshot. Khi kết nối lỗi hoặc trong lúc trận hoạt động, kiểm tra snapshot định kỳ với tần suất vừa phải để phát hiện cả trường hợp sự kiện cuối cùng bị mất mà không có event tiếp theo.
- Publish lỗi không rollback nước đã chấp nhận. Adapter ghi lỗi và retry có giới hạn, vẫn giữ nguyên event ID/version; snapshot là đường phục hồi P0.

## 8. Chốt kết quả và xử lý lỗi lưu/phát tin

```mermaid
flowchart TD
    TRIGGER["Chiếu bí / hết nước / hết giờ<br/>Đầu hàng / hòa / mất kết nối quá hạn"]
    LOCK["Giành quyền xử lý trận<br/>Kiểm tra trạng thái và thời hạn"]
    DONE{"Đã kết thúc hoặc<br/>đang chốt?"}
    OLD["Trả kết quả cũ hoặc đang lưu<br/>Không tạo lần kết thúc thứ hai"]
    PENDING["FINALIZING<br/>Đóng băng thao tác, giữ kết quả dự kiến"]
    TX["Transaction PostgreSQL<br/>Cập nhật trận có điều kiện + thêm outbox"]
    COMMIT{"Commit thành công?"}
    RETRY["Đối chiếu DB nếu commit chưa rõ<br/>Retry cùng match_id/event_id<br/>Báo đang lưu, chưa báo đã lưu"]
    FINAL["FINISHED hoặc CANCELLED<br/>Cập nhật snapshot cuối và trả kết quả đã lưu"]
    OUTBOX["Outbox worker<br/>Đọc sự kiện chưa phát"]
    PUB["Realtime service rồi Centrifugo"]
    ACK{"API publish xác nhận?"}
    MARK["Đánh dấu outbox đã phát"]
    BACKOFF["Giữ bản ghi, retry có backoff"]

    TRIGGER --> LOCK --> DONE
    DONE -->|"Có"| OLD
    DONE -->|"Chưa"| PENDING --> TX --> COMMIT
    COMMIT -->|"Không hoặc chưa rõ"| RETRY --> TX
    COMMIT -->|"Có"| FINAL --> OUTBOX --> PUB --> ACK
    ACK -->|"Có"| MARK
    ACK -->|"Không"| BACKOFF --> OUTBOX
```

- DB lưu duy nhất một hàng kết quả cho mỗi `match_id`; update có điều kiện chỉ cho phép từ trạng thái đang chơi. Kết quả và outbox được ghi trong cùng transaction.
- `FINALIZING` là trạng thái kỹ thuật trong bộ nhớ, chưa phải kết quả thi đấu đã lưu. Các yêu cầu khác nhận trạng thái đang lưu; không tính tiếp đồng hồ của ván đã phân xử.
- Nếu DB chưa phục hồi, giữ pending và báo lỗi vận hành; không cho phép dùng lại trận để tiếp tục đi quân hoặc ghi đè kết quả dự kiến.
- Publish được retry theo kiểu có thể gửi trùng. Consumer dùng `event_id` và version để bỏ trùng; API publish thành công không chứng minh mọi browser đã nhận tin.
- Khi game backend restart: đọc DB trước khi mở nhận trận mới; trận đã commit giữ kết quả, outbox tiếp tục được phát. Trận vẫn `ACTIVE` trong DB được đánh dấu `INTERRUPTED`, không suy đoán lại người thắng từ bộ nhớ đã mất.

## 9. Trạng thái phòng và trận

```mermaid
stateDiagram-v2
    state "Phòng chờ đối thủ" as WAITING
    state "Đang tạo trận và lưu metadata" as STARTING
    state "Phòng đóng" as CLOSED
    state "Đang chơi" as ACTIVE
    state "Đang chốt kết quả" as FINALIZING
    state "Kết thúc thắng/thua/hòa" as FINISHED
    state "Hủy do cả hai mất kết nối" as CANCELLED
    state "Gián đoạn do restart" as INTERRUPTED

    [*] --> WAITING: Tạo phòng
    WAITING --> CLOSED: Chủ phòng rời
    WAITING --> STARTING: Người thứ hai vào
    [*] --> STARTING: Ghép trận thành công
    STARTING --> ACTIVE: Metadata đã lưu, khởi tạo board/clock
    STARTING --> WAITING: Lỗi lưu khi vào phòng, hoàn tác
    STARTING --> CLOSED: Lỗi lưu khi ghép, giải phóng hai người
    ACTIVE --> ACTIVE: Nước hợp lệ hoặc đề nghị hòa bị từ chối
    ACTIVE --> ACTIVE: Mất kết nối hoặc nối lại trước hạn
    ACTIVE --> FINALIZING: Có nguyên nhân kết thúc hợp lệ
    FINALIZING --> FINISHED: Commit kết quả thi đấu
    FINALIZING --> CANCELLED: Commit hủy, theo quy ước đề xuất
    ACTIVE --> INTERRUPTED: Restart khi DB còn ACTIVE
    FINALIZING --> INTERRUPTED: Restart trước khi commit kết quả
    CLOSED --> [*]
    FINISHED --> [*]
    CANCELLED --> [*]
    INTERRUPTED --> [*]
```

- `WAITING`, `STARTING`, `CLOSED` thuộc vòng đời lobby/phòng; `ACTIVE` trở đi thuộc trận. Một trận đã kết thúc không quay lại `ACTIVE`; chơi tiếp tạo trận mới.
- Mất kết nối không tạm dừng trận hoặc đồng hồ. Trạng thái kết nối của từng người được lưu riêng với trạng thái trận.
- Hòa theo thỏa thuận là `FINISHED` với kết quả hòa. `CANCELLED` và `INTERRUPTED` không tính là thắng hoặc hòa thông thường.
- Mặc định 10 phút/bên, mất kết nối 30 giây và cách xử lý cả hai mất kết nối là đề xuất từ PRD, cần review trước triển khai.

### Phát hiện mất kết nối phía server

Đề xuất bản P0 dùng polling trạng thái kết nối qua API nội bộ của realtime service. Backend không dựa vào thông báo do đối thủ gửi lên.

```mermaid
sequenceDiagram
    participant W as Presence worker của game
    participant R as Realtime service
    participant C as Centrifugo
    participant M as Match use cases

    loop Chu kỳ polling cấu hình được
        W->>R: Đọc user đang subscribe kênh trận
        R->>C: Truy vấn presence theo kênh được phép
        alt Truy vấn thành công
            C-->>R: Danh tính các connection
            R-->>W: Danh sách user và thời điểm quan sát
            W->>M: Cập nhật kết nối dưới khóa trận
            Note over W,M: User còn ít nhất một connection hợp lệ thì vẫn online
            M->>M: Vắng lần đầu thì đặt deadline, trở lại thì hủy deadline cũ
            M->>M: Đến hạn thì phân xử lại theo trạng thái mới nhất
        else Lỗi hoặc chưa xác định
            R-->>W: Không xác định trạng thái kết nối
            W->>M: Đánh dấu khoảng quan sát không tin cậy
            Note over W,M: Không kết luận user rời trận từ lỗi hạ tầng
        end
    end
```

- Cấu hình presence cho namespace phù hợp; không mở API đọc danh sách kết nối cho browser tùy ý. Chu kỳ polling ví dụ 2 giây là tham số đề xuất, không phải cam kết độ trễ.
- Dùng user ID đã xác thực từ kết nối. Nhiều tab cùng user không làm phát sinh nhiều người chơi; chỉ bắt đầu tính vắng khi không còn connection hợp lệ ở kênh cần theo dõi.
- Cho phép khoảng khởi tạo subscription khi bắt đầu trận. Khi hạ tầng presence lỗi, vô hiệu hóa deadline mất kết nối đang dựa trên quan sát cũ; sau khi phục hồi thì quan sát lại và bắt đầu khoảng chờ mới nếu user vẫn vắng. Đồng hồ trận vẫn chạy.
- Timer hết giờ và deadline mất kết nối có mã thế hệ hoặc cơ chế hủy tương đương; callback cũ phải kiểm tra lại trước khi phân xử. Hết giờ được kiểm tra trước quy tắc mất kết nối.

## 10. Mô hình dữ liệu bền dự kiến

ERD dưới đây phục vụ tài khoản, session và lịch sử kết quả P0. Bàn cờ hiện tại, phòng chờ và hàng chờ nằm trong bộ nhớ; chưa có bảng nước đi phục vụ replay P1.

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : "co session"
    USERS ||--o{ MATCHES : "choi quan do"
    USERS ||--o{ MATCHES : "choi quan den"
    MATCHES ||--o{ OUTBOX_EVENTS : "co su kien ben"

    USERS {
        uuid id PK
        string username UK
        string password_hash
        datetime created_at
    }

    SESSIONS {
        uuid id PK
        uuid user_id FK
        string token_digest UK
        datetime expires_at
        datetime revoked_at
    }

    MATCHES {
        uuid id PK
        uuid red_user_id FK
        uuid black_user_id FK
        string status
        string result
        string end_reason
        int initial_time_seconds
        int final_version
        datetime started_at
        datetime ended_at
    }

    OUTBOX_EVENTS {
        uuid id PK
        uuid match_id FK
        string event_type
        string channel
        json payload
        datetime created_at
        datetime published_at
        int attempts
        datetime next_attempt_at
    }
```

| Ràng buộc | Ý nghĩa |
|---|---|
| Username unique sau chuẩn hóa | Không tạo hai tài khoản trùng tên theo quy ước đã chọn. |
| `red_user_id != black_user_id` | Không cho tài khoản chơi với chính nó. |
| `status = ACTIVE` | `result`, `end_reason`, `ended_at` chưa có giá trị cuối. |
| `status = FINISHED` | `result` là `RED_WIN`, `BLACK_WIN` hoặc `DRAW`, có lý do và thời điểm kết thúc. |
| `status = CANCELLED / INTERRUPTED` | Không gán kết quả thi đấu; có lý do và thời điểm kết thúc. |
| Khóa chính trận và update có điều kiện | Không có hai kết quả cuối cho cùng một trận. |
| Session lưu digest, không lưu token cookie dạng rõ | Có thể kiểm tra hạn và thu hồi phía server. |
| Outbox và kết quả chung transaction | Kết quả đã commit luôn có dữ liệu cần phát lại. |

Lịch sử lọc theo `red_user_id` hoặc `black_user_id`, sắp xếp mới nhất trước và có phân trang. Cần index theo hai cột người chơi/thời gian, session hết hạn và outbox chưa phát khi viết migration. Không xóa vật lý tài khoản đang được tham chiếu trong P0.

## 11. Ranh giới và hợp đồng của realtime service

```mermaid
flowchart LR
    APPS["Game backend / Chat backend"]
    HTTP["HTTP adapter<br/>Xác thực caller và định dạng"]
    UC["Application<br/>Authorize - Publish - ReadPresence"]
    POLICY["App policy<br/>Namespace, grant, quyền publish/subscribe"]
    PORT["Centrifugo port"]
    CFAD["Centrifugo adapter<br/>Chuyển giao thức và lỗi"]
    CONFIG["Config adapter<br/>Danh sách app và thông tin xác thực"]
    CF["Centrifugo"]

    APPS --> HTTP --> UC
    UC --> POLICY
    UC --> PORT
    CFAD -.->|"Triển khai"| PORT
    CONFIG --> POLICY
    CFAD --> CF
```

Sơ đồ này kết hợp luồng gọi từ trái sang phải và đường nét đứt chỉ việc triển khai interface. Use case không import Centrifugo adapter; `cmd/realtime/main.go` nối port với adapter.

Envelope chung dự kiến:

```json
{
  "event_id": "uuid",
  "schema_version": 1,
  "app_id": "xiangqi",
  "channel": "xiangqi:match:<match_id>",
  "type": "match.updated",
  "occurred_at": "2026-12-22T05:00:00Z",
  "payload": {
    "match_id": "uuid",
    "version": 12,
    "snapshot": {}
  }
}
```

- `snapshot` ở ví dụ chỉ là chỗ giữ cấu trúc; hợp đồng thực tế cần board, players/colors, lượt, thời gian kèm mốc server, trạng thái chiếu và trạng thái trận theo PRD.
- `schema_version` là phiên bản định dạng tin; `payload.version` là phiên bản trạng thái game. Không dùng chung hai ý nghĩa này.
- Realtime service kiểm tra envelope, app và quyền; payload là dữ liệu của ứng dụng, không kiểm tra quân cờ hoặc lượt.
- Hợp đồng cần chốt tiếp trong `docs/REALTIME.md`: endpoint, timeout, giới hạn kích thước, mã lỗi, thời hạn grant và cấu hình namespace. Bản thiết kế này chưa định nghĩa API đã chạy được.
- Tiêu chí tái sử dụng: khai báo app `chat` với credential/namespace riêng, dùng cùng API và JS client, không thêm nhánh `if app == chat` trong realtime service.

## 12. Sơ đồ triển khai Docker Compose

```mermaid
flowchart TB
    BROWSER["Trình duyệt người chơi"]

    subgraph COMPOSE["Docker Compose trên máy demo"]
        WEB["web<br/>Static build từ Vite + reverse proxy"]
        GAME["game-api<br/>Go binary + workers"]
        RT["realtime-api<br/>Go binary"]
        CF["centrifugo"]
        DB[("postgres")]
        VOL[("Volume dữ liệu PostgreSQL")]
        CFG["Cấu hình runtime và secrets"]
        CHAT["chat-demo<br/>Profile demo tùy chọn"]

        WEB -->|"/api"| GAME
        WEB <-->|"WebSocket proxy"| CF
        GAME --> DB
        GAME --> RT
        RT --> CF
        DB --- VOL
        CFG -.-> GAME
        CFG -.-> RT
        CFG -.-> CF
        CFG -.-> DB
        CHAT --> RT
    end

    BROWSER -->|"HTTP local hoặc HTTPS khi deploy"| WEB
```

- Proxy tạo cùng origin cho game frontend và API, giảm cấu hình cookie/CORS. WebSocket proxy cần chuyển tiếp upgrade và timeout phù hợp.
- Chỉ public cổng web cần cho demo game; API nội bộ realtime, DB và API quản trị Centrifugo ở mạng Compose. App chat demo có entry point riêng được mô tả khi thêm profile; frontend của app chat vẫn kết nối WebSocket qua proxy được cấu hình.
- Build frontend bằng Vite rồi phục vụ static; không xem Vite dev server là web server triển khai cuối.
- `depends_on` không thay thế readiness: cấu hình healthcheck, retry kết nối DB và migration trước khi API nhận thao tác.
- Giữ volume thì tài khoản và kết quả đã commit còn sau restart. Bộ nhớ game mất; xử lý `INTERRUPTED` theo mục 8. Không cam kết phục hồi ván đang chơi.
- File `.env.example` chỉ chứa biến mẫu; credential thật cấp qua môi trường hoặc file runtime ngoài Git. Các mũi tên cấu hình không có nghĩa là đã tồn tại file secrets trong repo.

## 13. Cấu trúc source code đề xuất

```text
xiangqi-pvp/
├── docs/
│   ├── OJT Plan.md
│   ├── PRD.md
│   └── architecture.md
├── backend/
│   ├── go.mod
│   ├── cmd/
│   │   ├── game/main.go
│   │   └── realtime/main.go
│   ├── internal/
│   │   ├── game/
│   │   │   ├── domain/             # Board, Piece, Move, Match, Room
│   │   │   ├── application/        # Auth, room, matchmaking, match và ports
│   │   │   └── adapter/
│   │   │       ├── http/           # Gin, middleware, router, DTO
│   │   │       ├── postgres/       # Repository, session, transaction, outbox
│   │   │       ├── memory/         # Lobby, match store và đồng bộ truy cập
│   │   │       ├── realtime/       # Client gọi API realtime service
│   │   │       └── worker/         # Clock, presence, retry/outbox
│   │   └── realtime/
│   │       ├── domain/             # App policy và envelope chung
│   │       ├── application/        # Authorize, publish, presence và ports
│   │       └── adapter/            # HTTP, config và Centrifugo
│   └── migrations/
├── frontend/                       # Game UI, Vite
├── packages/realtime-client/        # Thư viện JS chung, không có luật cờ
├── examples/chat/                  # UI/backend của app thứ hai
├── deploy/centrifugo/               # Cấu hình Centrifugo dự kiến
├── compose.yaml
├── .env.example
├── AGENTS.md
└── README.md
```

Ngoài các tài liệu hiện có và file kiến trúc này, cấu trúc trên là kế hoạch tạo dần. Không cần tạo tất cả folder rỗng trước. `game` và `realtime` dùng một Go module nhưng build/chạy riêng; cấm realtime import `internal/game`. Chia package theo từng use case/module khi code tăng, tránh gom toàn bộ logic vào một file `service.go`.

## 14. Thứ tự triển khai và kiểm tra thiết kế

1. Review ranh giới, sơ đồ và những đề xuất ở mục 15; xác định hợp đồng API và sự kiện tối thiểu.
2. Dựng hai Go entry point, frontend, Centrifugo, DB và Compose; kiểm tra health và kết nối thật.
3. Làm luồng đăng ký/đăng nhập → tạo/vào phòng → nhận sự kiện ở client thứ hai; xin quyền kênh và snapshot đúng trình tự.
4. Viết engine và unit test theo từng quân, trạng thái chiếu và kết thúc; engine chạy test độc lập với hạ tầng.
5. Hoàn thiện đi quân, ghép trận, clock, hòa, đầu hàng, mất kết nối, kết quả và outbox; thử hai browser riêng.
6. Thêm app chat bằng cấu hình, kiểm tra cách ly app và cập nhật hướng dẫn chạy.

| Phần cần kiểm tra khi triển khai | Bằng chứng cần có |
|---|---|
| Phụ thuộc Clean | Domain/application không import framework hoặc adapter; realtime không import game. |
| Lobby đồng thời | Hai request vào phòng/ghép/hủy không tạo trùng trận hoặc chiếm nhiều chỗ. |
| Nước đi và clock | Sai lượt, stale version, gửi lặp, sát hạn và callback cũ không làm hỏng trạng thái. |
| Chốt kết quả | DB lỗi, commit chưa rõ, restart và hai nguyên nhân kết thúc cạnh tranh vẫn chỉ có một kết quả. |
| Realtime | Publish lỗi/trùng, thiếu event và mất event cuối đều đồng bộ lại được bằng snapshot. |
| Phân quyền | Người ngoài trận/app không được thao tác, subscribe hoặc đọc presence trái phép. |
| Mất kết nối | Nhiều tab, nối lại trước hạn và lỗi hạ tầng không gây xử thua nhầm do deadline cũ. |
| Lưu bền | Giữ volume và restart vẫn đọc đúng lịch sử; ván dang dở được ghi gián đoạn. |

Đây là danh sách kiểm tra dự kiến; chưa có kết quả test hoặc benchmark của sản phẩm.

## 15. Các điểm cần review tiếp

| Nội dung | Đề xuất trong bản v0.1 |
|---|---|
| Framework HTTP và DB | Gin và PostgreSQL. |
| Xác thực | Session server-side; bổ sung chi tiết thu hồi kết nối realtime đang mở khi chốt API. |
| Frontend | Chưa chọn thư viện UI trên Vite. |
| Thời gian trận | 10 phút/bên, không cộng giờ; có cấu hình test/demo. |
| Mất kết nối | Grace 30 giây từ quan sát server đáng tin cậy; polling presence có thời gian khởi tạo. |
| Cả hai mất kết nối | Hủy nếu cả hai vắng khi đến hạn phân xử, sau khi kiểm tra hết giờ trước. |
| Engine | Tự viết và unit test; xác nhận với mentor trước khi dùng thư viện luật. |
| Luật lặp nước/chiếu dai/đuổi dai | Chưa xử tự động trong P0; phải thống nhất phạm vi, không tuyên bố đủ luật thi đấu chính thức. |
| Restart | Đánh dấu gián đoạn, không phục hồi bàn cờ; outbox kết quả đã commit vẫn được tiếp tục phát. |
| Quy mô vận hành | Một game instance; chưa thêm Redis, message broker hoặc chia auth/room thành microservice. |

Sau review, cập nhật tài liệu này và PRD nếu quyết định sản phẩm thay đổi. Các sơ đồ Mermaid có thể xem trong Markdown preview có hỗ trợ Mermaid hoặc trên GitHub; chúng được giữ dạng text để dễ sửa cùng source code.
