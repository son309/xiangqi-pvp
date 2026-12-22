# PRD — Xiangqi PVP

**Sản phẩm:** Game cờ tướng trực tuyến 1v1

**Phiên bản tài liệu:** 0.1 — Bản nháp để review với mentor

**Thời gian thực hiện:** 5 tuần OJT, phát triển theo 2 sprint từ tuần 2

**Người thực hiện:** 1 intern, phụ trách toàn bộ sản phẩm

**Nguồn yêu cầu:** [OJT Plan](OJT%20Plan.md) và định hướng dự án đã chọn.

> Đây là yêu cầu của sản phẩm dự kiến xây dựng, không phải báo cáo tính năng đã hoàn thành. Các mục ghi “đề xuất” là quyết định tạm thời của dự án, chưa phải yêu cầu do mentor xác nhận. Khi có khác biệt, yêu cầu trong OJT Plan và quyết định được mentor xác nhận được ưu tiên.

## 1. Bối cảnh và mục tiêu

Xiangqi PVP cho phép hai người chơi cờ tướng trên trình duyệt, mời nhau bằng mã/link phòng hoặc tìm đối thủ ngẫu nhiên. Hệ thống kiểm tra luật ở backend, đồng bộ ván đấu theo thời gian thực và lưu kết quả để người chơi xem lại lịch sử.

Ngoài game, dự án phải bàn giao một service realtime độc lập, xây dựng quanh Centrifugo. Service này phục vụ được nhiều ứng dụng, không chứa luật cờ hoặc nghiệp vụ phòng đấu. Khả năng dùng cho ứng dụng khác phải được chứng minh bằng app thứ hai.

Mục tiêu trong OJT:

- Hoàn thành toàn bộ tính năng cơ bản của game cờ tướng và service realtime.
- Hai người dùng độc lập chơi được một ván từ đăng nhập đến xem kết quả.
- Backend quyết định trạng thái, thời gian và kết quả; client không tự quyết định tính hợp lệ của nước đi.
- Người mới lấy repo có thể chạy toàn bộ hệ thống bằng Docker Compose theo README.
- Có PRD, thiết kế UI, tài liệu kiến trúc, test và demo đủ để mentor kiểm tra sản phẩm.

## 2. Người dùng và nhu cầu

| Đối tượng | Nhu cầu chính |
|---|---|
| Người chơi có bạn cùng chơi | Tạo phòng, gửi mã/link, bắt đầu trận và theo dõi lượt rõ ràng. |
| Người chơi chưa có đối thủ | Vào hàng chờ, được ghép với người khác và hủy chờ khi cần. |
| Người chơi trong trận | Đi quân đúng luật, biết tình trạng chiếu, thời gian còn lại và kết quả. |
| Người chơi sau trận | Xem đối thủ, thời điểm, kết quả và lý do kết thúc trong lịch sử cá nhân. |
| Lập trình viên tích hợp realtime | Khai báo app, dùng API và thư viện JS chung mà không sửa code service realtime. |
| Mentor | Chạy demo, kiểm tra luật, kiến trúc, chất lượng code và bằng chứng nghiệm thu. |

## 3. Phạm vi và mức ưu tiên

### 3.1. P0 — Bắt buộc trước khi nghiệm thu

- Đăng ký, đăng nhập bằng username/password; hiển thị tên người chơi; lưu mật khẩu dạng hash.
- Tạo phòng, vào bằng mã hoặc link; mỗi phòng thi đấu có tối đa 2 người.
- Ghép trận ngẫu nhiên, hủy tìm trận.
- PVP cờ tướng 1v1: bàn 9×10, đủ 7 loại quân, kiểm tra nước đi tại backend.
- Luật không để tướng đối mặt, chiếu, chiếu bí và thua khi hết nước đi hợp lệ.
- Đồng hồ riêng cho mỗi bên; đầu hàng; xin hòa và phản hồi đề nghị hòa.
- Đồng bộ trạng thái; xử thua khi rời trận hoặc mất kết nối quá hạn.
- Lưu kết quả và lịch sử của từng người chơi.
- Service realtime riêng trên Centrifugo: nhiều app, namespace và quyền riêng, định dạng tin chuẩn, client JS chung.
- App thứ hai chứng minh việc tích hợp chỉ cần cấu hình phía realtime, không sửa code realtime.
- Unit test luật và test luồng PVP chính; Docker Compose; tài liệu và demo.

### 3.2. P1 — Nâng cao, chỉ làm khi P0 đã ổn định

- Trở lại trận đang diễn ra sau khi tải lại trang hoặc đăng nhập lại; khôi phục tin realtime bị lỡ.
- Hiển thị lịch sử nước đi trong trận, gợi ý nước đi hợp lệ khi chọn quân, replay.
- Spectator, chat/biểu cảm trong game, responsive để chơi tốt trên mobile web.
- Google Sign-In, ELO, leaderboard, ghép trận theo trình độ, bot và nhiều mức độ bot.
- Log có cấu trúc, metrics, kiểm thử tải; rate limit/metrics theo app và scale ngang realtime.

