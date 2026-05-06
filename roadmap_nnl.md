# Day 20 — Workshop 2: Roadmap Now / Next / Later

## Project
Learning Path AI — Personalized Skill Journey

## Nguyên tắc roadmap

Roadmap này không dùng ngày tháng cụ thể.  
Mỗi cột mô tả **vấn đề cần giải**, không chỉ liệt kê tính năng.

---

# NOW

## Vấn đề 1: User không biết mình đang hổng kỹ năng AI nào

**Sẽ làm:**

- Xây dựng Initial Skill Assessment.
- Đánh giá theo các nhóm kỹ năng chính của AI thực chiến.
- Trả về kết quả skill gap ban đầu cho user.

**Lý do đưa vào NOW:**

Đây là điểm bắt đầu của toàn bộ sản phẩm. Nếu không biết user yếu gì, hệ thống không thể cá nhân hóa learning path.

**RICE Score:** 100.0

---

## Vấn đề 2: User không biết nên học gì tiếp theo sau khi được đánh giá

**Sẽ làm:**

- Sinh Personalized Learning Plan bản đơn giản.
- Gợi ý thứ tự học dựa trên skill gap.
- Mỗi plan cần chỉ rõ: học gì, vì sao học, liên quan skill nào.

**Lý do đưa vào NOW:**

Đây là value proposition chính của sản phẩm: không chỉ đánh giá, mà còn chỉ đường học tiếp.

**RICE Score:** 60.0

---

## Vấn đề 3: User cần một vòng học cơ bản để kiểm tra plan có thật sự hữu ích không

**Sẽ làm:**

- Xây dựng Learn Session + AI Feedback bản đơn giản.
- User làm câu hỏi / bài tập ngắn.
- Hệ thống phản hồi đúng / sai và giải thích ngắn.
- Lưu lại kết quả học để phục vụ điều chỉnh sau.

**Lý do đưa vào NOW:**

Nếu chỉ có assessment và plan mà không có learning session, sản phẩm mới dừng ở mức tư vấn học tập, chưa chứng minh được user học tốt hơn.

**RICE Score:** 26.7

---

# NEXT

## Vấn đề 1: User sai nhưng chưa hiểu vì sao mình sai

**Sẽ làm:**

- Xây dựng Review Mistake Loop.
- Với mỗi câu sai, hệ thống hiển thị:
  - Vì sao sai.
  - Skill nào bị ảnh hưởng.
  - Root cause của lỗi.
  - Gợi ý học lại.

**Lý do đưa vào NEXT:**

Đây là Strategic Bet. Nó tạo chiều sâu học tập và dữ liệu hành vi thật, nhưng chưa cần làm đầy đủ ngay trong MVP đầu tiên.

**RICE Score:** 16.7

---

## Vấn đề 2: User sửa lỗi xong nhưng hệ thống chưa biết user đã thật sự hiểu lại chưa

**Sẽ làm:**

- Thêm bước Similar Question Confirmation.
- Sau khi user sửa một lỗi, hệ thống đưa một câu tương tự.
- Nếu user làm đúng câu tương tự, mới đánh dấu lỗi đó là đã hiểu lại.

**Lý do đưa vào NEXT:**

Tính năng này giúp phân biệt giữa việc user chỉ xem lời giải và việc user thật sự hiểu lại khái niệm.

---

## Vấn đề 3: Learning plan chưa tự điều chỉnh đủ tốt sau mỗi phiên học

**Sẽ làm:**

- Cập nhật skill state sau mỗi session.
- Điều chỉnh plan dựa trên:
  - Câu đúng / sai.
  - Mức độ dùng hint.
  - Thời gian trả lời.
  - Lỗi lặp lại.
- Hiển thị phần Plan Update sau session.

**Lý do đưa vào NEXT:**

Đây là bước nâng sản phẩm từ personalized plan ban đầu thành adaptive learning system. Cần có dữ liệu học từ giai đoạn NOW trước.

---

# LATER

## Vấn đề 1: User cần động lực học dài hạn sau khi core learning loop đã hoạt động

**Có thể làm:**

- Gamification system:
  - XP.
  - Badge.
  - Streak.
  - Level.
  - Achievement.

**Lý do đưa vào LATER:**

Gamification có thể tăng retention, nhưng chưa trực tiếp chứng minh core value của sản phẩm. Chỉ nên triển khai sau khi assessment → plan → learn → feedback đã hoạt động tốt.

**RICE Score:** 3.3

---

## Vấn đề 2: Khi có nhiều user hơn, hệ thống cần mở rộng sang mentor / admin / cohort tracking

**Có thể làm:**

- Mentor dashboard.
- Teacher view.
- Cohort analytics.
- Leaderboard theo nhóm học.
- Báo cáo tiến bộ theo lớp / batch.

**Lý do đưa vào LATER:**

Đây là vision mở rộng. Có thể có giá trị nếu sản phẩm bán cho trung tâm đào tạo hoặc cohort-based course, nhưng chưa nên đưa vào MVP cá nhân đầu tiên.

---

# Tóm tắt ưu tiên

## NOW

1. Initial Skill Assessment
2. Personalized Learning Plan bản đơn giản
3. Learn Session + AI Feedback bản đơn giản

## NEXT

1. Review Mistake Loop
2. Similar Question Confirmation
3. Adaptive Plan Update

## LATER

1. Full Gamification System
2. Mentor / Admin Dashboard
3. Cohort Analytics

---

# Ghi chú chiến lược

Roadmap này ưu tiên chứng minh core learning loop trước:

```text
Assessment → Plan → Learn → Feedback → Adjust
```

Các tính năng chưa trực tiếp chứng minh core value, như gamification đầy đủ hoặc mentor dashboard, được đưa sang LATER để tránh scope creep.
