# keyfinceapps-cdn

KeyfinceApps mağazasının **herkese açık** dosya dağıtım (CDN) deposu. GitHub Pages üzerinden yayınlanır:

- CDN adresi: `https://ciftklik.github.io/keyfinceapps-cdn`
- Yayın kaynağı: `main` dalı, kök klasör (`/`)
- `.nojekyll` dosyası Jekyll işlemesini kapatır; dosyalar olduğu gibi servis edilir.

> Cloudflare R2 kullanılmadığı için APK ve DEX paketleri bu public depoda tutulur.
> Depoya yalnızca uygulama release dosyaları ve manifestler konur; gizli bilgi yazılmaz.

## Klasör düzeni

```
.nojekyll
apps/
  <slug>/
    manifest.json                      ← mağaza API'sinin okuduğu uygulama manifesti (schema 1)
    icon.png
    banner.png
    assets/screenshots/01.png          ← en fazla 12
    releases/
      <versionCode>/
        app.apk
        plugin.dex.zip                 ← classes*.dex + plugin.json (varsa)
        release.json                   ← tek sürümün özeti
```

## Nasıl doldurulur?

Bu depo elle doldurulmaz. Her uygulama deposundaki `KeyfinceApps Release` GitHub Actions
workflow'u release yayınlandığında dosyaları buraya push eder ve mağaza API'sine
`POST /api/internal/releases` ile manifesti bildirir.

CDN deposu GitHub Pages için ayarlanmamışsa: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)` → Save**.

Manifesti elle yeniden içe aktarmak için yönetim panelindeki
**Uygulamalar → CDN'den içe aktar** ya da **Senkronize et** düğmeleri kullanılabilir.

## Manifest şeması (özet)

```json
{
  "schema": 1,
  "app": {
    "name": "Not Defteri",
    "summary": "Kısa özet",
    "description": "Uzun açıklama",
    "category": "Üretkenlik",
    "developer": "KeyfinceApps",
    "package_name": "com.keyfinceapps.notdefteri",
    "source_repo": "ciftklik/NotDefteri",
    "icon_path": "icon.png",
    "banner_path": "banner.png",
    "screenshots": ["assets/screenshots/01.png"]
  },
  "releases": [
    {
      "version_code": 2,
      "version_name": "2.0",
      "tag": "v2.0",
      "changelog": "Değişiklik notları",
      "published_at": "2026-12-27T12:00:00.000Z",
      "apk_path": "releases/2/app.apk",
      "apk_size": 1843200,
      "apk_sha256": "…64 hex…",
      "min_sdk": 26,
      "target_sdk": 35,
      "release_url": "https://github.com/ciftklik/NotDefteri/releases/tag/v2.0",
      "dex": {
        "path": "releases/2/plugin.dex.zip",
        "size": 96400,
        "sha256": "…64 hex…",
        "entry_class": "com.keyfinceapps.notdefteri.NotDefteriPlugin",
        "loadable": true
      }
    }
  ]
}
```

Göreli yollar (`icon_path`, `apk_path`, `dex.path` vb.) `apps/<slug>/` klasörüne göre çözülür;
tam `https://` adresleri de kabul edilir.
