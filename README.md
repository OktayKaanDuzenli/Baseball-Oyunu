# Tam Sayım

Atıcı ve vurucu düellosuna odaklı üç boyutlu beyzbol oyunu. Atıcıyken atış türünü ve yerini seçip bırakma anını tutturursun, vurucuyken topu okuyup sopayı yerleştirirsin. Altı uydurma takım, her birinin kendi statı, sezon, home run yarışı, kısa görevler ve ağır çekim tekrar var.

Şu anki sürüm: **3.7.0**

## Bu sayfada ne var
- `oyun-3.7.0.html`: oyunun tamamı. İndirip çift tıklarsan tarayıcıda açılır, internet istemez.
- `surum.json`: Windows uygulamasının baktığı sürüm bilgisi.
- `LISANSLAR.txt`: oyunda kullanılan parçaların kaynakları ve lisans metinleri.

Oyunun kaynak kodu burada yok.

## Windows uygulaması
Uygulamanın zip'i bu repoda durmuyor. Oyunu denemek için yukarıdaki html dosyası yeter.

Uygulama açıldığında bu sayfadaki sürüme bakar. Yenisi varsa yalnızca 19 MB'lık oyun dosyasını indirir, dosyanın doğru indiğini denetler ve bir sonraki açılışta ya da menüde "Şimdi geç" deyince onu açar. Kayıtlar kalır. Yeni sürüm bilgisayarda açılmazsa uygulama kendiliğinden öncekine döner. Yeni zip yalnızca uygulamanın kendisi değişirse gerekir, o zaman oyun bunu söyler.

## Yenilikler
**3.7.0**
- Arayüz baştan yapıldı: stadın elle çevrilen skor tabelası gibi. Menülerde ok tuşları ve Enter da çalışıyor.
- Oyuncu kartlarında ve home run anında oyuncunun kendi yüzü var. Altı takımın arması yeniden çizildi.
- Grafikler yenilendi: maç gün batımında başlıyor, güneş batınca projektörler yanıyor. İstersen Ayarlar'da Görünüm bölümünden eskisine dönersin.
- Gündüz ve yağmurlu gece maçları geldi. Ayarlar'da Maç havası bölümünden seçilir, Karışık'ta her maç değişir.
- Maç sonunda bütün vuruşların sahanın üstünde duruyor, maçın oyuncusu seçiliyor.
- Ön sıralarda topu izleyen, coşunca ayağa kalkan üç boyutlu seyirciler var. Duvara çarpan topun ve kaleye kayan koşucunun sesi duyuluyor.

**3.6.1**
- Eldivenler baştan yapıldı: saha eldiveni gerçek bir eldivenin taramasından, tutucununki ve birinci kaleninki kendi modelimiz. Top artık cebin içinde duruyor.
- Metal sopa geldi. Menüde ve Ayarlar'da Sopan bölümünden seçilir. Gücü tahta sopayla aynı, görünümü ve sesi farklı.
- Metal sopanın çınlaması gerçek bir maçın kaydından.
- Bütün ses efektleri gerçek kayıt oldu: savurma, topun toprağa düşmesi, org, kalp atışı, havai fişek ve düğmeler de.
- Sesler artık patlamıyor. Hafif vuruşla sert vuruş, yavaş topla hızlı top birbirinden ayrılıyor.
- Yankı gerçek bir açık hava kaydından geliyor, vuruşların arkasındaki hışırtı gitti.

**3.6.0**
- Altı takımın altı ayrı statı var: liman, kayalık bozkır, ışıklı köprülü koy, karlı dağ, gökdelenli şehir ve çamlı yayla. Maç ev sahibinin statında oynanır.
- Yeni oyun türü, home run yarışı: üç tur, üç stat, üç rakip. Turda on savuruş var, sonuncusu altın top ve iki sayılır. Menüde Yarış sekmesinde.
- Statın dışına giden home run'da kamera topun peşinden uçar. Limanda ve Yakamoz koyunda top suya düşer.
- Atıcın strikeout yaptıkça tribün korkuluğa K kartı asar. Ters K, vurucu son topa bakakaldı demek.
- Tribün, hakem ve statların sesi artık gerçek kayıt: uğultu, coşku, alkış, denizde dalga ve martı, yaylada cırcır böceği.
- Vuruş anında vurucunun bileklerinin kırık durması düzeldi.

**3.5.4**
- Tam vaktinde ve topun ortasına yakın vurduğunda top artık çok daha sert gidiyor: çizgi vuruş, uzun vuruş ve home run çoğaldı. Azıcık altına vurunca top kolay havai top olmuyor.
- Sert vuruşta top bütün hızıyla fırlıyor, sağdaki kartta topun kaç km/s ile çıktığı yazıyor.
- Vurucular sopayı artık gerçek bir vurucu gibi tutuyor: sap iki avucun içinden geçiyor, parmaklar sarıyor, bilekler sopayla dönüyor, öndeki dirsek vuruş anında doğal duruyor.
- Sopayı bırakan ya da tek elle taşıyan vurucunun boş eli gevşiyor.

## Kaynaklar
Oyunda three.js, Saira ve Barlow yazı tipleri, Microsoft Rocketbox insan modelleri, Adobe Mixamo ve Carnegie Mellon Üniversitesi hareketleri, lamont-media'nın taradığı beyzbol eldiveni, Poly Haven dokuları ve manzaraları ile Freesound kayıtları kullanıldı. Hangisinin hangi izinle kullanıldığı `LISANSLAR.txt` içinde yazıyor. Bu adlar yalnızca kaynak göstermek için geçiyor, sahiplerinin bu oyunla bir ilgisi yok. Takımlar, oyuncular, armalar ve duvardaki reklamlar uydurmadır.
