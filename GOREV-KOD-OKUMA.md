# KOD OKUMA DOSYASI
## Sepetim — JavaScript hata ayıklama çalışması

Bu dosyayı kodları düzeltmeden önce doldur. Cevapları doğrudan bu Markdown dosyasına yazabilirsin. Amacımız kodu ezberlemek değil, okuyup ne yaptığını anlayabilmek.

### 1. Genel kod akışı

1. `products` dizisinin görevi ne? İçindeki her ürün hangi bilgilere sahip?
   - products bir array ve içinde objectler var. Her object'in içinde id, isim, fiyat ve emoji bilgisi var. Toplam 3 ürün var.

2. `cart` değişkeni başlangıçta neden boş bir dizi?
   - cart sepetin kendisi. Sayfa ilk açıldığında boş başlıyor, çünkü kullanıcı ürünleri sepete ekledikçe dolacak.

3. `TAX_RATE`, `DISCOUNT_LIMIT` ve `DISCOUNT_RATE` neden `const` ile tanımlanmış olabilir?
   - Bu değerler program çalışırken hiç değişmiyor (KDV oranı, indirim sınırı ve oranı sabit), bu yüzden `const` ile tanımlanmışlar.

4. `querySelector()` ne yapar? Örneğin `subtotalElement` hangi HTML elemanını seçiyor?
   - querySelector, CSS seçicileriyle (id, class, data özelliği) sayfadaki ilk eşleşen HTML elemanını seçer. `subtotalElement`, `id="subtotal"` olan elemanı, yani sipariş özetindeki ara toplam alanını seçiyor.
   - Koddaki elemanların hepsi id ile seçilmiş, bu yüzden getElementById ile de seçilebilirdi.

5. `renderCart()` fonksiyonu uygulamada hangi işleri yapıyor?
   - renderCart() sepete eklenen ürünlerle ilgili çalışma yapar. Yani sepete her ürün eklendiğinde ya da ürün çıkartıldığında, kısacası sepetle ilgili yapılan her işlemde ekranın güncellenme işlemini yapar. Sırf bu yüzden de projede birçok yerde çağrıldığını görmüş oluruz.

### 2. Fonksiyonları anlama

6. `formatPrice()` fonksiyonuna `289` gönderilirse ne yapmasını bekleriz?
   - 289 sayısını Türk Lirası formatına çevirir ve ₺289,00 şeklinde, TL işaretiyle gösterir.

7. `showToast()` fonksiyonu hangi iki işlemi gerçekleştiriyor?
   - Mesajı ekranda gösteriyor, setTimeout ile belli bir süre sonra show class'ını kaldırıp mesajı gizliyor.

8. `addToCart()` içinde ürün önce nereden bulunuyor, daha sonra sepet içinde olup olmadığı nasıl kontrol ediliyor?
   - İlk find ürünü products dizisinde arıyor. İkinci find ise aynı ürünün cart içinde olup olmadığına bakıyor. Varsa adedi artıyor, yoksa sepete adet 1 olarak ekleniyor.

9. `changeQuantity()` fonksiyonuna `-1` gönderilirse ne olması gerekiyor?
   - Ürünün adedi bir azalmalı. Adet 0 veya altına düşerse ürün sepetten kaldırılmalı.

10. `removeFromCart()` neden `filter()` kullanıyor?
    - filter, id'si silinecek ürünün id'sine eşit olmayan ürünleri tutuyor. Böylece sadece o ürün sepetten çıkarılmış oluyor.

11. `calculateTotals()` hangi dört değeri hesaplayıp geri döndürüyor?
    - Önce ürün adedi ile fiyatı çarparak ara toplamı (`subtotal`) hesaplar. Ara toplam 1.000 TL ve üzerindeyse %10 indirimi (`discount`) uygular. İndirimli tutar üzerinden %20 KDV'yi (`tax`) hesaplar. En son indirimli tutar ile KDV'yi toplayarak genel toplamı (`grandTotal`) bulur ve bu dört değeri geri döndürür.

12. `renderCart()` içinde `map()` neden kullanılmış?
    - map, sepetteki her ürün için ekranda ayrı bir satır oluşturur. Sepette kaç farklı ürün varsa o kadar satır çizilir. join("") ile de bu satırlar birleştirilip sepete yazılır.

### 3. Hata avı

Aşağıdaki bölümlerde sorun olabilecek satırları bul. Her biri için şu üç şeyi yaz:

- Sorunlu satır veya bölüm hangisi?
- Neden hatalı?
- Nasıl düzelttin?

