# Workshop Teardown - MoMo Moni

## 1. Chọn sản phẩm để dùng thử

- **Sản phẩm:** MoMo
- **AI feature:** Moni - trợ thủ tài chính, chatbot phân tích chi tiêu
- **Cách truy cập:** app MoMo

## 2. Promise vs reality

### Product hứa gì?

- Hỗ trợ quản lý chi tiêu và phân loại giao dịch.
- Gợi ý giải pháp tài chính hoặc tiết kiệm dựa trên dòng tiền của người dùng.
- Trả lời câu hỏi về lịch sử chi tiêu ngay trong app.

### User nào được hứa sẽ được giúp?

- Người dùng MoMo đã có lịch sử giao dịch trong ví.
- Người muốn xem nhanh mình đã chi tiêu bao nhiêu, chi vào đâu, có thay đổi gì so với trước.
- Người kỳ vọng AI đóng vai một trợ lý tài chính cá nhân, không chỉ đọc dữ liệu mà còn giúp hiểu dữ liệu.

### Tôi kỳ vọng AI làm được task nào?

- Trả lời chính xác các câu hỏi như: tổng chi tiêu, chi theo nhóm, so sánh tháng này với tháng trước.
- Hiểu các câu hỏi mơ hồ như "từ khi dùng MoMo" và biết hỏi lại khi thiếu mốc thời gian.
- Đưa ra gợi ý tiếp theo có ích, ví dụ phát hiện khoản chi bất thường hoặc đề xuất xem theo khoảng thời gian khác.

### Khi dùng thật, điểm gãy xuất hiện ở đâu?

- Moni làm tốt khi câu hỏi rất rõ và map được thẳng vào dữ liệu chi tiêu.
- Moni yếu khi câu hỏi có ambiguity về thời gian hoặc phạm vi.
- Khi không chắc, hệ thống chưa chủ động hỏi lại mà có xu hướng tự chọn một mốc thời gian rồi trả lời.
- Khi trả lời sai, user phải tự phát hiện và tự prompt lại từ đầu.

## 3. Evidence

### Observation cụ thể

- Sau khi chuyển tiền hoặc thanh toán thành công, app hiện khung thống kê tuần hoặc tháng, cho thấy Moni bám vào use case quản lý chi tiêu đúng như phần marketing.
- Khi hỏi: `Tổng chi tiêu của tôi là bao nhiêu`, AI trả lời khá đúng và có thể so sánh với tháng trước.
- Sau mỗi conversation, hệ thống hiện câu hỏi: `Tôi có hữu ích không?` với 2 lựa chọn `có` và `không`.

### Prompt/input đã thử

- `Tổng chi tiêu của tôi là bao nhiêu`
- `Tổng chi tiêu của tôi từ lúc tôi dùng MoMo`

### Hành vi quan sát được

- Với câu hỏi rõ, AI trả kết quả cụ thể, nhanh, đúng chủ đề.
- Với câu hỏi `từ lúc tôi dùng MoMo`, AI không hỏi lại để làm rõ mốc thời gian mà tự trả về một khoảng ngày do hệ thống chọn.
- Có trường hợp câu trả lời mở đầu bằng một mốc thời gian, nhưng kết quả sau đó lại dùng mốc ngày khác, làm user khó tin vào output.

### Quote từ app

- `Tôi có hữu ích không?`

## 4. Bốn paths

| Path | Quan sát |
|---|---|
| Happy | Khi user hỏi một câu rõ ràng như `Tổng chi tiêu của tôi là bao nhiêu`, Moni trả lời trực tiếp, có số liệu cụ thể, đôi khi có thêm so sánh với tháng trước. |
| Low-confidence | Khi câu hỏi mơ hồ về thời gian như `từ lúc tôi dùng MoMo`, Moni chưa thể hiện trạng thái không chắc. Hệ thống không hỏi lại, không đưa options như `3 tháng gần đây`, `từ đầu năm`, `tùy chỉnh ngày`. |
| Failure | Khi AI suy diễn sai mốc thời gian, user chỉ biết bằng cách tự đọc và đối chiếu kết quả. Không có cảnh báo rằng hệ thống đang giả định dữ liệu đầu vào. |
| Correction | Khi user sửa lại, correction chưa được hỗ trợ bằng UI hoặc flow rõ ràng. User phải tự gõ prompt mới. Chưa thấy dấu hiệu hệ thống lưu preference hoặc học từ lần sửa trước. |

