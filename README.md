# Day17-2A202600970-Ta-Duy-Xuan

## Thông tin học viên

| Trường | Điền |
|--------|------|
| Mã học viên | 2A202600970 |
| Họ tên | Tạ Duy Xuân |
| Dự án đang làm | AI Trợ lý Tư vấn và Đặt phòng Khách sạn |
| Vai trò của bạn trong dự án | Product Manager |

## Build-up Chain

| Hạng mục | Link / ghi chú |
|---|---|
| Day 16 artifact 02 | [02-jtbd-project-analysis.md](../Day16-2A202600970-Ta-Duy-Xuan/worksheet/02-jtbd-project-analysis.md) |
| Present board / frame / file | Nằm trong README này — Bước 3 (Cách A, B, C) |
| Phần của bạn trên board | Toàn bộ file này |

Công cụ dùng để làm studio: Markdown (README) + HTML (landing page artifact)

---

## Bước 0 — JTBD Checkpoint

| Câu hỏi | Điền |
|---|---|
| Core JTBD hiện tại là gì? | Lựa chọn và xác nhận chỗ ở phù hợp với hành trình và ngân sách cụ thể, nhanh và tự tin, ngay khi có ý định đi |
| Current workflow hiện tại là gì? | Mở Booking.com/Agoda → lọc tay hàng trăm kết quả → chuyển sang Google Maps/TripAdvisor đọc review → so sánh thủ công 30–60 phút → quyết định → bấm đặt |
| Pain step đau nhất là gì? | **Locate** (lọc candidates từ hàng trăm kết quả) + **Prepare** (đọc và so sánh thông tin giữa nhiều options) — hai bước này chiếm phần lớn friction |
| AI leverage point nằm ở bước nào? | Locate + Prepare: AI hiểu nhu cầu từ ngôn ngữ tự nhiên, trả về 3–5 gợi ý kèm tóm tắt ưu/nhược ngắn gọn → giảm thời gian ra quyết định |
| Điểm nào còn mơ hồ nhất trước khi vào phần hypothesis? | Liệu AI tóm tắt có đủ chất lượng và đủ tin để user chọn ngay từ 3 gợi ý đó, hay họ vẫn cần mở Booking.com để double-check? |

---

## Bước 1 — Hypothesis Quan Trọng Nhất

| Câu hỏi | Điền |
|---|---|
| Hypothesis bạn chọn là gì? | **AI có thể lọc và tóm tắt 3–5 gợi ý khách sạn đủ phù hợp để user ra quyết định chọn phòng mà không cần tự lọc thêm trên Booking.com** |
| Hypothesis này thuộc phần nào của dự án? | Core value proposition ở bước Locate + Prepare — đây là lý do chính user chuyển sang sản phẩm này thay vì giữ Booking.com |
| Nếu nó sai thì chuyện gì sập / yếu đi? | Sản phẩm mất đi lợi thế cốt lõi — nếu user vẫn phải mở Booking.com để kiểm tra thêm sau khi nhận gợi ý AI, thì AI chỉ là một bước thêm trong workflow, không giải được friction |
| Vì sao bạn chọn hypothesis này để làm bài hôm nay? | Đây là **Assumption A2** từ Day 16 — nếu AI không gợi ý đủ tốt, toàn bộ sản phẩm yếu đi. Đây cũng là thứ có thể test được ngay mà không cần build gì — chỉ cần tạo gợi ý tay và đưa cho user xem phản ứng. |

---

## Bước 2 — Current Approach Hiện Tại

| Câu hỏi | Điền |
|---|---|
| Dự án đã từng làm / đang định làm gì để test hypothesis này? | Build full AI recommendation engine: LLM backend hiểu ngữ cảnh chat + scrape/call OTA API lấy danh sách phòng thật + UI hiển thị kết quả → rồi mới biết gợi ý có tốt không |
| Cách đó có cần build gì tương đối lớn không? | Rất lớn: LLM prompt engineering cho travel context, OTA API integration, backend xử lý real-time availability, UI chat + card hiển thị |
| Cách đó tốn gì? | 2–4 tháng dev; chi phí API; cần data phòng thật để test; UI phải đủ tốt trước khi user mới chịu dùng để đánh giá gợi ý |
| Vì sao cách hiện tại đang đắt hoặc chậm? | Phải build gần xong mới có thể hỏi "gợi ý của AI có đủ tốt không?" — trong khi đây là câu hỏi có thể trả lời ngay bằng cách tạo gợi ý tay và đưa cho user xem phản ứng |
| Câu hỏi bắt buộc phải ghi ra | **Còn cách nào rẻ hơn để test "AI gợi ý có đủ tốt để user không cần lọc thêm" không?** |

