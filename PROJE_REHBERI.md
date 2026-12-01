# CrossPoint X4 Pro Insider Builder — Proje Rehberi & Mimari Dokümantasyonu

> **Son Güncelleme:** 2026-12-01 • **Aktif Yayın:** Rolling `insider` ön-sürümü (`<base>-dev+<7-char-commit>`) • **Ana Dal:** `main` (`023f904`)

---

## 1. Proje Ne Yapar? (Gerçek Mimari & Çalışma Mantığı)

**crosspoint-x4pro-insider**, kaynak kod barındırmayan, tamamen **GitHub Actions** tabanlı otomatik bir yazılım derleme (CI/CD mirror-builder) deposudur. Yukarı akış (upstream) `crosspoint-reader/crosspoint-reader` deposunun `develop` dalını takip ederek yalnızca **Xteink X4 Pro (ESP32-S3)** için günlük `insider` `firmware.bin` derler, 5 aşamalı donanım güvenlik kapısından geçirir ve sabit bir indirme bağlantısında yayınlar.

### Temel Çalışma Mantığı (`.github/workflows/insider-build.yml`)
1. **Tetikleyiciler:**
   - Günlük zamanlayıcı: `16:07 UTC` (`19:07 TR`, GitHub cron düşmelerini önlemek için saat başından kaydırılmış) + yedek koşu `18:07 UTC` (`21:07 TR`).
   - Manuel `workflow_dispatch`: isteğe bağlı `ref` (belirli commit/dal) ve `force` (upstream değişmese de zorla derle) parametreleri.
2. **Değişiklik Algılama (Gereksiz Derlemeyi Atlama):**
   - `git ls-remote` ile upstream `crosspoint-reader/crosspoint-reader` `refs/heads/develop` SHA değerini çeker.
   - Mevcut `insider` release gövdesinden `commit:<40-hex>` bilgisini okur; `full == PREV_SHA` ise ve `force`/`ref` verilmemişse derlemeyi güvenle atlar.
3. **Derleme Ortamı (Upstream `ci.yml` Birebir Yansıması):**
   - Upstream depoyu `submodules: recursive` ve `fetch-depth: 0` ile indirir.
   - Python 3.13 + `uv` (`astral-sh/setup-uv@v7`) ile `pioarduino/platformio-core` `v6.1.19` ve ESP/FS paketlerini kurar; `~/.platformio` önbelleğini `platformio.ini` + `scripts/patch_pioarduino_cache.py` anahtarıyla önbellekler.
   - `platformio.ini` içindeki `version = <base>` satırını `version = <base>-dev+<short>` olarak damgalar ve `pio run -e x4pro-gh_release` ile derler.
4. **5 Aşamalı İkili (Binary) Donanım Güvenlik Kapısı:**
   - `.pio/build/x4pro-gh_release/firmware.bin` yayınlanmadan önce Python betiğiyle doğrulanır:
     1. Bayt `0 == 0xE9` (geçerli ESP görüntü başlığı)
     2. Bayt `12..14` little-endian `uint16 == 0x09` (**ESP32-S3 / X4 Pro yonga kimliği**)
     3. Dosya boyutu `3.000.000 – 8.000.000` bayt aralığında
     4. İkili içinde `-dev+<short>` sürüm dizesi mevcut
     5. İkili içinde `x4pro` imzası mevcut
   - Herhangi biri başarısız olursa iş akışı hata verir ve **kesinlikle yayınlamaz**.
5. **Yayınlama & Temizlik:**
   - `firmware.bin` (sabit URL: `.../releases/download/insider/firmware.bin`) ve `x4pro-insider-<short>.bin` dosyalarını `--clobber` ile `insider` ön-sürümüne yükler, eski `x4pro-insider-*.bin` dosyalarını siler, başlık/gövdeyi (`commit:<FULL>`, `sha256`, son 15 upstream commit) günceller. Hiçbir cihaza otomatik flash yapmaz.

---

## 2. Klasör ve Dosya Yapısı

| Dosya | Görev |
|---|---|
| `.github/workflows/insider-build.yml` | Projenin tüm mantığı: cron/manuel tetikleyiciler, upstream commit karşılaştırma, `pioarduino` kurulumu ve önbellek, `x4pro-gh_release` derlemesi, 5 aşamalı ESP32-S3 ikili doğrulama ve `insider` ön-sürüm yayını. |
| `README.md` | Sabit `firmware.bin` indirme bağlantısı, manuel tetikleme adımları ve donanım uyumluluk uyarısı. |

---

## 3. Tamamlanan Özellikler & Yapılacak İşler

### Tamamlananlar
- [x] Saat başından kaydırılmış günlük (`19:07 TR`) + yedek (`21:07 TR`) otomatik cron derleme.
- [x] Upstream commit karşılaştırmalı tekrar önleme ve manuel `ref`/`force` tetikleme.
- [x] `pioarduino` `v6.1.19` önbellekleme, `-dev+<short>` sürüm damgalama ve 5 aşamalı ESP32-S3 güvenlik doğrulaması.
- [x] Sabit `firmware.bin` bağlantısı, SHA-256 özeti ve eski sürüm varlık temizliği.

### Yarım Kalan / Bakım İşleri
- [ ] **Upstream `ci.yml` Senkronu:** Upstream `crosspoint-reader/crosspoint-reader` kendi `.github/workflows/ci.yml` içindeki `pioarduino` veya Python bağımlılıklarını güncellediğinde bu iş akışının eşitlenmesi.
- [ ] **README Saat Notu:** `README.md` içindeki "19:00" saatinin isteğe bağlı olarak gerçek cron saatlerine (`19:07` + `21:07` yedek) güncellenmesi.

---

## 4. İleride Eklenecek Özellikler (Roadmap)
1. Upstream `crosspoint-reader` yapılandırma değişikliklerine karşı sürekli bakım uyumu.
2. İsteğe bağlı olarak derleme başarısız olduğunda bildirim (GitHub Issue veya webhook) eklenmesi.

---

## 5. Dikkat Edilmesi Gereken Teknik Kısıtlar
- **Donanım Güvenliği (Yalnızca X4 Pro):** Üretilen `firmware.bin` yalnızca **Xteink X4 Pro (ESP32-S3, yonga kimliği `0x09`)** içindir; X4, X3 veya X4C cihazlara asla yüklenmemelidir. 5 aşamalı ikili doğrulama adımı **asla** gevşetilmemeli veya atlanmamalıdır.
- **Release Gövdesi Formatı:** Değişiklik algılama adımı `grep -oE 'commit:[0-9a-f]{40}'` ile çalıştığından `insider` release gövdesindeki `commit:<40-hex>` biçimi bozulmamalıdır.
- **Sabit Varlık Adı:** Harici bağlantılar ve güncelleyiciler `releases/download/insider/firmware.bin` adresine bağlıdır; `firmware.bin` adı değiştirilmemelidir.
- **Eşzamanlılık & Upstream Eşitliği:** `cancel-in-progress: false` korunmalı (yedek cron çalışan derlemeyi kesmemeli); derleme hatalarında ilk olarak upstream `crosspoint-reader/crosspoint-reader` `.github/workflows/ci.yml` dosyasıyla karşılaştırma yapılmalıdır.
