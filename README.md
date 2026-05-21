# Legal Pages — GitHub Pages Deployment

Privacy Policy ve Terms of Use Markdown dosyaları. Apple App Store submission için URL gerekli.

## Hızlı kurulum (~10 dakika, ücretsiz)

### 1. GitHub repo aç
- https://github.com/new
- Repository name: `oknok-online-legal` (veya istediğin)
- **Public** seç (GitHub Pages free için zorunlu)
- README.md ile başlat

### 2. Bu klasördeki dosyaları yükle
- `privacy.md`
- `terms.md`

Web arayüzünden veya:
```bash
git clone https://github.com/dumancode/oknok-online-legal.git
cp privacy.md terms.md ./oknok-online-legal/
cd oknok-online-legal
git add . && git commit -m "Add legal pages" && git push
```

### 3. GitHub Pages aktifleştir
- Repo → **Settings** → **Pages** (sol menü)
- **Source:** Deploy from a branch
- **Branch:** `main` / `(root)` → **Save**
- 1-2 dakika sonra URL hazır: `https://dumancode.github.io/oknok-online-legal/`

### 4. Markdown'ı HTML olarak göstermek için Jekyll
GitHub Pages otomatik Jekyll çalıştırır. Markdown'lar HTML'e dönüştürülür.

Root'a `_config.yml` ekle (opsiyonel ama daha güzel görünür):
```yaml
title: OK mu NOK mu Online
theme: minima
```

Sonra URL'ler:
- `https://dumancode.github.io/oknok-online-legal/privacy`
- `https://dumancode.github.io/oknok-online-legal/terms`

### 5. App.json + Settings.tsx'i güncelle
`app/modal/settings.tsx` içindeki sabitleri değiştir:
```ts
const PRIVACY_URL = 'https://dumancode.github.io/oknok-online-legal/privacy';
const TERMS_URL = 'https://dumancode.github.io/oknok-online-legal/terms';
```

Sonra OTA push:
```bash
npx eas update --branch production --message "Update legal URLs"
```

### 6. Apple App Store Connect'te
- **App Information** → **Privacy Policy URL:** privacy URL'ini yapıştır
- (Terms of Use URL alanı yok — App Store sadece privacy ister, terms uygulama içi link yeterli)

## Alternatif: Notion / kendi domain
- **Notion:** her sayfayı public web page yap → linkleri kullan
- **Kendi domain:** `oknokonline.com/gizlilik` ve `oknokonline.com/kosullar` — bunu uzun vadede yap, GitHub Pages şimdilik yeterli

## ⚠️ Önemli notlar
- E-posta `info@dmn-group.net` — değişirse Markdown'da da değiştir
- Şirket bilgileri (DMN MOBİLYA...) — değişirse güncelle
- Hukuki danışman incelemesi öneririz — şablon **referans** amaçlı, profesyonel görüş yerine geçmez
- KVKK aydınlatma yükümlülüğünü karşılar ama VERBİS kaydı şirket sorumluluğundadır
