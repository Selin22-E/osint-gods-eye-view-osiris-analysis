# OSINT Araçları İncelemesi: God's Eye View, OSIRIS ve Yapay Zeka Ajanları Perspektifi

Bu depo; **OSINT Framework** ön bilgilendirmesi ışığında **God's Eye View** (`localhost:4173`) ve **OSIRIS** (`localhost:3000`) açık kaynak istihbarat/görselleştirme projelerinin Windows 11 ortamında yerel olarak incelenmesini, karşılaştırılmasını, **OpenAlex**, **ProQuest** ve **YÖK Ulusal Tez Merkezi** odaklamalı akademik çerçeveyi ve **yapay zeka ajanları ile insan uzmanlığı / örgütsel zeka** tartışmasını bir araya getirir.

> **Kapsam ve Doğruluk Notu:** İnceleme, uygulamalı arayüz gözlemi ve doküman taramasına dayanır. Bir katmanın veya panelin arayüzde görünmesi, verinin kesin, gerçek zamanlı veya operasyonel kararlar için tek başına yeterli olduğu anlamına gelmez.

---

## İncelenen Temel Kaynaklar ve Araçlar

- **OSINT Framework:** https://osintframework.com/
- **God's Eye View (`bilawalsidhu/gods-eye-view`):** https://github.com/bilawalsidhu/gods-eye-view
- **OSIRIS (`simplifaisoul/osiris`):** https://github.com/simplifaisoul/osiris
- **Akademik Veritabanları (2021-2025 / Son 5 Yıl Odaklı):**
  - **OpenAlex:** https://openalex.org/
  - **ProQuest:** https://www.proquest.com/
  - **YÖK Ulusal Tez Merkezi:** https://tez.yok.gov.tr/UlusalTezMerkezi/

---

## Öne Çıkan Karşılaştırma ve Gözlemler

| Ölçüt | God's Eye View | OSIRIS |
| :--- | :--- | :--- |
| **Yerel Adres** | `http://localhost:4173/` | `http://localhost:3000/` |
| **Yaklaşım** | 3B küre ve harita üzerinde açık veri katmanları | Çoklu istihbarat alanlarını birleştiren gösterge paneli |
| **İncelenen Katmanlar / Bölümler** | Satellites, Live Flights, Street Traffic, Cameras, Recent Imagery | Weather, Aviation, Space Tracking, Natural Hazards, Maritime, Surveillance, Threats |
| **Gözlemlenen Sınırlılıklar** | Bazı katmanlar veri göstermedi veya `STALE` / `FALLBACK` / `LOADING` durumları gözlendi | `Ground Transit` arayüzde bulunamadı; dış veri kaynakları/API bağımlılıkları mevcut |

---

## Depo İçeriği

- `README.md` — Proje özeti, kaynak bağlantıları ve karşılaştırma tablosu.
- `docs/arac-incelemeleri-ve-karsilastirma.md` — OSINT Framework, God's Eye View ve OSIRIS uygulama gözlemleri ve karşılaştırması.
- `docs/literatur-ve-ai-ajanlari-perspektifi.md` — OpenAlex/ProQuest/YÖK Tez çerçevesi, literatür notları, yapay zeka ajanları vs. insan uzmanlığı ve örgütsel zeka değerlendirmesi.
- `references/kaynakca.md` — Kullanılan tüm araç, veritabanı ve akademik yayın kaynakları.

---

## Temel Çıkarım

Görsel OSINT panoları ve yapay zeka ajanları veri tarama ve özetleme hızını artırırken; kaynak doğrulama, zaman damgası kontrolü, mahremiyet/etik sınırları ve insan gözetimi güvenilir karar alma için vazgeçilmez olmaya devam etmektedir.
