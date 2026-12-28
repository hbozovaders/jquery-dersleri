# jQuery İlk Ders Planı (Web Uygulama Geliştirme)

> Tüm HTML dosyaları **jQuery 3.7.1 CDN** (`https://code.jquery.com/jquery-3.7.1.min.js`) bağlantısını kullanır. Yerel jQuery dosyası eklenmemiştir.

## Klasör Yapısı

| Dosya | Açıklama |
| --- | --- |
| `index.html` | Akıllı tahta için tüm derslere hızlı geçiş ana menüsü |
| `style.css` | Tüm sayfaların ortak, projektör dostu stili |
| `01_js_vs_jquery.html` | `aaa.html` örneğinin jQuery'ye çevrilmesi ve `data-renk` bonusu |
| `02_seciciler_icerik_css.html` | `#id`, `.class`, etiket seçicileri; `text()`, `html()`, `css()`, `val()` |
| `03_olaylar.html` | `click`, `dblclick`, `mouseenter`/`mouseleave`, `keyup`, `change` |
| `04_efektler.html` | `jquery1.html`'deki `if/else` yapısının `slideToggle()` ile tek satıra inişi + akordeon SSS |
| `05_dom_ve_siniflar.html` | `toggleClass()` (Gece Modu), `attr()` (Şifre Göster/Gizle), `append`/`prepend`/`remove` |
| `06_mini_proje_todo.html` | Tüm konuların birleştiği çalışan Görev Listesi mini projesi |
| `ogrenci_uygulamalari/gorevler.html` | Öğrencilere dağıtılacak 4 uygulamalı görev (boş `script` şablonu) |
| `ogrenci_uygulamalari/cozumler.html` | Öğretmen için 4 görevin çalışan cevap anahtarı |

## Önerilen Ders Akışı

### 2 Ders Saati (80 dk) için hızlı plan
1. **Giriş ve `index.html` (5 dk):** jQuery'nin neden kullanıldığı (*"Az yaz, çok iş yap"*).
2. **Ders 01 — `01_js_vs_jquery.html` (15 dk):** Eski `onclick` yöntemi ile jQuery karşılaştırması. Önce CDN `<script>`, sonra kendi `<script>` kuralı.
3. **Ders 02 — `02_seciciler_icerik_css.html` (15 dk):** `#id`, `.class`, etiket seçicileri; `text()` vs `html()` vs `val()`.
4. **Ders 04 — `04_efektler.html` (15 dk):** `jquery1.html`'deki `isVisible` mantığını gösterip tek satır `slideToggle()` sürprizini yap.
5. **Öğrenci Uygulaması — `ogrenci_uygulamalari/gorevler.html` (25 dk):** Öğrenciler Görev 1–3'ü (hızlı bitirenler Görev 4'ü) yapar.
6. **Kapanış — `ogrenci_uygulamalari/cozumler.html` (5 dk):** Birlikte kontrol.

### 3–4 Ders Saati için tam plan
Yukarıdaki akışa ek olarak:
- **Ders 03 (`03_olaylar.html`):** Canlı karakter sayacı ve fare olayları (20 dk)
- **Ders 05 (`05_dom_ve_siniflar.html`):** Gece/Gündüz modu ve Şifre Göster/Gizle (20 dk)
- **Mini Proje (`06_mini_proje_todo.html`):** Görev Listesi + Olay Devri mantığı (30 dk)

## Laboratuvarda En Sık Çıkan 5 Hata
1. jQuery CDN `<script>` etiketini kendi `<script>` etiketinin **altına** yazmak → `ReferenceError: $ is not defined`
2. Seçicide `#` (`id`) veya `.` (`class`) işaretini unutmak.
3. `<input>` değerini okumaya çalışırken `val()` yerine `text()` kullanmak.
4. `});` parantezlerinden birini eksik kapatmak.
5. Hata olduğunda `F12` → **Console** sekmesine bakmamak.
