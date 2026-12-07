# OSINT Framework, God's Eye View ve OSIRIS İncelemesi

## 1. OSINT ve OSINT Framework
Açık kaynak istihbaratı (OSINT); kamuya açık verilerin (haritalar, uydu/uçuş/hava durumu kayıtları, haberler, açık kameralar vb.) belirli bir araştırma sorusuna yanıt üretmek amacıyla toplanması, doğrulanması, bağlamlandırılması ve sunulması sürecidir.

**OSINT Framework** (`https://osintframework.com/`), araştırma alanlarına göre sınıflandırılmış araç ve kaynaklara yönlendiren bir rehberdir. Tek başına veri toplayan bütünleşik bir sistem değildir; her aracın veri doğruluğu, erişim koşulları ve güvenilirliği ayrıca değerlendirilmelidir.

## 2. God's Eye View (`localhost:4173`)
- **Kaynak:** https://github.com/bilawalsidhu/gods-eye-view
- **Gözlemler:** Windows 11 üzerinde yerel geliştirme sunucusuyla `http://localhost:4173/` adresinde açılmıştır. İnceleme sırasında `Satellites` ve `Live Flights` katmanlarında kayıtlar görüntülenmiş; `Street Traffic`, `Cameras` ve `Recent Imagery` katmanları incelenmiştir.
- **Sınırlılıklar ve Notlar:** Bazı katmanlarda gecikmiş (`STALE`), yedek/simüle (`FALLBACK`) veya yüklenmekte olan (`LOADING`) durumlar gözlemlenmiş; bazı katmanlar veri göstermemiştir. Bunun nedeni API anahtarı, veri sağlayıcısı, bağlantı veya bölgesel kapsama olabilir.

## 3. OSIRIS (`localhost:3000`)
- **Kaynak:** https://github.com/simplifaisoul/osiris
- **Gözlemler:** Windows 11 üzerinde `http://localhost:3000/` adresinde çalıştırılmıştır. İnceleme sırasında `Weather`, `Aviation`, `Space Tracking`, `Natural Hazards`, `Maritime`, `Surveillance` ve `Threats` bölümleri gözlemlenmiştir.
- **Sınırlılıklar ve Notlar:** Test sırasında `Ground Transit` adlı bölüm arayüzde bulunamamıştır. Arayüzdeki veriler ilk inceleme ve durumsal farkındalık için faydalı olsa da kaynak ve zaman damgası doğrulanmadan kesin kanıt sayılmamalıdır.

## 4. Karşılaştırma Özeti
- **God's Eye View**, 3B küre ve harita üzerinde mekânsal ve hareket katmanlarının görsel keşfine odaklanır.
- **OSIRIS**, farklı istihbarat ve izleme alanlarını tek bir gösterge panelinde bir araya getirmeyi hedefler.
- Her iki araçta da arayüzde görülen işaretler tek başına doğruluk veya gerçek zamanlılık garantisi vermez.
