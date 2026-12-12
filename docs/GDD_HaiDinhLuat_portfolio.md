# Hai Định Luật
### Game Design Document · Bản portfolio · Tuấn (TuanNor) · 12/2026

> Tổng hợp từ Sổ tay thế giới và cốt truyện (bản 1.2) và dữ liệu game. Tài liệu đi theo thứ tự nguyên lý → luật → nội dung, vì đó cũng là thứ tự game được thiết kế.

---

## 1. Định vị

| | |
|---|---|
| **High concept** | RPG theo lượt ở thành phố nơi thực tại nghe theo lời khẳng định nào vững nhất |
| **Thể loại** | Turn-based party RPG, pixel art |
| **Nền tảng** | PC (Windows), Unity 6. Prototype gốc trên trình duyệt |
| **Cấu trúc** | 6 chương + chương 7 hậu truyện · 5 đồng đội · 3 con đường · 3 kết · 3 mức độ khó |
| **Câu hỏi chủ đề** | Một thế giới chỉ có một định luật có an toàn hơn thế giới có hai không? |
| **Câu hỏi kịch tính** | Có chặn được Seraph Số Không trước khi nó niệm xong câu "Xóa bỏ" không? |

**Nghịch lý trung tâm:** Học Đô muốn đo mọi thứ để không còn gì đáng sợ. Chính việc đo mọi thứ sinh ra thứ đáng sợ nhất.

---

## 2. Nguyên lý gốc

> **Thực tại không có luật cố định. Nó làm theo lời khẳng định nào chắc chắn nhất về nó.**

Có hai cách để một lời khẳng định trở nên chắc chắn:
1. **Đo kỹ tới mức không ai cãi được** (khoa học): lời khẳng định là phương trình, chắc hơn khi có thêm quan sát.
2. **Mang một ý nghĩa chưa ai hiểu thấu để cãi** (ma thuật): lời khẳng định là biểu tượng, chắc chừng nào chưa bị nhìn ra cách hoạt động.

Mọi luật chơi phải suy ra được từ nguyên lý này. Luật nào không suy ra được thì hoặc bị sửa, hoặc bị bỏ.

| Câu hỏi | Trả lời từ nguyên lý | Luật chơi |
|---|---|---|
| Vì sao khoa học mạnh dần trong trận? | Quan sát càng lâu, phương trình càng sát | Dữ liệu +1/lượt; Chính xác tăng theo Dữ liệu |
| Vì sao ma thuật yếu dần khi dùng? | Mỗi lần dùng, người có mặt hiểu thêm cách phép chạy | −1 bậc Thần bí mỗi lần dùng |
| Vì sao Thần bí hồi ở trận sau? | Người chứng kiến là người khác | Thần bí tính riêng từng trận |
| Vì sao luật khoa học neo vào người, ma thuật neo vào vật? | Phương trình thuộc về người tìm ra; ý nghĩa được gửi vào đồ vật | Hạ người neo hoặc phá vật biểu tượng → luật sụp |
| Vì sao phép lớn phải niệm? | Ý nghĩa lớn phải nói hết thì thực tại mới nghe | Niệm 1–3 lượt, có Độ vững, ngắt được |
| Vì sao trùm đổi điểm yếu ở pha 2? | Bị nhìn thấu tới mức sắp gục, trùm tự viết lại ý nghĩa của mình | Pha 2 đổi điểm yếu và kháng |
| Vì sao năng lực gia bị phản phệ khi dùng phép? | Cơ thể đã khắc một phương trình, giờ bị bắt tin thêm lời thứ hai | Mất máu khi dùng phép; Kẻ lai mất ít hơn |

**Giá trị của cách tiếp cận này:** người chơi không phải học một danh sách luật rời rạc. Hiểu nguyên lý là đoán được luật mới trước khi game giải thích, và truyện có sẵn lời giải thích cho mọi con số.

---

## 3. Core loop

| Nhịp | Hành động |
|---|---|
| Lượt | Chọn lệnh cho từng thành viên: đánh, viết luật, niệm phép, ngắt câu chú địch, dùng vật phẩm |
| Trận | Đọc điểm yếu, kháng, luật của địch → tranh ô luật → tích Dữ liệu hoặc quản lý Thần bí → hạ địch |
| Chương | Bản đồ thành phố → nhiệm vụ → trận → trùm; mỗi chương mở một luật chơi mới gắn với mốc truyện |
| Toàn game | Lên cấp, mở chiêu theo Vòng hoặc Thư viện, chọn đồng đội, đọc Sổ tay thế giới, chọn kết |

---

## 4. Hệ thống combat

