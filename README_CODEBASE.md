# Codebase Onboarding — Hướng dẫn sử dụng

Đọc hiểu source code hiện hữu và sinh hai tài liệu tiếng Việt: `docs/PROJECT_OVERVIEW.md` và `docs/DD.md` (AS-IS). DD có Flowchart, Sequence Diagram Mermaid và bảng mô tả chi tiết từng bước, liên kết source code. Không sửa code ứng dụng. Có thể cung cấp thêm tài liệu nghiệp vụ hoặc kỹ thuật hiện có để AI đối chiếu với source code; không bắt buộc.

## 1. Phiên bản này có gì?

- `understand-codebase`: skill điều phối và template đã thống nhất, tự nhận diện tài liệu tham chiếu theo từng task.
- `doc-and-modernize`: **đã có sẵn**, nguyên bản từ ZIP bạn cung cấp (SKILL.md + 2 reference). Workflow chỉ tái sử dụng phương pháp khảo sát trong Documentation mode, giới hạn từng luồng; không thực hiện toàn bộ workflow kiến trúc gốc hay Modernization mode.
- `acquire-codebase-knowledge` và `documentation-writer`: cài trực tiếp một lần từ GitHub Awesome Copilot theo bước 3. Chưa đóng gói bản gốc vì môi trường tạo ZIP không phân giải được github.com.
- `domain-modeling`, `grill-with-docs`, `grilling`: tùy chọn, không cần cho workflow cơ bản.
- Không BMad, không uv, không Teach, không toolkit/installer riêng.

## 2. Chuẩn bị

Claude Code, Git, Node.js 22+ và npm/npx (để dùng Skills CLI), Python 3.8+ (khuyến nghị 3.11+ cho scanner của acquire-codebase-knowledge). Không cần uv. Nếu copy skill bằng tay, Node/npm không phải dependency riêng của skill doc-and-modernize.

Giải nén, bật hiển thị thư mục ẩn nếu cần. Copy `.claude/`, `.codebase-work/` và `README_CODEBASE.md` vào thư mục gốc repository đang tìm hiểu, cùng cấp `src/`, `pom.xml` nếu dùng Java. Không ghi đè các file hiện có mà chưa xem khác biệt. Tạo `docs/` nếu chưa có. Nếu có tài liệu tham chiếu, chuẩn bị `docs/references/` theo mục 4. Không copy ZIP vào bên trong một thư mục skill. Nếu đang dùng bản cũ, thay riêng thư mục `understand-codebase` bằng bản mới; giữ dữ liệu `.codebase-work/` và docs, đọc mục 8 trước khi tiếp tục. Có thể xóa các skill BMad cũ chỉ khi không còn workflow nào khác sử dụng chúng.

## 3. Cài skill còn thiếu (PowerShell tại root project)

```powershell
npx skills@latest add github/awesome-copilot --skill acquire-codebase-knowledge documentation-writer -a claude-code -p --copy
```

Không cài lại `doc-and-modernize` nếu dùng bản có sẵn trong ZIP. `-p` chọn project, `--copy` tránh symlink. Nếu CLI phiên bản hiện tại thay đổi, xem `npx skills@latest add --help` và chọn phạm vi project. Không bỏ qua xác nhận bảo mật. Kiểm tra danh sách upstream bằng `npx skills@latest add github/awesome-copilot --list` nếu thiếu tên skill. Chỉ tải nguồn chính thức. Các lệnh tải phiên bản upstream hiện tại, chưa pin commit; giữ lock file nếu CLI sinh ra.

Tùy chọn: cài các skill Matt Pocock nếu cần thống nhất thuật ngữ hoặc hỏi chuyên gia nghiệp vụ:

```powershell
npx skills@latest add mattpocock/skills --skill domain-modeling grill-with-docs grilling -a claude-code -p --copy
```

Không cần cài nhóm tùy chọn để chạy init/next. Nếu upstream yêu cầu cấu hình riêng, xem SKILL.md thực tế và chỉ setup khi cần. Không tự động thực hiện setup hay tạo ticket. Kiểm tra bằng:

```powershell
Get-ChildItem -Force .claude/skills -Directory | Select-Object Name
Test-Path .claude/skills/understand-codebase/SKILL.md
Test-Path .claude/skills/doc-and-modernize/SKILL.md
Test-Path .claude/skills/acquire-codebase-knowledge/SKILL.md
Test-Path .claude/skills/documentation-writer/SKILL.md
```

