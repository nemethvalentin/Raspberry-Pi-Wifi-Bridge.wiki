# Raspberry Pi Wifi Bridge
***
## Az ötlet
Azért esett arra a választásom, hogy egy Wifi Bridge-t fogok készíteni a Raspberry Pi-ból, mert ennek gyakorlati hasznát is élvezni tudom az itthoni környezetemben. Itthon a számítógépemhez nem tudok kábeles internetet csatlakoztatni a Routertől való távolság miatt, ezért mindig Wifi használatára kényszerülök. Habár a vezeték nélküli kapcsolattal sincsen gondom, a vezetékes kapcsolat stabilabb és megbízhatóbb internetkapcsolatot tud szolgáltatni, mint a vezeték nélküli. Ezért is döntöttem úgy, hogy megragadom az alkalmat, és elkészítek egy saját eszközt, amellyel a beérkező Wifi jelet Ethernet kábelen keresztül tudom továbbítani a számítógépbe.
## A hardver
A feladat elkészítéséhez egy Raspberry Pi 3 B+ modellt használtam.
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/p1080x2048/104748776_2509655542678795_4325150049608521584_n.jpg?_nc_cat=103&_nc_sid=b96e70&_nc_ohc=k38zP4CVfOkAX8klDR5&_nc_ht=scontent-vie1-1.xx&_nc_tp=6&oh=27cb6520fbc6118c18eb9c328b26a8ee&oe=5EF0801F)
Ezen kívül semmi egyéb kiegészítő hardverre nem volt szükség az elkészítéséhez, kivéve egy ethernet kábel, valamint az olyan alapvető dolgok, mint egy monitor, egy billentyűzet és egy egér. A Raspberryre a Raspbian operációs rendszert telepítettem, az adatok tárolásáról pedig egy 32GB-os microSD kártya gondoskodik. A 3B+ modellben van egy beépített Wifi
modul, így nem volt szükséges egy Wifi dongle vásárlására a Bridge elkészítéséhez. Minden előfeltétel megvolt, hogy elkezdődjön a projekt lényegi része, a Raspberry Pi beállítása, hogy képes legyen a Wifi jelet Ethernetté átalakítani.
![A Raspberry kinézete a szükséges perifériákkal csatlakoztatva](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/104827079_708404393307555_2971020894974228189_n.jpg?_nc_cat=108&_nc_sid=b96e70&_nc_ohc=Xeeeu-pFOXYAX-taVT1&_nc_ht=scontent-vie1-1.xx&oh=b11f722cde8a43d28d53a0517abd4316&oe=5F14684C)

A képen konfiguráció közbeni állapotában látható a Raspberry Pi, az összes szükséges perifériával és csatlakozóval ellátva.(tápellátás, HDMI kábel, USB egér/billentyűzet, Ethernet kábel)
## A szoftver
A projekt megvalósítása egy terminálon keresztül történt, amely hasonló a Windows-os commander-hez. Itt a megfelelő parancsok beírásával létrehoztam a Wifi Bridget. 

Először is szükség volt a dnsmasq nevű csomag telepítésére. Ezt használtam a legtöbb lépés megvalósítására. Ez a csomag egyaránt működik DHCP-kiszolgálóként és DNS-kiszolgálóként is. Arra használtam, hogy IP-címeket rendeljek hozzá, és DNS-kéréseket dolgozzak fel a Raspberry Pi-on keresztül. 

Amennyiben az operációs rendszer telepítése után nem állítottuk be a Wifi kapcsolatunkat, ezt a lépést is meg kell tenni, mielőtt tovább haladunk a projekttel. Én ezt már korábban beállítottam, így ezzel nem kellett foglalkoznom.

A következő lépés az eth0 interfész beállítása volt. Egy statikus IP-címet kellett neki adnom. Ennek megvalósításhoz módosítanom kellett a dhcpcd.conf fájlt, majd menteni a változtatásokat. A mentés után érdemes újraindítani a dhcpcd szolgáltatást, hogy biztosan érvényesüljenek a változtatások.

Ezután a dnsmasq konfigurálása következett, ám mielőtt ebbe belekezdtem volna elmentettem az alapbeállítást egy másik fájlba, hogy bármikor vissza tudjam állítani. Mikor ezzel megvoltam a dnsmasq.conf fájlba bele kellett írnom a szükséges sorokat, például, hogy melyik interfészt használja, milyen IP-címről várja a jelet, a szerver címét és még egyéb dolgokat.

