#Nyomkövetés alapú fotó böngésző

##Feladat
A cél egy olyan mobil alkalmazás megvalósítása, amely lehetőséget ad GPS koordinátákkal ellátott fényképek készítésére, címkézésére (vagy kategóriákba sorolására), és azok tárolására. Az alkalmazásból lehet a tárolt képeket böngészni, keresni címke (vagy kategória), illetve térbeli pozíció (kezdőpont és sugár, vagy terület kijelölés) alapján.

##Felhasználandó technológiák
###Alkalmazás
Az alkalmazás a Xamarin keretrendszerben, C# nyelven kerül megvalósításra. A Xamarin keretrendszer kereszt-platform megvalósítást tesz lehetővé a .NET keretrendszer felhasználásával, így a kódjainkat újra felhasználhatjuk Android, iOS és Windows Phone alkalmazás készítéséhez is.
Az alkalmazás a .NET 4.5 eszközeinek és a C# 6 nyelvi elemeinek segítségével készül.

Az alkalmazás első sorban Android operációs rendszerre készül el, de grafikai felület a Xamarin.Forms csomag használatával készül, így az alkalmazáslogika mellett ez is nagy részben újra felhasználható lesz a más platformokra történő megvalósításhoz. A Xamarin.Forms csomag használata miatt az alkalmazás az Android 4.0.1 és későbbi verzióit támogatja majd.
Az Android-os megvalósításhoz szükséges eszközöket a Xamarin.Android csomag biztosítja.

Az alkalmazás lokális adatbázisa SpatiaLite-al készül. A SpatiaLite egy olyan térinformatikai bővítmény az SQLite adatbázishoz, amely vektoros geoadatbázis funkcionalitást biztosít.
Mivel a SpatiaLite kereszt-platform implementációként nem elérhető C# nyelven, ezért valamelyik hozzá készült binding library-t fogom használni. Ez természetesen nem lesz újra felhasználható a platformok között, viszont a Xamarin.Forms DependencyService nevű Service Locator-át használva könnyedén elérhetővé tehetjük az egyes platformokhoz készült binding library-ket megosztott kódból is. Így mindig az aktuális platform megvalósítását fogja használni az alkalmazás.

###Verziókövetés és projekt menedzsment
A projekt menedzsmentje a GitHub segítségével történik. A verziókövetéshez szintén ezt használom.

###Fejlesztői környezet
A fejlesztéshez a Xamarin keretrendszerhez készült Xamarin Studio legfrissebb verzióját használom.

##Architektúra
A rendszer MVVM architektúrában fog megvalósulni. A Modellben (Model) találjuk az alkalmazás "logikáját",
a Nézetben (View) a grafikus felület kerül megvalósításra, a Nézetmodellben (ViewModel) pedig a modellben lévő változásokat fogjuk nyomon követni. Mivel az alkalmazás a Xamarin.Forms csomag felhasználásával készül, ezért kereszt-platform formában kerül megvalósításra a Model, a Nézet és a Nézetmodell is. Ezáltal a megírt kód több platformon is újra felhasználhatóvá válik.

##Tervezett funkcionalitás
Az alkalmazásban a következő funkciók lesznek elérhetőek:
- Fénykép készítése
- Fénykép mentése GPS pozícióval (amennyiben a felhasználó engedélyezte)
- Címke hozzáadása fényképhez
- Készített fényképek böngészése
- Készített fényképek közötti keresés címke alapján
- Készített fényképek közötti keresés térbeli pozíció alapján (kezdőpont és sugár megadásával)

##Tervezett osztályok
A következő osztályokra lesz szükség a megvalósításhoz:
- **App** osztály  
Ez az osztály fogja betölteni a kezdő oldalt és a szükséges szolgáltatásokat.
- **Gallery** osztály  
Ez az osztály lesz a felelős a tárolt képek megjelenítéséért. Modell, Nézet és Nézetmodell is szükséges.
    Ellátja a képek listázásának, szűrésének és az egyes képek betöltésének feladatát.
- **Camera** osztály  
Ezt az osztály használjuk az eszköz fényképezőjének bekapcsolására és a szolgáltatás használatához. Modell, Nézet és Nézetmodell is szükséges.
    Gondoskodik a képek készítéséről és adatbázisba mentéséről.
- **DatabaseService** osztály  
Ez az osztály lesz a felelős az adatbázis és az adatbázis-kapcsolat létrehozásáért és az adatbázis-műveletek végrehajtásáért.

##Felhasználói esetek
![UseCase diagram](https://github.com/tamasszadvari/TraceableGalleryApp/blob/master/Usecasediagram1.png)

##Képernyő drótváz terv
A főképernyő drótváz terve. Innen elérhető a kamera modul elindítása, a készített képek listázása és szűrése.  
![wireframe](https://github.com/tamasszadvari/TraceableGalleryApp/blob/master/gallery_screen.PNG)  
  
Egy kiválasztott kép megjelenítésének drótváz terve. Itt látszódnak a képhez adott címkék, illetve új címkét tudunk hozzáadni a képhez.  
![wireframe2](https://github.com/tamasszadvari/TraceableGalleryApp/blob/master/wireframe2.PNG)