# Day 20 — Workshop 1: Ma trận RICE

## Dự án

**Learning Path AI — Tối ưu lộ trình học cá nhân hóa**

## Giả định

- Quy mô pilot ban đầu: **100 học viên / quý**.
- Vì chưa có dữ liệu sử dụng thật từ pilot, phần lớn chỉ số **Confidence** được giới hạn ở mức **50%**.
- Effort đã được tính thực tế hơn bằng cách nhân thêm hệ số dự phòng cho QA, sửa lỗi, tích hợp và kiểm thử.

---

## 1. Bảng RICE

| # | Tính năng | Reach / quý | Impact | Confidence | Effort | RICE Score | Quyết định |
|---|---:|---:|---:|---:|---:|---:|---|
| 1 | Đánh giá kỹ năng ban đầu | 100 | 3.0 | 0.5 | 1.5 | 100.0 | Quick Win / NOW |
| 2 | Lộ trình học cá nhân hóa | 90 | 3.0 | 0.5 | 2.25 | 60.0 | NOW |
| 3 | Phiên học + phản hồi AI | 80 | 2.0 | 0.5 | 3.0 | 26.7 | NOW, phiên bản đơn giản |
| 4 | Vòng lặp sửa lỗi sai | 50 | 2.0 | 0.5 | 3.0 | 16.7 | Strategic Bet / NEXT |
| 5 | Hệ thống gamification đầy đủ | 60 | 0.5 | 0.5 | 4.5 | 3.3 | Non-starter cho MVP |

---

## 2. Giải thích cách chấm

### 2.1. Đánh giá kỹ năng ban đầu

- **Reach:** 100 học viên / quý
- **Impact:** 3.0 — tác động rất lớn
- **Confidence:** 0.5 — chưa có dữ liệu pilot thật
- **Effort:** 1.5 person-month
- **RICE Score:** 100.0

**Lý do:**

Đây là điểm bắt đầu của toàn bộ hệ thống. Nếu không đánh giá được học viên đang yếu kỹ năng nào, hệ thống không thể sinh lộ trình học cá nhân hóa đáng tin cậy.

**Kết luận:** Làm đầu tiên.

---

### 2.2. Lộ trình học cá nhân hóa

- **Reach:** 90 học viên / quý
- **Impact:** 3.0 — tác động rất lớn
- **Confidence:** 0.5 — chưa có dữ liệu pilot thật
- **Effort:** 2.25 person-month
- **RICE Score:** 60.0

**Lý do:**

Đây là giá trị cốt lõi của sản phẩm. User không chỉ cần biết mình yếu ở đâu, mà còn cần biết nên học gì tiếp theo, theo thứ tự nào, và vì sao.

**Kết luận:** Đưa vào MVP, làm ngay sau phần đánh giá kỹ năng.

---

### 2.3. Phiên học + phản hồi AI

- **Reach:** 80 học viên / quý
- **Impact:** 2.0 — tác động cao
- **Confidence:** 0.5 — chưa có dữ liệu pilot thật
- **Effort:** 3.0 person-month
- **RICE Score:** 26.7

**Lý do:**

Tính năng này biến sản phẩm từ một bảng gợi ý học tập thành một vòng học thật. User cần làm bài, nhận phản hồi đúng/sai, hiểu vì sao sai và biết nên sửa ở đâu.

**Kết luận:** Đưa vào NOW, nhưng chỉ làm phiên bản đơn giản trong MVP.

---

### 2.4. Vòng lặp sửa lỗi sai

- **Reach:** 50 học viên / quý
- **Impact:** 2.0 — tác động cao
- **Confidence:** 0.5 — chưa có dữ liệu pilot thật
- **Effort:** 3.0 person-month
- **RICE Score:** 16.7

**Lý do:**

Đây là tính năng quan trọng cho chất lượng học dài hạn. Khi user trả lời sai, hệ thống không chỉ báo sai, mà cần giúp user sửa lỗi, sau đó đưa một câu tương tự để kiểm tra xem user đã thật sự hiểu chưa.