Các mục P1 là danh sách lựa chọn, không phải cam kết hoàn thành tất cả trong 5 tuần. App chat dùng để nghiệm thu realtime thuộc P0; chat tích hợp trong game thuộc P1.

### 3.3. Ngoài phạm vi bản OJT cơ bản

- Giải đấu, nạp tiền, phần thưởng, quản trị nội dung và ứng dụng mobile native.
- Tách auth, room, matchmaking và match thành các microservice riêng.
- Triển khai nhiều instance game backend, phục hồi đầy đủ ván đang chơi sau khi backend khởi động lại.
- Tích hợp vào kho game của team trong đợt OJT.
- Website public không phải tiêu chí bắt buộc trong OJT Plan hiện có; môi trường Docker chạy được vẫn là yêu cầu bắt buộc.

## 4. Quyết định tạm thời cần review

| Nội dung | Đề xuất cho bản đầu | Trạng thái |
|---|---|---|
| Frontend | Vite; chọn framework/thư viện UI khi dựng khung. | Vite bắt buộc; framework chưa chốt. |
| Backend | Go, modular monolith, tổ chức theo Clean Architecture. | Go bắt buộc; cách tổ chức đã chọn. |
| Dữ liệu | PostgreSQL lưu tài khoản, thông tin trận và kết quả. | Phương án đề xuất, không phải ràng buộc của đề. |
| Xác thực | Chọn session hoặc JWT; ghi lý do trong tài liệu kiến trúc. | Chưa chốt cơ chế. |
| Thời gian trận | Mỗi bên 10 phút, không cộng thêm sau nước đi. | Giá trị mặc định đề xuất, cần mentor xác nhận. |
| Thời hạn mất kết nối | 30 giây liên tục, tính từ khi server xác định mất kết nối. | Giá trị đề xuất, cần mentor xác nhận. |
| Màu quân | Server chọn ngẫu nhiên Đỏ/Đen khi bắt đầu; Đỏ đi trước. | Quy ước sản phẩm đề xuất. |
| Bắt đầu trận | Tự bắt đầu khi người thứ hai vào phòng thành công hoặc được ghép trận. | Quy ước sản phẩm đề xuất. |
| Luật lặp nước/chiếu dai/đuổi dai | Chưa áp dụng xử phạt hoặc xử hòa tự động trong bản cơ bản. | Phải hỏi mentor; không tuyên bố tuân thủ đầy đủ luật thi đấu chính thức. |
| Thư viện luật cờ | Mặc định tự viết engine và unit test; xác nhận quyền dùng thư viện trước khi tích hợp. | Cần mentor xác nhận. |

Các giá trị thời gian phải cấu hình được và được thông báo trước khi bắt đầu trận. Có thể dùng thời gian ngắn hơn trong môi trường test/demo nhưng phải công bố cấu hình đang dùng.

## 5. Luồng người dùng chính

### 5.1. Mời bạn vào phòng

1. Người A đăng ký hoặc đăng nhập.
2. A tạo phòng, nhìn thấy mã phòng và link mời.
3. Người B đăng nhập rồi nhập mã hoặc mở link để vào phòng.
4. Backend kiểm tra phòng còn chỗ và cả hai chưa tham gia trận khác.
5. Server gán màu, tạo bàn cờ và đồng hồ; hai người chuyển sang màn hình trận.
6. Hai bên lần lượt đi quân; mọi thay đổi được backend xác nhận và phát qua realtime.
7. Khi trận kết thúc, cả hai nhận cùng kết quả; trận xuất hiện trong lịch sử cá nhân.

### 5.2. Tìm đối thủ ngẫu nhiên

1. Người chơi chọn “Tìm trận”.
2. Hệ thống hiển thị trạng thái đang tìm và nút hủy.
3. Khi có một người chờ phù hợp, backend ghép hai tài khoản khác nhau vào một trận.
4. Hai người nhận thông tin trận, màu quân và trạng thái ban đầu.
5. Nếu hủy trước khi ghép thành công, người chơi rời hàng chờ; nếu trận đã được tạo thì UI chuyển vào trận đó.

### 5.3. Gửi một nước đi

1. Người chơi chọn quân của mình và ô đích.
2. UI gửi yêu cầu tới game backend, kèm định danh thao tác và phiên bản trạng thái đang thấy.
3. Backend kiểm tra tài khoản, trận, lượt, đồng hồ và luật.
4. Nước sai bị từ chối với lý do; bàn cờ không thay đổi.
5. Nước đúng được áp dụng một lần; backend cập nhật lượt, thời gian, trạng thái chiếu và kết quả nếu có.
6. Backend gọi API service realtime để gửi trạng thái mới cho hai người.
7. Nếu client phát hiện thiếu phiên bản, client lấy trạng thái mới nhất từ game backend.

