# Đề xuất dự án CalculusLab

## 1. Thông tin chung

| Hạng mục | Nội dung |
| --- | --- |
| Tên dự án | CalculusLab |
| Học phần | Phát triển ứng dụng web cơ bản (CSE122) |
| Lĩnh vực | Hỗ trợ giảng dạy và học tập Giải tích 1 & 2 |
| Quy mô nhóm | 03 sinh viên |
| Thành viên | SV1 — Bùi Ngọc Khánh; SV2 — Nguyễn Minh Dương; SV3 — Phạm Minh Đức |
| Phạm vi Mốc 1 | Xác định bài toán, người dùng, luồng nghiệp vụ, màn hình và mô hình dữ liệu sơ bộ |

## 2. Bối cảnh và bài toán

Giải tích 1 và 2 là các học phần nền tảng trong chương trình kỹ thuật, nhưng nhiều nội dung được trình bày bằng ký hiệu và phép biến đổi đại số liên tiếp. Sinh viên có thể ghi nhớ công thức mà chưa hiểu hình học của đạo hàm, ý nghĩa tích lũy của tích phân hoặc lý do của từng bước biến đổi. Đồ thị trong tài liệu tĩnh cũng khó thể hiện sự thay đổi khi tham số hay điểm khảo sát thay đổi.

Trong quá trình tự học, người học thường phải chuyển qua lại giữa giáo trình, bài giải và các công cụ vẽ đồ thị. Việc thiếu một nơi để học theo chương, thử nghiệm trực quan, làm bài và nhận giải thích theo từng bước khiến họ khó xác định mình sai ở đâu. Giảng viên cũng cần công cụ thuận tiện để tổ chức nội dung, ngân hàng câu hỏi, bài kiểm tra và xem tiến độ lớp.

**Bài toán cần giải quyết:** xây dựng một ứng dụng web học phần có nội dung theo cấu trúc, trực quan hóa một số khái niệm cốt lõi, hỗ trợ luyện tập/đánh giá và cung cấp các màn hình quản lý phù hợp với vai trò. Ở phạm vi đồ án, dữ liệu được mô phỏng bằng JSON Server; hệ thống không thay thế nền tảng LMS chính thức.

## 3. Mục tiêu và phạm vi

### 3.1 Mục tiêu

1. Giúp sinh viên tiếp cận nội dung Giải tích theo khóa học, chương và bài học.
2. Minh họa tương tác mối liên hệ giữa biểu thức và đồ thị.
3. Hỗ trợ làm bài theo chủ đề, xem lời giải tự luận từng bước và ôn tập bằng Flashcard.
4. Cung cấp luồng tạo nội dung, giao bài, chấm bài và xem thống kê cho giảng viên.
5. Mô phỏng chức năng quản trị người dùng và khóa học bằng dữ liệu JSON.

### 3.2 Phạm vi đề xuất

- Một giao diện web đáp ứng màn hình desktop và có bố cục sử dụng được trên thiết bị nhỏ.
- Bốn nhóm vai trò: khách, sinh viên, giảng viên và quản trị viên.
- Dữ liệu giả lập, phục vụ trình diễn và kiểm thử luồng giao diện; không dùng dữ liệu thật.
- Các phép tính/đồ thị phục vụ minh họa học tập, không tuyên bố là hệ thống CAS có thể giải mọi dạng bài.

## 4. Nhóm người dùng và quyền hạn

| Nhóm người dùng | Nhu cầu | Chức năng và quyền dự kiến |
| --- | --- | --- |
| **Khách** | Tìm hiểu hệ thống, nội dung và ví dụ trực quan trước khi đăng ký | Xem trang chủ, danh sách khóa học và thư viện minh họa; đăng ký hoặc đăng nhập. Chỉ đọc nội dung công khai, không tạo/sửa/xóa dữ liệu học tập. |
| **Sinh viên** | Học theo tiến độ, luyện tập và biết mình cần ôn phần nào | Xem bài học; tương tác đồ thị; làm câu hỏi/bài kiểm tra; xem lời giải và tiến độ của chính mình; ôn Flashcard. Tạo bài nộp của mình; chỉ xem/sửa thông tin cá nhân được cho phép. |
| **Giảng viên** | Tổ chức nội dung và theo dõi kết quả lớp | Tạo/cập nhật bài học, câu hỏi, bài tập/bài kiểm tra trong phạm vi được giao; xem bài nộp; chấm và phản hồi; xem thống kê lớp. Không quản trị tài khoản toàn hệ thống. |
| **Quản trị viên** | Quản lý vận hành dữ liệu và kiểm soát tổng quan | Xem dashboard; tạo/đọc/cập nhật/vô hiệu hóa người dùng; quản lý khóa học và dữ liệu danh mục. Thao tác xóa nên được xác nhận và ưu tiên vô hiệu hóa để giữ liên kết dữ liệu demo. |

