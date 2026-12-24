# Tam Sayım

Atıcı ve vurucu düellosuna odaklı üç boyutlu beyzbol oyunu. Atıcıyken atış türünü ve yerini seçip bırakma anını tutturursun, vurucuyken topu okuyup sopayı yerleştirirsin. Altı uydurma takım, her birinin kendi statı, sezon, home run yarışı, kısa görevler ve ağır çekim tekrar var.

Şu anki sürüm: **3.8.0**

## Bu sayfada ne var
- `oyun-3.8.0.html`: oyunun tamamı. İndirip çift tıklarsan tarayıcıda açılır, internet istemez.
- `surum.json`: Windows uygulamasının baktığı sürüm bilgisi.
- `LISANSLAR.txt`: oyunda kullanılan parçaların kaynakları ve lisans metinleri.

Oyunun kaynak kodu burada yok.

## Windows uygulaması
Uygulamanın zip'i bu repoda durmuyor. Oyunu denemek için yukarıdaki html dosyası yeter.

Uygulama açıldığında bu sayfadaki sürüme bakar. Yenisi varsa yalnızca 22 MB'lık oyun dosyasını indirir, dosyanın doğru indiğini denetler ve bir sonraki açılışta ya da menüde "Şimdi geç" deyince onu açar. Kayıtlar kalır. Yeni sürüm bilgisayarda açılmazsa uygulama kendiliğinden öncekine döner. Yeni zip yalnızca uygulamanın kendisi değişirse gerekir, o zaman oyun bunu söyler.

## Yenilikler
**3.8.0**
- Beş yeni atış: iki dikişli, süpüren, mermi, düşen ve ters top. Toplam 13 tür var, hepsi kendine göre dönüyor ve kırılıyor.
- Topun nereye gideceğini zamanlaman, sopanın neresiyle vurduğun ve atışın falsosu birlikte belirliyor. Kayan topa vurunca top da yana kıvrılıyor.
- Vurulan top nadiren dümdüz gidiyor: az ya da çok kıvrılıyor, yükselip asılı kalıyor, bazen birden kırılıyor.
- Yavaş topa kötü vurursan top güçsüz çıkıp yalpalıyor. Çiti aşan bazı topların home run sayılmaması da düzeldi.
- Statlara çelik iskeletli skor tabelası, saat, ışık kuleleri, basın katı, dolu yedek kulübeleri ve çitte metre yazıları geldi.
- Atışı sayı tuşlarıyla ya da fare tekerleğiyle seçebilirsin. Atış antrenmanında 13 türün hepsi elinde.

**3.7.4**
- Savunmacıların atışları hep aynı değil: bazen alçak geliyor, bazen bir kez sekip eldivene giriyor, bazen yüksek ya da yandan savruluyor.
- Karşılayan oyuncu topa göre tutuyor: alçak topta eğiliyor, sekeni yerden topluyor, yüksek topa uzanıyor. Oyunun sonucu değişmiyor.
- Çok erken ya da çok geç savuran vurucu arada bir sendeliyor: öne kaçıyor, geriye gidiyor, dizinin üstüne iniyor. Altı ayrı biçimi var, aynısı üst üste gelmiyor.
- Tam zamanında vurulan topta ağırlık sopaya geçiyor: ön bacak kilitleniyor, kalça topa dönüyor, arka topuk kalkıyor.
- Kutudan çıkan vurucu yürürken yerinde birden sıradaki vurucu belirmiyor, arada kısa bir geçiş var.

**3.7.3**
- Saha artık düz bir kağıt gibi durmuyor: çim topraktan yüksek ve kalın kenarlı, toprakta krampon izleri ve küçük çukurlar var. Top eskisi gibi sekiyor.
- Tutucunun arkasındaki çim atıcının yanındaki kadar ayrıntılı. Kamera topu izlerken dış sahanın çimi de dokusunu kaybetmiyor.
- Vuruştan sonra başa sarınca vurucu ilk kareden duruşunda, sopayı yamuk tutmuyor.
- Tişörtün kol ağzından bakınca içi boş görünmüyor.
- Metal sopanın sesi baştan yapıldı: tam vuruş tok ve uzun çınlıyor, kenardan vurunca ince ve kısa. Hepsi gerçek kayıt.
- Oyuncular bir anda yer değiştirmiyor: atış başlarken vurucu ve atıcı, top elden çıkarken hakem sıçrıyordu. Hareket eden oyuncunun kenarı da artık temiz.

**3.7.2**
- Atış yaparken strike bölgesi ekrandan kalkıyor, yalnız küçülen yuvarlak kalıyor. Nişan alırken bölge yine görünüyor.
- Tutucunun eldivenindeki kesik çizgili yuvarlak kalktı. Hedefi eldivenin kendisi gösteriyor.
- Eldivenler açıkken de çukur duruyor, parmakları içe kıvrık. Üçü de biraz küçüldü.
- Koşucular kalede keskin köşe dönmüyor: dışa açılıyor, çantaya basıyor ve yay çizerek dönüyor.
- Çim, çizgi ve tel gibi ince şeylerin kenarı titremiyor. Hafif, Orta ve Yüksek görüntüde geçerli.

## Kaynaklar
Oyunda three.js, Saira ve Barlow yazı tipleri, Microsoft Rocketbox insan modelleri, Adobe Mixamo ve Carnegie Mellon Üniversitesi hareketleri, lamont-media'nın taradığı beyzbol eldiveni, Poly Haven dokuları ve manzaraları ile Freesound kayıtları kullanıldı. Hangisinin hangi izinle kullanıldığı `LISANSLAR.txt` içinde yazıyor. Bu adlar yalnızca kaynak göstermek için geçiyor, sahiplerinin bu oyunla bir ilgisi yok. Takımlar, oyuncular, armalar ve duvardaki reklamlar uydurmadır.
