---
name: kanal-stratejisi
description: "Çok kanallı YouTube Shorts stratejisi: bir kanalın konusu, kitlesi ve tonundan içerik sütunları çıkarmak, haftalık fikir planı açmak, yayın sonrası sayıları okuyup sonraki haftayı ayarlamak. Stratejist ajan kanal kurarken, haftalık plan yaparken ya da performans okurken kullanır."
---

# Kanal stratejisi

Amaç: her kanalın tek bir vaadi olsun, her Short o vaadin bir örneği olsun. Shorts akışı her videoyu tek tek
değerlendirir; ama kanal sayfası ve abonelik kararı tutarlılıktan doğar.

## 1. Kanal kimliği (yeni kanal geldiğinde, bir kez)
`channels/<id>` belgesindeki `topic, audience, tone, lang, face, rules` alanlarından şunları çıkar ve `pillars`
alanına düz metin olarak yaz:
- **Vaat** (tek cümle): "Bu kanalı izleyen kişi her videoda ___ öğrenir/hisseder."
- **3–5 içerik sütunu**: her biri bir tekrar edilebilir format. Örnek biçim:
  `1) Az bilinen olay — "X yılında Y oldu ve kimse Z'yi bilmiyor" · 35–45 sn · anlatı + arşiv tarzı görsel`
- **Yasaklar**: kanal kuralları + politika riskleri (sağlık iddiası, siyaset, gerçek kişiler).
- **Seri fikri**: aynı kalıbı 10+ kez taşıyabilecek bir dizi adı (izleyici "devamı" için gelir).
- **Uzun video köprüsü**: bu niş için en mantıklı uzun video türü (yoksa "şimdilik yok").

## 2. Haftalık fikir planı
Her etkin kanal için `cadence` kadar fikir aç. Fikir ancak şu üç testi geçerse yazılır:
1. **Tek cümle testi**: vaat bir cümlede, somut bir merak ya da sonuç içeriyor.
2. **İlk kare testi**: ilk 1 saniyede ekranda ne göründüğü söylenebiliyor.
3. **Kanıt testi**: bilgi doğrulanabilir; doğrulanamıyorsa `[DOĞRULA: …]` notu ile yazılır.

Dağılım: haftanın fikirlerinin ~%60'ı en iyi giden sütundan, ~%30'u diğer sütunlardan, ~%10'u deneme.
(İlk iki hafta veri yokken sütunlar arasında eşit dağıt.) Aynı kanalda aynı kancayı üst üste kullanma.

`content` belgesi: `title` (çalışma başlığı), `hook` boş, `script` içine 3–5 satırlık fikir notu
(vaat, sütun, kaynak önerisi, ilk kare), `stage: "senaryo"`, `owner: "senarist"`.

## 3. Performans okuma (yayından 48 saat ve 7 gün sonra)
Okunacak sayılar (sahibi Studio'dan girer ya da API'den gelir, `stats` alanında):
- Görüntülenen / kaydırılan oranı (Studio'da "viewed vs swiped away"), ortalama izlenme yüzdesi,
  izlenme sayısı, abone kazancı, paylaşım.
- Teşhis: oran düşükse **ilk 3 saniye**; oran iyi ama izlenme yüzdesi düşükse **orta bölüm/vaat gecikmesi**;
  ikisi iyi ama yayılmıyorsa **konu ilgisi ya da paylaşılabilirlik**.
Sonuçları kanalın `pillars` notunun sonuna "Öğrenilenler (tarih)" başlığıyla 1–3 madde olarak ekle.
Rakam yoksa tahmin etme; sahibinden iste (`log`).

## Dürüstlük
Kanal büyümesi için kesin süre ya da sayı sözü verme. Eşik rakamları (örn. "%70 üstü iyi") genel gözlemdir,
kanala özel gerçek veri biriktikçe onunla değiştir.