| No | İncelenecek bölüm | Bulduğun sorun / açıklaman |
|---|---|---|
| 1 | Ürün ekleme butonlarının event listener bölümü | 136. satır: Butonlarda `data-add` var ama kod `dataset.id` okuyordu, bu yüzden `undefined` geliyor ve "Ürün bulunamadı" çıkıyordu. `dataset.add` yaptım. |
| 2 | `products.find()` kullanılan bölüm | 38. satır: Tek `=` ile atama yapılıyordu, bu yüzden hep ilk ürün (Seramik Kupa) ekleniyor ve id'si bozuluyordu. `===` ile karşılaştırma yaptım. |
| 3 | Sepetteki ürünün adetini artıran bölüm | 48. satır: `+ "1"` string olduğu için adet 2 yerine "11" oluyordu. `+ 1` yaptım. |
| 4 | `calculateTotals()` içindeki `reduce()` işlemi | 80. satır: Başlangıç değeri `"0"` string olduğu için toplamlar yan yana yazılıyordu ("0578349"). `0` yaptım. Ayrıca 5. satırda kupanın fiyatı `"289"` string'di, `289` yaptım. |
| 5 | Toplam ürün adedini hesaplayan bölüm | 98. satır: Üst menüde `cart.length` (ürün çeşidi) gösteriliyordu. 3 kupa ekleyince üst menü 1, sepet başlığı 3 diyordu. `totalQuantity` yaptım. |
| 6 | KDV hesaplama satırı | 11. satır: `TAX_RATE = 20` olduğu için KDV tutarın 20 katı çıkıyordu. `0.20` yaptım. |
| 7 | Sepet boş mu kontrolü | 153. satır: `cart.length = 0` atama olduğu için hem sepeti boşaltıyor hem de if hiç çalışmıyordu, boş sepetle sipariş oluşuyordu. `===` yaptım. |

Ek olarak 83. satırda `>` vardı, tam 1000 TL'lik sepet indirim almıyordu. İş kuralı "1000 ve üzeri" olduğu için `>=` yaptım.

### 4. Veri türleri

13. `products` dizisinde fiyatlardan biri neden diğerlerinden farklı davranabilir?
    - Seramik Kupa'nın fiyatı tırnak içinde, yani string. Toplamaya girince sayı gibi değil yazı gibi birleşiyor.

14. `"289" + 1` işleminin sonucu ne olur? Peki `289 + 1`?
    - `"289" + 1` → `"2891"` (string birleştirme). `289 + 1` → `290`.

15. `typeof` operatörünü kullanarak ürün fiyatlarının türlerini nasıl kontrol edersin?
    - `console.log(typeof products[0].price)` → düzeltmeden önce `"string"`, sonra `"number"`.

16. `quantity` değerinin sayı olarak kalması neden önemli?
    - String olursa adet artırınca "11" gibi saçma değerler oluyor, azaltınca da hesaplar bozuluyor.

### 5. Kendi testlerin

Aşağıdaki işlemleri uygulayıp gerçek sonucu yaz:

| İşlem | Uygulamanın verdiği sonuç | Beklenen sonuç |
|---|---|---|
| Kupa ekle | Ara toplam 289 TL | Ara toplam 289 TL |
| Kupa'yı tekrar ekle | Tek satır, adet 2, ara toplam 578 TL | Tek satır, adet 2, ara toplam 578 TL |
| Adedi azalt | Son üründe boş sepet mesajı geldi | Boş sepet mesajı |
| Ürünü sil | Sadece seçilen ürün silindi | Sadece seçilen ürün silinir |
| 1.000 TL üzeri sepet oluştur | 1.067 TL, indirim 106,70 TL, KDV 192,06 TL, genel toplam 1.152,36 TL | Aynı |
| Boş sepetle siparişi tamamla | "Önce sepetine ürün eklemelisin." uyarısı | Uyarı gösterilir, sipariş oluşturulmaz |

### 6. Kısa değerlendirme

17. En çok zorlandığın hata hangisiydi? Neden?
    - En çok zorlandığım hata, HTML'deki butonlarda `data-add` olmasına rağmen JavaScript'in `dataset.id` okumaya çalışmasıydı. Kodu düzeltmek için `dataset.id`'yi `dataset.add` ile değiştirdim. Zorlandım çünkü hatayı bulmak için sadece JavaScript'e değil, HTML'e de bakmam gerekti.

18. Console ekranında gördüğün bir hata mesajını kendi cümlelerinle açıkla.
    - Projeyi ilk çalıştırdığım andan itibaren DevTools'taki Console hep açıktı ve hiçbir hata görmedim. Hataların hepsi sessiz mantık hatalarıydı: kod çalışıyordu ama yanlış sonuç veriyordu. Bu yüzden hataları Console'dan değil, uygulamayı test ederek ve kodu okuyarak buldum.

19. Bir sonraki benzer hatayı kendin bulabilmek için hangi adımları izlersin?
    - Önce projeyi kendi bilgisayarıma indirip hiçbir şeyi değiştirmeden çalıştırır ve test ederim, çalışmayan şeyleri not alırım. Console'u açık tutarım. Sonra JavaScript dosyasını baştan sona okuyup gözüme çarpan hataları not ederim. En son hataları birer birer düzeltip her düzeltmeden sonra tekrar test ederim.

20. Projeye kendi eklediğin bir özellik var mı? Varsa nasıl çalışıyor?
    - Hayır, ekleme fırsatım olmadı.

> Not: Bu dosyanın cevaplarını kendi cümlelerinle yaz. Sadece düzeltilmiş kodu teslim etmek, kodu anladığını göstermeye yetmez.