# Dynamic Bar

Ekranın üstünde duran, Dynamic Island tarzı küçük bir bar. İçinde bir maskot yaşar: bildirimleri gösterir, müziği
kontrol eder, saatini ve takvimini tutar. En özel yanı **Claude Code ile çalışması**: Claude kod yazarken maskot laptop
açıp yazı yazar, iş bitince haber verir, izin isterken karar vermeni bardan sağlar.

> Yalnızca Windows 10/11. Electron ile yazıldı.

| Claude çalışıyor | Bitirdi | Takıldı |
|---|---|---|
| ![çalışıyor](docs/claude-working.png) | ![bitirdi](docs/claude-done.png) | ![takıldı](docs/claude-failed.png) |

| Bardan onay | Su içme | Panel |
|---|---|---|
| ![onay](docs/claude-ask.png) | ![su](docs/water.png) | ![panel](docs/panel.png) |

## Özellikler

**Claude Code**
- **Canlı durum:** Claude çalışırken maskot laptop açıp kod yazar; barda "Kod yazıyor · main.js", "Komut çalıştırıyor", "İnternette arıyor" gibi durum görünür.
- **Bitiş bildirimi:** "Claude Code bitirdi" başlığı ve en çok 10 kelimelik özet (isteğe bağlı olarak Haiku ile üretilir). Maskot Claude Code maskotuna dönüşüp geri döner.
- **Bardan onay:** Claude izin isteyince Onayla / Reddet düğmeleri çıkar. Yanıtlamazsan terminaldeki soru geçerli kalır.
- **Hata durumu:** İş takılırsa maskot üzülür ve başlık "Claude Code takıldı" olur.
- **Günlük özet:** Panelde bugünkü görev sayısı ve çalışma süresi, 21:00'den sonra özet bildirimi.
- **Odak modu:** Pomodoro odak turunda Claude bildirimleri beklenir, onay istekleri anında gelir.

**Genel**
- Maskotun günlük yaşamı: sabah esner, öğlen acıkır, gece uykulu olur.
- Su içme hatırlatıcısı: "İçtim" düğmesi, günlük hedef ve seri.
- Toplantı modu: takvimde (ICS) etkinlik varken bildirimler susar, bitince kaçırdıkların özetlenir.
- Medya kontrolü, saat, takvim, pomodoro, kronometre, yapılacaklar, hava, döviz, dünya saatleri, pano geçmişi ve daha fazlası.
- Yerel API (`127.0.0.1:47800`): her program bildirim gönderebilir; port ve anahtar `~/.dynbar-ecosystem/dynamic-bar.json` dosyasından otomatik bulunur. Ayrıntı: [API.md](API.md).

**macOS görünümü:** Üstte menü çubuğu (Windows logosu, etkin uygulamanın adı, klasik uygulamaların menüleri üstteki panelde açılır, Wi‑Fi, pil, saat, sistem tepsisi düğmesi; ayarlardan otomatik gizlenebilir), altta Big Sur tarzı Dock (büyütme, sürükleyerek sıralama, pencere önizlemesi, otomatik gizleme). Yerel C# kabuğu `native/MacShell` altında; `dotnet publish -c Release -r win-x64 --self-contained false -o native/bin` ile derlenir (.NET 9 gerekir), release iş akışı bunu kendisi yapar. Dock simgeleri [WhiteSur](https://github.com/vinceliuice/WhiteSur-icon-theme) simge temasından (GPL-3.0) türetilmiştir; Inter yazı tipi OFL lisanslıdır.

