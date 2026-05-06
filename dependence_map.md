# Day 20 — Workshop 4: Dependency Map

## Project
Learning Path AI — Personalized Skill Journey

## NOW Scope

Workshop 4 được thực hiện dựa trên cột **NOW** trong roadmap Day 20:

1. Initial Skill Assessment  
2. Personalized Learning Plan bản đơn giản  
3. Learn Session + AI Feedback bản đơn giản  

Mục tiêu của workshop này là xác định các **external dependencies** có thể làm dự án gặp rủi ro trong 30 ngày tới, viết **worst-case scenario**, chuẩn bị **Plan B cụ thể**, ước lượng **cost**, và vẽ **Critical Path** cho phần NOW.

---

# 1. External Dependencies

## Tổng quan

| # | Dependency | Tier | Vì sao nguy hiểm? |
|---|---|---|---|
| 1 | OpenAI / LLM Provider | Tier 1 — Critical | Ảnh hưởng trực tiếp đến feedback, giải thích lỗi, gợi ý plan và grading câu trả lời mở |
| 2 | Course Knowledge Base / RAG Data | Tier 1 — Critical | Nếu concept map, metadata hoặc retrieval sai thì assessment, feedback và learning plan đều sai |
| 3 | Database / Learning State Storage | Tier 1 — Critical | Nếu learning state mất hoặc sai, hệ thống không thể cá nhân hóa liên tục |

---

## Dependency 1: OpenAI / LLM Provider

### Tier

**Tier 1 — Critical**

### Vai trò trong sản phẩm

Learning Path AI có thể phụ thuộc vào LLM để:

- Sinh feedback cho câu trả lời của user.
- Giải thích vì sao user sai.
- Tóm tắt skill gap.
- Gợi ý learning plan.
- Hỗ trợ grading câu trả lời mở.
- Sinh hoặc biến thể câu hỏi học tập.

### Worst-case scenario

OpenAI API bị rate limit, tăng giá đột ngột, lỗi API hoặc account gặp vấn đề, khiến hệ thống không thể phản hồi feedback học tập trong thời gian chấp nhận được. Chi phí mỗi learning session có thể vượt mức dự kiến, làm sản phẩm càng có nhiều user càng tốn tiền.

### Plan B

Xây **LLM abstraction layer** để có thể chuyển provider trong vòng 7 ngày:

- OpenAI → Gemini / Claude / local model cho các tác vụ đơn giản.
- Tách riêng các tác vụ:
  - grading
  - feedback
  - explanation
  - plan generation
- Với câu hỏi có đáp án rõ ràng, dùng fallback không phụ thuộc LLM:
  - MCQ: chấm bằng answer key.
  - Short answer: chấm theo keyword/rubric.
  - Explain/design: dùng rubric + confidence threshold, nếu không đủ tin cậy thì chuyển sang review queue.

### Cost của Plan B

| Loại cost | Ước lượng |
|---|---|
| Thời gian dev | 5–7 ngày |
| Công việc chính | LLM abstraction layer, provider config, fallback grading, retry/caching |
| Chi phí vận hành | Có thể tăng 10–30% nếu provider thay thế đắt hơn |
| Trade-off | Feedback có thể kém mượt hơn, nhưng core learning loop vẫn chạy |

---

## Dependency 2: Course Knowledge Base / RAG Data

### Tier

**Tier 1 — Critical**

### Vai trò trong sản phẩm

Learning Path AI cần knowledge base để:

- Xác định concept và skill.
- Xây skill graph / concept graph.
- Sinh câu hỏi theo từng concept.
- Chấm câu trả lời theo rubric.
- Giải thích lỗi sai.
- Gợi ý phần học lại.
- Cá nhân hóa learning path theo skill gap.

### Worst-case scenario

RAG retrieval trả sai concept, thiếu nội dung liên quan, metadata không đủ hoặc chunking lỗi. Hệ thống có thể sinh feedback sai, đánh giá nhầm skill gap, và đề xuất learning path không phù hợp. Khi đó sản phẩm vẫn chạy, nhưng chạy sai hướng — dạng nguy hiểm nhất vì nhìn ngoài có vẻ thông minh.

### Plan B

Không để RAG tự động toàn phần làm nguồn quyết định duy nhất trong MVP.

Triển khai bản an toàn hơn:

