# Baseball

Atıcı ve vurucu düellosuna odaklı üç boyutlu beyzbol oyunu. Atıcıyken atış türünü ve yerini seçip bırakma anını tutturursun, vurucuyken topu okuyup sopayı yerleştirirsin. Altı uydurma takım, her birinin kendi statı, sezon, home run yarışı, kısa görevler ve ağır çekim tekrar var. Ayarlar'dan Türkçe ya da İngilizce oynanır. 3.8.1'e kadar adı Tam Sayım'dı.

*A 3D baseball game built around the duel between pitcher and batter, in Turkish and English. To play in English, open the game and choose English under Ayarlar, Dil / Language.*

Şu anki sürüm: **3.10.0**

## Bu sayfada ne var
- `oyun-3.10.0.html`: oyunun tamamı. İndirip çift tıklarsan tarayıcıda açılır, internet istemez.
- `surum.json`: Windows uygulamasının baktığı sürüm bilgisi.
- `LISANSLAR.txt`: oyunda kullanılan parçaların kaynakları ve lisans metinleri.

Oyunun kaynak kodu burada yok.

## Windows uygulaması
Uygulamanın zip'i bu repoda durmuyor. Oyunu denemek için yukarıdaki html dosyası yeter.

Uygulama açıldığında bu sayfadaki sürüme bakar. Yenisi varsa yalnızca 22 MB'lık oyun dosyasını indirir, dosyanın doğru indiğini denetler ve bir sonraki açılışta ya da menüde "Şimdi geç" deyince onu açar. Kayıtlar kalır. Yeni sürüm bilgisayarda açılmazsa uygulama kendiliğinden öncekine döner. Yeni zip yalnızca uygulamanın kendisi değişirse gerekir, o zaman oyun bunu söyler.

## Yenilikler
**3.10.0**
- Yeni tekrar, "Aynı yol, iki atış": strikeout'tan sonra zaman vurucunun karar anında donuyor, kamera havadaki iki topun çevresini dolaşıyor.
- İki top o ana kadar aynı yoldan geliyor, sonra ayrılıyor. Aradaki farkı santim santim görüyorsun. Tıklayınca geçer.
- Vuran sensen bir dahakine ne yapacağını da söylüyor: biraz bekle ya da sopayı erken başlat.
- Tekrar biterken kamera artık bir an için başka yere sıçramıyor.

**3.9.2**
- Oyuncular daha akıcı: bekleyen oyuncu ağırlığını bir ayağından öbürüne veriyor, dizler ve ayaklar artık bir anda sıçramıyor, koşarken topu alan savunmacı hızını birkaç adımda kesip atıyor.
- 13 atışın falsosu gerçek ölçümlere göre yeniden yapıldı. Changeup hızlı top gibi çıkıyor, yavaş geliyor, atan kolun tarafına kaçıp düşüyor.
- Her atış kendi yerinde kırılıyor: Cutter ve Splitter son anda, sert. Curveball ve Sweeper baştan, geniş.
- Sahanın sol ve sağ ucundaki boşluklar kapandı: top artık gördüğün duvardan sekiyor, savunmacı duvarın içine girmiyor.
- Deniz kenarındaki statlarda ışık kuleleri rıhtımın üstünde duruyor. Alçak güneşte bembeyaz parlayan yan duvar, topuklu gibi duran ayakkabı ve formayla kemer arasındaki açıklık da düzeldi.

**3.9.1**
- Oyuncuların kolları artık hep bükük durmuyor: savunmacılar ve hakemler kollarını yanda rahat sarkıtıyor, işaret verirken kol düz uzanıyor.
- Tutucu bir kez yerleşiyor, tek bir yer gösteriyor ve top gelene kadar eldivenini orada tutuyor.
- Vuruş kamerası tutucunun göz hizasına indi: düz gelen top ekranda aynı yükseklikte kalıyor, aşağı kırılan topun düşüşü açıkça görünüyor.
- Savunmacıların atışı baştan yapıldı: önce adım ve kalça, sonra omuz ve kol dönüyor, el topu en hızlı anında bırakıyor. Yakına yumuşak atıyorlar.
- Hızlı top adı geri geldi, her atıcıda var ve düğmelerde ilk sırada. İki dikişli top ayrı bir atış olarak duruyor.

**3.9.0**
- Oyun artık İngilizce de oynanıyor: Ayarlar'da Dil bölümünden Türkçe ya da English seçilir. Maçın ortasında da değiştirebilirsin.
- Menüler, ipuçları, sezon haberleri, rakip defteri, anlatım ve bu yenilikler listesi gerçek beyzbol İngilizcesiyle yazıldı.
- Sesli anlatım İngilizcede bilgisayarının İngilizce sesiyle okur. Stattaki tabela da İngilizcede R, H ve E yazar.
- Oyuncu, takım ve stat adları iki dilde de aynı. Kayıtların, sezonun ve ayarların olduğu gibi duruyor.

## Kaynaklar
Oyunda three.js, Saira ve Barlow yazı tipleri, Microsoft Rocketbox insan modelleri, Adobe Mixamo ve Carnegie Mellon Üniversitesi hareketleri, lamont-media'nın taradığı beyzbol eldiveni, Poly Haven dokuları ve manzaraları ile Freesound kayıtları kullanıldı. Hangisinin hangi izinle kullanıldığı `LISANSLAR.txt` içinde yazıyor. Bu adlar yalnızca kaynak göstermek için geçiyor, sahiplerinin bu oyunla bir ilgisi yok. Takımlar, oyuncular, armalar ve duvardaki reklamlar uydurmadır.
