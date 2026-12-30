# The War Hawk

### Cenk'in Savaşı · 1942 – 1945

İkinci Dünya Savaşı'nda geçen, gerçek olaylardan esinlenen bir savaş oyunu. Karada, havada ve denizde geçer, **Türkçe seslendirmelidir**. Ücretsizdir; kurulum, hesap ve internet gerektirmez.

Oyunu Godot Engine ile, **yapay zekâ destekli geliştirme (Claude Code) kullanarak hazırladım**. Fikir, tasarım ve yönlendirme bana ait.

**📱 Çok yakında mobilde: iOS ve Android**

**[⬇ Oyunu indir (Windows)](https://github.com/cenksahin/warhawk/releases/latest/download/The.War.Hawk.exe)** · [Son sürüm](https://github.com/cenksahin/warhawk/releases/latest)

İndirdikten sonra dosyayı yeni, boş bir klasöre taşı ve oyunu her zaman oradan aç. Ayrıntısı aşağıda, **[Nasıl oynanır](#nasıl-oynanır)** bölümünde.

**[🛒 Microsoft Store'dan kur](https://apps.microsoft.com/detail/9PFN70F9LVDJ?cid=github_sayfa)**: Windows uyarısı çıkmaz, güncellemeler Store'dan kendiliğinden gelir. Store'daki sürüm Microsoft'un incelemesinden sonra yenilendiği için bu sayfadakinden birkaç gün geride kalabilir.

[![Microsoft Store'da "the war hawk" araması: The War Hawk, Oyun · Atıcı, Ücretsiz](gorseller/microsoft-store.png)](https://apps.microsoft.com/detail/9PFN70F9LVDJ?cid=github_sayfa)

**[▶ Store'dan kurulumu izle (YouTube, 40 sn)](https://youtu.be/90J8Zs-reH4)**

[![The War Hawk tanıtım videosundan: Stalingrad, Kursk, Ortona, Norveç fiyortları, Kasserine, Berlin](gorseller/fragman.webp)](https://youtu.be/IfP4LkXF0oc)

**[▶ Tanıtım videosunu izle (YouTube, 45 sn)](https://youtu.be/IfP4LkXF0oc)**

<!-- hesaplar:bas -->
Tank, uçak, motosiklet, kamyon ve keskin nişancı videoları YouTube kanalımda. Yenilikleri buralardan izleyebilirsin:

**[YouTube](https://www.youtube.com/@cenksahintr)** · **[X](https://x.com/cenksahintr)** · **[LinkedIn](https://www.linkedin.com/in/cenksahin)**
<!-- hesaplar:son -->

<!-- kisa:bas -->
### Kısa videolar

Oyunun içinden, yarım dakikalık anlar. Resme tıklayınca YouTube'da açılır.

| <a href="https://youtube.com/shorts/3erj_NS-6DY"><img src="gorseller/kisa_gemi.jpg" width="170" alt="Wildcat iki bombayla savaş gemisini vuruyor, Wake Adası 1941"></a> | <a href="https://youtube.com/shorts/y3C7BI82Fs8"><img src="gorseller/kisa_duello.jpg" width="170" alt="İki nişancının düellosu: mermiler havada çarpışıyor, Ortona 1943"></a> | <a href="https://youtube.com/shorts/2Rco8oYkIeU"><img src="gorseller/kisa_mobil.jpg" width="170" alt="Çok yakında mobilde: iOS ve Android"></a> | <a href="https://youtube.com/shorts/C6DkFieRuwg"><img src="gorseller/kisa_acilis.jpg" width="170" alt="Açılış filmi: Cenk'in Savaşı, Köln 1945"></a> |
|:---:|:---:|:---:|:---:|
| **İki küçük bomba** | **İki nişancı, iki atış** | **Çok yakında mobilde** | **Cenk'in Savaşı** |
| <a href="https://youtube.com/shorts/9I4I1Q_24P4"><img src="gorseller/kisa_delip.jpg" width="170" alt="Kurşun arkadan çıkıyor: Nijmegen, Monte Cassino, Normandiya"></a> | <a href="https://youtube.com/shorts/wi2UptzVJYk"><img src="gorseller/kisa_mermi2.jpg" width="170" alt="Merminin yolculuğu: Nijmegen ve Ortona"></a> | <a href="https://youtube.com/shorts/NGzJ2str7VE"><img src="gorseller/kisa_mermi.jpg" width="170" alt="Keskin nişancı: mermi kamerası, Ortona"></a> | <a href="https://youtube.com/shorts/l0Y_QDrqYQc"><img src="gorseller/kisa_bomba.jpg" width="170" alt="Londra'da patlamamış bomba"></a> |
| **Bu mermi durmuyor** | **Namludan hedefe** | **Mermiyi izle** | **Tik tak...** |
| <a href="https://youtube.com/shorts/-SIz93qG0fE"><img src="gorseller/kisa_b17.jpg" width="170" alt="B-17, Schweinfurt üstünde"></a> | <a href="https://youtube.com/shorts/CR9q0CbPzhU"><img src="gorseller/kisa_kursk.jpg" width="170" alt="Kursk, T-34'ün içinden"></a> | <a href="https://youtube.com/shorts/IrlCszTFcKs"><img src="gorseller/kisa_normandiya.jpg" width="170" alt="Omaha Sahili"></a> | |
| **Eksi 45 derece** | **Zırhın içinde** | **Siper yok, koş!** | |
<!-- kisa:son -->

<!-- guncellemeler:bas -->
## Güncellemeler

Son sürüm **1.1.129** (30.12.2026). Oyun GitHub'dan 30.12.2026 itibarıyla toplam **154 kez** indirildi (Microsoft Store'dan kurulanlar bu sayıya girmez).

<details>
<summary><b>Bu sürümde neler var</b> (bölüm adları geçer)</summary>

- Uçaklardaki ulus işaretleri (yıldız, haç, halka, Türk karesi) ve bayraklar yakından da keskin görünüyor; eskiden kenarları tırtıklıydı.
- Gemilerin arkasındaki köpük izi yukarıdan bakınca gerçek deniz köpüğü gibi, öbek öbek ve turkuaz.
- El bombası ve mayın artık gerçekteki gibi patlıyor: alev topu yerine kısa bir parlama ve koyu gri duman; sıçrayan mayının bilyeleri çevredeki toprağa saçılıyor.
- Denize düşen mermi ve bombaların su sütunu yenilendi: damlalar parmak parmak yükselip dağılıyor, ağır ağır denize dökülüyor.
- Pointe du Hoc: Uçurumun dibine, gemi toplarının kopardığı kireçtaşı blokları yığıldı; kumsal artık bomboş ve düz değil.
- Trenli bölümler: Yük ve yolcu vagonlarının arkadan bakınca açık fıçı gibi duran damı düzeldi; alın duvarı dama kadar kapalı, dikmeleri ve tutamakları var.
- Gece bölümleri: Cenk'in saçı ay ışığında griye dönmüyor, her ışıkta kumral görünüyor.
- Tel Örgü: Cenk esir düştüğü için dışarıdan görünüşünde (F) artık miğfersiz ve çantasızdır.
- Tel Örgü: Tel örgüyü keserken elde tel makası görünür; elde yalnız bıçak varken makas çizilmiyordu.
- Hürtgen Ormanı ve mayınlı öbür bölümler: Toprağa gömülü mayınlar yakından daha gerçekçi; kazılmış toprak, ateşleyici ve çevresindeki orman döküntüsü yenilendi.
- Tel Örgü: Kalkan yük treninin son vagonunda kırmızı kuyruk fenerleri yanar; karanlıkta yetişilecek vagon uzaktan seçilir.
- Elçinin Kasası: Çelik kasa yakından gerçek bir dönem kasası gibi duruyor: eskimiş boya, yaldız şerit, pirinç levha, sayılı şifre kadranı ve anahtar deliği. İçinde de üst üste gizli dosyalar, sırtı etiketli hesap defterleri ve elçinin kırmızı evrak kutusu var; fotoğrafı çekilen belge gerçek daktilo kâğıdı gibi.
- Silahlar: Thompson, MP40, BAR ve Garand yakından gerçeğine göre yenilendi: kurma kolu yarığı, pimler, emniyet ve seçici mandalları, kazınmış yazılar, doğru gez ve arpacık.
- Uçuş ve deniz bölümleri: Geminin baş dalgası yukarıdan bakınca ip gibi ince bir çizgi değil, gerçekteki gibi yana açılan köpüklü dalgacıklar; dönen pervane yandan da görünür.
- Askerler ve Cenk yürürken omuzları ve gövdesi daha doğal salınıyor, silah adımla oynuyor; çok yavaş yürüyen asker artık yerde kaymıyor.
- Havan, top ve uçak bombası gerçekteki gibi patlıyor: kısa bir ateş çakması, ardından kabaran koyu duman ve toprak.
- Büyük patlamalarda alev, kabaran ve yer yer kararan bir bulut gibi görünüyor; su üstünde yayılan duman keskin bir çizgiyle kesilmiyor.
- Gemilerin korkulukları ve tel halatları uzaktan beyaz bir çizgi gibi parlamıyor; geminin köpük izi önündeki dumanın üstüne çizilmiyor.
- Bütün askerlerin çizmesi, tozluğu ve postalı yeniden modellendi: bileği dar, ayağın üstüne oturuyor, derisi bilekte kırışıyor; paraşütçünün postalı bağcıklı. Ceket ve pantolonları kalın kumaş gibi kıvrımlı.
- Elçinin kasasının ağır kapağı ağırca açılıyor, birden fırlamıyor; fotoğraf makinesinin kromu gerçek metal gibi.
- Cenk sürgü çekerken ve şarjör takarken kol ağzı bileğiyle birlikte kıvrılıyor; ceketin kolu bilekte kesik duruyordu.
- Silahların namlu alevi gerçekteki gibi sarı ve beyaz; kenarları kırmızı kıvılcım gibi durmuyor.
- Duvara ve yere çarpan mermi, pamuk topu gibi duran toz topakları yerine ince bir toz fışkırtıyor; toz havada kıvrılıp dağılıyor.
- Hürtgen Ormanı: ormanın zemini artık gerçek ladin iğnesi örtüsü; yakından bakınca çakıllı toprak gibi durmuyor.
- Gece bölümleri: patlamaların alevi daha belirgin, dumanı aydınlatma fişeğinin altında pamuk gibi parlamıyor.
- Denizli bölümler: suyun kıyıya değdiği yer artık düz, keskin bir çizgi değil; ince köpük ve ıslak kumla karaya karışıyor.
- Hürtgen Ormanı ve mayınlı öbür bölümler: mayın elle açılırken kapağı ve ateşleyicisi yakından gerçek metal gibi.
- Silahlar: MG 42'nin mermi tamburu, Sten, PPSh, StG 44, Luger ve Webley'in yuvarlak parçaları yakından köşeli durmuyor.
- Silahlar: nişan alınca bize dönük metal yüzler simsiyah kalmıyor; Gewehr 43'ün çeliği mavi ayna gibi parlamıyor, ahşabı cilalı durmuyor.
- Askerler: Kolları artık boru gibi düz değil; kumaş dirsek içinde toplanıyor, kolda ve bilekte kıvrılıyor. Pantolonun diz arkası ve paçası da öyle.
- Keskin nişancı tüfeği: dürbünle nişan alırken fare tekeri artık adım adım yaklaştırıyor ve uzaklaştırıyor. Tekeri ileri çevir, hedef yaklaşsın; geri çevir, görüş genişlesin. Kaç kat yaklaştığın ekranda yazıyor, şarjör değiştirince ayarın bozulmuyor.
- Askerler artık daha büyük ve yakından görünüyor: düşman uzaktan beklemiyor, sana sokulup öyle çatışıyor; sağ tıkla nişan daha çok yaklaştırıyor.
- Görüş açısı herkeste en düşük değerden (40°) başlıyor, oyunu daha önce oynamış olsan da. Ayarlar > Görüntü bölümünden kendine göre değiştirebilirsin, seçtiğin değer kalır.
- Askerler: Ayakta ateş eden asker dimdik durmuyor; dizlerini kırıp öne eğiliyor, tüfeğine yaslanıyor. Açıkta yakalananların çoğu diz çöküp ateş ediyor.
- Askerler: Eğimli yerde yatan asker toprağa oturuyor; kolları ve ayakları havada kalmıyor.
- Düşük ayar: Denize düşen bombanın su sütunu parlak göğün önünde de görünüyor. Bütün ayarlarda patlamanın yerdeki izi mürekkep lekesi gibi kapkara değil, yanmış toprak renginde.

</details>

**[📋 Bütün güncellemeler: hangi sürümde neler geldi](GUNCELLEMELER.md)**
<!-- guncellemeler:son -->

## Hikâye

![Stalingrad yıkıntıları, Ocak 1943](gorseller/stalingrad.jpg)

Eskişehir, Ekim 1942. Cenk eğitimini bitirir ve Türkiye'nin dışında kaldığı savaşın gizli cephesine gönderilir. Adana'daki İnönü–Churchill görüşmesinin güvenliğinde, "Kurt" kod adlı düşman ajanının izine rastlar. Bu iz onu Tunus'a, İtalya'ya, Normandiya'ya, Ardenler'e ve sonunda Berlin'e götürür. Arada, savaşın başka cephelerinden anılar da oynanır.

Hikâye ve karakterler kurgudur; olaylar, yerler, silahlar ve araçlar gerçek tarihten esinlenir.

## Oyunda neler var

- **Piyade:** siper, yüzüstü yatma, yana eğilme, tırmanma, pencereden girme, sessiz baskın. Düşmanlar kanattan dolaşır, bastırma ateşi açar, takviye alır.
- **İçeriden ya da dışarıdan:** oyun Cenk'in gözünden oynanır; istersen F ile kamerayı omzunun üstüne alıp Cenk'i koşarken, siper alırken, sürünürken, merdiven tırmanırken ve yüzerken görürsün. Nişan alınca ve dar yerlerde görüntü yine Cenk'in gözüne geçer.
- **Keskin nişancılık:** mermi uçar ve düşer, dürbün sallanır ve nefes tutulur, uzak hedefli görevlerde dürbünün üçüncü büyütmesi açılır. Uzak vuruşlar mermi kamerasıyla izlenir, sol tıkla geçilir.
- **Dönemin silahları:** 21 silah: Türk Mauser, M1 Garand, Springfield, Lee-Enfield, Mosin-Nagant, Gewehr 43, Thompson, MP 40, PPŞ-41, Sten, StG 44, BAR, MG 42, Luger, Walther P38, Webley, Welrod, De Lisle, pompalılar ve bazuka. Askerler de cephesine göre kendi ordusunun silahını taşır.
- **Araçlar:** tank, uçak, helikopter, cip, motosiklet, kamyon, bot ve savaş gemisi topu. Tankta, uçakta ve helikopterde içeriden ya da dışarıdan bakılır; her uçağın kokpitinde kendi dönem gösterge tablosu var.
- **Farklı görevler:** paraşütle atlayış, hareket eden trende çatışma, denizaltıya ve savaş gemisine baskın, esir kampından kaçış, B-17'nin içinde hava savaşı, Burma ormanında ilk helikopterlerden biriyle yaralı kurtarma.
- **Takım:** "beni izleyin", "burada bekleyin", "şurayı ateş altına alın" emirleri. Silah arkadaşını ikinci kez vurursan ya da bombayla yaralarsan görev biter, son kontrol noktasından sürersin.
- **Üç zorluk:** Kolay, Orta, Zor. Bölümün ortasında da değiştirilebilir.
- **Yolunu kaybettirmez:** her görevin yeri haritada adıyla yazar, ne yapılacağı adım adım anlatılır.

| | |
|---|---|
| ![Kasserine, Tunus](gorseller/kasserine-tank.jpg) | ![Fiyort Avı, Norveç](gorseller/fiyort-mosquito.jpg) |
| ![Ortona sokakları, İtalya](gorseller/ortona-sokak.jpg) | ![Doğu Treni, Westfalya](gorseller/dogu-treni.jpg) |
| ![Leros iskelesi, Onikiadalar](gorseller/leros-iskele.jpg) | ![Berlin, Nisan 1945](gorseller/berlin.jpg) |

*Görüntüler oyunun içinden, göstergeler kapalıyken alındı.*

## Nasıl oynanır

1. **[The.War.Hawk.exe](https://github.com/cenksahin/warhawk/releases/latest/download/The.War.Hawk.exe)** dosyasını indir.
2. Masaüstünde ya da Belgeler'de yeni, boş bir klasör oluştur (örneğin adı *The War Hawk* olsun).
3. İndirdiğin dosyayı bu klasöre taşı ya da kopyala.
4. Oyunu her zaman bu klasördeki dosyaya çift tıklayarak aç. Kurulum yoktur.
5. Oyun ilk açılışta bilgisayarını kısaca dener ve görüntü ayarını kendisi seçer.

Kayıtlar, oyunun yanında oluşan `kayitlar` klasöründe durur. Bu yüzden oyunu İndirilenler klasöründen ya da bir zip dosyasının içinden açma: kayıtlar oradaki dosyalara karışır, klasör temizlenince kaybolabilir. **Yeni sürüme geçerken** yalnız oyun dosyasını yenisiyle değiştir, `kayitlar` klasörüne dokunma: kaldığın yerden devam edersin.

Oyun açılışta yeni sürüm olup olmadığına kendisi bakar (internet varsa, 1.1.6 ve sonrası): yeni sürüm yayındaysa ana menüde haber verir, **İndirme sayfasını aç** düğmesi bu sayfayı açar.

**[Microsoft Store'dan](https://apps.microsoft.com/detail/9PFN70F9LVDJ?cid=github_sayfa) kurduysan** yukarıdaki adımlar gerekmez: oyunu Başlat menüsünden aç. Kayıtlar Windows'un kullanıcı klasöründe durur, güncellemeler Store'dan gelir.

> **Windows uyarısı:** Oyun dijital olarak imzalı değildir, bu yüzden Windows "Kişisel bilgisayarınızı korudu" uyarısını gösterebilir. Dosyayı bu sayfadan indirdiysen **Ek bilgi → Yine de çalıştır** ile açabilirsin. Microsoft Store'dan kurarsan bu uyarı çıkmaz.

## Tuşlar

| Tuş | İş | Tuş | İş |
|---|---|---|---|
| W A S D | Hareket | E | Etkileşim, araca binme, yakına düşen düşman bombasını geri atma |
| Fare sol / sağ | Ateş / nişan (aç-kapa) | R | Şarjör değiştirme |
| Shift | Koşma, dürbünde nefes tutma, helikopterde alçalma | G | El bombası |
| Boşluk | Zıplama, tırmanma, helikopterde yükselme | V | Bıçak, kapı tekmeleme |
| C | Eğilme, araçta bakış değiştirme | H | Sağlık kapsülü |
| Z ya da Ctrl | Yüzüstü yatma | M | Harita |
| Q / X | Sola / sağa eğilme | Tab | Görevler |
| 1 – 4, fare tekeri | Silah seçme (en çok 4 silah), dürbünde büyütme | F1 / F2 / F3 | Takıma emir |
| F5 / F9 | Hızlı kayıt / yükleme | Esc | Menü |
| F | Dış görünüm: Cenk'i omzunun üstünden gör (aç-kapa) | T | Sis bombası (düşman sisin içini göremez) |
| L | El feneri (aç-kapa) | B | Kalan düşmanların ve görevin yerini birkaç saniye gösterme |

Tuşlar **Ayarlar > Kontroller** bölümünden değiştirilebilir. Alt+Enter ya da F11, tam ekranla pencere arasında geçer.

## Bilgisayar gereksinimi

- 64 bit Windows 10 ya da 11
- Tümleşik ekran kartında Düşük ve Orta ayarda açılır. Yüksek ve üstü ayarlar için ayrı bir ekran kartı önerilir.

## Bölümler

<details>
<summary><b>Bölümlerin listesi</b> (bölüm adlarını önceden görmek istemiyorsan açma)</summary>

| Bölüm | Yer | Tarih |
|---|---|---|
| Son Eğitim | Eskişehir | Ekim 1942 |
| Kanatlar | Eskişehir Hava Okulu | Kasım 1942 |
| Yenice İstasyonu | Adana | Ocak 1943 |
| Kasserine | Tunus | Şubat 1943 |
| Casuslar Şehri | İstanbul | Temmuz 1943 |
| Gelgit | Trakya ve Karadeniz | 1 Ağustos 1943 |
| Troina Tepesi | Sicilya, İtalya | 5 Ağustos 1943 |
| Chiunzi Geçidi | Salerno, İtalya | 18 Eylül 1943 |
| İleryoz | Leros, Onikiadalar | Kasım 1943 |
| Küçük Stalingrad | Ortona, İtalya | 25 Aralık 1943 |
| Elçinin Kasası | Ankara, Türkiye | Ocak 1944 |
| Patlamamış Bomba | Londra, İngiltere | Mart 1944 |
| Sömbeki Baskını | Simi, Onikiadalar | Nisan 1944 |
| Telsiz Hattı | Monte Cassino, İtalya | 11–12 Mayıs 1944 |
| Manastır Tepesi | Monte Cassino, İtalya | Mayıs 1944 |
| D-Günü | Normandiya, Fransa | 6 Haziran 1944 |
| Pointe du Hoc | Normandiya, Fransa | 7–8 Haziran 1944 |
| Çitler | Normandiya, Fransa | Temmuz 1944 |
| Uçan Bombalar | Kent, İngiltere | Ağustos 1944 |
| Kanallar | Varşova, Polonya | 1–2 Eylül 1944 |
| Gökten İniş | Grave, Hollanda | 17 Eylül 1944 |
| Waal Geçişi | Nijmegen, Hollanda | 20 Eylül 1944 |
| Tel Örgü | Kleve yakını, Almanya | Ekim 1944 |
| Brest Kalesi *(anı)* | Brest, Sovyetler Birliği | 22–24 Haziran 1941 |
| Wake Adası *(anı)* | Pasifik Okyanusu | 11 Aralık 1941 |
| Doğu Treni | Westfalya, Almanya | 18 Ekim 1944 |
| Sidi Haneish *(anı)* | Mısır | Temmuz 1942 |
| Yüzük *(anı)* | Stalingrad, Sovyetler Birliği | Ocak 1943 |
| Veluwe | Hollanda | 8 Kasım 1944 |
| Beyaz Sessizlik *(anı)* | Kuzeydoğu Grönland | 24–25 Mayıs 1943 |
| Kiska *(anı)* | Aleut Adaları, Alaska | Haziran 1943 |
| Prohorovka *(anı)* | Kursk, Sovyetler Birliği | Temmuz 1943 |
| Hürtgen Ormanı | Bergstein, Almanya | 6–8 Aralık 1944 |
| Karlı Orman | Ardenler | Aralık 1944 |
| Bastogne | Belçika | Aralık 1944 |
| Sorvella *(anı)* | Apeninler, İtalya | Eylül 1943 |
| Kara Perşembe *(anı)* | Schweinfurt, Almanya | Ekim 1943 |
| Meza Nehri *(anı)* | Kuzey Burma | Mayıs 1944 |
| Kar Gecesi | Eifel, Almanya | Ocak 1945 |
| Tank Avcısı | Köln, Almanya | 6 Mart 1945 |
| Jet Üssü | Bavyera, Almanya | Mart 1945 |
| Fiyort Avı | Batı Norveç kıyısı | Mart 1945 |
| Deniz Kurdu | Kristiansand, Norveç | Nisan 1945 |
| Skagerrak | Skagerrak Boğazı | Nisan 1945 |
| Seeadler | Kiel, Almanya | Nisan 1945 |
| Brunsbüttel | Elbe ağzı, Almanya | Nisan 1945 |
| Flak Kulesi | Hayvanat Bahçesi, Berlin | 30 Nisan 1945 |
| Son Perde | Berlin, Almanya | Nisan 1945 |
| Son Nöbet | Haydarpaşa, İstanbul | Haziran 1945 |
| Eve Dönüş | Sapanca | 2 Eylül 1945 |

*Anı* yazan bölümler, Cenk'in daha önce yaşadıklarıdır.

</details>

## Emeği geçenler

Hazırlayan ve tasarlayan: **Cenk Şahin** ([YouTube](https://www.youtube.com/@cenksahintr) · [X](https://x.com/cenksahintr) · [LinkedIn](https://www.linkedin.com/in/cenksahin)). Yapay zekâ destekli geliştirme (Claude Code) kullanarak hazırladım.

Oyun motoru [Godot Engine](https://godotengine.org) (MIT). Oyunda kullanılan ve atıf isteyen eserler:

- **Müzik:** "For the Fallen", "Exciting Trailer", "Clenched Teeth", "Oppressive Gloom", "Egmont Overture" — Kevin MacLeod ([incompetech.com](https://incompetech.com)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). "You Were My Brother (Live Orchestra)" — Matthew Pablo ([matthewpablo.com](http://www.matthewpablo.com)), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- **Türkçe karakter sesleri:** [Alania Turkish Synthetic Speech](https://huggingface.co/datasets/cloud0day3/alania-synthetic-speech-tr) — PatientDesk AI, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Seçilen kısa örneklerden Chatterbox Multilingual V3 (Resemble AI, MIT) ile yeni konuşma üretildi.
- **Mauser modeli:** ["Mauser Karabiner 98k"](https://sketchfab.com/3d-models/mauser-karabiner-98k-a77a31d9131f4c03a4f8733341b9a1cd) — dmronurrr, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Sadeleştirildi, malzemesi ve bazı parçaları değiştirildi; dürbünlü tüfekler de bu modelden türetildi.
- **Dönem silahlarının modelleri:** PPŞ-41 — [Euclid](https://sketchfab.com/Euclid), Mosin-Nagant — [everlastinggrey](https://sketchfab.com/everlastinggrey), Lee-Enfield — [toxcrewproductions](https://sketchfab.com/toxcrewproductions), Sten Mk II — [Connlan_Immure](https://sketchfab.com/Connlan_Immure), StG 44 — [danscrivy](https://sketchfab.com/danscrivy), Gewehr 43 — [rushe](https://sketchfab.com/rushe), MG 42 — [LVirolainen](https://sketchfab.com/LVirolainen), Luger P08 — [zdani98](https://sketchfab.com/zdani98), Webley — [cholmes2131](https://sketchfab.com/cholmes2131) (Sketchfab, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Ölçüleri, malzemeleri ve bazı parçaları değiştirildi.
- **Hareket yakalama:** askerlerin ve Cenk'in yürüyüşü, koşusu ve bekleyişi [CMU Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu) kayıtlarından (The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.); silahı hazır yürüyüş, çömelerek yürüyüş ve nişanda bekleyiş ["The 100STYLE Dataset"](https://zenodo.org/records/8127870) — Ian Mason, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Kayıtlar oyunun iskeletine aktarıldı, döngüye çevrildi; adım boyu, kalça yüksekliği ve gövde eğimi askerlere göre ayarlandı.

Ayrıca Poly Haven, MakeHuman, Thorsten-Voice, The Free Firearm Sound Library ve Musopen (CC0) ile Sonniss #GameAudioGDC ses kütüphaneleri kullanıldı. Tam liste oyunda **Emeği Geçenler** sayfasındadır.
