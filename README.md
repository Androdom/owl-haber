# owl-haber

Türk ve dünya gündemini tek yerde toplayan, **omalauncher** için yazılmış bir haber uygulaması ve ana ekran kutusu.
Arayüz [owl](https://github.com/SimonSchubert/omalauncher) dilinde; haberleri toplayan, birleştiren ve sınıflandıran
taraf Python betikleri. Hesap, anahtar ya da sunucu gerekmez: her şey telefonda çalışır.

*English below.*

## Neler var

**Haberler uygulaması** (`widgets/haberler.owl`)
- **Bülten, Son dakika, Akış, Takip** sekmeleri; Türkiye / Dünya süzgeci, kategori düğmeleri, arama.
- **Sabah bülteni:** her sabah seçtiğin saatte dünden bu yana öne çıkanlar, kategori kategori.
- **Bildirimler:** son dakika haberleri ve 3+ kaynağın aynı anda verdiği haberler (23:00–07:00 sessiz);
  takip ettiğin kelimeler geçen yeni haberler.
- **Kaydırma kısayolları:** habere sağa kaydır → kaydet, sola kaydır → paylaş.
- **4 gösterim stili:** Kart, Kompakt, Manşet, Izgara.
- **Elle kaynak ekleme:** bir site adresi ya da RSS bağlantısı yaz, akış kendiliğinden bulunur.
- **Kendi kategorilerin:** ad + anahtar kelimeler; eşleşen haberler o kategoride de görünür.
- **Saklama:** eski haberler seçtiğin süre sonunda (12 saat – 3 gün) listeden kalkar; uygulama hiçbir zaman
  10 MB'tan fazla yer kaplamaz.
- **Türkçe / English:** telefonun diline göre otomatik, ayarlardan elle de seçilir.
- Ayarlarda sağdaki raydan başlıklara hızlı atlama.

**Haber nabzı kutusu** (`widgets/40-haber-nabzi.owl`)
- Boyuta göre dört görünüm: tek sıra **şerit**, **dar** sütun, **liste** ve özetli **manşet**.
- Kategori renkli çizgiler (kırmızı yalnız son dakika), kaç kaynağın verdiği, yayın saati; dokununca uygulama açılır.
- Sığmayan başlık iki satıra iner, kutu sığdığı kadar haberle dolar.
- Arka plan taramasını ve sabah bültenini tetikler (owl uygulamaları yalnız açıkken çalıştığı için bu kutu gerekir).

**Betikler** (`bin/`)
- `haber-topla`: 60'tan fazla RSS akışını (TRT Haber, NTV, Sözcü, Habertürk, CNN Türk, Cumhuriyet, BBC Türkçe,
  DW Türkçe, BBC, Al Jazeera, NYT, Webtekno, Bloomberg HT, Merlin'in Kazanı, IGN, PC Gamer…) paralel çeker ve `~/.cache/haber/news.json` yazar.
  - Aynı olayı veren haberleri IDF ağırlıklı kelime örtüşmesiyle tek hikâyede birleştirir (“N kaynak”).
  - Kategoriyi önce sitenin verdiğinden alır (haberin RSS `<category>` etiketleri, adresteki bölüm), sonra akışın
    etiketi, alan sitesinin türü ya da her taramada öğrenen bir Naive Bayes + sözlük modeli.
  - Kategoriler: Gündem, Dünya, Ekonomi, Spor, Bilim-Teknoloji, Sağlık, Kültür-Sanat, Eğlence (PC, konsol ve mobil oyun).
  - Önemi kaynak sayısı, etki sözcükleri, tazelik ve son dakika işaretiyle puanlar; çekiliş, burç, indirim gibi
    gürültüyü düşürür.
  - Bildirimleri `omalauncher notify` ile gönderir.
- `haber-ayar`: ayarları `~/.cache/haber/ayar.json` dosyasına yazar.
- `haber-kaynak`: elle kaynak ve kategori ekler / siler; sayfadaki `<link rel="alternate">` ya da `/feed`, `/rss`
  gibi yollardan akışı bulur.

## Kurulum

omalauncher içindeki Linux'ta:

```sh
pacman -S --needed python util-linux
git clone https://github.com/Androdom/owl-haber.git
cd owl-haber
install -m 755 bin/* ~/.local/bin/
cp widgets/*.owl ~/.config/omalauncher/widgets/
haber-topla            # ilk tarama
```

Uygulama çekmecede **Haberler** olarak, kutu ana ekranın ilk sayfasında **Haber nabzı** olarak görünür.
Kutuyu ana ekranda tut: bildirimleri ve sabah bültenini o tetikler.

## Dosyalar

| Yol | Ne |
| --- | --- |
| `widgets/haberler.owl` | Haberler uygulaması |
| `widgets/40-haber-nabzi.owl` | Ana ekran kutusu |
| `bin/haber-topla` | Toplayıcı, birleştirici, sınıflandırıcı |
| `bin/haber-ayar` | Ayar yazıcı |
| `bin/haber-kaynak` | Elle kaynak ve kategori yönetimi |
| `~/.cache/haber/` | Çalışma anı verisi (depoya girmez) |

## Lisans

[MIT](LICENSE)

---

## English

A news app and home-screen tile for **omalauncher**, gathering Turkish and world headlines in one place. The UI is
written in owl; Python scripts fetch, merge and classify the news. No account, key or server needed.

- **App:** briefing, breaking, feed and follow tabs; morning briefing and alerts; swipe right to save, left to share;
  four display styles; add your own sources (site or RSS address) and categories (name + keywords); retention from
  12 hours to 3 days with a hard 10 MB cap; Turkish / English, automatic by the phone's language or picked by hand.
- **Tile:** four layouts by size (strip, narrow, list, headline); triggers background scans and the morning briefing.
- **Scripts:** `haber-topla` pulls 60+ RSS feeds in parallel, merges stories reported by several sources, classifies
  them by the site's own category tags and URL section first, then feed labels and a self-learning model
  (categories include Entertainment: PC, console and mobile games), and scores importance; `haber-ayar` and `haber-kaynak` manage
  settings, sources and categories.

Install with the commands above. Licensed under [MIT](LICENSE).
