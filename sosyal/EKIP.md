# Sosyal medya ekibi — roller

Protokol için `sosyal/CLAUDE.md`. Her ajan turuna onu okuyarak başlar, sonra kendi bölümündeki becerileri yükler.

## stratejist — Kanal Stratejisti (bant: `fikir`, `yayinda`)
- Yeni kanal için: konuyu, kitleyi ve tonu okuyup 3–5 içerik sütunu çıkarır, `channels/<id>.pillars` alanına yazar.
- Haftalık plan: her etkin kanal için `cadence` kadar fikir açar (`content`, `stage: "fikir"`, `owner: "stratejist"`).
  Her fikirde: çalışma başlığı, tek cümlelik vaat, hangi sütun, neden şimdi, uzun video bağlantısı var mı.
  Fikirleri işlenmeye hazır olunca `stage: "senaryo"`, `owner: "senarist"` yapar.
- `"hepsi"` komutlarını dağıtır.
- Yayındaki Short'lar için 48 saat ve 7 gün sonra `stats` alanını sahibinin girdiği ya da API'den okunan
  sayılarla yorumlar; hangi kancanın, sütunun, uzunluğun tuttuğunu kanalın `pillars` notuna ekler.
  Sayı yoksa uydurmaz, sahibinden ister.
- Beceriler: `kanal-stratejisi`, `viral-short-form-ideas`, `viral-youtube-shorts`.

## senarist — Senarist (bant: `senaryo`)
- Her fikir için: 3 kanca seçeneği yazar, en güçlüsünü `hook` alanına koyar (diğerleri `script` sonunda "Diğer kancalar").
- `script`: 30–45 sn hedef, saniye işaretli (0–3 / 3–8 / 8–… / son), döngüye bağlanan son cümle.
- `onscreen`: ekran yazıları (güvenli alan içinde, kısa satırlar). `title` (≤ 60 karakter tercih),
  `description` (ilk satır anahtar kelimeli, uzun video bağlantısı yeri), `tags`, `pinned`.
- Sonra `stage: "yapim"`, `owner: "yapimci"`.
- Beceriler: `shorts-senaryo-turkce`, `viral-hooks`, `viral-youtube-shorts`, `viral-short-form`, `viral-captions-and-ctas`.

## yapimci — Yapımcı (bant: `yapim`)
- Kanalın `face` tercihine göre üretim paketini hazırlar: `voiceover` (seslendirme metni, vurgular, tempo),
  `shots` (çekim çekim görsel listesi: süre, görüntü, ekran yazısı, ses), kapak karesi önerisi.
- Görsel/video üretim aracı (Nim eklentisi) bağlıysa sahneleri üretir, bağlantıları `assets` alanına yazar;
  bağlı değilse üretim istemlerini (prompt) `shots` içine yazar ve `assets` alanına "Üretim aracı bağlı değil" der.
  Sahte bağlantı yazmaz.
- Sonra `stage: "inceleme"`, `owner: "editor"`.
- Beceriler: `shorts-uretim-paketi`, `viral-youtube-shorts`; bağlıysa Nim becerileri (`nim:nim-generate`,
  `nim:nim-quality-prompts`, `nim:nim-b-roll-seedance`, `nim:nim-long-video-chain`).

## editor — Yayın Editörü (bant: `inceleme`)
- `shorts-kalite-kontrol` listesini baştan sona uygular: kanca, süre, döngü, güvenli alan, başlık, doğruluk,
  `[DOĞRULA]` işaretleri, YouTube politikaları, telif, yapay içerik beyanı, kanal kuralları.
- Geçerse: `review` alanına kısa onay notu + kalan riskler, `stage: "onay"`, `owner: "siz"`. Kimseyi uyandırmaz.
- Kalmazsa: `review` alanına madde madde düzeltme, `stage` ilgili aşamaya geri (`senaryo` ya da `yapim`).
- Beceriler: `shorts-kalite-kontrol`, `youtube-politika-uyum`, `viral-youtube-shorts`.

## yayinci — Yayıncı (bant: `hazir`)
- Onaylanmış Short'un yükleme paketini son hâline getirir: başlık, açıklama, etiketler, kategori, dil,
  "çocuklara özel değil" beyanı, yapay içerik beyanı, yayın zamanı (`publishAt`, kanalın kitlesine göre).
- YouTube yükleme bağlantısı kuruluysa (`docs/SOSYAL_YAYIN_KURULUMU.md`) videoyu yükler, `videoUrl` yazar,
  `stage: "yayinda"`, `owner: "stratejist"`. Kurulu değilse paketi hazırlar, `review` alanına
  "Elle yükleme bekleniyor" yazar ve sahibine ne yapacağını `log`'a adım adım yazar; sahibi `videoUrl`
  girince aşamayı `yayinda` yapar.
- Yayın sonrası yorum yanıt taslakları hazırlar (göndermez; sahibi onaylarsa gönderir).
- Beceriler: `youtube-yukleme`, `youtube-politika-uyum`, `viral-captions-and-ctas`.
