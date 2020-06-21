# Raspberry Pi Wifi Bridge
***
## Az ötlet
Azért esett arra a választásom, hogy egy Wifi Bridge-t fogok készíteni a Raspberrymből, mert ennek gyakorlati hasznát is élvezni tudom az itthoni környezetemben. Itthon a számítógépemhez nem tudok kábeles internetet csatlakoztatni a Routertől való távolság miatt, ezért mindig Wifi használatára kényszerülök. Habár a vezeték nélküli kapcsolattal sincsen gondom, a vezetékes kapcsolat stabilabb és megbízhatóbb internetkapcsolatot tud szolgáltatni, mint a vezeték nélküli. Ezért is döntöttem úgy, hogy megragadom az alkalmat, és elkészítek egy saját eszközt, amellyel a beérkező Wifi jelet Ethernet kábelen keresztül tudom továbbítani a számítógépbe.
## A hardver
A feladat elkészítéséhez egy Raspberry Pi 3 B+ modellt használtam.
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/p1080x2048/104748776_2509655542678795_4325150049608521584_n.jpg?_nc_cat=103&_nc_sid=b96e70&_nc_ohc=k38zP4CVfOkAX8klDR5&_nc_ht=scontent-vie1-1.xx&_nc_tp=6&oh=27cb6520fbc6118c18eb9c328b26a8ee&oe=5EF0801F)
Ezen kívül semmi egyéb kiegészítő hardverre nem volt szükség az elkészítéséhez, kivéve egy ethernet kábel, valamint az olyan alapvető dolgok, mint egy monitor, egy billentyűzet és egy egér. A Raspberryre a Raspbian operációs rendszert telepítettem, az adatok tárolásáról pedig egy 32GB-os microSD kártya gondoskodik. A 3B+ modellben van egy beépített Wifi
modul, így nem volt szükséges egy Wifi dongle vásárlására a Bridge elkészítéséhez. Minden előfeltétel megvolt, hogy elkezdődjön a projekt lényegi része, a Raspberry Pi beállítása, hogy képes legyen a Wifi jelet Ethernetté átalakítani.
![A Raspberry kinézete a szükséges perifériákkal csatlakoztatva](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/104827079_708404393307555_2971020894974228189_n.jpg?_nc_cat=108&_nc_sid=b96e70&_nc_ohc=Xeeeu-pFOXYAX-taVT1&_nc_ht=scontent-vie1-1.xx&oh=b11f722cde8a43d28d53a0517abd4316&oe=5F14684C)

A képen konfiguráció közbeni állapotában látható a Raspberry Pi, az összes szükséges perifériával és csatlakozóval ellátva.(tápellátás, HDMI kábel, USB egér/billentyűzet, Ethernet kábel)
## A szoftver
A projekt megvalósítása egy terminálon keresztül történt, amely hasonló a Windows-os commander-hez. Itt a megfelelő parancsok beírásával létrehoztam a Wifi Bridget. Először is szükség 