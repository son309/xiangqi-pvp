# OJT Plan — Intern xây dựng hệ thống game PVP (5 tuần)

## 1. Mục tiêu

- Đánh giá năng lực từng intern qua một sản phẩm làm trọn từ đầu đến cuối, làm căn cứ giữ người.
- Sản phẩm là dự án thật: các game sẽ được đưa vào kho game của team sau OJT (không yêu cầu tích hợp trong đợt này).
- Khuyến khích có bản demo chạy được, càng hoàn thiện càng tốt.
- Mỗi intern tự nghiên cứu và xây dựng một hệ thống realtime message trên Centrifugo, độc lập với business của game, có thể mở rộng cho nhiều game và nhiều hệ thống khác nhau.

## 2. Phạm vi và phân công

- 7 intern, 5 tuần, mỗi intern tự làm trọn một game, không có phần làm chung.
- Mỗi intern làm toàn bộ: PRD, design UI, frontend, backend, realtime, deployment.

| Game | Số intern |
|---|---|
| Cờ tướng | 1 |
| Cờ vua | 1 |
| Tetris | 2 |
| Puzzle Bubble | 2 |
| Cờ tướng hoặc cờ vua (bản thứ hai) | 1 |

Hai bạn cùng một game làm độc lập trên repo riêng, review riêng; không dùng chung code.

## 3. Yêu cầu kỹ thuật chung

- Backend: Golang. Frontend: Vite. Realtime: Centrifugo. Deployment: Docker (docker compose chạy được toàn bộ hệ thống bằng một lệnh).
- Đăng nhập bằng username/password (mật khẩu lưu dạng hash, ví dụ bcrypt); xác thực bằng session hoặc JWT token, intern tự chọn và giải thích lý do. Đăng nhập bằng Google là tuỳ chọn (cộng điểm).
- Mỗi intern tự xây: đăng nhập, phòng đấu, ghép trận, hệ thống realtime message, lưu kết quả trận.
- Luật chơi và trạng thái trận do backend game quản lý; hệ thống realtime message chỉ truyền tin nhắn, không chứa logic game (chi tiết ở mục 4.4).
- Chuẩn phát triển (intern tự xây, tính vào điểm):
  - Coding convention cho repo.
  - Viết rules/skills cho AI coding agent dùng trong repo.
- Test: unit test cho logic game (luật, tính điểm, thắng thua); có test cho luồng PVP chính.
- Tài liệu: README chạy được từ đầu, tài liệu kiến trúc ngắn (sơ đồ thành phần, luồng PVP, quyết định thiết kế chính).

## 4. Yêu cầu tính năng

Tính năng chia hai mức: **Cơ bản** (bắt buộc, điều kiện để đạt) và **Nâng cao** (cộng điểm).

### 4.1. Tính năng cơ bản chung (bắt buộc cho mọi game)

- Đăng ký và đăng nhập bằng username/password, xác thực bằng session hoặc JWT token; hiển thị tên người chơi.
- Thi đấu PVP 1v1 realtime giữa 2 người chơi:
  - Tạo phòng và mời bạn vào bằng mã phòng hoặc link.
  - Ghép trận ngẫu nhiên với người chơi đang chờ.
  - Đồng bộ trạng thái ván đấu giữa 2 người theo thời gian thực qua hệ thống realtime message.
  - Xác định thắng / thua / hoà và hiển thị kết quả cho cả 2 người.
  - Đầu hàng; đối thủ rời trận hoặc mất kết nối quá thời gian cho phép thì xử thua.
- Lưu kết quả trận và lịch sử đấu của từng người chơi.
- Chạy được toàn bộ hệ thống bằng docker compose.

### 4.2. Tính năng nâng cao chung (cộng điểm)

- Đăng nhập bằng Google (Google Sign-In / OAuth 2.0).
- Kết nối lại vào trận đang chơi khi mất mạng hoặc tải lại trang.
- Người xem (spectator) theo dõi trận đang diễn ra.
- Xem lại trận đã chơi (replay).
- Xếp hạng người chơi (ELO) và bảng xếp hạng (leaderboard).
- Ghép trận theo trình độ (dựa trên điểm xếp hạng).
- Chơi với máy (bot) khi không có đối thủ.
- Chat hoặc biểu cảm nhanh trong trận.
- Giao diện responsive, chơi được trên mobile web.
- Theo dõi hệ thống: log có cấu trúc, metrics cơ bản (số phòng, số người online, độ trễ tin nhắn).
- Kiểm thử tải: chứng minh hệ thống chịu được nhiều trận đấu đồng thời.

### 4.3. Yêu cầu riêng theo game

#### Cờ tướng
- Cơ bản: bàn 9×10, luật di chuyển đủ 7 loại quân, luật tướng không đối mặt, chiếu / chiếu bí / hết nước đi, backend kiểm tra nước đi hợp lệ, đồng hồ mỗi bên, xin hoà.
- Nâng cao: lịch sử nước đi, gợi ý nước đi hợp lệ khi chọn quân, bot với nhiều mức độ.

#### Cờ vua
- Cơ bản: luật di chuyển đủ 6 loại quân, nhập thành, bắt tốt qua đường, phong cấp, chiếu / chiếu bí, hoà (hết nước đi, 50 nước, lặp 3 lần), backend kiểm tra nước đi hợp lệ, đồng hồ mỗi bên, xin hoà.
- Nâng cao: lịch sử nước đi, xuất ván đấu dạng PGN, gợi ý nước đi hợp lệ khi chọn quân, bot với nhiều mức độ.

