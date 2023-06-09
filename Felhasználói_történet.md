[Vissza](Home)
|     | USER      | STORY                                                                                      |
| --------- | --------- | ------------------------------------------------------------------------------------------ |
|     Főmenü      | AS A      | Felhasználó                                                                                |
|           | I WANT TO | Megnyitni a súgót                                                                          |
|           |           |                                                                                            |
|           | GIVEN     | Főmenüben vagyunk                                                                          |
|           | WHEN      | Rákattintok a súgó gombra                                                                  |
|           | THEN      | Megnyílik a súgó                                                                           |
|           |           |                                                                                            |
|           | AS A      | Felhasználó                                                                                |
|           | I WANT TO | Beállítani a csapatok és robotok számát                                                    |
|           |           |                                                                                            |
|           | GIVEN     | Főmenüben vagyunk                                                                          |
|           | WHEN      | Beírom a számot (2-4-ig)                                                                   |
|           | THEN      | Beállítódik a csapatok és robotok száma                                                    |
|           |           |                                                                                            |
|           | AS A      | Felhasználó                                                                                |
|           | I WANT TO | Elindítani a játékot                                                                       |
|           |           |                                                                                            |
|           | GIVEN     | Beállítottam a csapatok és robotok számát                                                  |
|           | WHEN      | Megnyomom a Játék indítása gombot                                                          |
|           | THEN      | Elindul a játék a belállított paraméterekkel                                               |
|           |           |                                                                                            |
|           | AS A      | Felhasználó                                                                                |
|           | I WANT TO | Kilépni                                                                                    |
|           |           |                                                                                            |
|           | GIVEN     | Fut a program                                                                              |
|           | WHEN      | Rányomok az ablak szélén lévő piros x-re                                                   |
|           | THEN      | Bezár a program                                                                            |
|           |           |                                                                                            |
|           | AS A      | Felhasználó                                                                                |
|           | I WANT TO | Nézőként részt venni                                                                       |
|           |           |                                                                                            |
|           | GIVEN     | Be van pipálva a "néző" doboz                                                              |
|           | WHEN      | Elindul a játék                                                                            |
|           | THEN      | Lesz egy "néző kör" minden kör végén                                                       |
| Játék     |           |                                                                                            |
| Irányítás |           |                                                                                            |
|           | I WANT TO | Balra lépni                                                                                |
|           |           |                                                                                            |
|           | GIVEN     | Kiválasztottam mozgás gomb lenyomása után a balra opciót                                   |
|           | WHEN      | Nincs a robotom és rakománya útjában semmi                                                 |
|           | THEN      | Balra lép a robot és a rakománya                                                           |
|           |           |                                                                                            |
|           | I WANT TO | Felfele lépni                                                                              |
|           |           |                                                                                            |
|           | GIVEN     | Kiválasztottam mozgás gomb lenyomása után a fel opciót                                     |
|           | WHEN      | Nincs a robotom és rakománya útjában semmi                                                 |
|           | THEN      | Fel lép a robot és a rakománya                                                             |
|           |           |                                                                                            |
|           | I WANT TO | Jobbra lépni                                                                               |
|           |           |                                                                                            |
|           | GIVEN     | Kiválasztottam mozgás gomb lenyomása után a jobbra opciót                                  |
|           | WHEN      | Nincs a robotom és rakománya útjában semmi                                                 |
|           | THEN      | Jobbra lép a robot és a rakománya                                                          |
|           |           |                                                                                            |
|           | I WANT TO | Lefele lépni                                                                               |
|           |           |                                                                                            |
|           | GIVEN     | Kiválasztottam mozgás gomb lenyomása után a le opciót                                      |
|           | WHEN      | Nincs a robotom és rakománya útjában semmi                                                 |
|           | THEN      | Le lép a robot és a rakománya                                                              |
|           |           |                                                                                            |
|           | AS A      | Játékos                                                                                    |
|           | I WANT TO | Balra fordulni                                                                             |
|           |           |                                                                                            |
|           | GIVEN     | A forgás gomb lenyomása után a balra opciót választottam, valamint van hely a rakománynak  |
|           | WHEN      | Rányomok a balra gombra                                                                    |
|           | THEN      | Elfordul balra 90 fokot a robot a rakományával együtt (ha van)                             |
|           |           |                                                                                            |
|           | I WANT TO | Jobbra fordulni                                                                            |
|           |           |                                                                                            |
|           | GIVEN     | A forgás gomb lenyomása után a jobbra opciót választottam, valamint van hely a rakománynak |
|           | WHEN      | Rányomok a jobbra gombra                                                                   |
|           | THEN      | Elfordul jobbra 90 fokot a robot a rakományával együtt (ha van)                            |
|           |           |                                                                                            |
|           | I WANT TO | Felkapcsolni egy dobozra                                                                   |
|           |           |                                                                                            |
|           | GIVEN     | A dobozfelé néz a játékos és nincs más csapatnak már rákapcsolódott robotja                |
|           | WHEN      | Felkapcsol gombra rányom                                                                   |
|           | THEN      | Felcsatlakozik a dobozra a robot                                                           |
|           |           |                                                                                            |
|           | I WANT TO | Lekapcsolni egy dobozról                                                                   |
|           |           |                                                                                            |
|           | GIVEN     | Felkapcsolódva van egy dobozra                                                             |
|           | WHEN      | Lekapcsol gombra rányom                                                                    |
|           | THEN      | Lecsatlakozik a dobozról                                                                   |
|           |           |                                                                                            |
|           | I WANT TO | Összekapcsolni két dobozt                                                                  |
|           |           |                                                                                            |
|           | GIVEN     |  A doboz felé néz és egy másik játékos is összecsatlakoztat mellette                       |
|           | WHEN      | Rányom az összekapcsol gombra és kiválasztottam a két dobozt                               |
|           | THEN      | A két doboz összekapcsolódik                                                               |
|           |           |                                                                                            |
|           | I WANT TO | Szétkapcsolni két dobozt                                                                   |
|           |           |                                                                                            |
|           | GIVEN     | Az egyik doboz fele néz                                                                    |
|           | WHEN      | Szétkapcsol gombra rányom és kiválasztottam a két összekapcsolt dobozt                     |
|           | THEN      | Szétkapcsolja a két dobozt                                                                 |
|           |           |                                                                                            |
|           | I WANT TO | Leadni egy feladatot                                                                       |
|           |           |                                                                                            |
|           | GIVEN     | Egy feladatnak a dobozaihoz van kapcsolva, a kijáratban                                    |
|           | WHEN      | Belép a kijáratba a feladatnak megfelelő dobozokkal                                                                    |
|           | THEN      | A kijárat feldolgozza a dobozakat és megfelelő pontot kap a játékos csapat                 |
|           |           |                                                                                            |
|           | I WANT TO | Kiütni egy blokkot                                                                         |
|           |           |                                                                                            |
|           | GIVEN     | Van blokk a robotom mellett                                                                |
|           | WHEN      | A tisztít akciót használtam x-szer ugyanarra a blokkra                                     |
|           | THEN      | Eltűnik a blokk, és a csapatunk kap pontokat.                                              |
|           |           |                                                                                            |
|           | I WANT TO | Megnézni a térképet                                                                        |
|           |           |                                                                                            |
|           | GIVEN     | Nem járt le a köröm ideje                                                                  |
|           | WHEN      | Megnyomom a térkép gombot                                                                  |
|           | THEN      | Megnyílik a robotom térképe                                                                |
|           |           |                                                                                            |
|           | I WANT TO | Várakozni                                                                                  |
|           |           |                                                                                            |
|           | GIVEN     | Nem járt le a köröm ideje                                                                  |
|           | WHEN      | Megnyomom a várakozás gombot                                                               |
|           | THEN      | A robotom nem csinál semmit és vége a körömnek                                             |
| Néző      |           |                                                                                            |
|           | AS A      | Néző                                                                                       |
|           | I WANT TO | Megnézni a térképet                                                                        |
|           |           |                                                                                            |
|           | GIVEN     | A néző köre van                                                                            |
|           | WHEN      | Elkezdődik a kör                                                                           |
|           | THEN      | Látom a térképet                                                                           |
|           |           |                                                                                            |
|           | I WANT TO | Folytatni a játékot                                                                        |
|           |           |                                                                                            |
|           | GIVEN     | A néző köre van                                                                            |
|           | WHEN      | Megnyomom a folytatás gombot                                                               |
|           | THEN      | Folytatódik a játék                                                                        |