### 4.1 Ba con đường
| Con đường | Nguồn sức mạnh | Lựa chọn khi tạo nhân vật | Hồ sơ trận đánh |
|---|---|---|---|
| **Năng lực gia** | Phương trình (khoa học) | Hệ: Điện từ, Nhiệt hỏa, Dịch chuyển | Khởi đầu chậm, mạnh dần theo Dữ liệu |
| **Ma thuật sư** | Ý nghĩa (ma thuật) | Trường phái (Rune, Thánh ca, Âm Dương) + Khế danh | Bùng nổ sớm, yếu dần; Khế danh giữ sàn Thần bí |
| **Kẻ lai** | Cả hai, trả giá | Hệ + trường phái | Linh hoạt nhất; trần Vòng 2, phản phệ nhẹ |

Mỗi con đường chỉ chọn 1–2 thứ khi nhập học; phần còn lại của build mở dần theo Vòng, cấp và Thư viện.

### 4.2 Bốn ô luật
Sân đấu có 4 ô luật dùng chung cho cả hai bên. Luật bậc cao đè luật bậc thấp; hạ người neo hoặc phá vật biểu tượng thì luật sụp. Trùm cũng viết luật, nên trận trùm là trận **tranh quyền viết luật**, thêm một trục chiến thuật ngoài máu và sát thương.

### 4.3 Niệm chú và ngắt
Phép lớn niệm 1–3 lượt, có Độ vững; đòn đánh và chiêu đẩy lùi có thể ngắt. Câu "Xóa bỏ" của Seraph là câu chú dài nhất game, buộc cả đội phối hợp ngắt. Độ khẩn của truyện ở chương cuối được chuyển thành một đồng hồ đếm ngược trong luật chơi.

### 4.4 Chiêu tiện ích
Mỗi hệ có chiêu ngoài sát thương: khiên, hồi dần, nạp tài nguyên cho đồng đội, làm yếu địch, đẩy lùi câu chú, làm lộ sơ hở, hút máu, hạ bậc luật địch, hồi Thần bí. Mục tiêu: mỗi con đường có vai trò riêng trong đội thay vì đua cùng một chỉ số sát thương.

### 4.5 Kết liễu quyết định kết
Khi Seraph còn ≤ 12% máu, nó khuỵu ở 1 HP và cả đội mở 3 chiêu kết liễu:

| Chiêu | Điều kiện | Kết |
|---|---|---|
| Định lượng tuyệt đối | Dữ liệu ≥ 8 | Thời đại Khoa học |
| Khế danh phong ấn | Có 1 luật ma thuật của đội trên sân | Thời đại Ma thuật |
| Hai định luật | Luật khoa học và luật ma thuật của đội cùng đứng trên sân | Hai định luật |

**Ý đồ:** kết là hệ quả của cách người chơi đã chơi trận cuối, không phải một nút bấm tách rời. Kết khó đạt nhất là kết giữ được cả hai thế giới: người chơi phải duy trì hai loại luật trên sân dưới áp lực của "Xóa bỏ". Độ khó của kết tương ứng với thông điệp của nó.

---

## 5. Thế giới, nhân vật, cấu trúc truyện

**Học Đô Arcadia:** thành phố khoa học 2,3 triệu dân, tám phần là học sinh. Cột đo khắp nơi thu **Dư Ảnh** của người đi qua. Học sinh được xếp hạng theo **Vòng** (0–5). **Bên kia Tường** là các giáo hội và hội pháp sư.

Mỗi đồng đội được xây quanh một **lời dối họ tin**; cung nhân vật là quá trình lời dối đó bị thử thách:

| Đồng đội | Vị trí | Lời dối |
|---|---|---|
| Hạ Minh | Ban Trực Đêm, Vòng 3, Phong áp | "Có luật thì có an toàn." |
| Ngân Lộ | Giáo đoàn Lam Chung, Thủy Kính | "Nhớ là đủ. Hành động là nguy hiểm." |
| Thạch Viễn | Vòng 4, Trọng lực (tùy chọn) | "Người to như tôi chỉ nên đứng chắn." |
| Thầy Quân | Kẻ Đốt Sách: trùm chương 4, rồi đồng đội (tùy chọn) | "Tro là thứ duy nhất không làm hại ai." |
| Lò Thạc | Vòng 0, băng Mái Tôn (từ chương 7) | Muốn được đo bằng một con số khác 0 |

