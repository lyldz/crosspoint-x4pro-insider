# GitHub Copilot Çalışma ve Kodlama Kuralları

Bu repodaki tüm issue çözümleri ve Pull Request (PR) değişiklikleri aşağıdaki kurallara kesin olarak uymalıdır.

## 1. Proje Özeti ve Mimari (Repoya Özel)
- **Proje Amacı:** Upstream `crosspoint-reader/crosspoint-reader` deposunun `develop` dalını Xteink X4 Pro (ESP32-S3) cihazı için günlük otomatik olarak derleyip `insider` GitHub Release altında `firmware.bin` olarak yayınlayan CI/CD derleme otomasyonu.
- **Teknoloji Yığını:** GitHub Actions (YAML + Bash) + Python 3.13 / `uv` + PlatformIO Core (`pioarduino`, `x4pro-gh_release` ortamı) + `gh` CLI.
- **Mimari Desen:** Kaynak kodu barındırmayan iş akışı (workflow-only) otomasyon deposu; tüm derleme ve yayınlama akışı `.github/workflows/insider-build.yml` içinde tanımlıdır.
- **Kritik Dizinler:**
  - `.github/workflows/insider-build.yml` — Günlük zamanlanmış ve elle tetiklenebilir (`workflow_dispatch`) ESP32-S3 firmware derleme ve Release yayınlama iş akışı
  - `README.md`, `PROJE_REHBERI.md` — Kullanım, sabit indirme bağlantısı ve proje dokümantasyonu

## 2. Issue Sözleşmesi ve Kapsam Kuralları
Bu repodaki issue'lar standart bir teknik reçete formatıyla açılır. Kodlamaya başlamadan önce issue'nun tamamını oku ve şu kurallara uy:
1. **Planı Takip Et:** Issue içindeki **"Uygulama Planı"** adımlarını belirtilen dosya yolları üzerinde sırayla uygula.
2. **Sınırları İhlal Etme:** **"Dokunulmaması Gereken Alanlar"** bölümünde listelenen dosya, modül ve davranışlara kesinlikle dokunma.
3. **Gereksiz Refactor Yasağı:** İlgili issue kapsamı dışındaki dosyalarda kod temizliği, yeniden adlandırma, import sıralama veya formatlama değişikliği yapma; `git diff` yalnızca istenen değişikliği içermelidir.
4. **Belirsizlik Durumu:** Issue'daki bir dosya yolu veya sembol mevcut kod tabanıyla uyuşmuyorsa tahmini bir çözüm uydurma; PR veya issue yorumunda uyumsuzluğu açıkça raporla.

## 3. Kod Stili ve Dil Kuralları
- **Kod Dili:** Değişken, fonksiyon, sınıf, dosya adları ve teknik kod içi yorumlar **İngilizce** yazılır.
- **Kullanıcı Arayüzü (UI) Dili:** Uygulama içi metinler, hata mesajları ve kullanıcıya görünen etiketler **Türkçe** yazılır (aksi issue'da belirtilmedikçe). Mevcut metin kaynakları (`strings.xml`, `i18n` vb.) varsa sabit metin (hardcoded string) yazmak yerine bunları kullan.
- **Mevcut Desene Uyum:** Yeni bir mimari yaklaşım getirmek yerine dosyanın ve projenin mevcut adlandırma, durum yönetimi (state management) ve stil alışkanlıklarını koru.
- **Hata ve Uç Durum Yönetimi:** Boş veri, `null`, ağ kopması ve geçersiz kullanıcı girdisi gibi uç durumları sessizce yutma; güvenli varsayılanlarla veya anlamlı hata yakalama ile yönet.
- **Ölü Kod Bırakma:** Kullanılmayan import, yorum satırına alınmış eski kod bloğu veya geçici debug logları bırakma.

## 4. Bağımlılık ve Güvenlik Kuralları
- **Yeni Paket Yasağı:** Issue metninde açıkça onaylanmadıkça yeni harici kütüphane, SDK veya bağımlılık ekleme.
- **Gizli Bilgi Koruması:** API anahtarı, token, şifre, sunucu IP'si veya `.env` içeriğini asla koda gömme ve repoya ekleme.
- **Derleme Çıktıları:** Build artifaktlarını (`.apk`, `dist/`, `node_modules/`, `__pycache__/`, `.gradle/` vb.) commit etme.

## 5. Derleme, Lint ve Test Komutları
PR açmadan önce ilgili komutları çalıştır ve hatasız tamamlandığını doğrula (issue içinde özel bir **"Doğrulama Komutları"** bölümü varsa öncelik onundur):

```bash
# GitHub Actions iş akışı YAML sözdizimi doğrulaması:
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/insider-build.yml'))"

# Firmware derlemesi yerel değil GitHub Actions üzerinde "Crosspoint X4 Pro insider build" (workflow_dispatch) ile doğrulanır.
```

## 6. Pull Request ve Raporlama Kuralları
- Değişiklikleri doğrudan `main` dalına değil, yeni bir branch üzerinden Pull Request olarak gönder.
- PR açıklamasını **Türkçe** yaz ve aşağıdaki şablonu kullan:
  - **Özet:** Yapılan değişikliğin 2-3 maddelik net özeti ve ilgili issue bağlantısı (`Closes #ISSUE_NO`).
  - **Değişen Dosyalar:** Dokunulan her dosyanın ve yapılan işlemin tek satırlık listesi.
  - **Kabul Kriterleri Kontrolü:** Issue'daki her kabul kriterinin karşılandığına dair kısa teyit.
  - **Doğrulama Çıktısı:** Çalıştırılan build/lint/test komutları ve sonuçları (ortam kısıtı nedeniyle çalıştırılamayan komut varsa açıkça belirt).
