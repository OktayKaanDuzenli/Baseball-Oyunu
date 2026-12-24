# Tam Sayım

Atıcı ve vurucu düellosuna odaklı üç boyutlu beyzbol oyunu. Atıcıyken atış türünü ve yerini seçip bırakma anını tutturursun, vurucuyken topu okuyup sopayı yerleştirirsin. Altı uydurma takım, her birinin kendi statı, sezon, home run yarışı, kısa görevler ve ağır çekim tekrar var.

Şu anki sürüm: **3.7.3**

## Bu sayfada ne var
- `oyun-3.7.3.html`: oyunun tamamı. İndirip çift tıklarsan tarayıcıda açılır, internet istemez.
- `surum.json`: Windows uygulamasının baktığı sürüm bilgisi.
- `LISANSLAR.txt`: oyunda kullanılan parçaların kaynakları ve lisans metinleri.

Oyunun kaynak kodu burada yok.

## Windows uygulaması
Uygulamanın zip'i bu repoda durmuyor. Oyunu denemek için yukarıdaki html dosyası yeter.

Uygulama açıldığında bu sayfadaki sürüme bakar. Yenisi varsa yalnızca 22 MB'lık oyun dosyasını indirir, dosyanın doğru indiğini denetler ve bir sonraki açılışta ya da menüde "Şimdi geç" deyince onu açar. Kayıtlar kalır. Yeni sürüm bilgisayarda açılmazsa uygulama kendiliğinden öncekine döner. Yeni zip yalnızca uygulamanın kendisi değişirse gerekir, o zaman oyun bunu söyler.

## Yenilikler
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

**3.7.1**
- Oyuncuların yüzleri baştan yapıldı: her takımda on iki ayrı yüz var, artık kimse kimsenin ikizi değil.
- Saç, kaş, sakal ve kirpikler tek tek kıldan. Bıyıklı, sakallı, kirli sakallı ve tıraşlı oyuncular var.
- Gözler canlandı: iris ve ıslak parıltı var, oyuncular topa bakıyor ve göz kırpıyor.
- Deri artık plastik gibi parlamıyor. Boyun inceldi, formanın altına takım renginde tişört geldi.
- Yüzdeki ve şapkadaki sert gölge kenarları temizlendi. Oyuncu kartlarındaki portreler de yeni yüzlerle.

**3.7.0**
- Arayüz baştan yapıldı: stadın elle çevrilen skor tabelası gibi. Menülerde ok tuşları ve Enter da çalışıyor.
- Oyuncu kartlarında ve home run anında oyuncunun kendi yüzü var. Altı takımın arması yeniden çizildi.
- Grafikler yenilendi: maç gün batımında başlıyor, güneş batınca projektörler yanıyor. İstersen Ayarlar'da Görünüm bölümünden eskisine dönersin.
- Gündüz ve yağmurlu gece maçları geldi. Ayarlar'da Maç havası bölümünden seçilir, Karışık'ta her maç değişir.
- Maç sonunda bütün vuruşların sahanın üstünde duruyor, maçın oyuncusu seçiliyor.
- Ön sıralarda topu izleyen, coşunca ayağa kalkan üç boyutlu seyirciler var. Duvara çarpan topun ve kaleye kayan koşucunun sesi duyuluyor.

## Kaynaklar
Oyunda three.js, Saira ve Barlow yazı tipleri, Microsoft Rocketbox insan modelleri, Adobe Mixamo ve Carnegie Mellon Üniversitesi hareketleri, lamont-media'nın taradığı beyzbol eldiveni, Poly Haven dokuları ve manzaraları ile Freesound kayıtları kullanıldı. Hangisinin hangi izinle kullanıldığı `LISANSLAR.txt` içinde yazıyor. Bu adlar yalnızca kaynak göstermek için geçiyor, sahiplerinin bu oyunla bir ilgisi yok. Takımlar, oyuncular, armalar ve duvardaki reklamlar uydurmadır.
