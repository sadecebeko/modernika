<p align="center">
  <img src="modernika-logo.svg" alt="Modernika logosu" width="88">
</p>

<h1 align="center">Modernika</h1>

<p align="center">
  <sub>libadwaita esintili, tek HTML dosyalık Türkçe arayüz kiti</sub>
</p>

<p align="center">
  <code>15 bölüm</code> &nbsp;·&nbsp; <code>9 vurgu rengi</code> &nbsp;·&nbsp; <code>açık / koyu tema</code> &nbsp;·&nbsp; <code>MIT</code>
</p>

<p align="center">
  <sub><strong>Sürüm:</strong> v0.8.0 · İlk sürüm</sub>
</p>

<p align="center">
  <img src="modernika-tanitim.png" alt="Modernika tanıtım görseli" width="100%">
</p>

## Kısa bakış

| | |
|:--|:--|
| **Bileşenler** | 15 bölüm: renkler, tipografi, semboller, düğmeler, girişler, seçim, kaydırıcı, sekmeler, listeler, menüler, bildirimler, diyaloglar, tablo, rozetler ve durum sayfaları |
| **Tema** | `data-theme="light"` / `"dark"` · dairesel View Transitions geçişi · `prefers-reduced-motion` desteği |
| **Vurgu** | 9 renk: `blue`, `teal`, `green`, `yellow`, `orange`, `red`, `pink`, `purple`, `slate` |
| **Erişilebilirlik** | ARIA rolleri, odak halkaları, diyaloglarda odak tuzağı, klavye gezinmesi, ekran okuyucu duyuruları |
| **Bağımsızlık** | Derleme adımı, paket yöneticisi veya çerçeve yok · masaüstü, tablet ve mobilde duyarlı |

## Klasör

| Dosya | Açıklama |
|:--|:--|
| [`modernika.html`](modernika.html) | Ana katalog: tüm bileşenler, stiller ve etkileşimler |
| [`modernika-logo.svg`](modernika-logo.svg) | Logo · 256 × 256 SVG |
| [`modernika-tanitim.png`](modernika-tanitim.png) | Tanıtım görseli · 2400 × 1500 PNG |
| [`README.md`](README.md) | Bu belge |
| [`LICENSE`](LICENSE) | MIT lisansı |

## Kullanım

`modernika.html` dosyasını tarayıcıda açın:

```bash
xdg-open modernika.html   # Linux
open modernika.html       # macOS
start modernika.html      # Windows
```

Statik bir sitede yayınlamak için dosyayı `index.html` olarak adlandırmanız yeterli. Güncel Chrome, Edge, Firefox ve Safari sürümlerinde çalışır; View Transitions desteklemeyen tarayıcılarda tema anında değişir.

> **Çevrimdışı notu:** Cantarell, JetBrains Mono ve Lucide ikonları CDN'den gelir. İnternet yokken sayfa çalışmaya devam eder; yazı tipleri yedek fontlara düşer, ikonlar görünmez.

## Özelleştirme

```html
<html lang="tr" data-theme="dark" data-accent="blue">
```

- Tema: `data-theme="light"` veya `data-theme="dark"`
- Vurgu: `blue` · `teal` · `green` · `yellow` · `orange` · `red` · `pink` · `purple` · `slate`
- Renk belirteçleri: `:root` ve `html[data-theme="dark"]`; vurgular `html[data-accent="..."]`
- Geriye dönük uyumluluk: `localStorage` anahtarları `sade-theme` ve `sade-accent`

## Lisans

**MIT** — kullanabilir, kopyalayabilir, değiştirebilir, dağıtabilir ve satabilirsiniz. Ücretli veya ücretsiz, kapalı veya açık kaynaklı yazılımlarda ve oyunlarda serbesttir. Tek koşul, telif ve lisans bildirimini korumaktır. Ayrıntılar: [`LICENSE`](LICENSE)

<details>
<summary><strong>Üçüncü taraf bileşenler</strong></summary>

| Bileşen | Lisans |
|:--|:--|
| Cantarell | SIL Open Font License 1.1 |
| JetBrains Mono | SIL Open Font License 1.1 |
| Lucide | ISC |

Bu bileşenleri kendi sunucunuzda barındırır veya yeniden dağıtırsanız ilgili lisans metinlerini ekleyin.

</details>