- Xây **curated Concept Map** cho các ngày học.
- Chuẩn hóa metadata tối thiểu:
  - concept_id
  - day
  - skill_tags
  - difficulty
  - prerequisite
  - question_type
  - rubric_anchor
- Dùng **question bank kiểm soát thủ công** cho assessment và learn session bản đầu.
- RAG chỉ dùng để hỗ trợ giải thích hoặc trích xuất nội dung tham khảo, không quyết định trực tiếp learning state.
- Với các câu hỏi quan trọng, gắn rubric anchor rõ ràng để tránh grading mơ hồ.

### Cost của Plan B

| Loại cost | Ước lượng |
|---|---|
| Thời gian chuẩn hóa | 5–10 ngày |
| Công việc chính | Concept map, metadata schema, rubric anchor, curated question bank |
| Chi phí vận hành | Chủ yếu là thời gian product/learning designer |
| Trade-off | Scale chậm hơn, nhưng chất lượng ổn định hơn RAG tự động hoàn toàn |

---

## Dependency 3: Database / Learning State Storage

### Tier

**Tier 1 — Critical**

### Vai trò trong sản phẩm

Learning Path AI phải lưu và cập nhật learning state của user:

- Kết quả assessment.
- Skill gap.
- Learning plan hiện tại.
- Câu hỏi đã làm.
- Câu đúng / sai.
- Hint usage.
- Session history.
- Mistake status.
- Plan adjustment.

### Worst-case scenario

Learning state bị lưu sai, mất dữ liệu session, hoặc schema không đủ rõ để truy xuất lịch sử học. User có thể nhận learning plan không nhất quán, lỗi đã sửa vẫn bị tính là chưa sửa, hoặc tiến độ học bị reset. Khi đó sản phẩm mất niềm tin rất nhanh.

### Plan B

Thiết kế **learning_state schema tối giản** trước khi mở rộng UI phức tạp.

Trong 7 ngày có thể triển khai:

- Backup định kỳ hằng ngày.
- Event log cho các hành động chính:
  - assessment_completed
  - plan_generated
  - answer_submitted
  - feedback_viewed
  - session_completed
  - mistake_reviewed
- Export learning state ra JSON/CSV để khôi phục thủ công khi cần.
- Fallback local/session cache nếu database tạm lỗi.
- Migration script rõ ràng khi schema thay đổi.

### Cost của Plan B

| Loại cost | Ước lượng |
|---|---|
| Thời gian dev | 4–7 ngày |
| Công việc chính | Schema, event log, backup, export/recovery, migration |
| Chi phí vận hành | Thấp ở MVP, tăng khi user scale |
| Trade-off | Ban đầu schema đơn giản, chưa tối ưu cho analytics sâu |

---

# 2. Dependency Map Summary

| Dependency | Tier | Worst-case Scenario | Plan B | Cost |
|---|---|---|---|---|
| OpenAI / LLM Provider | Tier 1 — Critical | API bị rate limit, tăng giá hoặc lỗi, khiến feedback học tập chậm hoặc không chạy được | Xây LLM abstraction layer, fallback sang Gemini / Claude / local model, rule-based grading cho câu đơn giản | 5–7 ngày dev, chi phí vận hành có thể tăng 10–30% |
| Course Knowledge Base / RAG Data | Tier 1 — Critical | Retrieval sai concept hoặc thiếu dữ liệu, khiến feedback sai và learning plan không phù hợp | Dùng curated Concept Map, metadata schema, rubric anchor và question bank kiểm soát thủ công | 5–10 ngày chuẩn hóa dữ liệu |
| Database / Learning State Storage | Tier 1 — Critical | Learning state bị mất hoặc lưu sai, khiến plan không nhất quán và user mất tiến độ | Schema tối giản, event log, backup hằng ngày, export JSON/CSV, fallback local/session cache | 4–7 ngày dev |

---

# 3. Critical Path cho cột NOW

## 5–7 task chính