Việc lấy snapshot để sửa lệch trạng thái trong phiên đang hoạt động thuộc P0. Tự khôi phục toàn bộ phiên chơi sau tải lại trang và khôi phục lịch sử tin nhắn thuộc P1.

## 6. Yêu cầu chức năng và tiêu chí chấp nhận

### FR-01. Tài khoản và xác thực

- Người dùng đăng ký bằng username duy nhất và password; tài khoản trùng phải bị từ chối rõ ràng.
- Đăng nhập đúng cho phép truy cập sảnh, phòng, trận và lịch sử; sai thông tin hiển thị thông báo phù hợp.
- Mật khẩu lưu bằng thuật toán hash chuyên dụng, ví dụ bcrypt; không lưu hoặc ghi log mật khẩu dạng rõ.
- API cần đăng nhập phải kiểm tra xác thực ở backend. Đăng xuất vô hiệu hóa quyền truy cập theo cơ chế xác thực đã chọn.
- Tên người chơi hiển thị tại sảnh, phòng, trận và lịch sử; bản đầu có thể dùng username làm tên hiển thị.

**Chấp nhận:** tạo được hai tài khoản, đăng nhập/đăng xuất được; yêu cầu không có xác thực hợp lệ không truy cập được dữ liệu riêng hoặc thực hiện thao tác chơi.

### FR-02. Phòng và lời mời

- Người đã đăng nhập tạo được phòng và nhận mã/link mời; phòng có trạng thái chờ, đang chơi hoặc kết thúc.
- Phòng chờ nhận tối đa hai tài khoản khác nhau. Người thứ ba, mã không tồn tại hoặc phòng không còn nhận người phải nhận lỗi rõ ràng.
- Một tài khoản không đồng thời chiếm nhiều phòng chờ, hàng chờ hoặc trận đang chơi.
- Người chơi được rời phòng chờ mà không bị tính thua. Khi chủ phòng rời phòng chờ, phòng đóng.
- Khi đủ hai người, backend tạo đúng một trận và thông báo cho cả hai.

**Chấp nhận:** A gửi mã/link cho B và bắt đầu được trận; hai yêu cầu vào phòng đồng thời không tạo quá hai người hoặc hai trận.

### FR-03. Ghép trận ngẫu nhiên

- Cho phép tìm trận và hủy tìm; đăng ký tìm nhiều lần không tạo nhiều lượt chờ.
- Không ghép một tài khoản với chính nó hoặc với người đã vào trận khác.
- Không đưa người đã rời hàng chờ hoặc hết phiên xác thực vào trận mới.
- Xử lý tuần tự việc ghép/hủy để không tạo trận trùng; nếu ghép đã hoàn tất thì phản hồi cho biết trận hiện có.
- Không có đối thủ thì tiếp tục hiển thị trạng thái chờ; không tự tạo bot trong P0.

**Chấp nhận:** hai tài khoản tìm trận được đưa vào cùng một trận; hủy thành công trước khi ghép thì không còn bị ghép sau đó.

### FR-04. Bàn cờ và luật di chuyển

Bàn cờ có 9 cột và 10 hàng giao điểm, vị trí xuất phát đúng cho 32 quân, mỗi bên 16 quân. Tọa độ và hướng đi phải được thống nhất giữa backend và frontend.

| Quân | Quy tắc bắt buộc |
|---|---|
| Tướng | Đi một điểm ngang/dọc trong cung 3×3 của mình; hai tướng không được nhìn thẳng nhau trên cùng cột khi không có quân chắn. |
| Sĩ | Đi chéo một điểm, luôn ở trong cung của mình. |
| Tượng | Đi chéo hai điểm, không qua sông; bị chặn nếu điểm giữa đường chéo có quân. |
| Mã | Đi một điểm ngang/dọc rồi một điểm chéo ra ngoài; không đi được nếu điểm chân mã tương ứng có quân. |
| Xe | Đi ngang/dọc nhiều điểm, không nhảy qua quân. |
| Pháo | Đi không ăn quân giống xe; khi ăn phải có đúng một quân nằm giữa pháo và quân bị ăn. |
| Tốt | Trước khi qua sông chỉ tiến một điểm; sau khi qua sông được tiến hoặc đi ngang một điểm; không đi lùi. |

- Không được đi ra ngoài bàn, ăn quân cùng bên, đi quân của đối thủ hoặc đi khi chưa tới lượt.
- Nước đi chỉ hợp lệ nếu sau khi áp dụng, tướng của bên đi không bị chiếu và hai tướng không đối mặt.
- Khi đang bị chiếu, chỉ chấp nhận nước giải được chiếu.
- Backend phát hiện chiếu, chiếu bí và hết nước đi hợp lệ. Ở cờ tướng, hết nước đi hợp lệ là thua, kể cả khi không đang bị chiếu.
- Ván kết thúc khi xác định chiếu bí/hết nước đi; không yêu cầu người chơi thực hiện bước “ăn tướng”.

