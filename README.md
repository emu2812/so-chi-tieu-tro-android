# Sổ Chi Tiêu Trọ — Android

App Android vỏ mỏng (WebView) cho sổ chi tiêu trọ nhiều người
**Sổ Chi Tiêu Trọ**. Toàn bộ tính năng — cổng phòng bằng mã + tên + mật khẩu,
ghi khoản mua chung chia đều, nợ riêng, đã trả, chốt đợt và quyết toán — chạy
trên máy chủ web tại <https://so-chi-tieu-tro.nguyenhailinh140101.workers.dev/>;
app chỉ mở trang đó toàn màn hình và giữ phiên đăng nhập (cookie +
localStorage) để lần sau vào thẳng phòng.

- Package: `com.sochitieutro.app` — quyền duy nhất: `INTERNET`.
- Không Gradle: GitHub Actions biên dịch thẳng bằng aapt2 → javac → d8 →
  zipalign → apksigner (khoá debug tự sinh), giống pipeline của
  `emu2812/nay-party-android`.
- File APK sau mỗi lần build nằm ở mục **Actions → artifact
  `so-chi-tieu-tro-apk`**.
