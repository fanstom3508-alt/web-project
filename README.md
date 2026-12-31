# Web Project — Lập trình Web (LTW)

Dự án nhóm 3 thành viên, sử dụng chung một repository cho hai giai đoạn:

- **Giữa kỳ:** website tĩnh với HTML, CSS, JavaScript.
- **Cuối kỳ:** phát triển website động với Java Servlet, JSP, JDBC và MySQL.

Dự án sử dụng Maven, Java 17 và Apache Tomcat 10.1. README này hướng dẫn cài đặt, chạy dự án và làm việc nhóm trên GitHub.

## 1. Môi trường phát triển

Các phiên bản dưới đây là môi trường tham chiếu đã được cài đặt và kiểm tra trên Windows.

| Công cụ | Phiên bản tham chiếu | Trang tải chính thức |
| --- | --- | --- |
| Git for Windows | 2.54.0.windows.1 | [Git](https://git-scm.com/download/win) |
| Eclipse Temurin JDK | 17.0.21.1 | [Adoptium — JDK 17](https://adoptium.net/temurin/releases/?version=17) |
| IntelliJ IDEA | 2026.3.2 | [JetBrains](https://www.jetbrains.com/idea/download/) |
| Apache Maven | 3.9.16 | [Maven](https://maven.apache.org/download.cgi) |
| Apache Tomcat | 10.1.63 | [Tomcat 10](https://tomcat.apache.org/download-10.cgi) |
| Jakarta Servlet API | 6.0.0 | Maven tự tải theo `pom.xml` |
| MySQL Community Server | 8.0.46 | [MySQL](https://dev.mysql.com/downloads/mysql/) |
| Navicat Premium Lite | 17.3.12 | [Navicat Premium Lite](https://www.navicat.com/en/download/navicat-premium-lite.html) |

**Quy ước phiên bản:** sử dụng Java 17, Maven 3.9.x và Tomcat 10.1.x; ưu tiên các phiên bản tham chiếu ở bảng. Nếu phiên bản tham chiếu không còn được cung cấp hoặc có bản vá bảo mật mới, thống nhất với nhóm trước khi thay đổi. Git, IDE và Navicat có thể dùng phiên bản tương thích mới hơn. MySQL 8.0.46 là môi trường tham chiếu hiện tại; nếu máy đang sử dụng MySQL 8.4 hoặc phiên bản khác, thống nhất với nhóm trước khi sử dụng cho giai đoạn cuối kỳ, không tự ý nâng cấp/hạ cấp cơ sở dữ liệu đang có.

Không cần mua IntelliJ Ultimate để build và chạy dự án bằng Maven và Tomcat bên ngoài IDE. Không cài JRE thay cho JDK.

## 2. Cài đặt trên Windows

### Cài đặt thủ công

1. **Git:** chạy bộ cài Windows, cho phép sử dụng Git từ terminal và ứng dụng khác.
2. **JDK:** chọn Temurin JDK 17, Windows x64, bộ cài MSI. Bật tùy chọn đặt `JAVA_HOME` nếu phù hợp. Có thể giữ các JDK khác đã cài, không cần gỡ Java 26.
3. **IntelliJ IDEA:** cài phiên bản Windows, có thể sử dụng tính năng Java/Maven miễn phí.
4. **Maven:** tải binary ZIP, giải nén, ví dụ vào `%LOCALAPPDATA%\LTW\tools\apache-maven-3.9.16`.
5. **Tomcat:** tải binary ZIP của Tomcat 10.1, giải nén, ví dụ vào `%LOCALAPPDATA%\LTW\tools\apache-tomcat-10.1.63`. Không tải gói source code. Kiểm tra SHA-512 của file tải với checksum do Apache công bố.
6. **MySQL:** nếu chưa có, cài MySQL Community Server và hoàn tất MySQL Configurator. Sử dụng cổng 3306 cho môi trường local; không mở truy cập từ bên ngoài. Tự đặt mật khẩu, không chia sẻ trên GitHub. Nếu MySQL đã hoạt động, không cài đè.
7. **Navicat:** cài Premium Lite (miễn phí), tạo kết nối đến MySQL local khi cần.

Maven và Tomcat có thể được giải nén ở thư mục khác. Đặt các biến môi trường theo đường dẫn thực tế tại máy mình; không sao chép đường dẫn của người khác. Nên dùng `JAVA_HOME`, `MAVEN_HOME`, `CATALINA_HOME` cho các lệnh bên dưới.

Nếu chưa thiết lập các biến, có thể đặt cho phiên PowerShell hiện tại (đổi các đường dẫn cho đúng máy của mình):

```powershell
# Chỉ thay đường dẫn JDK bằng đường dẫn thực tế đã cài.
$env:JAVA_HOME = "C:\duong-dan\jdk-17"
$env:MAVEN_HOME = "$env:LOCALAPPDATA\LTW\tools\apache-maven-3.9.16"
$env:CATALINA_HOME = "$env:LOCALAPPDATA\LTW\tools\apache-tomcat-10.1.63"
```

Các biến trên chỉ tồn tại trong terminal hiện tại; có thể đặt trong Windows Environment Variables nếu muốn lưu lâu dài. Không cần thay đổi Java mặc định toàn hệ thống nếu đã có JDK khác.

### Cài đặt bán tự động (tùy chọn)

Trưởng nhóm có thể gửi riêng script **Setup-LTW.ps1**. Script không nằm trong repository.

- Cài Git, JDK 17 và IntelliJ IDEA trước; script kiểm tra ba công cụ này, không tự cài nếu thiếu.
- Script có thể tải Tomcat/Maven, cài MySQL/Navicat hoặc giữ bản đã có, rồi kiểm tra môi trường. Nếu chưa có MySQL, script có thể chọn MySQL 8.4; cần thống nhất phiên bản với nhóm trước khi sử dụng cho dự án. Có thể bỏ qua phần cơ sở dữ liệu bằng `-SkipDatabase`.
- Script không sửa mã nguồn, không commit hoặc push Git. MySQL có thể cần thao tác trong trình cấu hình.

Mở PowerShell tại thư mục thực sự chứa script, ví dụ Downloads:

```powershell
cd "$env:USERPROFILE\Downloads"
powershell -NoProfile -ExecutionPolicy Bypass -File ".\Setup-LTW.ps1" -TomcatVersion 10.1.63 -MavenVersion 3.9.16 -SkipDatabase
```

Chỉ chạy script nhận từ nguồn tin cậy sau khi xem nội dung. Lệnh không thay đổi Execution Policy vĩnh viễn. Nếu phiên bản đã chỉ định không còn tại mirror Apache hoặc máy đã có bản khác, trao đổi với nhóm; không tự ý gỡ/cài đè. Có thể dùng script không kèm `-SkipDatabase` khi đã thống nhất phần cơ sở dữ liệu.

### Kiểm tra phiên bản

Trong PowerShell (sau khi đặt các biến môi trường):

```powershell
git --version
& "$env:JAVA_HOME\bin\java.exe" -version
& "$env:JAVA_HOME\bin\javac.exe" -version
& "$env:MAVEN_HOME\bin\mvn.cmd" -version
& "$env:CATALINA_HOME\bin\version.bat"
```

Maven phải báo Java version 17; Tomcat phải thuộc dòng 10.1.x. MySQL có thể kiểm tra bằng Navicat, kết nối localhost:3306 và chạy `SELECT VERSION();`.

Nếu `java -version` báo phiên bản khác, kiểm tra Java qua `JAVA_HOME` và Project SDK thay vì gỡ JDK đang có.

## 3. Tham gia và clone repository

1. Chấp nhận lời mời Collaborator từ chủ repository trên GitHub.
2. Mở trang repository, chọn **Code → HTTPS**, sao chép URL clone.
3. Trong IntelliJ: **File → New → Project from Version Control** hoặc **Clone Repository**, dán URL và chọn thư mục lưu. Có thể dùng terminal thay thế:

```bash
git clone <HTTPS_URL_CUA_REPOSITORY>
cd web-project
git switch develop
git pull --ff-only origin develop
```

Thay `<HTTPS_URL_CUA_REPOSITORY>` bằng URL thực tế vừa sao chép; không chạy nguyên dấu giữ chỗ. Nếu `develop` chưa xuất hiện, chạy `git fetch origin` rồi `git switch --track origin/develop`.

Chỉ tin cậy project của nhóm. Không bật chế độ tin cậy mọi project không rõ nguồn gốc.

## 4. Cấu hình IntelliJ IDEA

### Java

Mở **File → Project Structure** (`Ctrl+Alt+Shift+S`):

- Project SDK: Eclipse Temurin JDK 17 (Add JDK from disk nếu chưa có).
- Language level: 17 hoặc SDK default khi SDK là Java 17.

### Maven

Mở **Settings** (`Ctrl+Alt+S`) → **Build, Execution, Deployment → Build Tools → Maven**:

- Maven home path: thư mục Maven đã giải nén trên máy mình (vd. `%LOCALAPPDATA%\LTW\tools\apache-maven-3.9.16`).
- Importing → JDK for importer: Use Project JDK.
- Runner → JRE: Project SDK hoặc Temurin 17.
- Không bật Skip Tests.

Khi mở repository, nếu IntelliJ hỏi **Load Maven Project**, chọn đồng ý. Nếu chưa nhận Maven, mở `pom.xml`, chọn Add as Maven Project hoặc reload trong Maven tool window.

## 5. Cấu trúc dự án

```text
web-project/
├── src/
│   └── main/
│       ├── java/              # Java, Servlet, Model, DAO, Controller (cuối kỳ)
│       ├── resources/         # Tài nguyên và cấu hình không chứa bí mật
│       └── webapp/
│           ├── assets/
│           │   ├── css/
│           │   ├── js/
│           │   └── images/
│           ├── WEB-INF/       # Tài nguyên nội bộ (khi cần)
│           └── index.html
├── .gitignore
├── pom.xml
└── README.md
```

Cấu trúc trên là định hướng chung; Git không theo dõi thư mục rỗng, vì vậy thư mục chưa có file có thể chưa xuất hiện sau khi clone. Tạo chúng khi cần, không bắt buộc thêm file giữ chỗ.

- Giữa kỳ tập trung vào `src/main/webapp`.
- Cuối kỳ thêm code Java, JSP, JDBC và MVC theo thiết kế đã thống nhất.
- Không tự ý đổi cấu trúc, package chung hoặc dependency trong `pom.xml` mà chưa trao đổi.

## 6. Build và chạy website

Mở Terminal (PowerShell) tại thư mục gốc của project, nơi có `pom.xml`. Đảm bảo biến môi trường đã được thiết lập ở mục 2.

### Build

```powershell
& "$env:MAVEN_HOME\bin\mvn.cmd" clean package
```

Khi có `BUILD SUCCESS`, Maven tạo file `target/web-project.war`. Không đưa file WAR này lên Git.

### Deploy

Lần đầu, khi Tomcat chưa chạy:

```powershell
Copy-Item ".\target\web-project.war" "$env:CATALINA_HOME\webapps\" -Force
$env:JRE_HOME = $env:JAVA_HOME
& "$env:CATALINA_HOME\bin\startup.bat"
```

Mở [http://localhost:8080/web-project/](http://localhost:8080/web-project/). Giữ cửa sổ Tomcat đang chạy. Nếu cổng 8080 bị chiếm, kiểm tra ứng dụng đang dùng cổng; không dừng tiến trình chưa xác định.

Sau khi sửa code, có thể build và copy lại WAR khi Tomcat đang chạy và auto-deploy được bật:

```powershell
& "$env:MAVEN_HOME\bin\mvn.cmd" clean package
if ($LASTEXITCODE -eq 0) {
    Copy-Item ".\target\web-project.war" "$env:CATALINA_HOME\webapps\" -Force
}
```

Đợi Tomcat triển khai lại, rồi refresh trình duyệt. Nếu trang không cập nhật, xem log và dừng/khởi động lại Tomcat của dự án.

Dừng Tomcat khi không sử dụng:

```powershell
& "$env:CATALINA_HOME\bin\shutdown.bat"
```

Nếu Tomcat được cấu hình chạy qua một instance riêng hoặc service, dùng đúng cơ chế dừng của instance đó, không dừng ứng dụng khác.

**Lưu ý:** Tomcat 10 sử dụng namespace `jakarta.servlet.*`, không dùng `javax.servlet.*` trong code Servlet mới. `pom.xml` đã khai báo Servlet API với scope `provided` vì Tomcat cung cấp thư viện này. Giai đoạn web tĩnh chưa cần cấu hình kết nối MySQL.

## 7. Quy tắc nhánh Git

| Nhánh | Mục đích |
| --- | --- |
| `main` | Phiên bản ổn định, dùng để nộp hoặc phát hành |
| `develop` | Tích hợp và kiểm thử code của cả nhóm |
| `feature/<ten-tinh-nang>` | Phát triển chức năng mới từ develop |
| `fix/<ten-loi>` | Sửa lỗi từ develop |
| `hotfix/<ten-loi>` | Sửa lỗi khẩn cấp của bản ổn định, cần thống nhất cách đồng bộ về develop |

Luồng thông thường:

```text
feature/* hoặc fix/*
          │
          ▼  Pull Request + Review
       develop
          │
          ▼  Pull Request + Review
         main
```

Không commit hoặc push trực tiếp lên `main` và `develop`. Không force push, không xóa các nhánh được bảo vệ. Mỗi tính năng dùng một nhánh riêng; tránh nhiều người sửa cùng một file khi chưa trao đổi.

## 8. Quy trình làm một nhiệm vụ

### Bắt đầu

Kiểm tra thay đổi local trước khi chuyển nhánh; commit vào nhánh đang làm hoặc trao đổi nếu chưa thể commit.

```bash
git status
git switch develop
git pull --ff-only origin develop
git switch -c feature/homepage
```

Đặt tên nhánh ngắn, chữ thường, phân cách bằng dấu gạch nối, ví dụ `feature/product-list`, `fix/navbar-responsive`.

### Làm việc và commit

Sau khi sửa code, chạy thử website và kiểm tra thay đổi.

```bash
git status --short
git diff
git add src/main/webapp/index.html
git diff --cached
git commit -m "feat: add homepage"
git push -u origin feature/homepage
```

Các đường dẫn, tên nhánh và nội dung commit trên là ví dụ; sửa chúng theo nhiệm vụ thực tế. Chỉ add file cần thiết, không add file cá nhân hoặc bí mật.

### Quy ước commit

| Prefix | Mục đích | Ví dụ |
| --- | --- | --- |
| `feat` | Thêm tính năng | `feat: add product listing` |
| `fix` | Sửa lỗi | `fix: correct navigation link` |
| `style` | Chỉnh kiểu trình bày code, định dạng | `style: format HTML source` |
| `refactor` | Tổ chức lại code, không đổi hành vi | `refactor: simplify menu logic` |
| `chore` | Cấu hình, thiết lập | `chore: initialize Maven web project` |
| `docs` | Cập nhật README | `docs: update environment setup` |

Mỗi commit nên có một mục đích rõ ràng. Thay đổi giao diện làm thay đổi chức năng có thể dùng `feat` hoặc `fix` tùy tình huống.

## 9. Pull Request (PR), Review, Approve và Merge

### Người làm chức năng

1. Push nhánh cá nhân lên GitHub.
2. Tạo Pull Request: **base = develop**, **compare = nhánh feature/fix của mình**.
3. Điền tiêu đề, tóm tắt thay đổi và cách kiểm thử; có thể đính kèm ảnh minh họa giao diện ngay trên PR.
4. Yêu cầu ít nhất một thành viên khác review.
5. Nếu được yêu cầu chỉnh sửa, sửa trên cùng nhánh rồi push commit mới.

### Người review

1. Đọc mô tả PR, xem mục **Files changed**.
2. Kiểm tra code và nếu cần, chạy thử chức năng trên máy local.
3. Kiểm tra không có file bí mật, file build hoặc file cấu hình cá nhân.
4. Chọn **Request changes** nếu phát hiện lỗi; chọn **Approve** nếu mã nguồn đáp ứng yêu cầu.
5. Giải quyết các trao đổi chưa hoàn tất trước khi merge.

### Merge

Theo cấu hình bảo vệ nhánh đã thiết lập:

- Phải có ít nhất **1 approval hợp lệ từ người khác**.
- Không tự approve PR của mình.
- Approval cũ có thể bị hủy khi có commit mới; cần review lại.
- Lượt push mới nhất phải được người khác phê duyệt theo ruleset.
- Các cuộc thảo luận phải được giải quyết trước khi merge.
- Dùng **Squash and merge** cho PR từ nhánh tính năng vào develop.
- Chỉ đưa develop vào main sau khi tích hợp, kiểm thử và có PR được approve.

**Lưu ý phát hành:** Ruleset main hiện đã được cấu hình Squash. Với nhánh develop tồn tại dài hạn, về lâu dài nên thống nhất cho phép **Merge commit** đối với PR develop → main (chủ repository phải điều chỉnh ruleset trước khi áp dụng), để Git giữ được quan hệ lịch sử nhánh khi phát hành nhiều lần. Không tự thay đổi ruleset hoặc merge trực tiếp.

Sau khi PR tính năng được merge, có thể xóa nhánh tính năng và cập nhật develop:

```bash
git switch develop
git pull --ff-only origin develop
```

Nếu có xung đột, trao đổi với người sửa cùng phần code; không force push để giải quyết.

## 10. Quy định về mã nguồn và dữ liệu

- Đưa lên Git: mã nguồn HTML/CSS/JS/Java/JSP, hình ảnh được phép sử dụng, `pom.xml`, `.gitignore`, README và cấu hình chung không chứa dữ liệu nhạy cảm.
- Không đưa lên Git: `.idea/`, `*.iml`, `target/`, `out/`, file build `*.war`, `*.class`, log, file môi trường có bí mật, mật khẩu DB, token và API key.
- Không đưa báo cáo, slide, tài liệu môn học hay bài tập giấy lên GitHub. README là ngoại lệ để hướng dẫn thống nhất môi trường và quy trình làm việc.
- Không đưa thông tin cá nhân, dữ liệu thật hoặc tài sản không có quyền chia sẻ lên repository public.
- Giữ nguyên quy trình bảo vệ main/develop và thực hiện qua PR. Không tự bypass.
- Không commit khi build lỗi hoặc chức năng chưa được kiểm thử, trừ khi trao đổi trước với nhóm.

## 11. Kiểm tra trước khi gửi PR

- [ ] Làm việc trên đúng nhánh feature/fix.
- [ ] Maven báo BUILD SUCCESS.
- [ ] Website chạy ở localhost:8080/web-project/ và phần chức năng liên quan hoạt động.
- [ ] Đã kiểm tra git status và git diff --cached.
- [ ] Không có file cá nhân, file build, tài liệu không thuộc repository hoặc bí mật.
- [ ] Commit rõ nội dung và PR trỏ đúng vào develop.
- [ ] Có người khác review và approve trước khi merge.