---

## Bước 3 — 3 Cách Test Rẻ Hơn

### Cách A — So sánh có kiểm soát (Controlled Task Test)

| Trường | Điền |
|---|---|
| Tên hướng test | Controlled Comparison |
| Loại artifact | Test protocol + bảng ghi kết quả |
| Người dùng sẽ thấy gì? | Một kịch bản đặt phòng cụ thể. Nhóm A: tự tìm trên Booking.com như bình thường. Nhóm B: nhận 3 thẻ gợi ý AI (tạo tay bằng ChatGPT + Booking.com). Cả hai nhóm cùng được hỏi: "Bạn đã sẵn sàng chọn chưa, hay cần xem thêm?" |
| Phía sau bạn sẽ làm gì? | Mời 6–10 người quen, chia 2 nhóm. Với nhóm B: chuẩn bị sẵn 3 thẻ gợi ý theo format chuẩn. Ghi lại thời gian đến khi họ chốt + có mở Booking.com thêm không. |
| Vì sao cách này rẻ hơn current approach? | Không cần code. Không cần AI thật — gợi ý tạo tay 100%. Cần khoảng 3–4 giờ chuẩn bị + 1 buổi chạy test. |
| Nó giúp học được gì? | Nhóm AI có ra quyết định nhanh hơn không? Họ có mở Booking.com để double-check không? Confidence của hai nhóm khác nhau như thế nào? |
| Nó chưa giúp học được gì? | Test với gợi ý tay — chất lượng có thể tốt hơn AI thật. Số lượng user nhỏ. Kịch bản lab không giống hoàn cảnh thật (user không có tiền thật bị ảnh hưởng). |
| Artifact A nằm ở đâu? | [artifacts/controlled-test-protocol.md](./artifacts/controlled-test-protocol.md) |

---

### Cách B — Prototype thẻ gợi ý (Recommendation Card Format)

| Trường | Điền |
|---|---|
| Tên hướng test | Recommendation Card Prototype |
| Loại artifact | Wireframe 3 format thẻ gợi ý khác nhau (ASCII bên dưới) |
| Người dùng sẽ thấy gì? | 3 phiên bản format thẻ gợi ý AI: Format 1 (danh sách bullet), Format 2 (thẻ card có điểm mạnh/yếu), Format 3 (tóm tắt dạng đoạn văn ngắn). Cùng hỏi: "Với format này, bạn có thể chọn phòng từ đây không?" |
| Phía sau bạn sẽ làm gì? | Ngồi cạnh user, quan sát họ đọc và phản ứng. Ghi lại: họ bỏ sót thông tin gì? Muốn thấy thêm gì? Format nào khiến họ tự tin nhất? |
| Vì sao cách này rẻ hơn current approach? | Chỉ cần thiết kế 3 format thẻ (không cần AI thật, không cần code). Thời gian: 2–3 giờ. Có thể iterate format ngay trong buổi test. |
| Nó giúp học được gì? | Format nào đủ thông tin để user quyết định? Thông tin nào user hay thiếu và phải hỏi thêm? Thứ tự thông tin nào giúp đọc nhanh nhất? |
| Nó chưa giúp học được gì? | Không test được chất lượng gợi ý của AI thật (accuracy, relevance). Không test được flow trước đó (chat, nhập yêu cầu). |
| Artifact B nằm ở đâu? | Wireframe 3 format bên dưới (trong README này) |

**Wireframe — 3 format thẻ gợi ý:**

```
FORMAT 1 — Danh sách bullet
┌─────────────────────────────────┐
│ 🏨 Mường Thanh Luxury           │
│ 750.000đ/đêm · ⭐ 4.2           │
│                                 │
│ • View biển trực tiếp           │
│ • Bữa sáng miễn phí             │
│ • Huỷ miễn phí trước 18/06      │
│ • Cách biển Mỹ Khê 50m         │
│                                 │
│ ⚠️ Không nhận thú cưng          │
└─────────────────────────────────┘

FORMAT 2 — Card có cột Mạnh / Yếu
┌─────────────────────────────────┐
│ 🏨 Mường Thanh Luxury           │
│ 750.000đ/đêm · ⭐ 4.2           │
│─────────────────────────────────│
│ ✅ Mạnh         ⚠️ Cần lưu ý   │
│ View biển       Không pet       │
│ Bữa sáng ✓     Cách TT 3km     │
│ Huỷ miễn phí                   │
│─────────────────────────────────│
│ → Phù hợp nhất cho: cặp đôi,   │
│   gia đình muốn nghỉ dưỡng      │
└─────────────────────────────────┘

FORMAT 3 — Đoạn tóm tắt ngắn
┌─────────────────────────────────┐
│ 🏨 Mường Thanh Luxury           │
│ 750.000đ/đêm · ⭐ 4.2           │
│                                 │
│ Khách sạn phù hợp nhất với yêu  │
│ cầu của bạn: view biển thật,    │
│ gần Mỹ Khê, có bữa sáng và có  │
│ thể huỷ miễn phí. Điểm trừ duy │
│ nhất là hơi xa trung tâm (~3km).│
└─────────────────────────────────┘
```

