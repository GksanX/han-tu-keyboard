# Lịch sử thay đổi

## 0.2.17

- **Android: làm mới giao diện cập nhật & thông báo:** hộp thoại giấy kinh đồng bộ chủ đề (hiện tiến độ tải, nút `Cài ngay` trong thông báo, bảng "Có gì mới" hỗ trợ tới 3 phiên bản gần nhất) và bật chữ ký APK Signature Scheme v3 (giữ nguyên khóa ký để cài đè bản cũ).
- **Android: tối ưu pin và bộ nhớ:** dời lịch kiểm tra cập nhật nền sang mỗi 24 giờ khi pin không yếu (tối thiểu 6 giờ giữa các lần tự kiểm tra khi mở app), xả kho từ ngay khi máy thiếu RAM và giữ kho 3 phút khi gõ xen Việt-Hán.
- **Android: làm rõ chế độ đang bật & gọn Cài đặt:** hiện pill nhỏ `PY ×` / `≈ ×` trên thanh gợi ý, nhãn `Pinyin` trên phím cách, chấm báo trên `⚙`, thu gọn ngăn `⚙` thành 3 ô (`Phồn thể`, `Pinyin`, `Mơ hồ`), thêm nút `!` mở/đóng giải thích ở từng dòng Cài đặt, bỏ chữ `Chỉ` dư thừa ở nhãn `Pinyin (thế Hán)`, bỏ nhấn giữ `EN` đổi bàn phím và cập nhật hướng dẫn sử dụng.
- **Linux (`fcitx5` + GNOME):** sửa lỗi nhấp nháy khung chọn chữ khi gõ nhanh trên GNOME Shell (`hanime-panel@hantu`) và gia cố tra Đại Từ Điển Phật Học trực tuyến (gom yêu cầu lấy phiên, dùng `expiresIn`, giới hạn 64 KiB, tôn trọng chế độ ẩn danh, giữ vị trí cuộn).
- **Windows:** chuyển tra Đại Từ Điển Phật Học trực tuyến sang luồng nền riêng với kết nối WinHTTP tái sử dụng (gom yêu cầu rê chuột mới nhất, dùng `expiresIn`, giới hạn 64 KiB, tôn trọng chế độ ẩn danh) và đóng gói mới toàn bộ bộ cài `0.2.17`.
- **Đa nền tảng:** đồng bộ kho từ điển mới nhất (25/12/2026) trên Android, Windows và Linux.

## 0.2.16

- Android kiểm tra cập nhật khi mở ứng dụng hoặc bàn phím nếu đã qua 30 phút từ lần kiểm tra gần nhất. Vẫn giữ lịch nền mỗi giờ và nút kiểm tra thủ công.

## 0.2.15

- Android dùng font nén trong APK, chỉ nạp kho chữ khi dùng chế độ Hán. Mở rộng vùng chạm ở mép phím và giữ dấu cách khi ngón tay trượt nhẹ.
- Android có màn hình gõ thử và bốn nhóm cài đặt riêng. Thanh dấu câu giữ nguyên khi nhấn phím cách.
- Khay nhớ tạm ẩn trong ô mật khẩu và khi gõ ẩn danh. Báo lỗi chỉ kèm thông tin máy và nhật ký khi bạn chọn.
- Kiểm tra cập nhật mỗi giờ theo lịch Android. Có thể dừng và tải tiếp, cho phép dùng dữ liệu di động trong Hỗ trợ.
- Giữ hỗ trợ Android 9 và bổ sung thư viện x86_64.

## 0.2.14

- **Cập nhật kho từ điển mới (HSK 2026 & kiểm định T1-T21):** nâng cấp lên 40.894 chữ đơn (phủ cả chữ hiếm Ext A-E), 171.107 từ ghép (trong đó 34.155 cụm thuật ngữ Phật học sạch kèm biến âm Nam bộ/kinh văn) và 164.439 mục từ điển ngoại tuyến; giảm hơn 4,5 MB dung lượng gói cài đặt.
- **Tra Đại Từ Điển Phật Học trực tuyến trên cả Android, Windows và Linux:** giữ trọn cụm từ Phật học ngoại tuyến để gõ tức thì, còn lời giải Phật học đầy đủ và đối chiếu Phạm / Pāli được tải trực tuyến từ hantu.wiki khi người dùng chủ động mở thẻ từ điển (có bộ đệm RAM, tự tắt ở ô mật khẩu/ẩn danh và bật/tắt được trong Cài đặt).
- **Thêm hàng phím số (`1-0`) trên Android:** hiển thị gọn phía trên hàng phím chữ (tự ẩn ở trang ký hiệu `?123` để tránh trùng), bấm số luôn chèn đúng chữ số kể cả khi đang soạn thế Hán; tùy chọn bật/tắt ngay trong Cài đặt.
- **Thêm Khay nhớ tạm (Clipboard) cục bộ trên Android:** lưu tới 20 mục sao chép gần đây và 20 mục đã ghim ngay trên máy (tự bỏ qua nội dung nhạy cảm và ô mật khẩu), có chip dán nhanh 1 chạm trên thanh công cụ và nút mở khay nhớ tạm dùng được ở cả thế Hán lẫn thế Vi/EN.