| # | Task | Mục tiêu |
|---|---|---|
| 1 | Chuẩn hóa Concept Map / Skill Taxonomy | Xác định concept, skill, prerequisite để assessment và plan có nền đúng |
| 2 | Thiết kế Assessment Rubric + Question Bank | Tạo câu hỏi và rubric để đo skill gap |
| 3 | Thiết kế Learning State Schema | Lưu kết quả assessment, session, câu sai, hint usage và plan |
| 4 | Xây Initial Skill Assessment Flow | Cho user làm assessment và xem skill gap |
| 5 | Xây Personalized Learning Plan Engine bản đơn giản | Sinh plan dựa trên skill gap và concept graph |
| 6 | Xây Learn Session + Feedback Flow bản đơn giản | Cho user học, trả lời, nhận feedback và lưu kết quả |
| 7 | Tracking + Analytics cho OKR | Đo activation, session completion, perceived relevance và retention sớm |

---

# 4. Task Dependencies

| Task | Phụ thuộc vào | Blocking task khác? |
|---|---|---|
| 1. Concept Map / Skill Taxonomy | Không | Blocking Task 2, 5, 6 |
| 2. Assessment Rubric + Question Bank | Task 1 | Blocking Task 4 |
| 3. Learning State Schema | Task 1 | Blocking Task 4, 5, 6, 7 |
| 4. Initial Skill Assessment Flow | Task 2, Task 3 | Blocking Task 5 |
| 5. Personalized Learning Plan Engine | Task 1, Task 3, Task 4 | Blocking Task 6 |
| 6. Learn Session + Feedback Flow | Task 1, Task 3, Task 5 | Blocking pilot validation |
| 7. Tracking + Analytics | Task 3, Task 4, Task 6 | Không blocking launch, nhưng cần để đo OKR |

---

# 5. Critical Path

```text
Concept Map / Skill Taxonomy
        ↓
Assessment Rubric + Question Bank
        ↓
Learning State Schema
        ↓
Initial Skill Assessment Flow
        ↓
Personalized Learning Plan Engine
        ↓
Learn Session + Feedback Flow
        ↓
Pilot Launch
```

## Vì sao đây là Critical Path?

- Nếu **Concept Map / Skill Taxonomy** sai, assessment và plan đều sai.
- Nếu **Rubric + Question Bank** chưa sẵn sàng, không thể đo skill gap.
- Nếu **Learning State Schema** yếu, hệ thống không nhớ được user đã học gì.
- Nếu **Assessment Flow** chưa xong, plan không có dữ liệu đầu vào.
- Nếu **Plan Engine** chưa xong, learn session không có hướng cá nhân hóa.
- Nếu **Learn Session + Feedback** chưa xong, MVP chưa chứng minh được core learning loop.

---

# 6. Buffer / Non-critical Tasks

Các task sau **không nên nằm trên Critical Path** và có thể làm song song hoặc làm sau:

- Landing page marketing.
- UI polish nâng cao.
- Gamification badge.
- Leaderboard.
- Mentor dashboard.
- Email notification nâng cao.
- Export report đẹp.
- Theme / animation / visual decoration.
- Advanced admin analytics.

Lý do: các phần này có thể hữu ích, nhưng không quyết định việc MVP có chứng minh được core loop hay không.

---

# 7. Investor Note

Learning Path AI hiện có 3 dependency lớn nhất:

1. **LLM Provider** — rủi ro về cost, latency, rate limit và provider lock-in.  
2. **Knowledge Base / RAG Data** — rủi ro về chất lượng concept, retrieval và feedback.  
3. **Learning State Storage** — rủi ro về tính nhất quán của dữ liệu học tập.  

Chiến lược giảm rủi ro trong MVP:

- Không để LLM là nguồn quyết định duy nhất.
- Dùng curated concept map trước khi scale RAG tự động.
- Dùng rubric và question bank kiểm soát được cho assessment bản đầu.
- Thiết kế learning state schema tối giản nhưng có event log và backup.
- Có fallback provider hoặc rule-based grading cho các trường hợp đơn giản.

## One-line VC Answer

> Learning Path AI is designed so the core learning loop can still run even if the LLM provider slows down, RAG quality is not perfect, or learning state needs recovery.

---

# 8. Final Checklist

- [x] Có 3 external dependencies cụ thể.
- [x] Mỗi dependency có worst-case scenario.
- [x] Mỗi dependency có Plan B cụ thể.
- [x] Mỗi Plan B có cost về thời gian / chi phí.
- [x] Có 5–7 task chính cho NOW.
- [x] Có task dependency.
- [x] Có Critical Path rõ ràng.
- [x] Có buffer tasks không nằm trên Critical Path.
- [x] Có Investor Note dùng được trong Milestone 1 Package.
