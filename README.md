# Gölge Hasadı

Gündüz gölgelerden öz topladığın, gece o özle Ocağı savunduğun, tek dosyalık bir roguelite aksiyon oyunu. Kurulum gerekmez: `index.html` dosyasını tarayıcıda aç.

## Nasıl oynanır

- **Gündüz:** Güneş döndükçe yer değiştiren gölgelerden öz topla.
- **Gece:** Kule, duvar ve tuzak kurup Ocağı koru.
- **Şafak penceresi:** Gecenin son 18 saniyesinde kristaller çıkar, yaratıklar güçlenir.
- **Kristaller:** Menüde kalıcı yükseltmelere harcanır.

Her bölüm 5 şafak sürer. Bir bölümü geçince sonraki açılır: Altın Kıyı, Kızıl Kanyon, Zümrüt Vaha, Ay Çölü. İlerleme tarayıcıda saklanır.

## Kontroller

| | Dokunmatik / fare | Klavye |
|---|---|---|
| Yürü | Sürükle | WASD veya oklar |
| Hasat et / yapı kur | Dokun | E |
| Yapı seç | Alt çubuk | 1, 2, 3 |
| Atıl | Atıl düğmesi | Boşluk |
| Duraklat | Sol üstteki düğme | P |
| Sesi aç/kapat | Ayarlar | M |

## Geliştirme

Ayar noktaları `index.html` içinde "AYAR" yorumlarıyla işaretlidir: güneş eğrisi, öz üretimi, dalgalar, yükseltmeler, yapılar, kutsamalar, renkler, müzik ve bölüm zorluğu.

`CONFIG.debug` değerini `true` yapınca bütün bölümler açılır ve N tuşu fazı atlar.