## 0.2.13

- **Gõ liền nhiều âm tiết Hán-Việt một lần bấm Space (cả Android, Windows và Linux):** bổ sung bộ ghép câu Viterbi cho âm Hán-Việt, nối trọn các cụm 3+ âm tiết (`nhanduyenhoahop` → 因緣和合, `taamkinhbatsnhax` → 心經般若, `nammooadi'ddafphaatj` → 南無阿彌陀佛) và tự học theo thói quen chọn chữ; giới hạn dung lượng lịch sử tự học để dùng lâu dài không phình bộ nhớ.
- **Làm mới biểu tượng ứng dụng & nâng cấp trải nghiệm bàn phím Android:**
  - Cập nhật biểu tượng ứng dụng, biểu tượng đơn sắc (Themed Icon) và biểu tượng vector nét sắc cho các phím Shift, Xóa, Enter.
  - Đổi nút góc trái hàng dưới thành nút `EN` chạm nhanh để bỏ/bật Telex tiếng Anh và bấm giữ để chuyển bàn phím hệ thống; hỗ trợ thêm bàn phím vật lý (USB/Bluetooth), vuốt phím cách để di chuyển con trỏ, nhãn phím Enter theo ngữ cảnh, khung phóng to phím đang chạm, chỉnh chiều cao bàn phím và bật/tắt rung ngay trong ứng dụng.
  - Sửa lỗi nhấn Space ra chữ `null`, lỗi nhấn giữ dấu câu Trung chèn thừa khoảng trắng và tối ưu nạp phông chữ nền để mở bàn phím mượt hơn.
- **Tăng cường bảo mật đa nền tảng (Android, Windows, Linux):**
  - Android: bỏ ghi tên phím vào log hệ thống, bật chế độ ẩn danh cho ô mã PIN số, khóa kiểm tra tên phiên bản và giới hạn tên miền GitHub HTTPS khi tải cập nhật, chặn kết nối HTTP thường.
  - Windows: tắt hoàn toàn biến môi trường ghi nhật ký phím thử nghiệm trong bản phát hành, cải thiện chống lọt phím ở ô mật khẩu trình duyệt/Electron và đóng băng lịch sử trong ô mật khẩu.
  - Linux (Fcitx5): bỏ qua phím ở ô mật khẩu (`Password`), bật chế độ ẩn danh không ghi lịch sử cho ô nhạy cảm (`Sensitive`), siết quyền tệp cấu hình/lịch sử (`0700`/`0600`) và sửa an toàn tiến trình mở cửa sổ cài đặt.

## 0.2.12

- **Nâng cấp lớn cho Pinyin trên cả Android, Windows và Linux:** hỗ trợ giản bính (`zg` → 中國, `wsm` → 為什麼, `nhao` → 你好), ghép câu dài thông minh theo ngữ cảnh (`woxiangquzhongguo` → 我想去中國), tự học cụm từ người dùng hay chọn và tùy chọn **Âm mơ hồ Pinyin** (7 cặp `zh/z`, `ch/c`, `sh/s`, `an/ang`, `en/eng`, `in/ing`, `n/l`) mà vẫn bảo toàn nguyên xếp hạng Hán-Việt Telex.
- **Viết tay chữ Hán bút lông ngoại tuyến trên Android:** chạm `✎ Vẽ` góc trái thanh gợi ý để viết tay hơn 9.500 chữ Hán ngay trên giấy điền tự cách (nhận cả sai thứ tự hoặc thiếu/thừa nét), ngòi bút thư pháp tự thích nghi màn hình kèm 3 mức Mảnh · Vừa · Đậm.
- **Gom gọn thanh đề xuất Android (62dp, không giật khung):** gộp bảng tùy chọn vào góc `⚙` bên phải (`Phồn/Giản ⇄`, `Chỉ Pinyin`, `Âm mơ hồ`), đồng bộ hai chiều với cửa sổ Cài đặt; bổ sung nút tách âm `'` ngay bên phải khi đang gõ và cập nhật hướng dẫn sử dụng.
- Biên tập và chuốt lại toàn bộ phần tóm tắt chữ đơn và thuật ngữ Phật học: đưa nghĩa cốt lõi lên đầu, lược bỏ các đoạn trích dẫn dài và mục đồng âm lẫn chữ.
- Tối ưu đóng gói và bảo vệ dữ liệu từ điển đi kèm, giúp dữ liệu trên máy gọn nhẹ hơn và vẫn mở tra tức thì.
- Khắc phục lỗi cắt lửng ký tự số La Mã ở cuối tóm tắt ngắn trên thẻ từ điển tra nhanh.

