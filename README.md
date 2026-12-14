# CapCut Auto-SRT Studio

Công cụ chạy hoàn toàn trên trình duyệt để chia kịch bản tiếng Việt thành file phụ đề `.SRT` / `.VTT`, căn chữ trực tiếp trên video dọc 9:16 và xuất file kéo vào CapCut. Không cần cài phần mềm, không gửi file lên server.

**Mở dùng trực tiếp:** https://quoctuan364.github.io/capcut-srt-studio/

![Giao diện CapCut Auto-SRT Studio](./preview-v2.png)

## Tính năng chính

- **Tự ngắt dòng phụ đề tiếng Việt:** Chia đoạn kịch bản theo số chữ mỗi dòng (4 / 6 / 9 chữ, tránh rớt lẻ 1 chữ cuối câu) và ước lượng thời lượng theo tốc độ đọc (`130–230 WPM`).
- **Chỉnh sửa timeline `.SRT` / `.VTT`:** Import file phụ đề có sẵn, sửa nội dung từng dòng, dịch toàn bộ timeline (`-0.5s`, `-0.1s`, `+0.1s`, `+0.5s`), tách dòng (`Split`), gộp dòng (`Merge`) và báo cảnh báo khi tốc độ đọc quá nhanh (`CPS > 20`).
- **Xem trước trực tiếp trên video/audio thật:** Kéo thả video dọc hoặc file thu âm vào khung 9:16 để đối chiếu chữ với tiếng nói, có thanh tua, tốc độ phát `0.75x / 1.0x / 1.25x`, phím `Space` tạm dừng và khung Safe Zone của TikTok/Reels.
- **Teleprompter & lưu nháp tự động:** Chế độ máy nhắc chữ toàn màn hình (có lật gương) để quay điện thoại, tự lưu kịch bản đang làm vào `localStorage`.
- **Xuất file nhanh:** Xuất `.SRT`, `.VTT` hoặc `.TXT` sạch dùng ngay trong CapCut PC.

## Chạy offline trên máy

Không cần build hay cài thư viện:

```bash
git clone https://github.com/quoctuan364/capcut-srt-studio.git
```

Mở trực tiếp file `index.html` bằng trình duyệt (hoặc nhấp đúp `start-capcut.bat` trên Windows).

## Giấy phép

MIT License.