**Chấp nhận:** unit test có trường hợp đúng/sai cho cả 7 loại quân, cản chân mã, cản mắt tượng, ngòi pháo, qua sông, giới hạn cung, tướng đối mặt, tự để bị chiếu, giải chiếu, chiếu bí và hết nước đi.

### FR-05. Trạng thái trận và đồng bộ

- Game backend là nguồn trạng thái có thẩm quyền, xử lý các thao tác của cùng một trận theo thứ tự.
- Client gửi ý định đi quân; backend không tin bàn cờ, thời gian hoặc kết quả do client tự gửi lên.
- Trạng thái gửi cho người chơi tối thiểu gồm bàn cờ, hai người chơi và màu quân, lượt, thời gian, tình trạng chiếu, trạng thái trận và phiên bản.
- Mỗi thay đổi được chấp nhận làm tăng phiên bản. Gửi lại cùng thao tác không được áp dụng nước đi hai lần.
- Client bỏ qua cập nhật cũ, phát hiện thiếu phiên bản và lấy snapshot từ backend để đồng bộ lại.
- Chỉ hai người tham gia được thao tác và nhận dữ liệu riêng của trận trong P0.
- Khi realtime gián đoạn, UI báo mất kết nối; thao tác chưa được backend xác nhận không được coi là nước đã đi thành công.

**Chấp nhận:** chơi bằng hai trình duyệt hoặc hai hồ sơ đăng nhập độc lập; sau mỗi nước hợp lệ hai bên có cùng bàn cờ, lượt và phiên bản. Yêu cầu sai lượt, trùng hoặc dựa trên trạng thái cũ không làm hỏng trận.

### FR-06. Đồng hồ

- Mỗi bên có thời gian riêng theo cấu hình ván; chỉ đồng hồ bên tới lượt chạy.
- Server bắt đầu tính thời gian khi trận bắt đầu, đổi bên chạy khi chấp nhận nước đi.
- Frontend hiển thị thời gian theo mốc server; chỉnh đồng hồ máy hoặc sửa dữ liệu client không làm thay đổi thời gian chính thức.
- Hết giờ thì thua kể cả khi người chơi không gửi thêm nước đi. Nước gửi đến sau hạn không được chấp nhận.
- Đồng hồ tiếp tục chạy khi người chơi mất kết nối hoặc khi có đề nghị hòa chưa được chấp nhận.

**Chấp nhận:** hai bên thấy đồng hồ tương ứng; dùng cấu hình test ngắn xác minh tự kết thúc do hết giờ và nước đi sát hạn được xử lý theo thời gian server.

### FR-07. Đầu hàng và xin hòa

- Người chơi đầu hàng sau bước xác nhận trên UI; backend kết thúc trận và xử người đó thua.
- Chỉ người trong trận đang diễn ra được xin hòa hoặc phản hồi đề nghị.
- Một thời điểm chỉ có một đề nghị hòa; không được tự chấp nhận đề nghị của chính mình.
- Đối thủ chấp nhận thì trận hòa; từ chối thì tiếp tục chơi.
- Đề nghị hòa không tạm dừng đồng hồ; hết hiệu lực khi có nước đi tiếp theo hoặc trận kết thúc.
- Yêu cầu hòa/đầu hàng gửi sau khi trận đã kết thúc không thay đổi kết quả.

**Chấp nhận:** kiểm tra đủ đầu hàng, hòa được chấp nhận, hòa bị từ chối và thao tác muộn; hai client hiển thị cùng kết quả cuối.

### FR-08. Rời trận và mất kết nối

- Bấm “Rời trận” trong trận đang chơi phải có xác nhận và được tính như đầu hàng. Rời phòng chờ không bị xử thua.
- Đóng tab hoặc mất mạng được coi là mất kết nối, không mặc định xử thua tức thì.
- Backend theo dõi thời hạn mất kết nối và thông báo cho người còn lại; client không được tự khai đối thủ đã mất kết nối.
- Đề xuất: nếu kết nối trong phiên hiện tại được thiết lập lại trước hạn, hủy bộ đếm và lấy snapshot; quá hạn thì xử người mất kết nối thua.
- Đồng hồ vẫn chạy; hết giờ có thể kết thúc trận trước hạn mất kết nối.
- Đề xuất: nếu cả hai đang mất kết nối khi đến hạn phân xử đầu tiên, kết thúc với trạng thái “Hủy do cả hai mất kết nối”, không gán thắng/thua cho một bên. Cần mentor xác nhận quy ước này.
- Mọi nguyên nhân kết thúc phải qua cùng cơ chế chốt kết quả, không tạo hai kết quả khi hết giờ, đầu hàng và mất kết nối xảy ra gần nhau.

