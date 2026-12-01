# Antigravity Proje Talimatları (crosspoint-x4pro-insider)

- Her oturum başında ilk olarak `PROJE_REHBERI.md` dosyasını oku ve projenin mevcut durumunu buradan öğren.
- Yeni bir özellik eklendiğinde veya iş akışı değiştiğinde `PROJE_REHBERI.md` dosyasını güncel tut.
- `.github/workflows/insider-build.yml` içindeki 5 aşamalı ESP32-S3 (`0x09`, `0xE9`, boyut, `-dev+<short>`, `x4pro`) ikili donanım güvenlik kapısını asla gevşetme veya atlama.
- `insider` release gövdesindeki `commit:<40-hex>` biçimini, sabit `firmware.bin` dosya adını ve `cancel-in-progress: false` eşzamanlılık kuralını koru.
- Derleme hatalarında önce upstream `crosspoint-reader/crosspoint-reader` `.github/workflows/ci.yml` dosyasındaki `pioarduino` ve Python bağımlılık sürümlerini kontrol et.
