# IELTS Vocabulary – hướng dẫn cho Claude

Web học từ vựng IELTS cá nhân của chủ repo (Academic Word List, 570 từ). Chạy bằng GitHub Pages: `index.html` đọc `words.json`.
Trả lời chủ repo bằng tiếng Việt, ngắn gọn. Giao diện web toàn bộ bằng tiếng Anh, chỉ nghĩa tiếng Việt giữ tiếng Việt.

## Cấu trúc một từ trong `words.json`
```json
{"no": 1, "id": "abandon", "term": "abandon", "pos": "v", "sublist": 8,
 "family": "abandoned (adj), abandonment (n)", "ipa": "/əˈbændən/",
 "vi": ["nghĩa 1", "nghĩa 2"], "en": ["English definition 1", "English definition 2"],
 "coll": [{"en": "abandon a plan", "vi": "từ bỏ kế hoạch"}],
 "ex": ["Example sentence 1.", "Example sentence 2."]}
```
- `no`: số thứ tự, từ mới lấy số lớn nhất + 1. **Không đánh số lại** khi xóa.
- `id`: chữ thường, không dấu, nối bằng gạch ngang, không trùng.
- `vi` và `en` cùng độ dài, nghĩa thứ i ứng với định nghĩa thứ i.
- `sublist`: 1–10 theo AWL. Từ ngoài AWL thì bỏ trống hoặc hỏi người dùng.

## Thêm / xóa từ
- "update" hoặc "thêm từ X": thêm object mới theo cấu trúc trên, bỏ qua từ đã có (so `term` không phân biệt hoa thường) và báo lại.
- "xóa từ X": xóa object khỏi `words.json`, không đánh số lại.
- Giữ JSON hợp lệ, commit và push lên `main`. Web tự cập nhật sau 1–2 phút.

## Web
- Tab List: tìm kiếm, lọc theo Sublist, nhóm 10 số, nút Print; mỗi từ có nghĩa + định nghĩa tiếng Anh, collocations, ví dụ.
- Âm thanh: mỗi từ có 2 nút 🔊 UK và 🔊 US; ví dụ đọc theo giọng chọn ở ô "Examples voice". Dùng giọng đọc có sẵn của trình duyệt (Web Speech API), không có file âm thanh riêng.
- Tab Flashcards: mặt trước từ + IPA, mặt sau nghĩa + ví dụ; có Shuffle và Auto-play.
- Nút Delete chỉ ẩn từ trên trình duyệt đang dùng (localStorage).
- Giữ thiết kế đơn giản, không thêm thư viện hay bước build.