**Spotlight ve kargo**
- **Spotlight araması:** Spotlight for Windows'ta "Dynamic Bar ile entegre ol" açıkken kısayol (Alt+Space) aramayı adada açar. Spotlight çalışıyor olmalı; yoksa kendi çubuğu açılır. `dynbar search` ile de açılır.
- **Pyramid'e hızlı not:** Arama kutusuna `!!p notun metni` yazıp Enter'a basınca not Pyramid'in not klasörüne kaydedilir (ilk satır başlık olur). Pyramid kurulu değilse komut etkin olmaz, metin normal aranır.
- **Pil paneli:** Pil simgesine tıklayınca güç modu (verimlilik / dengeli / performans), pil tasarrufu ve kalan süre. Güç modu Windows 11 gerektirir.
- **Sistem tepsisi paneli:** Çalışan tepsi uygulamaları simgeleriyle listelenir; tıklayınca uygulama öne gelir, sağ tıklayınca uygulamanın kendi menüsü imlecin olduğu yerde açılır (Windows'un gizli simgeler paneline dayanır).
- **Windows bildirimleri adada:** Ayarlardan açılır; masaüstü bildirimleri adada kart olur, istenirse Windows'un kendi balonu kapatılır.
- **Barı ve Dock'u gizle:** Varsayılan Alt+Enter (Ayarlardan değişir); kenara gelince geçici belirir.
- **Dock hover stili:** Normal, Çok yumuşak, Zıplamalı.
- **Dört mod:** yüzen, yüzen (yalnızca masaüstünde), üste yapışık, yapışık (yalnızca masaüstünde). Yapışık modda ekranın üstünde görev çubuğu gibi yer ayrılır (Ayarlar > Üstte pencerelere yer bırak).
- **Kargo:** Bir dosyayı sürükleyip adanın üstüne getir; hedefi seç (Drive/OneDrive/Dropbox klasörü, kendi klasörlerin, Telegram, Discord, WhatsApp), maskot götürür. Hedefler Ayarlar > Gönder'de. Komut satırından: `dynbar send dosya --to drive`.
  - Klasör hedefleri: Google Drive, OneDrive veya Dropbox masaüstü uygulaması kuruluysa içindeki `Dynamic Bar` alt klasörüne kopyalar.
  - Phoneix (telefon bağlantısı) çalışıyor ve bir telefonla eşleşmişse "Telefon" hedefi kendiliğinden çıkar: `dynbar send dosya --to telefon`. Klasör gönderilmez.
  - Telegram (50 MB) ve Discord webhook (25 MB) klasör kabul etmez. WhatsApp yarı otomatiktir: dosyayı panoya koyar, sohbeti açar, sen Ctrl+V yaparsın.

## Kurulum

### Hazır paket
`npm run dist` ile `dist/` içinde kurulum (`Dynamic Bar Setup.exe`) ve taşınabilir sürüm üretilir.

### Kaynaktan
```
npm install
npm start
```
Gereksinimler: Node.js 18+, Windows 10/11. `koffi` kurulu değilse sanal masaüstü desteği kısıtlı çalışır (bar bunu söyler).

### Claude Code bağlantısı
```
node cli.js setup-claude         # hook'ları ~/.claude/settings.json dosyasına ekler (önce yedek alır)
node cli.js setup-claude --remove
```
Ya da tray menüsünden **"Claude Code hook'larını kur"**. Sonra Claude Code oturumunu yeniden başlat.
Hook'lar `node` ister (PATH'te olmalı). Üç özelliği (canlı durum, bardan onay, yapay zekâ özeti) **Ayarlar > Claude Code** bölümünden ayrı ayrı kapatabilirsin.

İsteğe bağlı komut satırı aracı: `npm link` sonra `dynbar notify "Bitti"`, `dynbar run npm test`, `dynbar water` ...

## Kullanım

- Adaya tıkla veya `Ctrl+Alt+B`: panel açılır. İki parmakla kaydırarak sayfa değiştir.
- Tray simgesi: ayarlar, rahatsız etme, test bildirimleri, **günlüğü aç**.
- `Ctrl+Alt+N`: test bildirimi.

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| Bar görünmüyor | Tam ekran uygulama olabilir (Ayarlar > "Tam ekranda gizle"). Tray > Günlüğü aç. |
| Üst bar / Dock yerel çizilmiyor, "Bu uygulamanın bir kısmı engellendi" bildirimi | Windows 11 Akıllı Uygulama Denetimi imzasız `MacShell` dosyalarını engelliyor. Windows Güvenliği → Uygulama ve tarayıcı denetimi → Akıllı Uygulama Denetimi ayarları → **Kapalı** (kapatınca Windows sıfırlanmadan yeniden açılamaz). |
| Claude durumu gelmiyor | `node cli.js setup-claude` çalıştır, Claude Code'u yeniden başlat. Rahatsız etme açık olmasın. |
| 4 parmak hareketi sonrası tıklama tepkisiz | `npm install` yapıldığından emin ol (`koffi`). Bar kendi yedek tıklamasını kullanır. |
| `npm run dist` EBUSY hatası | OneDrive içinde derlerken olur: `npx electron-builder --win -c.directories.output=C:/Temp/dist` |

## Geliştirme

Yapı: `main.js` (ana süreç, API, tıklama bölgesi), `renderer.js` + `index.html` (ada ve maskot), `extras*.js` (sayfalar, hatırlatıcılar),
`integrations/claude-code-hook.js` (Claude Code), `scripts/*.ps1` (Windows izleyicileri), `vdesk.js` (sanal masaüstleri).
Yol haritası: [ROADMAP.md](ROADMAP.md).

## Lisans

MIT, bkz. [LICENSE](LICENSE).