## 5. Finding thành product decision

### Finding 1

Khi user hỏi các câu có intent đúng nhưng thiếu mốc thời gian như `Tổng chi tiêu của tôi từ lúc tôi dùng MoMo`, AI/product tự suy diễn khoảng thời gian thay vì hỏi lại, hậu quả là user nhận được câu trả lời có vẻ hợp lý nhưng khó kiểm chứng và giảm niềm tin vào kết quả.

Lỗi thuộc layer: `Intent + Data-tool + UX recovery`

Nên sửa bằng:

- Requirement: mọi câu hỏi liên quan tới tổng hợp chi tiêu phải check đủ tham số thời gian trước khi truy vấn dữ liệu.
- UX: nếu thiếu tham số, bot phải hỏi lại hoặc đưa quick replies.
- Fallback: hiển thị rõ giả định đang dùng nếu hệ thống buộc phải default.
- Test case: câu `từ lúc tôi dùng MoMo`, `chi tiêu gần đây`, `dạo này tôi tiêu bao nhiêu` đều phải đi qua low-confidence path thay vì trả luôn.

### Finding 2

Khi AI trả lời sai hoặc chưa đủ rõ, product gần như chỉ cho user 2 lựa chọn là tự prompt lại hoặc thoát flow chat, hậu quả là việc sửa lỗi bị đẩy hoàn toàn cho user và không tận dụng được context của cuộc hội thoại trước đó.

Lỗi thuộc layer: `UX recovery + Promise`

Nên sửa bằng:

- Requirement: kết quả trả lời phải có action sửa nhanh ngay tại chỗ.
- UX: thêm `Chọn lại khoảng thời gian`, `Xem theo tháng`, `So sánh tháng trước`.
- Human role/fallback: nếu truy vấn quá mơ hồ hoặc hệ thống fail 2 lần liên tiếp, chuyển sang flow lọc dữ liệu truyền thống thay vì để user tự mò.

## 6. Sketch as-is / to-be

### As-is

```text
User: "Cho tôi biết tổng chi tiêu từ khi dùng MoMo."
    ->
AI: Tự suy diễn mốc thời gian
    ->
AI: Trả kết quả với khoảng ngày không rõ hoặc không nhất quán
    ->
User: Tự đọc để phát hiện sai
    ->
User: Gõ lại prompt từ đầu hoặc thoát chat
```

Điểm gãy:

- Gãy ở bước hiểu intent vì câu hỏi đúng nhu cầu nhưng thiếu tham số.
- Gãy ở bước recovery vì không có UI sửa lỗi tại chỗ.

### To-be

```text
User: "Cho tôi biết tổng chi tiêu từ khi dùng MoMo."
    ->
AI: "Mình chưa rõ mốc thời gian bạn muốn xem."
    ->
Quick replies: [Từ đầu năm] [3 tháng gần đây] [Từ khi mở ví] [Chọn ngày]
    ->
User chọn 1 option
    ->
AI truy vấn đúng khoảng thời gian
    ->
AI trả kết quả + action tiếp theo
    ->
Actions: [Đổi khoảng thời gian] [So sánh tháng trước] [Xem theo danh mục]
```

Path đã sửa:

- Low-confidence path có hỏi lại thay vì tự bịa.
- Failure path có thể recover ngay trong chat.
- Correction path được hỗ trợ bằng quick replies và edit action.

## 7. Path mạnh nhất và yếu nhất

- **Mạnh nhất:** Happy path với câu hỏi ngắn, rõ, bám sát dữ liệu có sẵn.
- **Yếu nhất:** Low-confidence và Correction path, vì hệ thống chưa biến ambiguity thành một flow làm rõ có kiểm soát.

## 8. Câu chốt cho SPEC

Finding này sẽ đổi SPEC ở chỗ: mọi truy vấn chi tiêu có tham số thời gian chưa rõ phải đi qua bước làm rõ bằng quick-reply hoặc picker trước khi AI được phép trả kết quả tổng hợp.

## 9. Tự kiểm trước khi nộp

- [x] Có observation cụ thể.
- [x] Có đủ 4 paths.
- [x] Finding được viết thành product decision.
- [x] Có sketch as-is và to-be.
- [x] Có một câu nói rõ finding này sẽ đổi gì trong SPEC.
