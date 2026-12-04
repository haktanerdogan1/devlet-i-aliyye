# Sosyal medya ekibi — YouTube'a otomatik yükleme kurulumu

Bu adımları yapmasanız da ekip çalışır: video paketini hazırlar, siz YouTube uygulamasından elle yüklersiniz.
Ajanların kendisinin yüklemesi için aşağıdakiler gerekir. Hepsi sizin Google hesabınızla yapılır; ajan
şifre ya da anahtar görmez.

## 1. Google Cloud projesi
1. https://console.cloud.google.com → yeni proje (örn. "shorts-yayin").
2. "APIs & Services → Library" → **YouTube Data API v3** → Enable.
3. "OAuth consent screen": User type **External**, uygulama adı, e-posta. Scope olarak
   `https://www.googleapis.com/auth/youtube.upload` ve `https://www.googleapis.com/auth/youtube.force-ssl` ekleyin.
4. Kanallarınızın bağlı olduğu Google hesaplarını "Test users" listesine ekleyin.

## 2. Bilinmesi gereken sınırlar
- **Doğrulanmamış uygulama:** Google'ın denetiminden geçmemiş projelerden API ile yüklenen videolar
  gizli (private) olarak kilitlenir. Ya her videoyu Studio'dan siz herkese açık yaparsınız, ya da projeyi
  YouTube API denetimine (audit) gönderirsiniz (form: YouTube API Services Audit and Quota Extension).
- **Test modunda yenileme anahtarı 7 gün geçerli:** onay ekranı "Testing" durumundayken verilen yetki
  haftada bir yenilenmeli. Kalıcı çözüm: uygulamayı "In production" yapmak (Google doğrulaması isteyebilir).
- **Kota:** varsayılan günlük kota 10.000 birim; bir yükleme bunun büyük kısmını harcar (yaklaşık 1.600 birim,
  güncel değeri konsoldan kontrol edin). 5 kanal × günde 1 Short için kota artışı istemeniz gerekebilir.

## 3. Kanal yetkileri
Her kanal ayrı yetki ister (marka hesapları dahil). Bunun en güvenli yolu, kendi bilgisayarınızda bir kez
OAuth akışını çalıştırıp çıkan yenileme anahtarını (refresh token) **ortam gizli bilgisi** olarak bu bulut
ortamına kaydetmektir. Ajan bu adımı kendisi yapamaz; istendiğinde size güvenli bir form açar.

## 4. Bulut ortamı
- Ağ izni: `www.googleapis.com` ve `oauth2.googleapis.com`.
- Gizli bilgiler: her kanal için yenileme anahtarı ve OAuth istemci bilgisi. Bunları sohbete yapıştırmayın;
  ortam ayarlarından ya da ajanın açtığı güvenli formdan girin.

Hazır olduğunuzda panelden yayıncıya "otomatik yüklemeyi kur" komutu verin; kalan adımları birlikte bitiririz.
