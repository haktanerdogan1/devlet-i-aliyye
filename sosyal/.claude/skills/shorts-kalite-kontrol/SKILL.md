---
name: shorts-kalite-kontrol
description: "Yayın editörünün bir Shorts paketini onaya göndermeden önce uyguladığı geçti/kaldı kontrol listesi: kanca, süre, döngü, ekran yazısı, başlık-açıklama, doğruluk ve DOĞRULA işaretleri, telif, YouTube politikaları, yapay içerik beyanı ve kanal kuralları. Editör ajan inceleme aşamasında kullanır."
---

# Shorts kalite kontrolü

Her maddeye **GEÇTİ / KALDI / YOK** yaz. Tek bir "KALDI" işi geri gönderir. `review` alanına tablo değil,
madde listesi yaz: önce kalanlar (ne, nerede, nasıl düzelir), sonra kısa "geçenler" özeti.

## A. Dikkat (ilk 3 saniye)
1. İlk cümle ≤ 10 kelime ve somut bir vaat içeriyor; selamlama/intro yok.
2. İlk kare ilk cümleyle aynı şeyi gösteriyor.
3. Vaat 30 sn içinde ödeniyor; yarıda "devamı ikinci videoda" yok (seri ise bu bölüm kendi başına tamam).

## B. Yapı
4. Tahmini süre 15–60 sn arasında; daha uzunsa gerekçesi var.
5. Her 2–5 sn'de görsel değişim var; 5 sn'yi geçen durgun kare yok.
6. Son cümle/sahne başa bağlanıyor (döngü).
7. Ekran yazıları güvenli alanda, satır ≤ 6 kelime, ses kapalıyken anlaşılır.

## C. Metin
8. Başlık vaatle uyumlu, yanıltıcı değil, ≤ 70 karakter.
9. Açıklamanın ilk satırı anahtar kelime içeriyor; kaynak gerekiyorsa yazılmış.
10. Dil bilgisi ve yazım (kanal dilinde) temiz.

## D. Doğruluk
11. Bütün `[DOĞRULA]` işaretleri kapatılmış (kaynakla doğrulandı ya da iddia çıkarıldı/yumuşatıldı).
12. Tarih, sayı, ad gibi her somut iddia için en az bir güvenilir kaynak not edilmiş; emin olunmayan
    iddia "denir/anlatılır" diye çerçevelenmiş ya da çıkarılmış.
13. Sağlık, finans, hukuk konusunda kesin tavsiye yok.

## E. Politika ve hak (ayrıntı: `youtube-politika-uyum`)
14. Telifli müzik, başkasının video kesiti, marka logosu yok; müzik kaynağı yazılı.
15. Gerçekçi yapay görüntü/ses varsa yükleme paketinde "yapay içerik" beyanı işaretli.
16. Gerçek kişileri küçük düşüren, nefret, şiddet övgüsü, tehlikeli eylem yok.
17. Kitle çocuk değilse "çocuklara özel değil"; çocuklara yönelikse işaretli ve yorum/kişiselleştirme kısıtları kabul.
18. Kanalın `rules` alanındaki her kural sağlanmış.
19. Aynı kanalın son 10 Short'una göre şablon tekrarı değil (yalnız kelimesi değişmiş "seri üretim" değil):
    her Short'ta özgün bilgi/anlatı var.

## F. Paket
20. `title, description, tags, pinned, onscreen, voiceover, shots` dolu; `assets` ya gerçek dosya ya da dürüst not.

Geçerse: `review` = "Onaya hazır. Riskler: …", `stage: "onay"`, `owner: "siz"`.
Kalırsa: `stage` en erken sorunlu aşamaya (`senaryo` veya `yapim`), `owner` o aşamanın ajanı.
