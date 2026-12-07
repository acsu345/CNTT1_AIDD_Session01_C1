# Phân tích lỗi diff – C1. Việc đến hạn hôm nay

## Từng dòng sai

**Dòng 2:** `const today = now.toISOString().slice(0, 10);`

`toISOString()` trả chuỗi theo UTC, không phải giờ máy. Ở múi giờ UTC+7, lúc 06:30 ngày 08/12 theo giờ máy thì UTC vẫn là 23:30 ngày 07/12, khiến `today` bị lùi lại một ngày — mục "hôm nay" hiện sai việc (T2 thay vì T4, T6).

**Dòng 3:** `return tasks.filter(t => t.due === today);`

Điều kiện thiếu `!t.done`, nên các việc đã hoàn thành (ví dụ T5 vào ngày 07/12) vẫn lọt vào kết quả, vi phạm định nghĩa "việc chưa xong".

## Bản sửa

```js
function dueToday(tasks, now) {
  const today = todayLocal(now);                    
  return tasks.filter(t => !t.done && t.due === today);
}
```

## Bảng kiểm tra

| Thời điểm (giờ máy)     | Mong đợi | Bản cũ (sai)   |
|-------------------------|----------|----------------|
| 09:00 ngày 07/12/2026   | T2       | T2, T5 (lộ T5 done) |
| 06:30 ngày 08/12/2026   | T4, T6   | T2, T5 (lùi ngày)   |
