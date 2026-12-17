# Karşılaştırma ve doğrulama

## A. İlk prompt ve iyileştirilmiş prompt (Prompt 1, Claude, 17.12.2026)
Ham çıktılar: [ilk](ciktilar/ham-cevaplar/p1-ilk-claude.md), [iyileştirilmiş](ciktilar/calisma-plani.md)

| Ölçüt | İlk prompt | İyileştirilmiş prompt |
|---|---|---|
| Süre varsayımı | 4 hafta (kendisi uydurdu) | 14 gün (istenen) |
| Günlük süre | 70 dk'lık genel düzen | Her gün 90 dk, görev bazında bölünmüş |
| Ayrıntı | Haftalık 4 satır | Günlük 14 satır |
| Başarı ölçütü | Haftalık, genel | Her gün için ayrı, çoğu ölçülebilir |
| Deneme sınavı | Son haftada 2 deneme, günü belirsiz | 7. ve 14. gün, geçme barajıyla |
| Kapsam | İstenmeyen konular da var (indeks, view, SQL injection) | Verilen konu listesine bağlı kaldı |
| Kaynak | 4 site linki | Yalnızca DB Browser for SQLite |

**Sonuç:** İlk cevap fena değil ama süreyi ve kapsamı tahmin etmek zorunda kaldı. İkinci cevap doğrudan uygulanabilir.

## B. Aynı prompt, iki farklı araç
Prompt: promptlar.md içindeki **1 numaralı iyileştirilmiş prompt**

> **DOLDURULACAK:** Prompt ChatGPT veya Gemini'de çalıştırılıp cevap aşağıya yapıştırılacak, tablonun sağ sütunu gerçek cevaba göre doldurulacak.

### İkinci aracın cevabı
(buraya yapıştır)

| Ölçüt | Claude | İkinci araç: ____ |
|---|---|---|
| 14 günün tamamı var mı? | Evet | |
| İstenen 5 sütun var mı? | Evet | |
| Günlük toplam 90 dk mı? | Evet | |
| 7. ve 14. gün deneme mi? | Evet | |
| 500 kelime sınırına uydu mu? | Evet | |
| Kaynak uydurdu mu? | Hayır (tek link: sqlitebrowser.org) | |
| Türkçe anlatım | Akıcı, yer yer fazla kısa ("30/50/10") | |

## C. Doğruluk kontrolü
Yapay zekânın ürettiği 5 SQL sorusunun çözümleri ve **iddia ettiği sonuç satırları**, SQLite'ta gerçekten çalıştırılarak karşılaştırıldı ([dogrula.py](ciktilar/dogrula.py), [sonuç](ciktilar/dogrulama-sonucu.txt)).

| Soru | Konu | YZ'nin iddiası | Çalıştırma sonucu |
|---|---|---|---|
| 1 | WHERE | 4 satır | Birebir aynı |
| 2 | INNER JOIN | 3 satır (Ali: NULL) | Birebir aynı |
| 3 | LEFT JOIN | 6 satır (Can: 0) | Birebir aynı |
| 4 | GROUP BY + HAVING | Python, 81.67 | Birebir aynı |
| 5 | Alt sorgu | 3 satır | Birebir aynı |

**Dikkat çeken nokta:** 4. soruda Veritabanı ortalamasını insan gözüyle (90+60+NULL)/3 = 50 sanmak kolaydır. AVG, NULL'ları saymadığı için doğru değer 75'tir.
