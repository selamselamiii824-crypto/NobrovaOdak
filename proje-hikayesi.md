## İlham

Dikkat, günümüzde en çok harcanan ama en az ölçülen kaynağımız. Telefon bildirimleri, sonsuz akışlar ve çoklu sekmeler bir yandan hayatı kolaylaştırıyor, diğer yandan bir işe odaklanma süremizi dakikalara indiriyor. Bu durumu tarif eden çok şey okuduk; ama kimse bize "senin dikkatin ne kadar dağınık, hangi bileşeni zayıf, ne yaparsan düzelir" diye somut bir cevap vermiyordu.

Sinirbilim literatüründe dikkat tek bir şey değil; sürekli dikkat, seçici dikkat ve tepki kontrolü ayrı ayrı incelenen süreçler. Biz de bu üç bileşeni tek bir çatı altında toplayan, ölçen ve sonucu doğrudan bir eylem planına çeviren bir araç yapmak istedik: **Nobrova**.

## Ne öğrendik

- **Ölçmek, hissetmekten farklı.** Kullanıcılar kendi dikkatlerini "dağınık" ya da "iyi" diye tarif ediyor; ama test sonucu çoğu zaman bu algıyla örtüşmüyor. Üç bileşeni ayrı ölçtüğümüzde, "dikkatim dağınık" diyen birinin aslında yalnızca tepki kontrolünde zorlandığını gördük.
- **Dikkat bir özellik değil, bir durum.** Uyku, ortam ve motivasyon puanı doğrudan değiştiriyor. Bu yüzden site hiçbir yerde "sen böylesin" demiyor; "şu anki performansın bu" diyor ve tekrar ölçmeyi öneriyor.
- **Şeffaflık güven demek.** Puanların nasıl hesaplandığını, hangi sınırların kullanıldığını ve hangi kaynaklara dayandığını açıkça yazdık. Kuralı görünmeyen bir skor, kullanıcının güvenmediği bir skordur.
- **Yapay zekâyı bağırmak yerine kuralla konuşmak.** Sistem dışarıdan hiçbir yapay zekâ servisi çağırmıyor; puanlar sabit, denetlenebilir kurallarla hesaplanıyor ve tüm hesaplama kullanıcının tarayıcısında kalıyor. Bu, jüride ve gerçek kullanımda savunulabilir olanı seçmemizi sağladı.

## Nasıl yaptık

**1. Ölçüm katmanı.** Üç ayrı görev tasarladık: harfler arasında nadir hedefi yakalama (sürekli dikkat), iki renkli kelimeden doğru olanı yazma (seçici dikkat) ve yeşilde dokunup kırmızıda durma (tepki kontrolü). Her görev kendi kuralını başlamadan önce ekranda gösteriyor; her biri tek başına da çalışıyor.

**2. Puanlama katmanı.** Sürekli dikkatte doğru dokunuş oranından yanlış alarm oranı düşülüyor; seçici dikkatte doğruluk oranı ortalama cevap süresiyle hafifçe ağırlıklandırılıyor; tepki kontrolünde hız puanı ile kırmızıda durma başarısı birleştiriliyor. Üçü tek bir 0–100 odak skoruna dönüşüyor ve üç seviyeye ayrılıyor: 0–39 dağınık, 40–69 dalgalı, 70–100 toplu.

**3. Eylem katmanı.** Sonuç ekranı yalnızca puan vermiyor: en güçlü ve en zayıf bileşeni söylüyor, altı antrenman yöntemini zayıf bileşene göre sıralıyor ve günlük plan aracı bu antrenmanı saatlere yerleştiriyor (Pomodoro, derin odak veya kısa blok; sabah, öğleden sonra veya akşam ritmi).

**4. Arayüz.** Tek dosyalık, harici kütüphane kullanmayan bir site yazdık. Karanlık/aydınlık mod, 14 ana dil seçici ve mobil uyumlu düzen var. Tasarımda gösterişten çok okunabilirlik ve ciddiyet öncelikli oldu.

**5. Uygulama tarafı.** Aynı mantığı Android (Java) tarafında da kurduk: ana ekran, bilişsel yük testi ve nöro plan ekranları. Böylece proje hem webde hem telefonda aynı kurallarla çalışıyor.

## Karşılaştığımız zorluklar

- **"Yapay zekâ" beklentisi ile şeffaflık arasındaki denge.** Jüri yapay zekâ görmek istiyor; biz ise puanın nereden geldiğini açıkça göstermek istedik. Çözüm: kural tabanlı, denetlenebilir bir sistem kurup bunu açıkça beyan etmek. Belirsiz bir "akıllı puan" yerine, kuralı yazılı olan bir puan.
- **Testlerin kısa ama güvenilir olması.** Süreyi kısaltmak doğruluğu düşürüyordu. Her testi 45–60 saniye aralığında tutup uyaran sayısını ve deneme sayısını buna göre ayarladık.
- **Ölçümün kendi kendini bozması.** İlk sürümde kelimeler görünmüyor, sayaç takılıyor ve puanlar sıfır çıkıyordu. Test motorunu her görevi ayrı bir nesne olarak yeniden yazıp tarayıcıda tek tek doğruladık.
- **Dil ve tema altyapısı.** Metinlerin bir kısmı çeviri sözlüğüne taşındığında ekranda ham anahtarlar göründü; Türkçe sözlüğü de ekleyip her iki dilde kontrol ederek düzelttik.

## Ne öğrendik (süreç olarak)

- Bir arayüzü "profesyonel" göstermek, süslemekten çok **ölçülü olmakla** ilgili: küçülen başlıklar, ince çizgiler, sakin renkler ve düzenli boşluk.
- Kullanıcıya güven veren şey iddia değil, **sınır çizmek**: "Bu bir tıbbi tanı değil" demek, sistemi zayıflatmıyor güçlendiriyor.
- Küçük bir ekip için en büyük risk, kapsamı büyütmek. Tek dosya, tek mantık, tek puanlama kuralı — üçü de sonunda bize zaman kazandırdı.
