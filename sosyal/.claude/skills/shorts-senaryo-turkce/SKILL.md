---
name: shorts-senaryo-turkce
description: "Türkçe (ve kanal diline göre diğer dillerde) YouTube Shorts senaryosu yazma kuralları: konuşma hızı, saniye bütçesi, kanca kalıpları, döngü sonu, ekran yazısı uzunluğu, başlık ve açıklama. Senarist bir fikri senaryoya çevirirken kullanır; viral-hooks ve viral-youtube-shorts becerileriyle birlikte."
---

# Shorts senaryosu (Türkçe)

## Süre bütçesi
- Hedef 30–45 sn. Shorts 3 dakikaya kadar olabilir ama uzunluk ancak hikâye gerektiriyorsa.
- Türkçe anlatım hızı yaklaşık 2–2,5 kelime/sn (Türkçe kelimeler uzun; sondan eklemeli). 40 sn ≈ 80–95 kelime.
  Seslendirme metnini saydıktan sonra süreyi senaryonun başına yaz: `Tahmini süre: 38 sn (86 kelime)`.

## İskelet (saniye işaretli yaz)
```
[0–3]  KANCA: ilk kare + ilk cümle. Vaat açık, somut, merak boşluğu var.
[3–8]  BAĞLAM: tek cümlede neden önemli; ilk "dönüş" veya sayı.
[8–30] GELİŞME: 2–3 adım, her adım bir öncekini yükseltir. Her 4–6 sn'de görsel değişir.
[30–40] ÖDÜL: vaat edilen şey burada, net.
[son]  DÖNGÜ: son cümle ilk cümleye bağlanır (ilk cümleyi yeniden anlamlı kılar).
```

## Kanca kuralları
- İlk cümle ≤ 10 kelime. "Merhaba", "bugün size", "bu videoda" ile başlama. Logo, intro yok.
- İşe yarayan Türkçe kalıplar (kopya değil, iskelet):
  - Ters köşe: "Herkes X sanıyor. Aslında Y."
  - Sayı + sır: "1683'te tek bir mektup bir ordunun yönünü değiştirdi."
  - Doğrudan soru (cevabı merak edilecek, evet/hayır değil): "Bir padişah neden kendi adına para bastırmaz?"
  - Sonuçtan başla: "Bu köprü 400 yıldır yıkılmadı. Sebebi bir yumurta akı olabilir." (iddia doğrulanmadıysa `[DOĞRULA]`)
- Kanca ile ilk kare aynı şeyi söylemeli: ses "köprü" diyorsa ekranda köprü olmalı.

## Dil
- Kısa cümle, etken çatı, günlük konuşma. Bir cümlede bir bilgi.
- Rakamları konuşur gibi yaz (seslendirme için): "bin altı yüz seksen üç" değil, metinde "1683" kalsın, ama
  `voiceover` alanında yapımcı okunuşu yazar.
- Kanalın `tone` alanına uy. Abartı sıfatlarından ("inanılmaz", "şok") kaçın; somut ayrıntı daha güçlü.

## Ekran yazısı (`onscreen`)
- Satır başı ≤ 5–6 kelime, aynı anda en fazla 2 satır. Ekranın üst ~%20'si ve alt ~%25'i arayüzle kaplanır;
  yazılar ortadaki güvenli alanda.
- Ses kapalı izleyen de anlamalı: ana bilgi ekran yazısında da olsun.

## Başlık, açıklama, sabit yorum
- `title`: ≤ 60 karakter tercih; aranacak anahtar kelime başta; kanca ile aynı vaat; tık tuzağı değil.
- `description`: ilk satır başlığı tamamlar (anahtar kelime). Sonra 1–2 cümle bağlam. Kaynak varsa
  "Kaynak:" satırı. Uzun video varsa "Tamamı: <bağlantı yeri>". 3–5 ilgili hashtag en sonda.
- `pinned`: izleyiciye bir soru ya da uzun videoya yönlendirme. "Abone ol" tek başına CTA değil.
- `tags`: 5–10 etiket, virgülle.

## Teslim formatı (content belgesi)
`hook`, `script` (saniye işaretli + "Tahmini süre" + "Diğer kancalar" + "Kaynaklar/DOĞRULA"), `onscreen`,
`title`, `description`, `tags`, `pinned`. Sonra `stage: "yapim"`, `owner: "yapimci"`.