> **KEY QUESTION khi show cho user:** Với thẻ này, bạn có thể chọn phòng ngay không — hay vẫn cần mở Booking.com để xem thêm?

---

### Cách C — WoZ live qua Zalo (Real-world Behavior Test)

| Trường | Điền |
|---|---|
| Tên hướng test | WoZ Live Recommendation |
| Loại artifact | Script vận hành + form theo dõi hành vi |
| Người dùng sẽ thấy gì? | Chat Zalo bình thường: user nhắn nhu cầu, nhận về 3 gợi ý AI format chuẩn trong vòng 3 phút. Không biết phía sau là người làm tay. |
| Phía sau bạn sẽ làm gì? | Operator nhận yêu cầu → dùng ChatGPT + Booking.com tạo 3 gợi ý format chuẩn → gửi lại. Sau 10 phút, hỏi: "Bạn đã chọn được chưa?" và "Bạn có mở Booking.com để kiểm tra thêm không?" |
| Vì sao cách này rẻ hơn current approach? | Không cần code, không cần LLM integration. Toàn bộ là manual. Chạy được ngay với 5–10 người trong 1 buổi. |
| Nó giúp học được gì? | Hành vi thật nhất: user có chọn từ 3 gợi ý không? Họ có mở Booking.com sau khi nhận gợi ý không? Câu hỏi họ hay hỏi thêm là gì? |
| Nó chưa giúp học được gì? | Gợi ý do người tạo có thể tốt hơn AI thật. Khó phân biệt "trust vào gợi ý" và "tin vì là người quen gửi". Không đo được scale. |
| Artifact C nằm ở đâu? | [artifacts/woz-live-script.md](./artifacts/woz-live-script.md) |

---

## Bước 4 — Artifact Checklist

| Cách | Đã có artifact chưa? | Artifact là gì? | Link / ảnh / frame |
|---|---|---|---|
| A — Controlled Test | Rồi | Test protocol + bảng ghi kết quả | [artifacts/controlled-test-protocol.md](./artifacts/controlled-test-protocol.md) |
| B — Card Format | Rồi | Wireframe 3 format thẻ gợi ý | Bước 3, phần Cách B trong README này |
| C — WoZ Live | Rồi | Script vận hành + form theo dõi | [artifacts/woz-live-script.md](./artifacts/woz-live-script.md) |

---

## Bước 5 — So Sánh Nhanh 3 Cách

| Tiêu chí | Cách A (Controlled Test) | Cách B (Card Format) | Cách C (WoZ Live) |
|---|---|---|---|
| Nhanh hơn current approach ở đâu? | Không cần build AI — tạo gợi ý tay | Không cần code, chỉ cần thiết kế | Không cần code, chạy ngay hôm nay |
| Rẻ hơn current approach ở đâu? | 1 buổi setup + test, ~5–10 người | 2–3 giờ thiết kế 3 format | Gần như miễn phí |
| Gần với hành vi thật tới đâu? | Trung bình — kịch bản lab, không có tiền thật | Thấp — chỉ test format, không có context thật | **Cao nhất** — user nhắn thật, nhu cầu thật |
| Học được điều gì rõ nhất? | AI có tiết kiệm thời gian so với Booking.com không? (đo được) | Format nào đủ thông tin để user quyết định? | User có mở Booking.com sau khi nhận gợi ý không? |
| Giới hạn lớn nhất là gì? | Lab setting — user biết đang được test | Không test chất lượng gợi ý, chỉ test format | Khó phân biệt trust vào gợi ý vs trust vào người gửi |

**Chốt nhanh:**
- **Cách nào nhìn thuyết phục nhất khi present:** Cách A — có số liệu so sánh cụ thể (thời gian, tỷ lệ cần xem thêm)
- **Cách nào dễ bị lớp phản biện nhất:** Cách C — khó tách "user tin AI" khỏi "user tin người quen đang làm WoZ"