Các quyền trên là quy tắc nghiệp vụ dự kiến cho đồ án. Giao diện phải ẩn hoặc khóa thao tác không phù hợp với vai trò; khi tích hợp backend thật, quyền truy cập cần được kiểm tra ở phía máy chủ, không chỉ dựa vào giao diện.

## 5. Luồng nghiệp vụ chính (User Flow)

### 5.1 Khách

`Trang chủ → Khóa học → Thư viện trực quan hóa → (Đăng ký | Đăng nhập)`

Khách có thể xem nội dung giới thiệu và các minh họa công khai. Thao tác cần tài khoản dẫn đến đăng nhập/đăng ký; không tự động tạo dữ liệu học tập trước khi xác thực.

### 5.2 Sinh viên

`Đăng nhập → Chọn khóa học → Chọn chương/bài → Học và tương tác trực quan → Luyện tập → Xem giải thích → Ôn Flashcard`

Khi có bài kiểm tra:

`Bài kiểm tra được giao → Xem hướng dẫn/thời lượng → Làm bài → Nộp bài → Xem kết quả/nhận xét → Theo dõi tiến độ`

Chỉ chủ sở hữu bài nộp được xem dữ liệu cá nhân của mình; bài kiểm tra có thể giới hạn xem đáp án cho đến khi giảng viên cho phép.

### 5.3 Giảng viên

`Đăng nhập → Chọn khóa học/lớp → Soạn bài hoặc quản lý ngân hàng câu hỏi → Tạo bài tập/bài kiểm tra → Theo dõi bài nộp → Chấm và phản hồi → Xem thống kê`

Giảng viên xem dữ liệu trong phạm vi lớp/khóa học được phân công. Cập nhật nội dung đã giao cần giữ lịch sử/trạng thái nhất quán trong phạm vi mô phỏng.

### 5.4 Quản trị viên

`Đăng nhập → Dashboard quản trị → Quản lý người dùng hoặc khóa học → Tạo/cập nhật/vô hiệu hóa → Kiểm tra số liệu tổng quan`

Thao tác ảnh hưởng dữ liệu cần thông báo kết quả rõ ràng và xác nhận trước khi vô hiệu hóa/xóa.

## 6. Tính năng cốt lõi và điểm nhấn trực quan

| Tính năng | Mô tả |
| --- | --- |
| Trang khóa học và bài học | Duyệt nội dung theo khóa học, chương, bài; thể hiện trạng thái học và đường dẫn đến phần luyện tập liên quan. |
| Đồ thị hàm số động | Vẽ đồ thị bằng Canvas hoặc SVG; cho phép thay đổi miền khảo sát/tham số và đọc tọa độ cơ bản. Các giới hạn đầu vào cần được kiểm tra để tránh đồ thị không hợp lệ. |
| Trực quan hóa đạo hàm/tiếp tuyến | Chọn điểm `x₀`, hiển thị tiếp tuyến và hệ số góc tại điểm; khi `x₀` thay đổi, điểm khảo sát và đường tiếp tuyến cập nhật đồng bộ. Nội dung cần có chú giải để phân biệt hàm số, tiếp tuyến và điểm tiếp xúc. |
| Trực quan hóa tích phân | Minh họa diện tích có hướng trên khoảng xác định bằng các hình chữ nhật tổng Riemann; cho phép thay đổi số khoảng chia `n` và phương pháp lấy mẫu nếu phạm vi cho phép. Cần nêu rõ đây là xấp xỉ và giá trị có thể âm khi hàm nằm dưới trục hoành. |
| Lời giải tự luận từng bước | Hiển thị đề bài, hướng tiếp cận, từng phép biến đổi, lý do áp dụng và kết luận; có thể mở/đóng từng bước để người học tự suy nghĩ trước. |
| Luyện tập và kiểm tra | Chọn câu hỏi theo chương/mức độ; ghi nhận câu trả lời, kết quả và phản hồi. Bài kiểm tra có trạng thái và thời lượng theo cấu hình. |
| Bộ thẻ Flashcard | Lật thẻ giữa khái niệm/câu hỏi và định nghĩa/công thức/giải thích; hỗ trợ duyệt theo chủ đề và đánh dấu thẻ cần ôn lại. |
| Quản lý và thống kê | Giảng viên quản lý bài học, câu hỏi, bài tập và bài nộp; quản trị viên quản lý tài khoản/khóa học; thống kê tổng hợp theo lớp hoặc toàn hệ thống. |

## 7. Danh mục màn hình

Dự án dự kiến có **20 màn hình**, gồm 4 màn hình dùng chung, 3 màn hình khách, 5 màn hình sinh viên, 5 màn hình giảng viên và 3 màn hình quản trị viên. Mã truy cập, quyền CRUD và trạng thái giao diện từng trang được mô tả tại [docs/screen-list.md](screen-list.md).

## 8. Thiết kế dữ liệu giả lập (`data/db.json`)