**Kết luận:** Không phải Quick Win, nhưng là Strategic Bet cho moat dài hạn.

---

### 2.5. Hệ thống gamification đầy đủ

- **Reach:** 60 học viên / quý
- **Impact:** 0.5 — tác động thấp ở giai đoạn MVP
- **Confidence:** 0.5 — chưa có dữ liệu pilot thật
- **Effort:** 4.5 person-month
- **RICE Score:** 3.3

**Lý do:**

Gamification có thể giúp tăng động lực học, nhưng nếu core learning loop chưa chứng minh được giá trị, thì badge, streak, XP hay leaderboard chưa nên là ưu tiên. Nó làm sản phẩm trông vui hơn, nhưng chưa chắc làm việc học tốt hơn.

**Kết luận:** Loại khỏi MVP, đưa vào Later.

---

## 3. Ma trận 2x2 Value-Effort

|  | Effort thấp | Effort cao |
|---|---|---|
| **Value cao** | Đánh giá kỹ năng ban đầu; Lộ trình học cá nhân hóa bản đơn giản | Vòng lặp sửa lỗi sai; Phiên học + phản hồi AI bản nâng cao |
| **Value thấp** | Badge hoàn thành cơ bản | Gamification đầy đủ; Leaderboard; Streak phức tạp |

---

## 4. Quick Win

### Đánh giá kỹ năng ban đầu

**Lý do chọn:**

- Có RICE Score cao nhất: **100.0**.
- Là điều kiện bắt buộc trước khi tạo lộ trình học cá nhân hóa.
- Effort thấp hơn so với các tính năng lõi khác.
- Gắn trực tiếp với nỗi đau chính của user: không biết mình đang hổng kỹ năng nào.

**Quyết định:** Đưa vào **NOW** và làm đầu tiên.

---

## 5. Strategic Bet

### Vòng lặp sửa lỗi sai

**Lý do chọn:**

- Tạo dữ liệu học tập thật qua hành vi sửa lỗi của user.
- Giúp hệ thống biết user đã hiểu lại thật hay chỉ đoán đúng.
- Hỗ trợ adaptive learning path và cập nhật skill state.
- Khó copy hơn các tính năng giao diện bề mặt.

**Quyết định:** Đưa vào **NEXT** như một hướng đầu tư tạo moat dài hạn.

---

## 6. Non-starter

### Hệ thống gamification đầy đủ

**Lý do loại khỏi MVP:**

- RICE Score thấp nhất: **3.3**.
- Effort cao.
- Không trực tiếp chứng minh core value của sản phẩm.
- Có nguy cơ làm MVP bị phình scope.
- Chỉ nên làm sau khi core loop đã hoạt động tốt.

**Quyết định:** Loại khỏi MVP, đưa vào **LATER**.

---

## 7. Ưu tiên cuối cùng

### NOW

1. Đánh giá kỹ năng ban đầu.
2. Lộ trình học cá nhân hóa bản đơn giản.
3. Phiên học + phản hồi AI bản đơn giản.

### NEXT

1. Vòng lặp sửa lỗi sai.
2. Câu hỏi tương tự để xác nhận user đã hiểu thật.
3. Cập nhật skill state sau khi user sửa lỗi.

### LATER

1. Gamification đầy đủ.
2. Leaderboard.
3. Streak và hệ thống XP nâng cao.

---

## 8. Ghi chú ra quyết định

Trong giai đoạn MVP, dự án nên tập trung chứng minh vòng giá trị cốt lõi:

```text
Đánh giá skill gap → Sinh learning path → Học một session → Nhận feedback → Điều chỉnh plan
```

Chưa nên đầu tư vào gamification phức tạp trước khi chứng minh được rằng hệ thống thật sự giúp user học đúng phần họ đang yếu.

**Kết luận:** MVP cần ưu tiên lõi học tập trước, động lực hóa và trang trí trải nghiệm để sau.