**Chấp nhận:** ngắt mạng một client, kiểm tra thông báo và xử thua sau hạn; nối lại phiên trước hạn thì không bị xử thua do bộ đếm cũ; test trường hợp cả hai mất kết nối theo quy ước đã duyệt.

### FR-09. Kết quả và lịch sử

- Kết quả gồm định danh trận, hai người chơi, màu quân, thời điểm bắt đầu/kết thúc, thắng/thua/hòa và lý do kết thúc.
- Lý do tối thiểu: chiếu bí, hết nước đi hợp lệ, hết giờ, đầu hàng/rời trận, mất kết nối quá hạn, hòa theo thỏa thuận.
- Trận bị hủy hoặc gián đoạn hệ thống được ghi riêng, không hiển thị như một chiến thắng hoặc trận hòa thông thường.
- Một trận chỉ có một kết quả cuối; yêu cầu kết thúc lặp lại không tạo bản ghi trùng.
- Lịch sử cá nhân hiển thị các trận của tài khoản hiện tại, mới nhất trước; mỗi dòng có đối thủ, màu, thời gian, kết quả và lý do.
- Kết quả đã lưu phải còn sau khi khởi động lại hệ thống; không thông báo “đã lưu” nếu ghi dữ liệu thất bại.
- Xem lịch sử kết quả thuộc P0; xem lại từng nước đi/replay thuộc P1.

**Chấp nhận:** kết thúc trận rồi mở lịch sử của cả hai tài khoản; kết quả khớp nhau theo góc nhìn thắng/thua. Khởi động lại hệ thống với dữ liệu lưu trữ được giữ nguyên vẫn xem được lịch sử.

### FR-10. Service realtime dùng cho nhiều app

- Chạy thành service riêng, tích hợp Centrifugo. Game backend gọi API service này, không gọi trực tiếp API quản trị/publish của Centrifugo.
- Không chứa luật cờ, kiểm tra lượt, ghép trận, tính giờ hoặc xác định thắng thua.
- Mỗi app có định danh, namespace và quyền riêng; danh tính app được kiểm tra, không chỉ dựa vào trường `app_id` do bên gọi tự khai.
- Tách quyền publish của backend và quyền subscribe của client. Client game không được tự publish trạng thái trận có thẩm quyền.
- Chỉ cấp quyền nhận kênh theo phạm vi được cho phép; không cho người ngoài nghe lén trận hoặc app khác.
- Định dạng tin chung tối thiểu thể hiện: định danh tin, phiên bản định dạng, app, kênh, loại sự kiện, thời điểm và payload. Phiên bản trạng thái game nằm trong dữ liệu sự kiện game.
- Có thư viện JS chung cho kết nối, đăng ký kênh, nhận tin, thông báo lỗi và trạng thái kết nối; không chứa xử lý bàn cờ.
- Thêm app bằng cấu hình namespace, thông tin xác thực và quyền truy cập; không thêm nhánh xử lý riêng theo tên app vào code realtime.
- Quyền và cấu hình mới có thể cần tải lại hoặc khởi động lại service theo hướng dẫn; không bắt buộc nạp cấu hình nóng trong P0.

**Chấp nhận:** game và app demo thứ hai dùng cùng service và client JS; app A không publish/subscribe vào vùng của app B khi không được cấp quyền. Có hướng dẫn thêm app và bằng chứng không sửa source của realtime service/client JS.

### FR-11. App thứ hai để nghiệm thu

- Cung cấp app demo tối giản, ví dụ một phòng chat: hai client gửi và nhận tin qua cùng hệ thống realtime.
- App demo có thể có UI/backend riêng để tích hợp API; yêu cầu “chỉ bằng cấu hình” áp dụng cho việc thêm app vào service realtime đã xây.
- Giữ nguyên source realtime service và thư viện JS chung khi thêm app; chỉ bổ sung cấu hình/credentials/quyền và code riêng của app demo.
- Chạy được app demo theo README, ưu tiên profile Compose riêng nếu không cần bật trong luồng chơi cờ thông thường.

**Chấp nhận:** demo hai phiên chat nhận tin của nhau, game vẫn hoạt động, quyền giữa hai app được cách ly; mentor đối chiếu thay đổi cấu hình và source liên quan.

## 7. Trạng thái và quy tắc kết thúc trận

| Trạng thái | Ý nghĩa | Chuyển tiếp chính |
|---|---|---|
| Chờ đối thủ | Phòng có một người, chưa chạy đồng hồ. | Đủ hai người → đang chơi; chủ phòng rời → đóng phòng. |
| Đang chơi | Đã gán màu, có lượt và đồng hồ; có thể đang bị chiếu hoặc tạm mất kết nối. | Thắng/thua, hòa hoặc hủy/gián đoạn. |
| Kết thúc | Đã xác định thắng/thua hoặc hòa, không nhận thêm nước đi. | Chỉ xem kết quả, lịch sử hoặc về sảnh. |
| Hủy/gián đoạn | Không có kết quả thi đấu hợp lệ theo quy ước đã duyệt. | Chỉ xem lý do hoặc về sảnh. |

