<p align="center">
  <img src="assets/logo.svg" alt="Maycobietvietkhong logo" width="108" height="108" />
</p>

<h1 align="center">Maycobietvietkhong</h1>

<p align="center">
  Bộ quy tắc viết sắc gọn và chống văn phong AI cho tiếng Việt lẫn tiếng Anh.<br/>
  Tương thích Antigravity, Claude Code, Cursor, Codex, Gemini CLI và chuẩn <code>npx skills add</code>.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-005E69" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/version-1.0.0-F26F33" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/skill-SKILL.md-0F1E36" alt="Agent Skill" />
</p>

---

## English Summary

**Maycobietvietkhong** (literally *"Do you even know how to write?"*) is a reusable Agent Skill and Antigravity plugin that forces AI assistants to write concrete, direct, natural prose in Vietnamese and English while stripping common AI writing tells.

It synthesizes 39 diagnostic patterns from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (`WP:AISIGNS`, updated Dec 2026), [softaworks/agent-toolkit](https://github.com/softaworks/agent-toolkit/blob/main/skills/writing-clearly-and-concisely/signs-of-ai-writing.md), William Strunk Jr.'s *The Elements of Style* (1918), and Vietnamese university essay conventions into 10 strict rules and a 4-gate self-check.

```bash
npx skills add trungngthin-sys/Maycobietvietkhong
```

Using a browser chat such as Gemini, ChatGPT, or Claude? Copy [`skills/Maycobietvietkhong/SKILL.md`](skills/Maycobietvietkhong/SKILL.md) into your Gem instructions, Custom Instructions, or Project instructions and attach both files in `skills/Maycobietvietkhong/references/`.

---

## Tại sao nên dùng Maycobietvietkhong

Khi nhờ mô hình ngôn ngữ viết tiểu luận, báo cáo hay kịch bản thuyết trình, văn bản trả ra thường rơi vào cùng một nhóm lỗi: mở đầu vòng vo, chêm tiếng Anh trong ngoặc đơn máy móc, lạm dụng *"Không chỉ X mà còn Y"*, nối đuôi *", qua đó góp phần..."*, liệt kê bộ ba tính từ rỗng, nhồi số liệu vào ngoặc đơn hoặc rò rỉ rác hội thoại.

Skill này ép AI sửa lỗi ngay từ gốc trước khi xuất câu trả lời. Tệp `SKILL.md` giữ gọn 10 điều luật cốt lõi, còn hai tệp trong `references/` tách riêng để AI chỉ nạp thêm khi cần quét sâu bài dài hoặc kiểm định định dạng học thuật tiếng Việt.

## Cài đặt nhanh

### Dùng chung qua CLI (Claude Code, Cursor, Codex, Gemini CLI và các agent hỗ trợ `skills`)

```bash
npx skills add trungngthin-sys/Maycobietvietkhong
```

### Cài thủ công từng công cụ

- **Antigravity:** Chép toàn bộ thư mục repository vào `~/.gemini/config/plugins/Maycobietvietkhong/` (Windows: `%USERPROFILE%\.gemini\config\plugins\Maycobietvietkhong\`), sau đó khởi động lại hoặc bật trong mục Plugins.
- **Claude Code:** Chép thư mục `skills/Maycobietvietkhong/` vào `~/.claude/skills/Maycobietvietkhong/`.
- **Codex:** Chép thư mục `skills/Maycobietvietkhong/` vào `~/.codex/skills/Maycobietvietkhong/`.
- **Gemini CLI:** Chép thư mục `skills/Maycobietvietkhong/` vào `~/.gemini/skills/Maycobietvietkhong/`.
- **Cursor:** Chép thư mục `skills/Maycobietvietkhong/` vào `.cursor/skills/Maycobietvietkhong/` trong dự án hoặc dùng nội dung `SKILL.md` làm rule viết văn.

### Dùng trên bản web (Gemini, ChatGPT, Claude)

Các trình duyệt webchat không chạy lệnh `npx skills add`, nhưng vẫn áp dụng được đầy đủ bộ quy tắc theo hai cách sau:

- **Cố định cho nhiều bài:** Mở [skills/Maycobietvietkhong/SKILL.md](skills/Maycobietvietkhong/SKILL.md), sao chép nội dung rồi dán vào hướng dẫn nền của từng nền tảng. Trên **Gemini**, tạo một **Gem**, dán `SKILL.md` vào ô hướng dẫn và tải thêm 2 tệp trong `skills/Maycobietvietkhong/references/` vào phần kiến thức đính kèm. Trên **ChatGPT**, dán `SKILL.md` vào **Custom Instructions**, hoặc tạo **Project** / **Custom GPT** rồi tải cả `SKILL.md` lẫn 2 tệp tham chiếu lên. Trên **Claude**, tạo một **Project**, dán `SKILL.md` vào phần hướng dẫn dự án và tải 2 tệp tham chiếu vào mục kiến thức dự án.
- **Dùng nhanh cho một lần viết:** Bấm nút **Code** → **Download ZIP** ở đầu trang GitHub để tải kho mã nguồn về, kéo thả `SKILL.md` cùng 2 tệp trong `references/` vào khung chat rồi nhắn: *"Đọc kỹ tệp `SKILL.md` và tuân thủ toàn bộ quy tắc trong đó để viết/sửa nội dung sau."*

## 10 điều luật thép

### 5 luật xây

1. **Mỗi đoạn một luận điểm, mở đoạn trực diện:** Câu đầu tiên nêu thẳng phát hiện chính. Cấm mở đoạn bằng *"Trong bối cảnh hiện nay..."* hay *"Ngày nay, với sự phát triển..."*.
2. **Thể chủ động, khẳng định và động từ trực tiếp:** Đặt chủ thể hành động làm chủ ngữ; dùng `là, có, dùng, tăng, giảm, gây ra` thay cho `đóng vai trò như là, sở hữu, tận dụng tối đa`.
3. **Ngôn ngữ cụ thể, đo đếm được:** Mọi nhận định phải đi kèm con số, tỷ lệ so sánh (*"gấp 2,3 lần"*, *"cứ 10 đơn có gần 4 đơn hủy"*) và hệ quả thực tế lên chi phí, thời gian hoặc quyết định vận hành.
4. **Cắt từ đệm, giữ mạch nhân quả:** Bỏ cụm rỗng (*"tiến hành thực hiện việc"*, *"mang tính chất"*, *"với mục đích nhằm để"*), nhưng giữ nguyên lý do *"vì sao"* và hệ quả *"dẫn tới đâu"* để văn không bị cụt ý.
5. **Đặt thông tin đắt giá ở cuối câu:** Chốt câu bằng con số quyết định, điểm đối lập sắc nét hoặc hành động cụ thể.

### 5 luật cấm

6. **Cấm từ phô trương, đuôi bình luận lửng lơ và khoảng giả tạo:** Loại bỏ nhóm từ kiểu *bức tranh toàn cảnh, then chốt, sống còn, đa chiều, liền mạch, pivotal, delve, tapestry, seamless*; cấm nối đuôi *", qua đó góp phần..."* và cấm mẫu *"Từ X đến Y"* khi hai đầu không cùng thang đo.
7. **Cấm 4 khuôn đối xứng phủ định, quy tắc số 3 và né lặp từ hoa mỹ:** Bỏ *"Không chỉ X mà còn Y"*, *"Đó không phải là X — đó là Y"*, *"Y thay vì X"* lặp kiểu tu từ, *"Không A. Không B. Chỉ có C."*, thói gom đúng 3 tính từ và việc đổi 4 tên khác nhau cho cùng một khái niệm.
8. **Thuần Việt, siết chặt ngoặc đơn, cân bằng dấu câu và khóa quy ước:** Cấm chêm tiếng Anh mở ngoặc máy móc kiểu `MỞ ĐẦU (INTRODUCTION)`; đưa số liệu vào mạch câu thay vì nhồi `(...)`; phối hợp tự nhiên câu ngắn và câu ghép; khóa đồng nhất ngôi xưng và chuẩn số tiếng Việt (`,` thập phân, `.` hàng nghìn).
9. **Văn xuôi sạch và cấm rác chatbot:** Cấm băm bài phân tích thành danh sách `- **Nhãn in đậm:** ...`, cấm tô đậm từ khóa rải rác, cấm emoji, cấm tiêu đề con rỗng, cấm lời rào đón kiểu *"Điều quan trọng cần lưu ý là..."* và mã truy xuất nội bộ (`oaicite`, `[cite: 1]`, `grok_card`).
10. **Trung thực trích dẫn:** Cấm quy chụp nguồn vô danh (*"Nhiều chuyên gia cho rằng"*), cấm bịa DOI/ISBN, cấm tạo danh mục tham khảo không xuất hiện trong thân bài. Thiếu dữ kiện phải báo rõ và hỏi lại.

## Trước và sau khi áp dụng

| Lỗi thường gặp | Bản dính mùi AI | Bản sau khi sửa |
|---|---|---|
| Song ngữ ngoặc đơn, từ sáo rỗng và đuôi bình luận | *Trong giai đoạn thấu cảm (Empathy), tỷ lệ người dùng bỏ giỏ hàng đạt 68% (34/50 người), qua đó nhấn mạnh vai trò then chốt của việc tối ưu trải nghiệm liền mạch.* | *Khảo sát giai đoạn thấu cảm ghi nhận 34 trên 50 người dùng, tương ứng 68%, thoát ứng dụng ngay ở bước nhập địa chỉ vì biểu mẫu bắt điền 11 trường thông tin bắt buộc.* |
| Đối xứng phủ định và quy tắc số 3 | *Giải pháp này không chỉ mang tính đột phá mà còn tạo ra sự thay đổi nhanh chóng, toàn diện và bền vững trong bức tranh toàn cảnh ngành bán lẻ.* | *Bỏ bước đăng ký tài khoản bắt buộc giúp rút thời gian đặt hàng trung bình từ 4 phút xuống còn 55 giây.* |
| Khoảng giả tạo và né động từ `là` | *Từ thói quen thanh toán tiền mặt đến chiến lược chuyển đổi số quốc gia, ví điện tử đóng vai trò như là một trụ cột không thể thiếu.* | *Ví điện tử hiện chiếm 42% giao dịch tại chuỗi cửa hàng nhờ hoàn tất thanh toán dưới 5 giây tại quầy.* |
| Rào đón kiểu chatbot và nguồn vô danh | *Các chuyên gia nhận định kết quả này cần được xem như tín hiệu bước đầu thay vì kết luận tuyệt đối, và điều quan trọng cần lưu ý là dữ liệu có thể thay đổi.* | *Kết quả thử nghiệm hiện giới hạn trên 25 sinh viên tại TP.HCM nên nhóm cần kiểm chứng thêm ở nhóm nhân viên văn phòng trước khi nhân rộng.* |

## Quy trình 4 chốt kiểm duyệt

Mỗi khi xuất văn bản, skill buộc mô hình rà soát ngầm qua 4 bước: khóa thể loại và quy ước, dựng bản thảo theo 5 luật xây, quét sạch 39 dấu hiệu AI theo danh mục tham chiếu, cuối cùng kiểm tra mạch nhân quả, chống lặp đoạn và khớp nguồn thật.

## Cấu trúc repository

```text
Maycobietvietkhong/
├── .gitignore
├── LICENSE
├── plugin.json
├── README.md
├── assets/
│   └── logo.svg
└── skills/
    └── Maycobietvietkhong/
        ├── SKILL.md
        └── references/
            ├── ai-writing-tells-catalog.md
            └── composition-and-vn-academic-craft.md
```

## Nguồn tham khảo và ghi nhận

- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (`WP:AISIGNS`, `/Style`, `/Markup`, cập nhật tháng 12/2026) — giấy phép CC BY-SA 4.0.
- [softaworks/agent-toolkit](https://github.com/softaworks/agent-toolkit/blob/main/skills/writing-clearly-and-concisely/signs-of-ai-writing.md) (`writing-clearly-and-concisely`).
- William Strunk Jr., *The Elements of Style* (1918, phạm vi công cộng).
- Quy chuẩn trình bày tiểu luận học thuật tiếng Việt UEH và kinh nghiệm biên tập thực tế.

## Đóng góp

Nếu phát hiện khuôn mẫu AI mới bằng tiếng Việt hoặc muốn bổ sung ví dụ sửa lỗi thực tế, bạn có thể mở Issue hoặc gửi Pull Request.

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE) © 2026 `trungngthin-sys`.