---

## Bước 6 — Gom Lại Thành Present Board Cá Nhân

```
+--------------------------------------------------------------+
| 1. HYPOTHESIS: AI gợi ý đủ tốt → user không cần tự lọc     |
|    thêm trên Booking.com                                     |
|    → Nếu sai: AI chỉ là bước thêm trong workflow, không     |
|    giải được friction ở Locate + Prepare                     |
+------------------------------+-------------------------------+
| 2. CURRENT APPROACH          | Vì sao đắt / chậm?           |
|    Build LLM engine + OTA    | 2–4 tháng; phải build xong   |
|    API + chat UI → mới biết  | mới test được câu hỏi đơn    |
|    gợi ý có tốt không        | giản nhất: "gợi ý có tốt?"  |
+------------------------------+-------------------------------+
| 3. TEST A — Controlled       | 4. TEST B — Card Format      |
|    2 nhóm, cùng kịch bản    |    3 format thẻ gợi ý        |
|    Đo: thời gian, có mở     |    Đo: format nào đủ info    |
|    Booking.com thêm không?   |    để user quyết định ngay?  |
+------------------------------+-------------------------------+
| 5. TEST C — WoZ Live Zalo   | So sánh trade-off:           |
|    Gợi ý tay trong 3 phút   |    A: có số, lab setting     |
|    Đo: user có chọn ngay    |    B: format focus, no real  |
|    hay vẫn double-check?    |    C: thật nhất, khó tách    |
+--------------------------------------------------------------+
```

| Câu hỏi | Điền |
|---|---|
| Bạn đã gom đủ 5 khối lên board chưa? | Rồi — ASCII board phía trên và chi tiết trong từng bước |
| Ảnh / screen / artifact nào quan trọng nhất khi present? | Bảng so sánh kết quả Cách A (thời gian nhóm A vs B) + wireframe 3 format Cách B |
| Chỗ nào trên board đang bị dài chữ quá? | Bảng so sánh Bước 5 — cần rút xuống 3 dòng key khi present |

---

## Bước 7 — Present Cá Nhân

| Câu hỏi | Điền |
|---|---|
| Bạn sẽ mở link / frame nào khi present? | README này (wireframe Cách B) + [artifacts/controlled-test-protocol.md](./artifacts/controlled-test-protocol.md) |
| Bạn muốn lớp phản biện mạnh nhất vào chỗ nào? | Controlled test (Cách A) — gợi ý tạo tay có chắc đại diện được chất lượng AI thật không? Kết quả có generalize được không? |
| Nếu chỉ có 30 giây để mở đầu, bạn sẽ nói câu gì? | "Sản phẩm của nhóm yếu đi rõ rệt nếu AI gợi ý không đủ tốt để user thôi mở Booking.com — hôm nay tôi show 3 cách test điều đó mà không cần build gì." |

**Câu hỏi muốn lớp phản biện:**
1. Gợi ý tạo tay trong Cách A và C có chất lượng tốt hơn AI thật không — và nếu có, kết quả test có còn có giá trị không?
2. "User không mở Booking.com thêm" có thực sự chứng minh gợi ý AI đủ tốt, hay có thể chỉ là user lười double-check?

---

## Bước 8 — Ghi Lại Sau Present

| Câu hỏi | Điền |
|---|---|
| Phản biện quan trọng nhất bạn vừa nhận là gì? | *(cập nhật sau present tại lớp)* |
| Trong 3 cách test, cách nào bị hỏi nhiều nhất? | *(cập nhật sau present tại lớp)* |
| Bạn nhận ra cần chỉnh gì trên board / artifact? | *(cập nhật sau present tại lớp)* |
| Điều gì bạn muốn giữ nguyên sau phản biện? | *(cập nhật sau present tại lớp)* |

---

## Checklist trước khi nộp

- [x] Tôi đã checkpoint lại JTBD
- [x] Tôi đã chọn đúng 1 hypothesis
- [x] Tôi đã ghi lại current approach hiện tại của dự án
- [x] Tôi đã nghĩ ra ít nhất 3 cách rẻ hơn để test cùng hypothesis đó
- [x] Tôi đã làm artifact cho cả 3 cách
- [x] Tôi đã gom thành present board (ASCII board trong Bước 6)
- [ ] Tôi đã present hoặc chuẩn bị xong phần present cá nhân *(present tại lớp)*