### 8.1 Quy ước chung

- Mỗi collection là một mảng JSON; mỗi bản ghi có `id` duy nhất, dạng chuỗi hoặc số nhất quán trong dữ liệu mẫu.
- Các trường thời gian dùng ISO 8601, ví dụ `2026-12-20T09:00:00+07:00`.
- Các trường quan hệ lưu ID tham chiếu; ví dụ `lesson.chapterId` trỏ đến `chapters.id`.
- Tên trường dưới đây là đề xuất ban đầu, có thể điều chỉnh khi triển khai nhưng cần cập nhật tài liệu và các luồng sử dụng liên quan.
- Không lưu mật khẩu thật. Với demo, nếu cần xác thực, chỉ dùng tài khoản giả lập và dữ liệu không nhạy cảm.

### 8.2 Collections và trường chính

| Collection | Trường dữ liệu chính | Quan hệ/chú thích |
| --- | --- | --- |
| `users` | `id`, `fullName`, `email`, `role`, `status`, `avatarUrl`, `createdAt`, `updatedAt` | `role`: `student`, `lecturer` hoặc `admin`. Không lưu mật khẩu/hash trong collection mà JSON Server công khai; đăng nhập của bản demo chỉ mô phỏng giao diện. |
| `courses` | `id`, `title`, `code`, `description`, `thumbnailUrl`, `status`, `lecturerIds`, `createdAt`, `updatedAt` | `lecturerIds` tham chiếu `users.id`; có thể phân biệt Giải tích 1 và Giải tích 2. |
| `chapters` | `id`, `courseId`, `title`, `order`, `summary`, `status` | `courseId` tham chiếu `courses.id`; `order` xác định thứ tự chương. |
| `lessons` | `id`, `chapterId`, `title`, `order`, `content`, `learningObjectives`, `visualizationConfig`, `estimatedMinutes`, `status`, `updatedAt` | `chapterId` tham chiếu `chapters.id`. `visualizationConfig` mô tả loại minh họa và tham số được phép. |
| `questions` | `id`, `courseId`, `chapterId`, `authorId`, `type`, `prompt`, `options`, `answerKey`, `solutionSteps`, `difficulty`, `tags`, `status`, `createdAt` | `authorId` tham chiếu `users.id`; `answerKey` không hiển thị cho người làm bài trước thời điểm được phép. |
| `exams` | `id`, `courseId`, `title`, `description`, `questionIds`, `durationMinutes`, `availableFrom`, `availableTo`, `attemptLimit`, `status`, `createdBy` | `questionIds` tham chiếu `questions.id`; `createdBy` tham chiếu `users.id`. |
| `submissions` | `id`, `examId`, `studentId`, `answers`, `startedAt`, `submittedAt`, `score`, `feedback`, `gradedBy`, `gradedAt`, `status` | `examId` tham chiếu `exams.id`; `studentId`/`gradedBy` tham chiếu `users.id`. `score` có thể chưa có trước khi chấm. |
| `flashcards` | `id`, `courseId`, `chapterId`, `front`, `back`, `tags`, `createdBy`, `status`, `updatedAt` | `courseId`, `chapterId` và `createdBy` là các tham chiếu tương ứng; mặt trước/mặt sau cần ngắn gọn, đúng nội dung học thuật. |

### 8.3 Mẫu cấu trúc rỗng

`data/db.json` khởi tạo các mảng trên ở trạng thái rỗng để JSON Server nhận diện collection. Dữ liệu mẫu sẽ được thêm sau khi thống nhất nội dung và luồng kiểm thử.

## 9. Giả định, giới hạn và tiêu chí nghiệm thu sơ bộ

### Giả định/giới hạn

- Đồ án sử dụng HTML, CSS, JavaScript và JSON Server theo phạm vi môn học; chưa bao gồm dịch vụ xác thực, cơ sở dữ liệu production hay triển khai bảo mật thực tế.
- Nội dung toán học và kết quả minh họa cần được thành viên kiểm tra lại trước khi trình diễn.
- Quyền hạn phía client chỉ phục vụ mô phỏng; không dùng ứng dụng để xử lý dữ liệu học tập thật.

### Tiêu chí nghiệm thu sơ bộ

1. Có đủ 20 màn hình trong danh mục, điều hướng phù hợp với vai trò.
2. Các luồng chính của khách, sinh viên, giảng viên và quản trị viên có thể trình diễn bằng dữ liệu mẫu.
3. Đồ thị/tiếp tuyến/tổng Riemann cập nhật theo tương tác và có nhãn giải thích dễ hiểu.
4. Các thao tác CRUD được phản hồi rõ ràng; dữ liệu mẫu sau thao tác nhất quán giữa các màn hình liên quan.
5. Hoàn thành kiểm tra responsive cơ bản và chuẩn bị liên kết thiết kế, demo, video theo yêu cầu học phần.
