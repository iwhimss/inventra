# Yayın (Deploy)

> Bu projenin sunucuda nasıl çalıştığı. Genel sunucu düzeni: `D:\Dosyalar\Yazilimsal\altyapi\ALTYAPI.md`.
> Gizli değerler buraya yazılmaz; sadece isimleri.

## Özet
| | |
|---|---|
| **Ne çalışıyor** | `inventra_server/` — Dart WebSocket/HTTP sunucusu (dükkan POS/stok) |
| **Ana sunucu** | SunucumWEB — Coolify, proje `inventra` / `production` |
| **Yedek sunucu** | Hosting Dünyam — `/opt/yedek`, servis `inventra` (profil `devral`, normalde kapalı) |
| **Adres** | `https://inventra.fatihdikec.me` (istemciler bu adrese bağlanır) |
| **Branch** | Tek branch: `main` |
| **Deploy** | **Elle.** Coolify'da Auto Deploy kapalı; Deploy'a basınca güncellenir. |

## Coolify ayarları
- Build pack: **Dockerfile**
- Base directory: **`/inventra_server`** · Dockerfile: **`/Dockerfile`**
- Ports Exposes: **5000** (Coolify varsayılanı 3000; yanlış kalırsa "Bad Gateway")
- Persistent storage: volume → **`/app/data`**
- Healthcheck: **kapalı** (imajda curl yok)
- Domain: `https://inventra.fatihdikec.me` (www eklenmez)

## Ortam değişkenleri
| Ad | Değer | Not |
|---|---|---|
| `TZ` | `Europe/Istanbul` | Gün sonu raporları ve satış saatleri için şart |

Buildtime kapalı, Runtime açık, Literal. `INVENTRA_*` kurulum değişkenleri **eklenmez**, çünkü `config.json` zaten var.

## Veri
- `/app/data/inventra.db` (SQLite, WAL), `/app/data/config.json`, `/app/data/server.log`.
- **Yedek:** saatlik `inventra-yedek.sh` → R2 `fatih-yedek/inventra/inventra-YYYY-AA-GG_SSDD.tar.gz` (30 gün).
  - Sadece `inventra.fatihdikec.me` o sunucuyu gösteriyorsa çalışır.
  - Kuma'da "Inventra yedek" monitörü (1 saat) izler.
- **Log:** `/etc/logrotate.d/inventra` (haftalık veya 20 MB, 4 kopya).

## Docker imajı
- `inventra_server/Dockerfile`:
  - `pubspec.lock` repoda yok, bağımlılıklar derlemede çözülür.
  - Çalışma imajında `libsqlite3-dev` + `libsqlite3.so` kısayolu gerekir. Dart sqlite3 paketi `.so` dosyasını arar, bu olmadan sunucu açılmaz.
- GitHub Actions `.github/workflows/docker.yml` → `ghcr.io/iwhimss/inventra-server:main`.
  - Sadece `inventra_server/**` değişince çalışır.
  - Hosting Dünyam bu imajı çeker (10 dk'da bir kontrol).

## Sunucuyu güncellemek
1. `inventra_server/` değişikliğini `main`'e gönder.
2. GitHub Actions'ın bitmesini bekle (Hosting Dünyam'daki imaj da güncellenir).
3. Dükkan kapalıyken Coolify → inventra → **Deploy**.
4. Uygulama/istemci uyumluluğu: GitHub Releases + dashboard'daki minimum sürüm ayarı.

## Arıza ve geri yükleme
- **SunucumWEB çökerse:** Hosting Dünyam'da `devral.sh`. Inventra son saatlik yedekle açılır.
- **Geri dönüş:** `geri-ver.sh` (Hosting Dünyam) + `inventra-geri-yukle.sh` (SunucumWEB).
- **Elle geri yükleme:** Son tar'ı indir → aç → `PRAGMA integrity_check` → konteyneri durdur → `inventra.db` ve `config.json`'u volume'a kopyala (eski `-wal`/`-shm`'yi sil) → başlat.

Ayrıntılı adımlar ALTYAPI.md'de, "Arıza senaryoları" bölümünde.

## Bilinen notlar
- Admin şifresinin kurulumdaki varsayılan değerden değiştirildiğinden emin ol.
- Test ortamı yok. Geliştirmeye dönülünce `dev` branch'i + ayrı veritabanlı test uygulaması kurulacak.