Ennek végeztével a tűzfalat kellett beállítani, mégpedig azért, hogy átengedje az adatforgalmat az eth0 és a wlan0 interfészek között. Ahhoz, hogy ezt elérjem, először engedélyeznem kell az ipv4 IP-továbbítást, amit a sysctl.conf fájlban tehetek meg. Most, hogy az ipv4 továbbítás engedélyezve van, konfigurálhatom a tűzfalat úgy, hogy új szabályokat adok meg neki IP-táblák segítségével. A változtatásokat el kell mentenem, hogy ne tűnjenek el a következő indítás után.

Az utolsó lépésként meg kellett oldanom, hogy indításnál betöltse ezt a fájlt a Raspberry, hogy már indításkor használható legyen Wifi Bridgeként. Ehhez az rc.local fájlt kellett módosítanom, majd mikor ezzel készen voltam, csak újra kellett indítanom a dnsmaq szolgáltatást, majd a Raspberryt.

## Működése
Miután csatlakoztattam a számítógépbe az Ethernet kábelt, az szinte azonnal érzékelte a hálózatot, és sikerült internetelérést biztosítania. 
![](https://scontent.xx.fbcdn.net/v/t1.15752-0/p280x280/104844239_950279702076699_5347542062264571778_n.png?_nc_cat=103&_nc_sid=b96e70&_nc_ohc=kKed2JEtNS4AX_SipbC&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=4aa10f40e5576ecd200453be0a598249&oe=5F162885)
![](https://scontent.xx.fbcdn.net/v/t1.15752-0/p280x280/104846401_600479410574432_2085500696369012731_n.png?_nc_cat=100&_nc_sid=b96e70&_nc_ohc=9sunWPViNoEAX-iJYEj&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=c6b8e74fcdd206b9216aa220c0210086&oe=5F1768E5)

Habár ezzel a projekt célja megvalósult, mégsem mondható teljesen sikeresnek a végeredmény. Ugyanis a Raspberry Pi-ba alapvetően beleintegrált Wifi modul nem képes túl gyors internetet továbbítani a számítógépnek. Összehasonlításként futtattam mind a Wifi kapcsolattal, mind az Ethernettel egy Speedtestet, hogy látszódjon a különbség.
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/105366463_271757233938515_6898466186045517474_n.png?_nc_cat=111&_nc_sid=b96e70&_nc_ohc=0c5fFj52CoUAX-vqMi1&_nc_ht=scontent-vie1-1.xx&oh=8e9d60751c4b9293d613d4fd0eb48de3&oe=5F14D273) 
![](https://scontent.xx.fbcdn.net/v/t1.15752-9/104618321_299312494533226_387057152792824846_n.png?_nc_cat=111&_nc_sid=b96e70&_nc_ohc=FOhQn7rBLa8AX9p6NNi&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=5c88bf836ddc3343fc21ff827aed92b7&oe=5F173417)

Felül látható a kábeles kapcsolattal mért eredmény, alul pedig a Wifi-vel mért. Habár a ping és a feltöltési sebesség egész jó eredményt mutat, a letöltési sebességnél hatalmas a különbség a Wifi javára. 

## Fejlesztési lehetőség
Erre a problémára jó megoldás lehet egy USB-s adapter vásárlása a Raspberry Pi-hoz, amely megnövelné a továbbítható internet sebességét. Amennyiben megvásárolom az adaptert és be üzemelem a Raspberrybe, valószínűleg stabilabb és gyorsabb internet elérésem lesz, mint ha közvetlenül a Wifi-re csatlakoznék, így a projekt megvalósításának sikeressége eléri a kívánt állapotot.

## Összegzés
A projekt megvalósítása összességében nagyon hasznos volt számomra. Megismerkedtem a Raspberry Pi-al, a Raspbian operációs rendszerrel, valamint a parancssoros kódolásban is szereztem ismereteket, amik szintén jól jöhetnek a későbbiek során. Ezen kívül a GitHubot is megtanultam valamilyen szinten kezelni, ami akár a későbbi együttműködést igénylő feladatoknál, vagy a a munkahelyemen is jól jöhet.