Bốn lệnh Test-Path cần trả `True`. Review nội dung skill và scanner trước khi cho phép chạy. Khởi động lại Claude Code tại root project.

## 4. Chuẩn bị tài liệu tham chiếu (tùy chọn)

Workflow vẫn chạy được chỉ với source code. Nếu đã có BRD, SRS, DD cũ, business rules, đặc tả API, database schema, BPMN, test cases hoặc ADR, hãy đặt chúng trong `docs/references/` tại root project. Không cần tạo thư mục con nếu chỉ có vài file.

```text
docs/
  references/                    # INPUT: tài liệu gốc
    INDEX.md                     # danh mục tham chiếu (khuyến nghị)
    business/                    # BRD, SRS, business rules
    technical/                   # DD cũ, architecture, database, BPMN
    integrations/                # API specification, tài liệu đối tác
  PROJECT_OVERVIEW.md            # OUTPUT: AI sinh ra
  DD.md                          # OUTPUT: AI sinh ra
```

Phân biệt `docs/references/` (tài liệu của dự án) với `.claude/skills/understand-codebase/references/` (template và hướng dẫn của skill). Không đặt tài liệu dự án trong thư mục skill.

### 4.1. Danh mục tài liệu

Nếu có nhiều tài liệu, tạo `docs/references/INDEX.md` để AI chỉ đọc tài liệu liên quan đến task hiện tại (Pull Context). Ví dụ minh họa:

```markdown
# Reference Documents

| File (tương đối với docs/references/) | Nội dung | Phạm vi | Phiên bản / Ngày |
|---|---|---|---|
| business/BRD.md | Yêu cầu nghiệp vụ | Toàn hệ thống | v1.0 |
| business/payment.md | Quy tắc thanh toán | Payment | v2.0 |
| technical/Old-DD.md | Thiết kế cũ | Toàn hệ thống | Chưa rõ |
| integrations/Partner-API.pdf | API đối tác | Policy | v1.2 |
```

Ưu tiên Markdown, TXT, JSON, YAML hoặc BPMN. PDF, Word và Excel có thể dùng nếu agent đọc được nội dung; nếu không, cung cấp bản trích xuất Markdown/TXT và giữ bản gốc để đối chiếu. Không coi tên file là bằng chứng về nội dung.

### 4.2. Cách sử dụng (tự động)

Chỉ cần đặt tài liệu trong `docs/references/` (có thể dùng `INDEX.md` mẫu đi kèm ZIP). Không cần thêm prompt nhắc lại mỗi session.

```text
/understand-codebase init
```

`init` lập danh mục tài liệu (kể cả file chưa ghi trong INDEX.md), ghi dấu vết phiên bản nội dung và chỉ đọc tài liệu tổng quan cần thiết. Với từng flow:

```text
/clear
/understand-codebase next
```

Skill đọc STATE, danh mục và các phần tài liệu liên quan đến đúng task hiện tại; đối chiếu với source, ghi kết quả và checkpoint. Nếu không có tài liệu tham chiếu, skill tiếp tục phân tích chỉ từ source code. Nếu file không đọc được, skill ghi giới hạn, không đoán nội dung. Khi thêm, xóa hoặc sửa tài liệu, chạy `/understand-codebase refresh` để đưa phần bị ảnh hưởng vào backlog, kể cả khi source không đổi. Sau đó dùng `next` để cập nhật từng phần. `verify` cũng kiểm tra các nguồn tài liệu liên quan; `status` chỉ đọc checkpoint.

### 4.3. Nguyên tắc đối chiếu

| Nguồn | Vai trò |
|---|---|
| Source code và configuration | Hành vi được triển khai và cấu hình tại revision đang phân tích; không khẳng định hành vi production nếu chưa kiểm chứng |
| Test cases | Hành vi kỳ vọng được test mô tả; không khẳng định test đã pass nếu chưa chạy |
| BRD / SRS / business rules | Yêu cầu và ý định nghiệp vụ |
| DD cũ / ADR / API specification | Thiết kế, quyết định hoặc hợp đồng tại phiên bản tài liệu |
| BA / PO / Developer | Xác nhận các điểm chưa rõ hoặc mâu thuẫn |

