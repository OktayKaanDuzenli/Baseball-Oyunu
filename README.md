# Baseball

Atıcı ve vurucu düellosuna odaklı üç boyutlu beyzbol oyunu. Atıcıyken atış türünü ve yerini seçip bırakma anını tutturursun, vurucuyken topu okuyup sopayı yerleştirirsin. Altı uydurma takım, her birinin kendi statı, sezon, home run yarışı, kısa görevler ve ağır çekim tekrar var. Ayarlar'dan Türkçe ya da İngilizce oynanır. 3.8.1'e kadar adı Tam Sayım'dı.

*A 3D baseball game built around the duel between pitcher and batter, in Turkish and English. To play in English, open the game and choose English under Ayarlar, Dil / Language.*

Şu anki sürüm: **3.12.0**

## Bu sayfada ne var
- `oyun-3.12.0.html`: oyunun tamamı. İndirip çift tıklarsan tarayıcıda açılır, internet istemez.
- `surum.json`: Windows uygulamasının baktığı sürüm bilgisi.
- `LISANSLAR.txt`: oyunda kullanılan parçaların kaynakları ve lisans metinleri.

Oyunun kaynak kodu burada yok.

## Windows uygulaması
Uygulamanın zip'i bu repoda durmuyor. Oyunu denemek için yukarıdaki html dosyası yeter.

Uygulama açıldığında bu sayfadaki sürüme bakar. Yenisi varsa yalnızca 22 MB'lık oyun dosyasını indirir, dosyanın doğru indiğini denetler ve bir sonraki açılışta ya da menüde "Şimdi geç" deyince onu açar. Kayıtlar kalır. Yeni sürüm bilgisayarda açılmazsa uygulama kendiliğinden öncekine döner. Yeni zip yalnızca uygulamanın kendisi değişirse gerekir, o zaman oyun bunu söyler.

## Yenilikler
**3.12.0**
- Menü baştan yapıldı. Ana menü, takım seçimi, maç kartı, ayarlar, duraklatma, sezon ve maç sonu artık tek bir görünümde, arkalarında canlı stat var.
- Maçtan önce iki takım karşı karşıya geliyor. Armaları, güçleri ve kadroları yan yana duruyor.
- Yarım kalan maçın ana menüde ilk sırada, skoruyla bekliyor.
- Bütün menüler fareyle, ok tuşlarıyla ya da oyun koluyla geziliyor. Alttaki şerit hangi tuşun ne yaptığını yazıyor.
- Topa yetişmek için sağa ya da sola atlayan savunmacı artık gerçekten yana atlıyor. Öne atlayışı yalnız top önündeyken yapıyor.
- Vuruş işareti artık içi boş, ince çizgili bir sopa. Ortasındaki küçük işaret sopanın en iyi yerini gösteriyor.
- Atıştan önceki sarı gösterge birden silinmiyor, küçülerek kayboluyor.
- Vuruştan sonra çıkan kart da aynı sopayı gösteriyor. Topun sopanın neresine geldiğini resim de yazı da aynı söylüyor.
- Kaleye koşan savunmacı atışı geri geri giderek almıyor. Topu çitte alan dış sahacı da geriye kaymıyor, durup dönüyor ve içeri koşuyor.
- Saha hakemleri topa koşan ya da atlayan savunmacının yolundan çekiliyor.

**3.11.0**
- Kaleye kayan koşucu ile eldiven arasında gördüğün neyse karar da o. Eldiven önce değdiyse out, el ya da ayak kaleye önce değdiyse güvende.
- Yakın oyunda kamera kaleye yaklaşıyor. Ardından ağır çekim tekrar geliyor, ilk temasta duruyor ve kimin önce değdiğini yazıyor.
- Çite giden ya da dış sahacıların arasından geçen vuruşta vurucu ikinci kaleye sormadan varıyor. Öndeki koşucu da yolu tıkamadan bir kale daha gidiyor.
- "Tıkla, bir kale daha gitsin" sorusu yalnız şans %80 ve üstündeyken çıkıyor. Kale çalma düğmesi de öyle. Rakip de aynı kuralla koşuyor.
- Atarken ve vururken oyunu bekleten işler yükleme ekranına alındı, savuruşun hesabı karelere bölündü. Yine takılırsa Ayarlar'da "Takılma notunu kopyala" düğmesi nedenini yazıyor, not yalnız bilgisayarında duruyor.
- Topu çitin dibinde alan dış sahacı yerinde beklemiyor, topla birkaç adım içeri koşup atıyor. Tutucunun ikinci kaleye atışı da gerçek süresine geldi.
- Koşucular geçtikleri ve durdukları kaleye gerçekten basıyor. Eskiden birinci kalenin yanından geçiyorlardı.
- Savunmacı koşucuya yolun yanında durarak dokunuyor, eldiveni kalenin önünde bekliyor.

**3.10.4**
- Koşarken çömelip topa ya da koşucuya uzanan savunmacının bacağı havaya savrulmuyor, dizi ters dönmüyor. Yan adımdan koşuya da düzgün geçiyor.
- Kaleye balıklama dönen koşucu ve dalıştan kalkan savunmacı yerden düzgün kalkıyor. Kalçaları eskiden bir anda yükseliyordu.
- Koşucuya dokunan savunmacının eldiveni hep önünde kalıyor, boş eli de dizinde duruyor.
- Ağır çekimde çok seyrek çıkan bir hata düzeldi: bir oyuncunun bedeni bir anda bozulup öyle kalabiliyordu.
- Saha hakemi koşan oyuncunun yolundan önceden çekiliyor. Art arda iki karar verirken kolu bir işaretten ötekine düzgün geçiyor.
- Tutucu işaret verirken eli uyluğunun içinden geçmiyor. Topu tutup hemen atan atıcının kolu savrulmuyor.
- "Strikeout" yazısı sıradaki vurucu gelince atış türlerini kapatmıyor. Küçük pencerede oyuncu kartları atış türlerinin üstünde duruyor.

**3.10.3**
- Havadaki topun arkasında beyaz iz kalmıyor. Rakibin sopasındaki ve tekrarlardaki açık renkli izler de kalktı.
- Vururken skor tabelası dikey duruyor: sağ elli vurucunun kaskı ve omzu açıkta kalıyor.
- Vuruş kartındaki sopa, topa vuran oyuncunun eline göre duruyor. Sırada öbür elli bir vurucu varken artık ters dönmüyor.
- Spikerin cümleleri oyunda olanla uyuşuyor: zayıf vuruşa "sert", ortadan geçen atışa "köşede" demiyor, "Devreyi kurtardılar" sözünü yalnız devre bitince söylüyor.
- Kayan koşucu kaleye hızını kesmeden giriyor. Koşarken dizler, savuruştan sonra dirsekler bir anda sıçramıyor.
- Zıplayan savunmacının ve işaret veren hakemin kolu savrulmuyor. Home run'dan sonraki alkış göğsün önünde.

## Kaynaklar
Oyunda three.js, Archivo, Yellowtail ve Barlow yazı tipleri, Microsoft Rocketbox insan modelleri, Adobe Mixamo ve Carnegie Mellon Üniversitesi hareketleri, lamont-media'nın taradığı beyzbol eldiveni, Poly Haven dokuları ve manzaraları ile Freesound kayıtları kullanıldı. Hangisinin hangi izinle kullanıldığı `LISANSLAR.txt` içinde yazıyor. Bu adlar yalnızca kaynak göstermek için geçiyor, sahiplerinin bu oyunla bir ilgisi yok. Takımlar, oyuncular, armalar ve duvardaki reklamlar uydurmadır.
