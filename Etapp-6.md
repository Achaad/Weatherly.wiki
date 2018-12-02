| Ülesanne  | Etapp | Punktid |
| --------  | ----- | ------- |
| Päringute arvu ja mahu piiramine | 6. | 6p
| Automaattestid | 6. | 6p
| Jõudlustestid | 6. | 6p
|Kokku| Punkte| 18p |

# Päringute arvu ja mahu piiramine


# Automaattestid

Kasutades Selenium Webdriverit kirjutati tested, mis katavad kogu back-end funktsionaalsuse ja ka osa front-end funktsionaalsuset.

Testid: https://github.com/Achaad/Weatherly/blob/master/src/main/java/com/weatherly/demo/services/UnitTests.java

Kõik testid testid läksid viimase commiti järgselt läbi.

# Jõudlustestid

## Testid enne optimiseerimist:
loadimpact.com lehel weatherly.me:

#### Test 1
5 minutit, aina kasvav kasutajate arv(stress test). Kõige tihedamal hetkel tehakse 9 küsimist sekundis, keskmiselt 7 küsimist sekundis. Keskmine ooteaeg: 75 ms, suurim ooteaeg: 91 ms.

![eeltest1](https://user-images.githubusercontent.com/43058562/49154681-bf138d00-f321-11e8-82ac-bd84bd531f25.JPG)

##### Pärast optimisatsiooni:
[[images/test1.png]]
Keskmine ooteaeg: 75 ms
Suurim ooteaeg: 77 ms



#### Test 2
5 minutit, pidevalt suur kasutajate arv(load test). Üsna järjepidev 8 küsimist sekundis. Keskmine ooteaeg: 76 ms.
Suurim ooteaeg: 175ms. Selle testi puhul oli huvitav see, et kõige suurema koormusega ajal probleeme polnud, kuid kui kasutajad lahkusid, suurenes küsimise aeg märkimisväärselt.

![eeltest2](https://user-images.githubusercontent.com/43058562/49154780-0437bf00-f322-11e8-9801-a82b9dbae824.jpg)

##### Pärast optimisatsiooni:
[[images/test2.png]]
Keskmine ooteaaeg: 75 ms
Suurim ooteaeg: 76 ms
Võrreldes eeltestiga suurenes rakenduse stabiilsus ja ooteaeg ei suurenenud.



#### Test 3
3 minutit, simuleerib järsku kasutajate arvu suurenemist (spike test). Tippajal keskmiselt 8 küsimist sekundis. Keskmine ooteaeg: 92ms, suurim ooteaeg: 1,29 s. Enne massilist kasutajate tulekut hüppas ooteaeg korraks väga kõrgele. Kasutajate massiline pealetulek suurendas ooteaega veidi ning see ajakasv kestis kuni peaaegu lõpuni välja. Lõpus normaliseerus ooteaeg.

![eeltest3](https://user-images.githubusercontent.com/43058562/49154786-06018280-f322-11e8-8872-a479a68e8c08.jpg)

##### Pärast optimisatsiooni:
[[images/test3.png]]
Keskmine ooteaeg on stabiilselt 76 ms. Külastajate arvu suurenemine ei mõjutanud rakenduse tööt.
