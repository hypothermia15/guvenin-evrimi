# Uyarlama Kaydı — Güvenin Evrimi

- **Özgün çalışma:** [ncase/trust](https://github.com/ncase/trust) (*The Evolution of Trust*, Nicky Case, Temmuz 2017), **CC0 1.0** kamu malı ([`LICENSE`](LICENSE)).
- **Türkçe uyarlama:** Doç. Dr. Miraç Barış Usta (Ondokuz Mayıs Üniversitesi Tıp Fakültesi, Çocuk ve Ergen Ruh Sağlığı ve Hastalıkları Anabilim Dalı, Aralık 2026). Özgün yazar bu uyarlamayı incelemiş ya da onaylamış değildir.
- **Canlı yayın:** https://hypothermia15.github.io/guvenin-evrimi/

## Yapılan Değişiklikler

- [`words.html`](words.html): Oyunun tüm `231` metin bloğu (`~3.300` sözcük) tüm `[N]`/`[X]`/`[Y]` yer tutucuları ve HTML etiketleri korunarak TDK uyumlu, akıcı Türkçeye çevrildi; karakter adları (*Kopyacı*, *Hep Hileci*, *Hep İş Birlikçi*, *Kinci*, *Dedektif*, *Kopyacı Yavru*, *Basitçil*, *Rastgele*) tüm sahnelerde tutarlı biçimde kullanıldı.
- [`index.html`](index.html): `<html lang="tr">`, Türkçe başlık, Open Graph/Twitter paylaşım meta etiketleri, yükleme/ses etiketleri ve alt çubuk uyarlama künyesi eklendi.
- [`css/slides.css`](css/slides.css) ve [`js/sims/Tournament.js`](js/sims/Tournament.js): Özgün `FuturaHandwritten.ttf` yazı tipinin `ğ, Ğ, ş, Ş, ı, İ` karakterlerini desteklemediği saptandığından hem DOM hem PIXI tuvali Türkçe karakterleri eksiksiz destekleyen sistem yazı tipi yığınına (`Segoe UI`, `Trebuchet MS`, `Helvetica`, `Arial`) geçirildi.
- [`.nojekyll`](.nojekyll): GitHub Pages statik yayını için eklendi.

## 7 Aralık 2026 Güncellemesi

- **Çevrimdışı PWA ve Erişilebilirlik:** `manifest.webmanifest`, `sw.js`, standart `<!DOCTYPE html>`, `role="main"`, klavye erişilebilir ses düğmesi, `← Rehberler` bağlantısı ve `CITATION.cff` eklendi.
- **Ayrı Bilimsel Not (5 DOI):** Özgün slayt metnine dokunulmadan alt bara oyun kuramı ve gelişimsel iş birliği kaynaklarını (`10.1126/science.7466396`, `10.1177/0022002795039001008`, `10.1126/science.1133755`, `10.1126/science.1121448`, `10.1146/annurev-psych-113011-143812`) sunan bağımsız bilgi penceresi ve sol üste açılır *"Bu ne · Kimin için · Nasıl kullanılır · Sınır"* pusulası eklendi.

## 8 Aralık 2026 Görsel Güncellemesi

- Özgün oyun sahnelerine dokunulmadan uyarlayanın sol üst açılır pusulasına (`assets/img/kapak-levha.jpg`) ve Open Graph kartına (`og-image.png`) oyun kuramı kazanç matrisi ve iş birliği terazisini betimleyen editoryal kapak levhası eklendi.

### 11 Aralık 2026 — Ruhsal Gelişim Atlası Bilimsel Eki ve GitHub Pro Yönetişimi
- Özgün etkileşimli deneyime dokunmadan izole `atlas-bilim.css`, `atlas-veri.js` ve `atlas-bilim.js` modülü eklendi.
- Açık / Sepya / Koyu okuma temaları, `A− / Aa / A+` yazı ölçeği, `/` ve `Ctrl+K` anlık arama, 5 gelişimsel/nörobiyolojik derinlik kartı, 3 kurgusal ÇRS eğitim vakası ve **17 PubMed/Crossref doğrulamalı DOI** kütüphanesi bütünleştirildi.
- `.github/CODEOWNERS`, `.github/copilot-instructions.md` ve otomatik bütünlük doğrulama CI akışı (`.github/workflows/dogrulama.yml`) eklendi.

### 26 Aralık 2026 — Oyun düzeni onarımı
- 7 Aralık'ta eklenen standart `<!DOCTYPE html>`, özgün kodun birimsiz ölçülerini (`style.width = 700` gibi) geçersiz kılmıştı; başlık küçülmüş, oyun çizimleri iki kat büyümüştü. Dokuz betikteki 16 ölçüye `px` eklendi. Oyun kuralları, metinler ve özgün koordinatlar değişmedi.
