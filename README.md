# Tam Sayım

Atıcı ve vurucu düellosuna odaklı üç boyutlu gece beyzbolu. Atıcıyken atış türünü ve yerini seçip bırakma anını tutturursun, vurucuyken topu okuyup sopayı yerleştirirsin. Altı uydurma takım, her birinin kendi statı, sezon, home run yarışı, kısa görevler ve ağır çekim tekrar var.

Şu anki sürüm: **3.6.0**

## Bu sayfada ne var
- `oyun-3.6.0.html`: oyunun tamamı. İndirip çift tıklarsan tarayıcıda açılır, internet istemez.
- `surum.json`: Windows uygulamasının baktığı sürüm bilgisi.
- `LISANSLAR.txt`: oyunda kullanılan parçaların kaynakları ve lisans metinleri.

Oyunun kaynak kodu burada yok.

## Windows uygulaması
Uygulamanın zip'i bu repoda durmuyor. Oyunu denemek için yukarıdaki html dosyası yeter.

Uygulama açıldığında bu sayfadaki sürüme bakar. Yenisi varsa yalnızca 15 MB'lık oyun dosyasını indirir, dosyanın doğru indiğini denetler ve bir sonraki açılışta ya da menüde "Şimdi geç" deyince onu açar. Kayıtlar kalır. Yeni sürüm bilgisayarda açılmazsa uygulama kendiliğinden öncekine döner. Yeni zip yalnızca uygulamanın kendisi değişirse gerekir, o zaman oyun bunu söyler.

## Yenilikler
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

**3.5.3**
- Ayarlar'a ve Duraklat menüsüne vuruş halkası eklendi, kapalı gelir. Açarsan vururken sarı yuvarlağın üstüne bir halka daralır, oturduğu an tıklarsın. Kolay ve Orta'da çıkar, Zor'da çıkmaz.
- Halka açıkken rengi vaktini söyler: yeşil tam, turuncu ve kırmızı erken ya da geç.

**3.5.2**
- Vururken çıkan sarı yuvarlak her zorlukta yarı yarıya küçüldü, top yine hep içinden geçiyor.
- Vururken ipucu yazısı top gelmeden çekiliyor, alçak topların önünü kapatmıyor.

## Kaynaklar
Oyunda three.js, Barlow yazı tipleri, Microsoft Rocketbox insan modelleri, Adobe Mixamo ve Carnegie Mellon Üniversitesi hareketleri, Poly Haven dokuları ve manzaraları ile Freesound kayıtları kullanıldı. Hangisinin hangi izinle kullanıldığı `LISANSLAR.txt` içinde yazıyor. Bu adlar yalnızca kaynak göstermek için geçiyor, sahiplerinin bu oyunla bir ilgisi yok. Takımlar, oyuncular, armalar ve duvardaki reklamlar uydurmadır.