## 0.2.11

- Mở rộng kho dữ liệu đi kèm lên 40.912 chữ đơn, 167.115 từ ghép và 160.401 mục từ điển chi tiết.
- Đồng bộ kho Đại Từ Điển Phật Học đã biên tập và kiểm định sâu: 30.655 cụm từ Phật học (từ 2 đến 9 chữ như 阿耨多羅三藐三菩提, 般若波羅蜜多心經, 觀世音菩薩普門品), 30.793 mục từ ghép và 610 chữ đơn có lời giải tiếng Việt súc tích, không còn mục chờ biên tập bổ sung.
- Hiển thị thêm nguyên ngữ Phạm / Pāli ngay trên dòng thông tin của thẻ từ điển cho các thuật ngữ Phật học có đối chiếu cổ ngữ.
- Bổ sung Pinyin, dạng Giản thể và thu gọn phông chữ dự phòng Jigmo bao phủ toàn bộ kho từ mới.

## 0.2.10

- Làm mới toàn bộ giao diện trên máy tính theo phong cách phẳng, sáng rõ, dễ đọc ở cả chế độ Sáng và Tối với 3 tông màu nhấn Vàng ấm, Đỏ trầm, Xanh đá; mọi tùy chỉnh tự động lưu và áp dụng ngay.
- Ở Thế Việt trên Windows, chữ tiếng Việt được gõ trực tiếp tại con trỏ như bộ gõ thông thường (không hiện bảng nổi, không nhảy chữ trên thanh địa chỉ trình duyệt hay bảng tính Excel).
- Phím Enter và Shift + Enter ở Thế Việt trên cả điện thoại lẫn máy tính giữ nguyên chữ tiếng Việt có dấu rồi gửi tin nhắn hoặc xuống dòng ngay từ lần bấm đầu tiên.
- Bảng chọn chữ Hán và thẻ từ điển tự động né sang bên cạnh khi gõ trong thanh Tìm kiếm hoặc Start Menu của Windows 11, ẩn gọn khi gõ từ tiếng Anh chưa khớp chữ Hán.
- Bộ cài máy tính tự tạo lối tắt ngoài màn hình Desktop (tự dọn sạch khi gỡ ứng dụng); bổ sung tùy chọn chạy với quyền Quản trị trên Windows khi cần gõ trong ứng dụng hệ thống và giữ ổn định bộ gõ khi cập nhật trên Linux.

## 0.2.9

- Chuẩn hóa chính tả i / y trong âm Hán-Việt (tỉ ~ tỷ, kì ~ kỳ, yên ~ iên) và nhận đủ thanh điệu Pinyin trên chữ m / n (ń, ň, ǹ, ḿ), đạt mức 0 chữ bỏ sót trong toàn bộ 40.912 chữ đơn.
- Mở rộng kho từ lên 40.912 chữ đơn, 158.672 từ ghép và 151.865 mục từ điển chi tiết (bổ sung 波羅蜜多, 般若波羅蜜多, 三藐三菩提, 比丘, 比丘尼 và biến âm Phật học / Nam Bộ như đỉnh ~ đảnh, chân ~ chơn, thịnh ~ thạnh, tỉ ~ tỳ).
- Hiển thị thêm nghĩa Phật học chuyên sâu ngay cả với những thuật ngữ đã có giải nghĩa phổ thông (như 因緣, 般若, 菩提, 涅槃, 慈悲) và chuẩn hóa khoảng cách dấu ngoặc.
- Sửa lỗi đồng bộ và lưu cấu hình số thanh Pinyin, thế gõ mặc định, màu viền cửa sổ theo 3 chủ đề trên Windows, dọn tiến trình con fcitx5 và bảo toàn phông chữ GNOME / trạng thái Kimpanel khi cài hoặc gỡ trên Linux.
- Cải thiện hiển thị ghi chú cập nhật và mục báo lỗi trên Android.