#### Tetris
- Cơ bản: 7 loại khối, xoay khối, khối kế tiếp, giữ khối (hold), xoá hàng, tốc độ tăng dần, xoá hàng gửi hàng rác sang đối thủ, thua khi tràn bàn, 2 người chơi dùng chung chuỗi khối (cùng seed), hiển thị bàn của đối thủ.
- Nâng cao: combo, T-spin, chế độ nhiều người (battle royale), chống gian lận (backend kiểm tra lại số hàng xoá).

#### Puzzle Bubble
- Cơ bản: bắn bóng theo góc, nảy tường, 3 bóng cùng màu thì nổ, bóng mất điểm treo thì rơi, trần hạ dần, nổ bóng gửi bóng rác sang đối thủ, 2 người chơi dùng chung chuỗi bóng (cùng seed), hiển thị bàn của đối thủ.
- Nâng cao: vật phẩm hỗ trợ (power-up), nhiều màn chơi, chống gian lận (backend kiểm tra lại số bóng nổ).

### 4.4. Hệ thống realtime message (độc lập với game)

Mỗi intern tự xây dựng một service realtime trên Centrifugo, không chứa logic game, dùng chung được cho nhiều game và hệ thống khác.

- Cơ bản:
  - Service riêng, game backend chỉ giao tiếp qua API của service này.
  - Hỗ trợ nhiều app: mỗi app có namespace và quyền truy cập riêng.
  - Định dạng tin nhắn chuẩn chung, thư viện client JS dùng chung.
  - Nghiệm thu: thêm một app thứ hai (ví dụ phòng chat) chỉ bằng cấu hình, không sửa code realtime.
- Nâng cao: khôi phục tin khi kết nối lại, rate limit và metrics theo app, scale ngang.

## 5. Lộ trình theo sprint

Tuần 1 (không tính vào sprint): onboarding và nghiên cứu Centrifugo. Từ tuần 2, phần phát triển chia thành 2 sprint, mỗi sprint 2 tuần; cuối mỗi sprint có demo và đánh giá.

### Sprint 1 (tuần 2–3): Khung hệ thống và logic game

| Tuần | Scope | Kết quả cần có cuối tuần |
|---|---|---|
| 2 | Khung chạy đầu cuối | PRD ngắn, wireframe UI, tài liệu kiến trúc v1, coding convention và rules cho AI agent; đăng nhập → tạo/vào phòng → gửi một sự kiện qua service realtime → đối thủ nhận được; service realtime tách riêng khỏi service game; chạy bằng docker compose. |
| 3 | Logic game và realtime cơ bản | Luật chơi đầy đủ phần cơ bản, có unit test; service realtime đạt phần cơ bản (nhiều app, namespace và quyền riêng, định dạng tin chuẩn, client JS dùng chung). |

Kết thúc Sprint 1: demo khung hệ thống và luật chơi, mentor đánh giá giữa kỳ và cảnh báo sớm bạn chậm tiến độ.

### Sprint 2 (tuần 4–5): PVP hoàn chỉnh và hoàn thiện sản phẩm

| Tuần | Scope | Kết quả cần có cuối tuần |
|---|---|---|
| 4 | PVP hoàn chỉnh | Ghép trận, đồng bộ trạng thái giữa hai người, thắng/thua/hoà, đầu hàng, xử lý mất kết nối, lưu lịch sử đấu; chạy thêm app thứ hai trên service realtime để nghiệm thu khả năng mở rộng. |
| 5 | Nâng cao và demo | Tính năng nâng cao (tuỳ khả năng), hoàn thiện UI, bổ sung test, cập nhật tài liệu; đóng băng tính năng giữa tuần, demo và trình bày cuối kỳ. |

Kết thúc Sprint 2: demo cuối kỳ và chấm điểm theo rubric.

Hoạt động định kỳ:
- Hằng ngày: cập nhật ngắn tiến độ và vướng mắc.
- Mỗi MR: mentor review code.
- Cuối mỗi tuần: demo ngắn 10 phút mỗi bạn, mentor ghi nhận xét.
- Cuối mỗi sprint: sprint review, đánh giá theo rubric.

## 6. Rubric chấm cá nhân (100 điểm)

| Tiêu chí | Điểm | Nội dung đánh giá |
|---|---|---|
| Chất lượng game | 30 | Đúng luật, chơi mượt, PVP ổn định, mức độ hoàn thiện, tính năng nâng cao |
| Kiến trúc thiết kế | 20 | Phân tách thành phần rõ, backend quản lý trạng thái; hệ thống realtime độc lập với game, mở rộng được cho nhiều app; xử lý mất kết nối hợp lý; có giải thích quyết định thiết kế |
| Tổ chức source code | 15 | Cấu trúc thư mục, phân lớp, dễ đọc, dễ mở rộng; chuẩn phát triển tự xây và mức độ tuân thủ |
| Chất lượng code | 15 | Code sạch, xử lý lỗi, test cho logic chính, chất lượng MR và cách phản hồi review |
| Demo và trình bày | 15 | Demo chạy ổn, trình bày rõ kiến trúc và lựa chọn kỹ thuật, trả lời câu hỏi |
| PRD và design UI | 5 | PRD đủ ý, UI dễ dùng |

Ngoài điểm, mentor ghi nhận thêm mức độ tự chủ, khả năng học nhanh và tiến bộ qua từng tuần.

## 7. Bàn giao cuối kỳ

- Repo có README, docker compose chạy được toàn bộ hệ thống.
- Tài liệu kiến trúc và PRD bản cuối.
- Video hoặc buổi demo trực tiếp và slide trình bày.