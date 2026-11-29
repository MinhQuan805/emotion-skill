# /emotion — Skill viết tiếng Việt tự nhiên cho Claude

`/emotion` là skill dành cho Claude giúp tạo mới hoặc biên tập lại nội dung tiếng Việt theo đúng nhịp điệu và cảm xúc của người viết thật. Thay vì chỉ thay thế vài từ ngữ bề mặt, skill can thiệp trực tiếp vào **bộ khung và cấu trúc triển khai** trước khi tinh chỉnh câu chữ.

Cơ sở của skill được tổng hợp từ công trình [StoryScope](https://arxiv.org/abs/2604.03136) (Đại học Maryland & Google DeepMind). Khi đối chiếu 61.608 tác phẩm giữa người và AI, nhóm nghiên cứu chỉ ra rằng chỉ cần phân tích cấu trúc dựng bài (mạch truyện, trình tự thời gian, cách xây dựng nhân vật và chủ đề), hệ thống đã phân biệt được văn bản AI với độ chính xác 93,2%. Việc chỉ xóa bỏ các từ khóa sáo rỗng hay dấu gạch ngang dài hầu như không đánh lừa được bộ nhận diện, bởi dấu vết của AI nằm ở cách sắp xếp ý tứ.

## Hướng dẫn cài đặt

### Trên claude.ai (Web / Desktop App)

1. Tải về tệp [`emotion.skill`](emotion.skill) trực tiếp từ repository này.
2. Mở **Settings** -> **Capabilities**, kích hoạt mục **Code execution and file creation**.
3. Chuyển sang **Customize** -> **Skills** -> **Add** -> **Upload a skill** và tải lên tệp vừa lưu.

### Trên Claude Code (CLI)

```bash
git clone https://github.com/MinhQuan805/emotion-skill.git
mkdir -p ~/.claude/skills && cp -r emotion-skill/emotion ~/.claude/skills/
```

## Cách sử dụng

Thêm lệnh `/emotion` ở đầu yêu cầu của bạn tùy theo mục đích:

- **Lên bài mới:** `/emotion viết bài chia sẻ về trải nghiệm tháng đầu tự kinh doanh`
- **Biên tập lại:** `/emotion viết lại đoạn này cho đỡ sượng và giống người thật hơn` (kèm nội dung gốc)
- **Kiểm tra văn phong:** `/emotion kiểm tra xem đoạn văn này có bị lộ giọng AI không`

Skill tuyệt đối không tự bịa số liệu hay chi tiết ngoài thực tế. Nếu bài thiếu dữ kiện quan trọng, Claude sẽ chừa tối đa 3 ô trống trong ngoặc vuông `[...]` để bạn tự điền thông tin thật của mình.

## Cấu trúc cốt lõi của skill

Skill vận hành theo quy trình 3 lớp (xem chi tiết tại [`emotion/SKILL.md`](emotion/SKILL.md)):

1. **9 nguyên tắc dựng khung:** Không rao giảng bài học, gọi thẳng tên cảm xúc, dùng tên gọi và con số cụ thể, trò chuyện trực tiếp với người đọc, giữ kết mở tự nhiên, thêm chi tiết rẽ nhánh có chủ đích, đảo trình tự kể, dồn cao trào về cuối và chọn góc tiếp cận ít phổ biến.
2. **Nhận diện thói quen từng model:** Khắc phục các mô-típ đặc trưng thường gặp khi bài gốc được tạo từ ChatGPT, Gemini hoặc DeepSeek.
3. **Lọc từ ngữ và trình bày:** Loại bỏ các mẫu câu dịch, từ sáo rỗng, cách xuống dòng công thức hoặc lạm dụng ký tự trang trí.

## Tác giả & Bản quyền

Phát hành theo giấy phép **MIT**.
Tác giả: **Minh Kwan** — GitHub: [MinhQuan805](https://github.com/MinhQuan805).
Nội dung tham khảo và chuyển ngữ thực hành từ nghiên cứu [StoryScope](https://arxiv.org/abs/2604.03136).
