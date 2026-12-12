# Video Çekim Rehberi — SHSU Bearkat Transfer Assistant

## Demo Soruları (chatbot'a yapıştır)

Soru 1:
Fırat'tan SHSU'ya kaç kredi transfer edebilirim?

Soru 2 (takip sorusu — conversation memory testi):
Peki GPA şartı ne kadar?


## Transcript — Paragraf Paragraf

**[Chrome — bearkat-transfer-assistant.onrender.com]**
Merhaba, ben Elif. Bu videoda SHSU Bearkat Transfer Assistant projesini ve bu projeyi geliştirirken öğrendiklerimi anlatacağım. Fırat Üniversitesi'nden SHSU'ya transfer olan öğrenciler kredi denkliği, vize, kayıt gibi konularda çok zorlanıyor — bilgiler dağınık ve çoğu İngilizce. Bir RAG chatbot geliştirdik — Türkçe ya da İngilizce soru soruyorsun, kaynağıyla birlikte cevap alıyorsun.

**[Chrome — arayüzde dil butonu ve citation linklerini yakından göster]**
İlk öğrendiğimiz şey: iyi bir model yetmez, arayüz de önemli. Dil değiştirme butonu, tıklanabilir kaynak referansları ve mobil uyumlu tasarım — bunları sıfırdan yazdık, hazır template kullanmadık.

**[Chrome — chatbot'a "Fırat'tan SHSU'ya kaç kredi transfer edebilirim?" yaz, cevabı göster]**
Şimdi bir örnek göstereyim. Türkçe soruyorum: "Fırat'tan SHSU'ya kaç kredi transfer edebilirim?" Sistem İngilizce dokümanlarda arama yapıyor ama Türkçe cevap veriyor, kaynağıyla birlikte.

**[Chrome — chatbot'a "Peki GPA şartı ne kadar?" yaz, cevabı göster]**
Takip sorusu soruyorum: "Peki GPA şartı ne kadar?" Sistem önceki konuşmayı hatırlıyor ve bağlamı anlayarak cevaplıyor.

**[VS Code — sidebar açık, önce docs/ klasörünü expanded göster, sonra rag/ klasörüne geç]**
Önce bilgi havuzunu oluşturduk. SHSU'nun web sitesinden, katalogdan ve resmi kaynaklardan 13 doküman topladık — kredi transferinden vize işlemlerine, burslardan kampüs hayatına kadar. Bunları RAG pipeline'ına verdik. Loader, chunker, embedder, store, retriever, generator — her biri ayrı modül. Bir parçayı değiştirdiğinde diğerleri bozulmuyor.

**[VS Code — rag/config.py, Ctrl+G → 50, satır 50-52]**
Önemli bir öğrenim de deployment esnekliğiydi. Başta sadece lokalde çalışıyordu — Microsoft Foundry Local ile tamamen cihaz üstü, internet yok, veri dışarı gitmiyor. Ama bunu başkalarıyla paylaşmak için bulut da lazımdı. Üç backend desteği ekledik: Foundry lokal, Ollama yedek, Gemini bulut. Environment variable ile geçiş yapılıyor, koda dokunmadan. Böylece hem lokalde hem Render'da canlı çalışıyor.

**[VS Code — server.py, Ctrl+G → 216, satır 212-218]**
Çok önemli bir ders: dokümanlar İngilizce ama öğrenciler Türkçe soruyor. Türkçe sorguyu doğrudan embedding'e verince benzerlik skorları düşük kalıyordu, doğru sonuç gelmiyordu. Çözüm: soruyu retrieval için İngilizce'ye çeviriyoruz ama modele orijinal Türkçe soruyu gönderiyoruz — cevap da Türkçe geliyor.

**[VS Code — rag/config.py, Ctrl+G → 26, satır 26-30]**
RAG'da en kritik öğrenim halüsinasyonla başa çıkmaktı. Alakasız sorulara sistem uydurma cevap veriyordu. Cosine similarity eşiği koyduk — ölçümlerimizde gerçek sorular 0.44-0.69 skor alırken alakasız sorular 0.35-0.43'te kalıyordu. 0.42 eşiğiyle altını kestik.

**[VS Code — rag/config.py, Ctrl+G → 39, satır 39-44]**
Tek soru-cevap yetmiyordu. "Peki GPA şartı ne kadar?" gibi takip soruları için sohbet geçmişi gerekti. Son altı mesajı prompt'a eklemeyi öğrendik — ama dikkat: geçmiş sadece cevap üretiminde kullanılıyor, retrieval hâlâ yalnızca güncel soruya bakıyor.

**[VS Code — server.py, Ctrl+G → 139, satır 139-153]**
Canlıya geçince öğrendik: hata türlerini ayırt etmek şart. Gemini API'nın 429 quota hatası ile gerçek sunucu hatası aynı 503'ü döndürüyordu. Bu fonksiyonu yazarak ikisini ayırdık — biri geçici ve retry ile çözülür, diğeri farklı müdahale gerektirir. IP bazlı rate limiting de ekledik, dakikada 15 istek sınırı.

**[VS Code — rag/config.py, Ctrl+G → 61, satır 61-65]**
Son öğrenim: benchmark'lar her şeyi söylemiyor. phi3.5 daha hızlıydı — 25-50 saniye — ama Türkçe'de gerçek bir kayıt sorusunu bile yanlış çevirdi. gemma3:12b daha yavaş ama Türkçe'de çok daha güvenilir. Kendi verilerinle kendi dilinde test etmeden model seçme.

**[VS Code — server.py, Ctrl+G → 290, satır 290-302]**
Bir de gözlemlenebilirlik öğrendik. Sorulan her soru ayrı bir veritabanına loglanıyor — hangi dilde soruldu, cevap verebildi mi, kaç kaynak buldu. Token korumalı bir admin endpoint'i ile bu logları görebiliyoruz. Böylece öğrencilerin en çok neyi sorduğunu, sistemin nerelerde yetersiz kaldığını takip edebiliyoruz.

**[Chrome — bearkat-transfer-assistant.onrender.com]**
Bu proje bana RAG pipeline tasarımından, çok dilli retrieval'a, halüsinasyon kontrolünden production hata yönetimine kadar çok şey öğretti. Proje hem lokalde tamamen offline hem de Render'da canlı çalışıyor. İzlediğiniz için teşekkürler.
