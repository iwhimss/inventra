# Inventra — Claude Code Çalışma Kuralları

Bu proje hakkında mimari detay için [docs/project-overview.md](docs/project-overview.md) ve [README.md](README.md)'ye bakın. Bu dosya, **geliştirme sürecinin nasıl işlediğini** anlatır — bu proje üzerinde çalışırken önceki oturumlarda kararlaştırılan iş akışı budur.

## Genel iş akışı (kullanıcı bu şekilde çalışmayı tercih ediyor)

1. Kullanıcı genelde "vX.Y.Z --- Yenilik & Bug Fix" formatında yeni özellik/hata/stil isteklerini listeler.
2. **Onay olmadan asla kodlamaya başlama.** Önce araştır (ilgili kodu oku, gerekirse gerçek DOM/API/dosya örneği iste — tahmin yürütmek yerine), sonra detaylı bir plan hazırlayıp `.plan/` klasörüne bir `.md` dosyası olarak kaydet (fazlara ayrılmış, checkbox'lı). Aynı sürüm numarası altında birden fazla düzeltme turu olursa `v0.2.2-patch.md`, `v0.2.2-patch2.md` gibi soneklerle devam dosyaları oluştur.
3. Kullanıcı "Onaylıyorum başlayabilirsin" dedikten sonra fazlara göre kodla; **her faza tamamlandıkça plan dosyasındaki checkbox'ları işaretle** (`- [ ]` → `- [x]`, faz başlığına ✅ ekle) — böylece bir kesinti olursa nerede kalındığı plan dosyasından anlaşılır.
4. Her fazdan sonra `flutter analyze` (uygulama) ve/veya `dart analyze` (sunucu) çalıştır, sadece yeni hataları düzelt (önceden var olan ilgisiz info/warning'lere dokunma).
5. İş bitince: değişiklikleri commit et (Türkçe mesaj, sonunda `Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>`), `origin/main`'e push et, ardından plan dosyasını "tamamlandı" işaretleyen **ayrı küçük bir commit** daha at ve onu da push et.
6. `.plan/v0.1.2-bugfix.md` gibi görev dışı, önceden var olan dosyalardaki ilgisiz değişikliklere dokunma — sadece o an üzerinde çalışılan işe ait dosyaları commit'e dahil et.

## Sürüm numaralandırma

- Yeni bir sürüm numarası atamadan önce **mutlaka `git tag -l` ile kontrol et** — GitHub'da zaten yayınlanmış bir tag'i tekrar kullanma (bu, uygulamanın kendi güncelleme sisteminin `releases/tags/{tag}` sorgusuyla çakışır).
- Sürüm; `inventra_app/pubspec.yaml`, `inventra_server/pubspec.yaml` (sunucu tarafında değişiklik varsa) ve `inventra_invoice_extension/manifest.json` (eklenti değiştiyse) arasında birlikte güncellenir.
- Release asset adlandırma kuralı kesindir, bkz. [docs/release-process.md](docs/release-process.md): tag `v{sürüm}`, Android asset `inventra-v{sürüm}.apk`, Windows asset `v{sürüm}-Windows.rar`.

## Sunucu dağıtımı

Kullanıcının sunucu güncelleme yöntemi **Docker Compose'dur, systemd/systemctl değil**. `inventra_server` tarafında değişiklik olan her turda kullanıcıya şu komut dizisini hatırlat:

```bash
cd inventra && git pull origin main && docker compose down && docker compose up -d --build
```

## ⚠️ Android release imzalama — kritik, git'e dahil değil

`inventra_app/android/key.properties` ve `inventra_app/android/inventra-release-key.jks` **bilinçli olarak `.gitignore`'da** (imza anahtarını repoya koymak güvenlik riski olur — repoya erişimi olan biri "meşru" güncelleme gibi imzalanmış kötü amaçlı APK üretebilir). Bu iki dosya **sadece kullanıcının kendi bilgisayarında** duruyor, git clone ile gelmez.

- Bu dosyalar yoksa `inventra_app/android/app/build.gradle.kts` sessizce eski debug-imzalı davranışa döner (build bozulmaz) — ama bu, "Uygulama yüklenmedi / paket geçersiz" kurulum hatasına yol açar (bkz. [docs/android-release-signing.md](docs/android-release-signing.md), bu tam olarak yaşanmış ve çözülmüş bir sorun).
- Kullanıcı bu iki dosyayı makine değiştirirken **git dışında** (USB, şifre yöneticisi eki, güvenli bulut) manuel olarak yedeklemeli/taşımalıdır. Yeni bir makinede bu dosyalar yoksa ve release APK build alınacaksa, [docs/android-release-signing.md](docs/android-release-signing.md)'deki adımlarla **yeni bir keystore oluşturmak** son çare olur — ama bu durumda telefonlardaki mevcut kurulumlar üzerine güncelleme yapılamaz, kullanıcıların bir kereliğine sil-yükle yapması gerekir. Bu yüzden mümkünse eski keystore'u taşımak her zaman tercih edilmelidir.

## Dil ve stil

- Tüm kullanıcı arayüzü metinleri ve commit mesajları **Türkçe**.
- Kod yorumları: sadece WHY belirsizse yaz (bkz. genel Claude Code kuralları), gereksiz açıklama yorumu ekleme.

## Detaylı dokümantasyon haritası

| Konu | Dosya |
|---|---|
| Genel özellikler, kurulum | [README.md](README.md) |
| Mimari detay, dosya yapısı | [docs/project-overview.md](docs/project-overview.md) |
| VDS/Docker dağıtımı | [docs/vds-deployment.md](docs/vds-deployment.md) |
| Release/asset adlandırma | [docs/release-process.md](docs/release-process.md) |
| Android imzalama | [docs/android-release-signing.md](docs/android-release-signing.md) |
| Fatura tarayıcı eklentisi | [docs/invoice-extension.md](docs/invoice-extension.md) |
| Otomatik stok CSV içe aktarma | [docs/stock-auto-import.md](docs/stock-auto-import.md) |
| Versiyon bazlı geliştirme geçmişi | `.plan/` klasörü (her sürüm/patch için ayrı `.md`) |