- Trích dẫn source code theo file, class/method, dòng và revision; tài liệu tham chiếu theo đường dẫn, section/trang và phiên bản nếu có.
- Phân biệt nội dung đã quan sát (`OBSERVED`), suy luận (`INFERRED`), chưa đủ bằng chứng (`UNKNOWN`) và cần xác nhận (`NEEDS_CONFIRMATION`).
- Bảng đối chiếu trong DD mục 3.11a sử dụng `MATCH` (khớp trong phạm vi đã kiểm chứng), `CONFLICT` (mâu thuẫn có bằng chứng), `UNKNOWN` (chưa đủ bằng chứng). Khi mâu thuẫn, dẫn cả hai nguồn, liên kết ID với câu hỏi cần xác nhận. Không tự chọn bên đúng hoặc sửa implementation. `VERIFIED` chỉ nói tài liệu đã được review, không đồng nghĩa các mâu thuẫn đã được giải quyết.
- Ví dụ: BRD yêu cầu từ 18 tuổi, code kiểm tra từ 16 tuổi. DD ghi rõ hai điều kiện, tham chiếu tương ứng và yêu cầu BA/PO xác nhận.
- Không sửa tài liệu gốc, không đưa secrets, dữ liệu khách hàng hoặc thông tin nhạy cảm vào tài liệu sinh ra. Chỉ lưu tài liệu nội bộ trên repository được phép.

## 5. Workflow mỗi session

| Session | Lệnh Claude Code | Kết quả |
|---|---|---|
| 1 | `/understand-codebase init` | Mapping, Overview, danh sách luồng và STATE.md |
| 2 | `/understand-codebase next` | Phân tích một luồng, viết phần DD và checkpoint |
| 3... | `/understand-codebase next` | Một task tiếp theo (trace hoặc review) |
| Chọn luồng | `/understand-codebase flow BF-03` | Phân tích luồng đã xác định bằng ID thực tế |
| Review | `/understand-codebase verify all` | Đối chiếu docs với source và tài liệu liên quan; ghi phạm vi và giới hạn |
| Refresh | `/understand-codebase refresh` | Xác định phần bị ảnh hưởng khi source hoặc tài liệu tham chiếu thay đổi |
| Status | `/understand-codebase status` | Tiến độ, blocker và task tiếp theo |

Sau mỗi task đã checkpoint, chạy `/clear`, sau đó gọi `next` trong context mới. Skill tự áp dụng quy định tài liệu tham chiếu tại mục 4.2, không cần nhắc lại prompt. `next` có thể chọn task VERIFY thay vì TRACE tùy backlog. `all` chỉ dùng khi muốn xử lý nhiều task trong cùng phiên; không tự clear context. `init` mặc định compact: dùng scanner/checklist của mapper, không bắt buộc sinh bảy file kỹ thuật trung gian. `init full` giữ nguyên output mapper trong `docs/codebase/` làm tài liệu trung gian. Nếu documentation-writer yêu cầu duyệt outline, xác nhận template/phạm vi đã thống nhất, không bypass gate. Với skill chỉ người dùng được gọi, agent phải yêu cầu bạn gọi.

## 6. Cấu trúc sau khi cài và chạy

```text
my-project/
  .claude/skills/
    understand-codebase/          # có sẵn
      SKILL.md
      agents/openai.yaml
      references/
        PROJECT_OVERVIEW.md      # template
        DD.md                    # template
        STATE.md                 # template checkpoint
        dependencies.md
        output-contract.md
    doc-and-modernize/           # có sẵn, nguyên bản
      SKILL.md
      references/
        copilot-instructions.template.md
        migration-hazards.md
    acquire-codebase-knowledge/  # cài bước 3
    documentation-writer/        # cài bước 3
    domain-modeling/             # tùy chọn
    grill-with-docs/              # tùy chọn
    grilling/                    # tùy chọn
  .codebase-work/
    STATE.md                     # sinh khi init
    evidence/                    # sinh khi trace
  docs/
    references/                  # INPUT tùy chọn, do bạn cung cấp
      INDEX.md                   # danh mục tài liệu (khuyến nghị)
      business/
      technical/
      integrations/
    PROJECT_OVERVIEW.md          # sinh khi init
    DD.md                        # sinh và cập nhật theo flow
  README_CODEBASE.md
  src/                           # code hiện hữu
```

## 7. Hai tài liệu đầu ra

- Overview: mục đích, phạm vi nghiệp vụ, stack, kiến trúc, cấu trúc source, domain, tích hợp, danh sách flow và hướng dẫn đọc code.
- DD: từng flow, flowchart, sequence diagram, bảng xử lý chi tiết, business rules, state, database/transaction, API/Kafka/BPMN, exception, test, source references, open questions, review.