Đề xuất cho bản đầu: một instance game backend giữ trạng thái ván đang chơi trong bộ nhớ; database lưu thông tin tối thiểu của trận từ lúc bắt đầu và kết quả khi kết thúc. Backend khởi động lại thì không phục hồi bàn cờ đang chơi; các bản ghi trận còn dang dở được đánh dấu gián đoạn khi khởi động. Đây là giới hạn cần nêu trong README và demo.

Backend phân xử theo thời gian server và trạng thái mới nhất: kiểm tra hạn thời gian trước khi nhận thao tác, sau đó xử lý tuần tự. Khi kết quả đã chốt, sự kiện hoặc yêu cầu đến sau không được ghi đè. Chi tiết cơ chế lưu và phát sự kiện được mô tả trong tài liệu kiến trúc.

## 8. Yêu cầu UI/UX

| Màn hình | Nội dung và thao tác chính |
|---|---|
| Đăng ký/đăng nhập | Form rõ ràng, lỗi đầu vào, trạng thái đang gửi và chuyển sang sảnh khi thành công. |
| Sảnh | Tên người chơi; tạo phòng, nhập mã phòng, tìm trận, lịch sử, đăng xuất. |
| Phòng chờ | Mã/link có thể sao chép, người đang có mặt, cấu hình thời gian, trạng thái chờ và rời phòng. |
| Tìm trận | Thông báo đang tìm đối thủ, nút hủy, trạng thái khi ghép thành công. |
| Trận đấu | Bàn cờ 9×10, hai tên/màu quân, lượt, đồng hồ, trạng thái chiếu/kết nối, xin hòa và đầu hàng. |
| Kết quả | Thắng/thua/hòa hoặc hủy/gián đoạn, lý do kết thúc, về sảnh và mở lịch sử. |
| Lịch sử | Danh sách trận của bản thân với đối thủ, màu, thời gian, kết quả và lý do. |

- P0 ưu tiên trình duyệt desktop; hai bên có thể nhìn quân của mình ở phía dưới bằng cách xoay cách hiển thị, không đổi tọa độ nghiệp vụ.
- Quân cờ có ký hiệu dễ nhận biết; lượt và trạng thái chiếu có chữ hoặc biểu tượng, không chỉ dựa vào màu.
- Vô hiệu hóa thao tác khi chưa đến lượt, đang chờ phản hồi hoặc trận đã kết thúc; backend vẫn phải kiểm tra độc lập.
- Lỗi phòng đầy, mã sai, sai lượt, nước sai, hết phiên và mất kết nối phải có thông báo dễ hiểu.
- Không tự hiển thị nước đi thành công trước xác nhận backend; có trạng thái đang xử lý khi cần.
- Wireframe là sản phẩm bàn giao riêng, tối thiểu cho sảnh, phòng chờ, trận đấu và kết quả; PRD này chưa thay thế wireframe.

## 9. Yêu cầu phi chức năng và ràng buộc kỹ thuật

| ID | Yêu cầu | Cách kiểm tra |
|---|---|---|
| NFR-01 | Backend Go, frontend Vite, realtime Centrifugo; toàn bộ hệ thống chạy bằng `docker compose up --build`. | Làm theo README trên môi trường có Docker, có cấu hình mẫu và dữ liệu lưu bền. |
| NFR-02 | Clean Architecture: engine cờ không phụ thuộc HTTP, database hoặc Centrifugo; realtime không phụ thuộc luật game. | Review phụ thuộc và unit test engine độc lập. |
| NFR-03 | Xác thực và phân quyền cho thao tác, dữ liệu trận và kênh realtime; không nhúng credentials đặc quyền vào frontend hoặc commit secret. | Test người ngoài trận/app khác bị từ chối; kiểm tra cấu hình mẫu. |
| NFR-04 | Kết quả đã xác nhận lưu không mất sau restart; lỗi lưu/phát tin phải được ghi nhận, không âm thầm coi là thành công. | Test giữ volume database khi restart và tình huống lỗi chính. |
| NFR-05 | Mục tiêu đề xuất: ít nhất 95% trong 50 nước hợp lệ được hiển thị ở cả hai client trong 1 giây từ lúc gửi, trên máy demo và mạng ổn định. | Đo thử, ghi cấu hình máy và điều kiện mạng; đây là mục tiêu cần xác nhận, không phải số đo hiện có. |
| NFR-06 | UI và test hoạt động trên trình duyệt desktop được ghi phiên bản trong biên bản demo. | Kiểm tra ít nhất một trình duyệt được hỗ trợ, hai phiên đăng nhập độc lập. |
| NFR-07 | Có coding convention, rules/skills cho AI agent, README, tài liệu kiến trúc và test cho logic chính. | Mentor đối chiếu tài liệu với source và kết quả chạy test. |