| Chương | Mốc truyện | Luật chơi mới |
|---|---|---|
| 1. Ngày đầu ở Học Đô | Ẩu đả kèm "hiện tượng không giải thích được" | Đòn đánh, Dữ liệu |
| 2. Giáp sắt và Rune | Thấy ma thuật lần đầu (trùm Gã Đầu Sắt) | Luật neo vào vật, niệm chú |
| 3. Người đến từ bên kia | Gặp Ngân Lộ, biết về Thiên Thư | Thần bí |
| 4. Kẻ Đốt Sách | Ngân Lộ nhận ra kẻ thù của mình | Đè luật bằng bậc cao hơn |
| 5. Vườn ươm Thực tại | Dư Ảnh của chính bạn đã bị dùng | Luật địch bám người |
| 6. Thiên sứ không thuộc về ai | Seraph niệm "Xóa bỏ" | Mọi luật đã học |
| 7. Những cột đo im lặng | Hệ thống đo muốn "hiệu chuẩn" cả thành phố | Luật địch chặn Dữ liệu |

**Truyện và gameplay khóa vào nhau ở hai điểm:**
- Cú lật chương 5 (Dữ liệu bạn thu đã nuôi Seraph) chỉ có sức nặng vì người chơi đã tự tay tích Dữ liệu suốt game.
- Chương 7 lấy đi chính tài nguyên đã nuôi khoa học suốt game: người chơi phải thắng bằng thứ không đo được.

**Phép thử hòa hợp** được chạy cho tài liệu: bỏ truyện thì luật có mất nghĩa không; bỏ gameplay thì truyện có mất cú lật không; truyện và luật có nói ngược nhau không.

---

## 6. Độ khó và cân bằng

| Mức | Máu địch | Sát thương địch | Độ vững câu chú địch |
|---|---|---|---|
| Kể chuyện | ×0,7 | ×0,7 | −2 |
| Chiến thuật | ×1 | ×1 | gốc |
| Định luật khắc nghiệt | ×1,15 | ×1,3 | +2 |

**Phương pháp:** bot chơi hết game theo 3 con đường × 3 mức độ khó; ghi số lượt mỗi trận trùm, máu thấp nhất của đội, số trận thua.

**Mục tiêu mức Chiến thuật:** trùm 8–14 lượt, đội có lúc xuống dưới 20% máu, thỉnh thoảng thua 1–2 trận. Căng nhưng không bế tắc.

**Một vòng chỉnh tiêu biểu.** Dữ liệu tích theo lượt khiến Năng lực gia mạnh dần tới ×1,5 trong trận dài, trong khi phép tụt dần; Năng lực gia hạ trùm cuối nhanh gấp đôi các hệ khác. Hướng sửa đi vào gốc vấn đề thay vì chỉ giảm chỉ số:
- Kết liễu khoa học cần Dữ liệu ≥ 8 (trước 6), làm chậm điểm mở đòn kết thúc.
- Thưởng mỗi Vòng của Năng lực gia giảm.
- Khế danh giữ Thần bí không tụt dưới bậc 4, để Ma thuật sư không bị bào mòn trong trận dài.

**Kết quả:** không còn hệ nào nhanh gấp đôi hệ khác ở mức Chiến thuật.

**Độ khó cao:** mức Định luật khắc nghiệt ban đầu kéo trận trùm 21–25 lượt, dài mà không căng. Đã chuyển từ "máu địch cao" sang "sát thương địch cao" (×1,25/×1,2 → ×1,15/×1,3): độ khó tốt đến từ áp lực, không đến từ thời lượng.

---

## 7. Art, UI và audio direction

- **Pixel art vẽ bằng code** theo một bộ luật chung: ánh sáng trên-trái, mỗi chất liệu một dải 5 tông (bóng ngả tím lạnh, sáng ngả vàng ấm), viền chọn lọc, 8 khuôn nhân vật và quái.
- **UI pixel cho hai nền tảng:** desktop gói trận đánh vào 2 cột trong một màn hình; mobile xếp dọc.
- **Sổ tay thế giới:** 15 trang, mỗi trang có câu tóm, đoạn kể và khung "Trong trận" chỉ ra luật đó dùng thế nào. Lore làm luôn nhiệm vụ tutorial.
- **Nhạc mang nghĩa:** nhạc thành phố là các mẫu tối giản lệch pha (thành phố đang đếm); nhạc Seraph là thánh ca trên nền công nghiệp (thiên sứ do máy tạo ra); Kẻ Đốt Sách dùng nhạc cụ Việt (đàn tranh, sáo trúc, trống chầu). Trùm đổi bài khi dưới nửa máu.

---

## 8. Việc còn mở

- Playtest với người thật để đối chiếu với số liệu bot.
- Mở rộng nội dung sau kết (chương, đồng đội).
