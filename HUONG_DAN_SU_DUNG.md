# Hướng dẫn dùng skill "english-ops-speaking"

Skill giúp bạn luyện nói tiếng Anh công sở, chủ đề vận hành kinh doanh, bằng cách nhập vai với AI. Mặc định phù hợp trình độ TOEIC ~400.

## Cách 1 – Cài vào Claude.ai / Claude Desktop (khuyên dùng)
1. Tải file `english-ops-speaking.skill` (nằm trong thư mục này).
2. Vào **Settings → Capabilities (hoặc Customize) → Skills → Upload skill**, chọn file `.skill`.
3. Bật skill. Mở chat mới và nói, ví dụ: *"Luyện nói tiếng Anh, TOEIC 400, tình huống giao hàng trễ."*

## Cách 2 – Dùng trong Claude Code
Chép cả thư mục `english-ops-speaking/` vào:
- `~/.claude/skills/` (dùng cho mọi dự án), hoặc
- `<dự án>/.claude/skills/` (chỉ dùng trong dự án đó).

Khởi động lại Claude Code, sau đó nói yêu cầu luyện nói như trên.

## Cách 3 – Không cài được skill
Mở chat với bất kỳ AI nào, dán nội dung file `english-ops-speaking/SKILL.md` làm chỉ dẫn đầu tiên, rồi nói tình huống bạn muốn luyện.

## Quy trình một buổi luyện (15–20 phút)
1. **Bắt đầu**: nói trình độ + tình huống. Ví dụ: *"TOEIC 400, mình là nhân viên kho, luyện báo cáo hàng tồn kho."*
2. **Nhập vai**: AI nói 1–2 câu và kèm câu mẫu để bạn điền. Trả lời 6–10 lượt.
3. **Nói thành tiếng**: đọc to câu bạn gõ, hoặc dùng chế độ voice của ứng dụng. Càng nói ra miệng càng nhớ.
4. **Nhận tổng kết**: AI chỉ lỗi và gợi ý câu tự nhiên hơn. Bạn nói lại 3 câu quan trọng nhất.
5. **Lặp lại ngày hôm sau** với cùng tình huống nhưng bớt nhìn khung mẫu.

## Lộ trình gợi ý 4 tuần (mỗi tuần 3 buổi)
| Tuần | Tình huống | Mục tiêu |
|---|---|---|
| 1 | Stand-up hằng ngày; đặt hàng với nhà cung cấp | Câu ngắn, đúng, đọc số/ngày tháng |
| 2 | Giao hàng trễ (gọi điện); kiểm kho | Xin lỗi, giải thích, đưa phương án |
| 3 | Báo cáo KPI đơn giản; giới thiệu quy trình | Nói số liệu, nối ý bằng first/then/finally |
| 4 | Khiếu nại chất lượng; xin gia hạn | Nhận trách nhiệm, đề nghị lịch sự |

## Câu lệnh mẫu để gõ
- "Luyện nói TOEIC 400, tình huống đặt hàng với nhà cung cấp."
- "Sửa lỗi ngay trong lúc nói." (hoặc "sửa sau khi kết thúc")
- "Khó quá, nói chậm và gợi ý câu trả lời giúp mình."
- "Tăng độ khó, khách hàng giận hơn."
- "Cho mình 5 câu mẫu để mang về dùng ở công ty."
- "Luyện pitch 60 giây về quy trình xuất kho."
- "Bắt đầu lại tình huống trước nhưng không có khung mẫu."

## Mẹo để tiến bộ nhanh
- Luyện đều 15 phút mỗi ngày tốt hơn 2 giờ một lần.
- Dùng tình huống thật ở công ty bạn (tên hàng, số liệu giả lập tương tự).
- Ghi lại câu AI sửa vào sổ tay, ôn lại trước buổi sau.
- Đừng sợ sai: chế độ mặc định sửa sau khi nói xong để bạn giữ mạch.

---

# Skill thứ 2: english-ops-curriculum (giáo trình 4 kỹ năng)
Giáo trình 12 tuần cho 4 nhóm kỹ năng: đọc hiểu quy trình/hợp đồng/báo cáo, viết email, thuyết trình số liệu, điều phối và đàm phán.

**Cài đặt:** giống skill 1. Upload `english-ops-curriculum.skill` lên claude.ai, hoặc chép thư mục `english-ops-curriculum` vào `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`).

**Cách dùng:**
- "Bắt đầu giáo trình, TOEIC 400" → học từ tuần 1 theo lộ trình.
- "Học module email, hôm nay xin gia hạn giao hàng"
- "Đây là email của mình, sửa giúp" (dán email đã ẩn thông tin nhạy cảm)
- "Cho mình đoạn hợp đồng giả lập để tập đọc"
- "Kiểm tra mini module thuyết trình"
- Muốn nhập vai nói tự do: dùng skill `english-ops-speaking`.

---

# Skill thứ 3: english-teacher-ai (cô giáo AI Teacher Anna)
Cô giáo trò chuyện trực tiếp, dẫn dắt từng bước: khởi động → bài mới → hội thoại ngắn → sửa lỗi → tổng kết.

**Cài đặt:** `git pull`, rồi chạy trong PowerShell:
`Copy-Item -Recurse -Force .\english-teacher-ai $env:USERPROFILE\.claude\skills\`
Hoặc upload `english-teacher-ai.skill`. Sau đó gõ `/reload-skills`.

**Cách dùng:** gõ `/english-teacher-ai Dạy mình tiếng Anh, TOEIC 400.` rồi trả lời cô từng câu.