Bảng xử lý bắt buộc: `Bước | Thành phần xử lý | Input | Logic xử lý chi tiết | Output / Bước tiếp | Xử lý ngoại lệ | Source Code`. Đồng bộ ID bước giữa sơ đồ và các bảng. Có thể sửa hai template trong `understand-codebase/references/` để đổi format. DD mặc định một file; chỉ tách theo flow khi yêu cầu. Working files không phải tài liệu bàn giao. Mọi nhận định quan trọng có dẫn chứng file/dòng/method; nếu dùng tài liệu tham chiếu, bổ sung nguồn tài liệu và ghi nhận CONFLICT khi có mâu thuẫn; ghi SHA và dirty status; không suy diễn quy tắc hoặc coi phân tích tĩnh là xác nhận production. Không đưa secrets hoặc dữ liệu khách hàng vào docs. Không gửi private source ra ngoài; không chạy migration, build, test, service hay truy vấn môi trường thật nếu chưa được phép.

## 8. Nâng cấp từ bản cũ

Không xóa tài liệu đã có. Kiểm tra trạng thái cũ bằng `/understand-codebase status`. Nếu STATE chứa blocker BMad hoặc report path cũ, yêu cầu agent giữ các report làm lịch sử, cập nhật dependency và đưa task bị block do BMad về TODO sau khi xác nhận scope/revision; không tự đánh dấu hoàn thành. Với STATE cũ chưa có dấu vết tài liệu tham chiếu, dùng `refresh` để lập kế hoạch bổ sung baseline theo phạm vi ảnh hưởng; không xóa tiến độ cũ, không tự đánh dấu hoàn thành. Dùng `refresh` nếu source hoặc tài liệu tham chiếu thay đổi. Các flow đã kiểm chứng không cần làm lại chỉ vì đổi skill phân tích. Không cần gỡ uv khỏi máy nếu công cụ khác đang sử dụng.

## 9. Codex (tùy chọn)

Copy hai thư mục skill có sẵn sang `.agents/skills/`, thay `-a claude-code` bằng `-a codex` khi cài các skill còn lại. Gọi `$understand-codebase init` hoặc yêu cầu dùng skill theo tên tùy phiên bản. Không cho hai agent ghi cùng một DD đồng thời.

## 10. Đồng bộ qua Git

Sau khi cài các skill dạng copy, commit các file skill, template, README, tài liệu đầu ra và checkpoint cần thiết để máy khác có thể clone và tiếp tục công việc. Chỉ commit `docs/references/` và `.codebase-work/evidence/` nếu nội dung được phép lưu trên repository đó. Gói mới cho phép Git theo dõi `.codebase-work/STATE.md` (các evidence/scan vẫn bị ignore mặc định); nếu đã có `.gitignore` riêng, chỉ merge quy tắc cần thiết. Kiểm tra `.gitignore`, lock file, giấy phép skill bên thứ ba và secrets trước khi push. Không force-add evidence nhạy cảm; nếu thiếu evidence sau khi clone, yêu cầu skill dựng lại bằng chứng theo phạm vi trước khi verify. Không commit `node_modules/`, `.venv/`, credentials hoặc `.claude/settings.local.json`. Máy mới vẫn cần công cụ môi trường ở mục 2. Khi clone, chạy `/understand-codebase status` để xem tiến độ trước khi tiếp tục.

## 11. Nguồn và giới hạn

- https://github.com/github/awesome-copilot/tree/main/skills/doc-and-modernize — bản gốc do người dùng cung cấp trong ZIP; không xác định được commit upstream chỉ từ ZIP.
- https://github.com/github/awesome-copilot — mapper và writer.
- https://github.com/mattpocock/skills — các skill tùy chọn.
- https://github.com/vercel-labs/skills — Skills CLI.

Đã kiểm tra cấu trúc và đóng gói skill điều phối, đồng thời giữ nguyên từng file trong ZIP doc-and-modernize. Không kiểm thử end-to-end trong Claude Code trên repository Java; chưa tải được mapper/writer từ GitHub trong môi trường tạo file. ZIP này là gói project-local, không phải gói cài offline đầy đủ. Các lệnh cài ở mục 3 cần kết nối mạng.

Bản cập nhật này đã sửa đồng bộ SKILL.md, template Overview/DD/STATE và output contract; giữ nguyên doc-and-modernize. Không bổ sung script hoặc dependency runtime. Đã kiểm tra cấu trúc gói, chưa chạy end-to-end trên Claude Code/Java.