Không cam kết số trận đồng thời hoặc khả năng scale khi chưa có kiểm thử tải. Retry, đồng bộ lại và lỗi kết nối phải giữ nguyên nguyên tắc không áp dụng nước đi hoặc kết quả hai lần.

## 10. Định hướng hệ thống

Phần này ghi ràng buộc và ranh giới trách nhiệm; cấu trúc thư mục, API cụ thể, schema database và sơ đồ chi tiết sẽ nằm trong `docs/architecture.md` khi tài liệu đó được xây dựng.

```mermaid
flowchart LR
    FE[Frontend Vite] -->|Thao tác và lấy trạng thái qua HTTP| GAME[Game backend Go]
    GAME --> DB[(Database)]
    GAME -->|API: cấp quyền và phát sự kiện| RT[Realtime service Go]
    RT -->|API điều khiển và publish| C[Centrifugo]
    FE <-->|Kết nối realtime qua client JS chung| C
    APP[App demo thứ hai] -->|API theo namespace và quyền riêng| RT
    APP <-->|Kết nối realtime qua client JS chung| C
```

- Game backend gồm các module auth, room, matchmaking và match trong một ứng dụng.
- Domain xử lý bàn cờ và luật; application điều phối use case; adapter thực hiện HTTP, lưu trữ và gọi realtime service.
- Quyền tham gia trận do game backend quyết định; realtime thực thi quyền truy cập đã được cấp, không tự suy luận luật game.
- Database đề xuất là PostgreSQL; nếu đổi phương án, cập nhật tài liệu và cách lưu bền tương ứng.

## 11. Kịch bản nghiệm thu tối thiểu

| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| AT-01 | Chạy hệ thống theo README bằng Docker Compose. | Frontend, game backend, realtime service, Centrifugo và database hoạt động, không cần chạy thủ công từng service. |
| AT-02 | Đăng ký và đăng nhập hai tài khoản; thử sai mật khẩu và API chưa đăng nhập. | Luồng hợp lệ thành công, luồng không hợp lệ bị từ chối. |
| AT-03 | A tạo phòng, B vào bằng mã/link; C thử vào phòng đầy. | A/B bắt đầu đúng một trận, C không được tham gia. |
| AT-04 | Hai tài khoản tìm trận; thử hủy và gửi yêu cầu tìm lặp. | Ghép đúng hai người, không ghép chính mình hoặc tạo trận trùng. |
| AT-05 | Chạy bộ test 7 quân và các tình huống luật đặc biệt. | Nước đúng được chấp nhận, nước sai/tự để bị chiếu bị từ chối. |
| AT-06 | Hai client đi qua lại; thử sai lượt, gửi trùng và bỏ lỡ cập nhật. | Bàn cờ/lượt/phiên bản khớp; gửi trùng không áp dụng lại; lấy snapshot sửa được lệch trạng thái. |
| AT-07 | Dùng thế cờ kiểm thử chiếu bí và hết nước đi nhưng không bị chiếu. | Bên không còn nước hợp lệ thua với lý do tương ứng. |
| AT-08 | Để một bên hết giờ; thử gửi nước sau hạn. | Tự kết thúc do hết giờ, không nhận nước muộn. |
| AT-09 | Đầu hàng; xin hòa và lần lượt chấp nhận/từ chối trong các trận riêng. | Kết quả đúng, từ chối hòa thì chơi tiếp, đồng hồ không bị dừng bởi đề nghị. |
| AT-10 | Rời trận có xác nhận; ngắt mạng quá hạn; nối lại phiên trước hạn. | Kết thúc hoặc tiếp tục đúng quy ước; không còn bộ đếm cũ gây xử thua nhầm. |
| AT-11 | Kiểm tra lịch sử hai tài khoản, restart với volume còn nguyên. | Kết quả được lưu đúng một lần và vẫn đọc được; trận dang dở báo gián đoạn. |
| AT-12 | Tài khoản ngoài trận thử thao tác và subscribe kênh trận. | Cả game backend và realtime từ chối truy cập trái phép. |
| AT-13 | Thêm app chat bằng cấu hình realtime; chạy hai phiên chat và thử truy cập chéo app. | Chat gửi/nhận được, không sửa code realtime/client JS, cách ly quyền giữa các app. |
| AT-14 | Review repo và buổi demo. | Có PRD, wireframe, kiến trúc, convention, rules/skills AI, test, README và video hoặc demo trực tiếp kèm slide. |