## 0.2.8

- Bổ sung giải nghĩa tiếng Việt súc tích cho **18.320** thuật ngữ Phật học ngay trên dòng ứng viên và thẻ từ điển (**149.067** mục từ điển chi tiết).
- Hoàn thiện bộ cài tự bung cho **Linux x86_64** (HanTuIME-linux-x86_64.run): tự cài phông chữ Hán, tương thích GNOME 45–51 và khởi động lại nền fcitx5 an toàn mà không làm mất bộ gõ mặc định.
- Thu gọn gói phát hành Windows, loại bỏ các tệp siêu dữ liệu thừa.

## 0.2.7

- Đổi tên ứng dụng thành **Bộ gõ Hán Việt** và cập nhật ghi công tác giả (**Hue Hung, Claude & Gemini**).
- Mở rộng kho dữ liệu đi kèm lên **40.914** chữ đơn, **155.896** từ ghép và **148.985** mục từ điển chi tiết.
- Bổ sung **18.806** thuật ngữ Phật học (nhanduyen → 因緣, batnha → 般若…) từ Từ điển Phật Quang và Tổng hợp Phật học.
- Sửa lỗi lịch sử chọn chữ đơn làm đè ứng viên từ ghép khi gõ liền cả cụm.
- Phát hành đồng bộ thêm bản máy tính cho **Windows** (HanTuIME-win-Setup.exe) và **Linux x86_64** (HanTuIME-linux-x86_64.run cho fcitx5 + GNOME 45+):
  - Cửa sổ cài đặt dùng chung 6 mục (Cơ bản, Giao diện, Phím tắt, Hướng dẫn, Thông tin, Báo lỗi), kéo giãn góc để phóng cỡ chữ.
  - 3 chủ đề giấy kinh đồng bộ Sáng / Tối: **Phật Quang**, **Dấu Son**, **Thiền Ngọc**.
  - Bảng chọn chữ nhiều cột và thẻ từ điển hiện nhanh sau 0,3 giây rê chuột.

## 0.2.6

Bản phát hành đầu tiên.

- Gõ Hán-Việt kiểu Telex (nhaan → 人) và Pinyin (xuexi → 学习) trong cùng một dòng, xen tiếng Việt thoải mái.
- Gõ liền cả cụm từ, không cần cách: nhanduyen → 因緣, duibuqi → 对不起.
- Phím thế, bàn phím nhớ lựa chọn của bạn:
  - **Chạm**: đổi giữa chữ Latin và chữ Hán.
  - **Bấm giữ**: Vi ↔ EN ở chữ Latin; Phồn ↔ Giản ở chữ Hán.
- **Vi** gõ tiếng Việt như Unikey, **EN** gõ tiếng Anh không dấu. Ở hai thế này thanh gợi ý ẩn đi cho rộng chỗ.
- Nút gạt **Chỉ Pinyin** trên thanh gợi ý ở thế Hán, cho người chỉ gõ Pinyin.
- Pinyin cho người biết tiếng Trung: từ thông dụng lên trước (shi → 是, women → 我们), có cả từ hiện đại (微信, 二维码, 网红…) và hơn 22.000 chữ chưa có nghĩa tiếng Việt.
- Thanh gợi ý ba tầng: Hán-Việt, chữ Hán, Pinyin. Bấm giữ một chữ để xem từ điển gọn; thẻ từ điển cho 18.700 chữ và 113.211 từ ghép, trong đó 18.414 chữ và 104.837 từ ghép có nghĩa tiếng Việt đầy đủ.
- Bấm giữ a e i o u v để gõ Pinyin có dấu. Ba trang ký hiệu, có trang dấu câu Trung văn.
- Font Khải thư kèm theo, hiện được cả chữ hiếm.
- Hướng dẫn nhanh khi mở app; sau mỗi lần cập nhật, bàn phím hiện bảng "Có gì mới".
- Báo khi có bản mới: bàn phím hỏi một lần; đồng ý thì app tải sẵn khi có Wi-Fi, chạm thông báo để cài.
- Báo lỗi ngay trong app, gửi qua app thư sau khi bạn xem lại nội dung.
