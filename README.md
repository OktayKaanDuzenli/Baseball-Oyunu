# Baseball

Atıcı ve vurucu düellosuna odaklı üç boyutlu beyzbol oyunu. Atıcıyken atış türünü ve yerini seçip bırakma anını tutturursun, vurucuyken topu okuyup sopayı yerleştirirsin. Altı uydurma takım, her birinin kendi statı, sezon, home run yarışı, kısa görevler ve ağır çekim tekrar var. Ayarlar'dan Türkçe ya da İngilizce oynanır. 3.8.1'e kadar adı Tam Sayım'dı.

*A 3D baseball game built around the duel between pitcher and batter, in Turkish and English. To play in English, open the game and choose English under Ayarlar, Dil / Language.*

Şu anki sürüm: **3.9.0**

## Bu sayfada ne var
- `oyun-3.9.0.html`: oyunun tamamı. İndirip çift tıklarsan tarayıcıda açılır, internet istemez.
- `surum.json`: Windows uygulamasının baktığı sürüm bilgisi.
- `LISANSLAR.txt`: oyunda kullanılan parçaların kaynakları ve lisans metinleri.

Oyunun kaynak kodu burada yok.

## Windows uygulaması
Uygulamanın zip'i bu repoda durmuyor. Oyunu denemek için yukarıdaki html dosyası yeter.

Uygulama açıldığında bu sayfadaki sürüme bakar. Yenisi varsa yalnızca 22 MB'lık oyun dosyasını indirir, dosyanın doğru indiğini denetler ve bir sonraki açılışta ya da menüde "Şimdi geç" deyince onu açar. Kayıtlar kalır. Yeni sürüm bilgisayarda açılmazsa uygulama kendiliğinden öncekine döner. Yeni zip yalnızca uygulamanın kendisi değişirse gerekir, o zaman oyun bunu söyler.

## Yenilikler
**3.9.0**
- Oyun artık İngilizce de oynanıyor: Ayarlar'da Dil bölümünden Türkçe ya da English seçilir. Maçın ortasında da değiştirebilirsin.
- Menüler, ipuçları, sezon haberleri, rakip defteri, anlatım ve bu yenilikler listesi gerçek beyzbol İngilizcesiyle yazıldı.
- Sesli anlatım İngilizcede bilgisayarının İngilizce sesiyle okur. Stattaki tabela da İngilizcede R, H ve E yazar.
- Oyuncu, takım ve stat adları iki dilde de aynı. Kayıtların, sezonun ve ayarların olduğu gibi duruyor.

**3.8.2**
- Oyunun adı artık Baseball. Yeni logosu, stadın elle çevrilen tabelasına asılan harfler. Kayıtların ve sezonun olduğu gibi duruyor.
- Kale hakemleri canlandı: atıştan önce ellerini dizlerine koyup hazırlanıyor, topa göre yer alıyor, kararı gösterip yerine dönüyor.
- Out, safe, fair, faul ve home run işaretleri oyunun kararıyla aynı anda geliyor. Yakın kalede hakem daha sert işaret veriyor.
- Plakadaki hakem vurucuyla tutucunun arasından bakıyor. Strike ve strikeout işaretleri her seferinde aynı değil, plakadaki oyunda da yerini alıyor.
- Hakemlerin kıyafeti yenilendi: yakalı açık mavi gömlek, ince telli maske, belde top kesesi. Dördünün yüzü de farklı.
- Tutucunun maskesinin telleri de inceldi, yüzü artık görünüyor.

**3.8.1**
- Vururken strike bölgesi atıştan önce sönüyor, ardından sarı yuvarlak çıkıp top elden çıkmadan kayboluyor. Karardan sonra bölge topun iziyle geri geliyor.
- Vurucu ıskalama, faul ve strikeout'tan sonra duruşuna gerçekten dönüyor: sopa başından geçmiyor, el değiştirmiyor, ayakları yerde kaymıyor.
- Home run'da sopayı kolunu gerip atıyor ya da bırakıyor, topu izledikten sonra başı yumuşakça öne dönüyor, sevinirken kolu doğal duruyor.
- Maç açılmadan kısa bir yükleme ekranı var: oyun sırasında takılmaya yol açan hazırlıklar artık orada bitiyor.
- Metal sopa artık lamba gibi beyaz parlamıyor. Vuruş halkasını açtıysan halka sopa imlecinin çevresinde daralıyor.
- Koşucular kaleye üç ayrı biçimde kayıyor: kalça üstünde, kayıp hemen ayağa kalkarak ve baş önde.
- Strikeout'ta atıcı her seferinde başka seviniyor. Vurucu da başını eğiyor, sopayı omzuna atıyor, yere vuruyor ya da dönüp hakeme bakıyor.
- Home run turunda beş ayrı sevinç var, plakada da takım arkadaşların karşılayıp elini çakıyor.
- Üstüne gelen topu tutan atıcının beli artık geriye kırılmıyor, gövdesine gelen topa boşuna dalmıyor.

**3.8.0**
- Beş yeni atış: iki dikişli, süpüren, mermi, düşen ve ters top. Toplam 13 tür var, hepsi kendine göre dönüyor ve kırılıyor.
- Topun nereye gideceğini zamanlaman, sopanın neresiyle vurduğun ve atışın falsosu birlikte belirliyor. Kayan topa vurunca top da yana kıvrılıyor.
- Vurulan top nadiren dümdüz gidiyor: az ya da çok kıvrılıyor, yükselip asılı kalıyor, bazen birden kırılıyor.
- Yavaş topa kötü vurursan top güçsüz çıkıp yalpalıyor. Çiti aşan bazı topların home run sayılmaması da düzeldi.
- Statlara çelik iskeletli skor tabelası, saat, ışık kuleleri, basın katı, dolu yedek kulübeleri ve çitte metre yazıları geldi.
- Atışı sayı tuşlarıyla ya da fare tekerleğiyle seçebilirsin. Atış antrenmanında 13 türün hepsi elinde.

## Kaynaklar
Oyunda three.js, Saira ve Barlow yazı tipleri, Microsoft Rocketbox insan modelleri, Adobe Mixamo ve Carnegie Mellon Üniversitesi hareketleri, lamont-media'nın taradığı beyzbol eldiveni, Poly Haven dokuları ve manzaraları ile Freesound kayıtları kullanıldı. Hangisinin hangi izinle kullanıldığı `LISANSLAR.txt` içinde yazıyor. Bu adlar yalnızca kaynak göstermek için geçiyor, sahiplerinin bu oyunla bir ilgisi yok. Takımlar, oyuncular, armalar ve duvardaki reklamlar uydurmadır.
