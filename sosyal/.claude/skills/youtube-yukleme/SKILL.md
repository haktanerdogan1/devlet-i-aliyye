---
name: youtube-yukleme
description: "Onaylanmış bir Short'u YouTube'a yükleme: yükleme paketi alanları, yayın zamanı seçimi, YouTube Data API v3 ile yükleme (OAuth, kanal başına yetki, kota, doğrulanmamış uygulama kısıtı), elle yükleme yedeği ve yayın sonrası kayıt. Yayıncı ajan hazir aşamasında kullanır."
---

# YouTube'a yükleme

**Yalnız `stage == "hazir"` olan işler yüklenir.** `onay` aşamasındaki ya da sahibinin onaylamadığı hiçbir şey yüklenmez.

## 1. Yükleme paketi (her durumda hazırlanır, `review` alanına yazılır)
```
Kanal: <channels.name>
Dosya: <assets içindeki son video>
Başlık: …            (≤ 100 karakter; tercihen ≤ 60)
Açıklama: …
Etiketler: …
Kategori: <örn. Eğitim / Eğlence>
Dil: <kanal dili>
Çocuklara özel: Hayır
Değiştirilmiş/yapay içerik: EVET|HAYIR — gerekçe
Görünürlük: Planlı — <publishAt, kanal saat dilimi>
Sabit yorum: …
```
Yayın zamanı: veri yokken kanal kitlesinin akşam saatleri (TR kitlesi için 18:00–21:00). Aynı kanala günde
1'den fazla Short koyma (komut aksini söylemiyorsa). `publishAt` ISO biçimde `content` belgesine yazılır.

## 2. API ile yükleme (kurulduysa)
Kurulum sahibinin işidir: `docs/SOSYAL_YAYIN_KURULUMU.md`. Kurulu sayılması için oturumda
`googleapis.com` erişimi ve her kanal için yetki bulunmalı. Yoksa 3. adıma geç; anahtar isteme, uydurma.
- Uç nokta: `POST https://www.googleapis.com/upload/youtube/v3/videos?part=snippet,status` (devam ettirilebilir yükleme).
- `snippet`: `title, description, tags, categoryId, defaultLanguage`.
- `status`: `privacyStatus: "private"` + `publishAt` (planlı yayın için özel olmalı),
  `selfDeclaredMadeForKids: false`, `containsSyntheticMedia: true|false`.
- Sınırlar (doğrulanması gereken güncel değerler): yükleme kota maliyeti yüksektir (varsayılan günlük kotayla
  günde yalnız birkaç yükleme); Google denetiminden geçmemiş API projelerinden yüklenen videolar
  **gizli olarak kilitlenir**. Bu durumda video yüklenir ama sahibi Studio'dan herkese açık yapmalıdır;
  bunu `log`'a açıkça yaz.
- Başarılıysa `videoUrl: "https://www.youtube.com/shorts/<id>"`, `stage: "yayinda"`, `owner: "stratejist"`.
- Sabit yorum API ile eklenebilir (`commentThreads.insert`) ama sabitleme Studio'dan yapılır; bunu sahibine not et.

## 3. Elle yükleme (API yoksa)
- `review` alanına paketi yaz, `log`'a: "<başlık> elle yüklenmeyi bekliyor: YouTube uygulaması → + → Short yükle →
  paketteki alanları kopyala → 'Değiştirilmiş içerik' sorusunu pakette yazdığı gibi yanıtla → planla."
- Sahibi panelden `videoUrl` verince ya da komutla bildirince `stage: "yayinda"` yap.

## 4. Yayın sonrası
- 48 saat ve 7 gün sonra stratejist performans okur; sayılar `stats` alanına
  `{tarih, izlenme, izlenmeOrani, ortIzlenmeYuzdesi, abone, paylasim}` olarak yazılır.
- Yorumlara yanıt taslakları `pinned` altında "Yanıt taslakları" başlığıyla yazılır; gönderilmez.
