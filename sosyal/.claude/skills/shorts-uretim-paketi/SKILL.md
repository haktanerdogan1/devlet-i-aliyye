---
name: shorts-uretim-paketi
description: "Bir Shorts senaryosunu üretilebilir pakete çevirme: seslendirme metni, sahne sahne çekim/görsel listesi, yapay görüntü/video istemleri, ses ve müzik seçimi, kapak karesi, dosya teknik özellikleri. Yapımcı ajan yapım aşamasında kullanır."
---

# Shorts üretim paketi

## Teknik özellikler
- Dikey 9:16, 1080×1920 (en az 720×1280), 30 ya da 60 fps. 16:9 yükleme Shorts sayılmaz.
- Süre ≤ 3 dk (tercih 30–45 sn). Ses −14 LUFS civarı, konuşma müzikten belirgin yüksek.
- Ekran yazıları güvenli alanda (üst %20 ve alt %25 boş).

## Kanal türüne göre (`channels.face`)
- `yuzsuz-ses`: yapay ses anlatımı + görseller. Ses için `voiceover` alanına tam okunacak metni,
  vurgulanacak kelimeleri **kalın**, duraksamaları `/` ile işaretle. Gerçek bir kişinin sesini taklit eden ses
  kullanma.
- `yuzsuz-kendi-ses`: sahibi okur; okuma notları (tempo, vurgu) ekle.
- `yuzlu`: sahibi çeker; çekim listesi kamera açısı, çerçeve, mekân ve söylenecek cümle ile.
- `metin`: ekran yazısı + müzik; her yazı karesinin süresi (okuma için ≥ 1,5 sn/satır).

## Çekim listesi (`shots`) biçimi
```
#1 [0.0–2.5] GÖRÜNTÜ: … | EKRAN YAZISI: … | SES: … | KAYNAK: üretim/arşiv/stok/çekim
#2 [2.5–6.0] …
```
- Her 2–5 sn'de bir görsel değişim (kesme, yakınlaştırma, yeni nesne). Durgun tek kare 5 sn'yi geçmesin.
- Son sahne ilk sahneye bağlansın (döngü).
- **Kapak karesi**: listeden bir sahne seç ve neden seçtiğini yaz (Shorts kapağı videodan bir kare olur).

## Geçerli üretim yöntemi: yerel bant (sahibinin kalıcı kuralı, 4 Ara 2026)
Nim kullanılmıyor; görsel üretim istemi yazma. Videoyu sahibinin bilgisayarındaki Claude Code oturumu üretir:
PIL ile kare kare animasyonlu grafik (1080×1920, 30 fps; sayaçlar, takım renkleri, zoom/flash vurgu,
kelime kelime altyazı) + Chatterbox yerel yapay ses + sahibinin müzik klasörü (müzik sesin altında kısılır).
Bulut ajanı render etmez, ses üretmez. Yapımcının her iş için yazdığı paket:

1. `voiceover`: seslendirme metni, **tüm sayılar yazıyla** (ör. "on yedi puan"). 50–60 sn, ~110–130 kelime.
2. Okunuş listesi (`voiceover` sonunda "OKUNUŞ:" başlığı): yabancı isimlerin Türkçe okunuşu
   (ör. `Icardi → İkardi`). Ekranda asıl yazım kalır.
3. `shots`: sahne listesi. Her sahne bir satır:
   ```
   #1 [0.0–4.0] TÜR: big | EKRAN: "17" + "90+ golleri" | RENK: <takım> | PUNCH: "silinir" | KAYNAK: #K1,#K2
   ```
   Tür şunlardan biri: `big, trio, bars, pairs, vs, slam, shelf, cards, medals, score, question`.
   Ekrandaki her rakam ve etiket yazılır; vurgu (punch) kelimesi seslendirmedeki kelimeyle aynıdır.
4. Müzik ruh hali (ör. "gergin, düşük tempolu elektronik"). Dosya adını yerel oturum seçer.
5. Kaynaklar (`shots` sonunda "KAYNAKLAR:"): her rakam için iki bağımsız kaynak. Kaynağı bilinmiyorsa
   rakam `[DOĞRULA: …]` ile işaretlenir, uydurulmaz.
6. `assets`: "Yerel bantta üretilecek (PIL + Chatterbox). Bulutta dosya yok." Sahte bağlantı yazma.

Kanal kuralları: Doksan Ötesi'nde maç/lig görüntüsü, kulüp logosu, oyuncu fotoğrafı yok; yalnız özgün grafik.
Yerel yapay ses kullanıldığı için `review` alanına "Yapay ses: beyan gerekip gerekmediğini editör değerlendirsin" notu düşülür.
Kapak karesi: genellikle `big` ya da `vs` sahnesi; seçimi ve nedenini `shots` sonuna yaz.

## Görsel üretim (eski yöntem, yalnız sahibi yeniden açarsa)
Nim eklentisi bu oturumda bağlıysa (`nim:*` becerileri görünüyorsa):
- Durağan sahneler için `nim:nim-generate`, tutarlı karakter/nesne için `nim:nim-character-consistency`,
  kısa video sahneleri için `nim:nim-b-roll-seedance`, 15 sn'den uzun dizi için `nim:nim-long-video-chain`,
  istem kalitesi için `nim:nim-quality-prompts`.
- Kredi harcayan üretimlerden önce sahne sayısını ve tahmini maliyeti `log`'a yaz; komut ya da kanal kuralı
  aksini söylemiyorsa Short başına en fazla 6 sahne üret.
- Üretilen dosya bağlantılarını `assets` alanına sahne numarasıyla yaz.
Bağlı değilse: her sahne için hazır istem (İngilizce, 9:16, ışık/kamera/stil ile) `shots` içine yazılır,
`assets` alanına "Üretim aracı bağlı değil; istemler çekim listesinde." yazılır. Uydurma bağlantı yazma.

## Ses ve müzik
- Yalnız telifsiz kaynak: YouTube Ses Kitaplığı, Shorts içindeki lisanslı ses seçicisi (yüklemede eklenir) ya da
  özgün ses. Müzik adını ve kaynağını `assets` içine yaz. Popüler şarkı parçası kullanma.
- Lisanslı Shorts sesi gelirden pay alır; para kazanma hedefliyorsa özgün ses tercih et.

## Gerçek kişiler ve yerler
- Gerçek, yaşayan bir kişiyi gerçekçi yapay görüntüyle gösterme. Tarihî kişi gerekiyorsa stilize/illüstrasyon tercih et.
- Gerçekçi yapay görüntü kullanıldıysa `review` için not düş: "Yapay içerik beyanı gerekli".

Bitince `stage: "inceleme"`, `owner: "editor"`.