Thế cờ và dữ liệu dùng để kiểm thử phải được chuẩn bị bằng test/fixture; không mở chức năng sửa bàn cờ tùy ý cho người chơi thật. Ghi kết quả chạy thực tế khi triển khai, không đánh dấu các kịch bản này là đã đạt chỉ vì đã được viết trong PRD.

## 12. Kế hoạch bàn giao 5 tuần

| Giai đoạn | Kết quả cần bàn giao |
|---|---|
| Tuần 1 — Onboarding | Nắm yêu cầu, nghiên cứu Centrifugo, xác định ranh giới game/realtime và các câu hỏi cần mentor xác nhận. |
| Tuần 2 — Sprint 1 | PRD v1, wireframe, kiến trúc v1, convention và rules AI; chạy đầu cuối đăng nhập → phòng → sự kiện tới client khác; Docker Compose. |
| Tuần 3 — Sprint 1 | Đủ luật cơ bản và unit test; realtime có nhiều app, namespace/quyền riêng, tin nhắn chuẩn và client JS; demo cuối sprint. |
| Tuần 4 — Sprint 2 | PVP đầy đủ, ghép trận, đồng bộ, đồng hồ, thắng/thua/hòa, mất kết nối và lịch sử; demo app thứ hai. |
| Tuần 5 — Sprint 2 | Hoàn thiện UI/test/tài liệu, P1 theo thời gian còn lại; đóng băng tính năng giữa tuần, chuẩn bị slide và demo cuối kỳ. |

Cập nhật tiến độ hằng ngày; mentor review mỗi MR; demo ngắn hằng tuần và review cuối mỗi sprint. Mỗi intern làm độc lập, không dùng chung code với intern khác, kể cả phần realtime.

## 13. Điều kiện hoàn thành

- Tất cả yêu cầu P0 có bằng chứng nghiệm thu, không còn lỗi làm sai luật, mất kết quả đã lưu hoặc ngăn hai người hoàn thành một ván.
- Unit test luật và test luồng PVP chính chạy đạt; các lỗi và giới hạn còn lại được ghi rõ.
- Hai app dùng được cùng hệ thống realtime và vượt kiểm tra cách ly quyền.
- README hướng dẫn từ đầu: chuẩn bị cấu hình, chạy/dừng, chạy test, demo hai người, demo app thứ hai và lưu dữ liệu.
- Bàn giao PRD cuối, wireframe/UI, tài liệu kiến trúc gồm sơ đồ thành phần, luồng PVP, quyết định thiết kế chính; convention và rules/skills AI.
- Có video hoặc demo trực tiếp và slide; không trình bày mục đang dự kiến như tính năng đã hoàn thành.

Đối chiếu rubric: chất lượng game 30 điểm; kiến trúc 20; tổ chức source 15; chất lượng code 15; demo/trình bày 15; PRD/UI 5. Hoàn thành tài liệu không thay thế việc chứng minh game và realtime chạy được.

## 14. Rủi ro và nội dung cần xác nhận

| Rủi ro hoặc điểm mở | Hướng xử lý |
|---|---|
| Khối lượng lớn với một intern trong 5 tuần. | Ưu tiên P0, làm luồng đầu cuối sớm, đóng băng tính năng giữa tuần 5; chỉ chọn P1 khi P0 đã ổn định. |
| Sai luật ở chiếu, hết nước đi hoặc quân bị cản. | Viết engine độc lập và bộ test theo từng quy tắc, bổ sung thế cờ biên. |
| Realtime chỉ là một container Centrifugo, chưa đáp ứng đề. | Bàn giao service API riêng, phân quyền nhiều app, client JS và demo app thứ hai. |
| Gửi trùng, sai thứ tự hoặc mất sự kiện gây lệch bàn cờ. | Xử lý tuần tự theo trận, định danh thao tác, phiên bản trạng thái và API snapshot. |
| Backend restart làm mất ván trong bộ nhớ. | Công bố giới hạn, lưu metadata từ lúc bắt đầu, đánh dấu ván dang dở là gián đoạn; phục hồi đầy đủ ngoài P0. |
| Chưa thống nhất bộ luật thi đấu và quy tắc lặp nước. | Xin mentor xác nhận phạm vi; cập nhật PRD/test nếu yêu cầu thêm, không tự áp luật hòa của cờ vua. |
| Chưa chốt thời gian và xử lý cả hai mất kết nối. | Review các đề xuất 10 phút/30 giây và trạng thái hủy; cập nhật trước khi nghiệm thu luồng tương ứng. |
| Chưa rõ quyền dùng thư viện luật cờ. | Xác nhận trước khi chọn thư viện; vẫn phải hiểu luật và có test độc lập. |

Các đề xuất chưa được duyệt không làm thay đổi mức bắt buộc của tính năng gốc trong OJT Plan. Sau review, cập nhật phiên bản tài liệu và ghi lại quyết định thay thế.
