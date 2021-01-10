# Welcome to the AstroPlatform4Fastronik wiki!

Chciałbym tutaj opisać moje zmagania przy budowie platformy do astrofotografii. Również na wstępie chciałbym podziękować Panu Januszowi Wiland za pomoc i rady podczas budowy samego Fastronika - [astrojawil.pl](http://astrojawil.pl).

## Gotowy montaż:

[![Motor mount for Fastronik](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw1mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw1.jpg)

## Działanie montażu:

[Motor working on Fastronik](https://drive.google.com/file/d/1tWij-xcTLggVMSjhZzpmOW8Q1Q9tG-o7/view?usp=sharing)

Poniżej zamieszczam listę podzespołów, które wykorzystałem do budowy tego zestawu. Podane ceny są orientacyjne, mam świadomość, że można je dostać taniej kupując na azjatyckich serwisach. Mi zależało na czasie i żeby w miarę sprawnie to złożyć.

## Lista podzespołów i elementów:

1. Projekt [Fastronik](http://astrojawil.pl/blog/moje-urzadzenia/fastronik)

2. [ESP8266 NodeMCU v2 - Cena 40zł](https://botland.com.pl/moduly-wifi/4450-modul-wifi-esp8266-nodemcu-v2-4mb-5903351241328.html)         

3. [BYJ28 48 5V + ULN2003 – Cena 11zł](https://botland.com.pl/silniki-krokowe/3480-silnik-krokowy-z-przekladnia-28byj-48-5v-01a-003nm-ze-sterownikiem-uln2003-5903351241458.html)
4. [Czterokanałowy moduł radiowy 433 MHz + pilot – Cena 16zł](https://botland.com.pl/moduly-radiowe/16729-czterokanalowy-modul-radiowy-433-mhz-pilot.html)
5. Plytka drukowana 20x14, opornik 220Ohm, dioda Led
6. [Obudowa Kradex Z54JH](http://www.rutronic.eu/index.php/oferta/obudowy_kradex/hermetyczne/z54jh-detail)

7. pktriggercord - [Program do obsługi Pentax K-R](https://pktriggercord.melda.info/)

8. Program do obsługi ESP8266 [partofthething](https://github.com/partofthething/startracker), 
zmodyfikowany o obsługę odbiornika radiowego.          
9. [Śruba napędowa trapezowa M8/1MM – L300MM Cena 40zł](https://poltech24.pl/sruba-trapezowa-nierdzewna-tr8x1-l300mm-nakretka-p-1834.html)

10. [Nakrętka z kasowaniem luzu Cena 9zł](https://poltech24.pl/nakretka-z-kasowaniem-luzu-tr8x1-reprap-drukarka-p-2032.html)

11. Śruba 2*M6*120mm – stabilizacja płytki z silnikiem krokowym, mocowanie śruby napędowej

12. Śruba 2*M6*35mm – mocowanie śruby napędowej

13. [Sprzęgło bez-luzowe – Cena 8zł](https://poltech24.pl/sprzeglo-bezluzowe-elastyczne-cnc-rs-d20l25-5x8-mm-zaciskane-srubami-imbusowymi-p-1401.html)

14. Powerbank XIAOMI 20000mAh, 2*USB 5V

15. Laser zielony – Cena 15zł

## Odległość śruby napędowej od średnicy zawiasów.

Największym wyzwaniem była dla mnie budowa samego Fastronik-a i równomierne przykręcenie zawiasów jak i montaż śruby napędowej. 

Podchodziłem do tego dwa razy. Najpierw powstała wersja z sterowaniem ręcznym, ale po testach stwierdziłem że jednak ekspozycje są męczące i wygodniej było by tym wszystkim kierować jednak z pokoju, gdy cały sprzęt rozstawiony na balkonie.

Kolejną kwestią, którą starałem się ogarnąć jest odległość śruby M6 (w moim przypadku trapezowej M8) od średnicy zawiasów i czemu w przypadku Fastronika wynosi ona 114,3mm (Przy Fastronie 4, wychodzilo chyba 22.856mm).

Chyba nie rozumiałem poniższego wzoru:

       X = 13713,4 * 1 mm/60sec.

i skąd się wzięłą wartość 13713,4.

Ponieważ doba gwiazdowa 86 164 sekund to jest to 86 164/60 = 1436,07 minut. 
Zakładając teraz, że obracamy śrubą o jeden obrót na minutę to musimy w ciągu doby gwiazdowej obrócić  śrubę 1436,07 razy, 
a ponieważ skok gwintu ma 1mm zatem obwód wynosi 2 x PI x R.

Czyli R = 1436,07 / (2xPI) = 228,6 mm

Jest to odległość śruby napędowej od średnicy zawiasów dla FASTRONa 4. Dla FASTRONIKa, którego ramię jest dwa razy mniejsze czyli 114,3mm tą samą śrubą kręcimy ale dwa razy wolniej, czyli 1 obrót na DWIE minuty.

## PRIOJEKT PŁYTKI.

Tutaj chciałbym wyjaśnić, iż nie mam wiedzy elektronicznej, dlatego nie zamieszczam schematu płytki drukowanej, a tylko zdjęcia poglądowe z przykładem rozmieszczenia połączeń.

### Dolna część płytki:

[![Dolna część płytki](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw5mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw5.jpg)

### Górna część płytki

[![Górna część płytki](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw6mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw6.jpg)

OPIS połączeń na płytce: 

D1 – odczytywanie wartości przy wciśnięciu przycisku A na pilocie. 
Przytrzymanie tego klawisza przy podłączaniu zasilania z powerbanku, powoduje że silnik nie cofa do pozycji startowej.

D4 – podłączenie diody przez opornik 220Ohm. Świeci się stale podczas obrotu śruby do pozycji startowej. 
Miga przy ekspozycji i wyliczaniu obrotu o dany krok.

D5, D6, D7, D8 – Sterowanie silnikiem krokowym wykorzystując układ ULN2003

GND – Podłączenie masy do modułu radiowego, do diody Led

3.3V – zasilanie modułu radiowego

## Finalny projekt:

**Widok płytki z sterownikiem silnika krokowego:**

[![Widok płytki z sterownikiem silnika krokowego](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw8mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw8.jpg)

**Widok z góry na montaż śruby napędowej:**

[![Widok z góry na montaż śruby napędowej](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw9mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw9.jpg)

**Widok całości z silnikiem krokowym:**

[![Widok astronikiem z silnikiem krokowym](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw2mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw2.jpg)

**Dolna część montażu śruby napędowej:**

[![Dolna część montażu śruby napędowej](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw4mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw4.jpg)

**Płytka z przymocowanym silnikiem krokowym do prowadnic:**

[![Płytka z przymocowanym silnikiem krokowym do prowadnic](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw7mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw7.jpg)

**Złożony zestaw podzespołów:**

[![Złożony zestaw podsespołów](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw3mini.jpg)](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Images/zlozonyZestaw3.jpg)

## BATCHOWKA do uruchomienia rejestrowania zdjeć przez lustrzanke Pentax K-r. 

Należy ściągnąć pktriggercord i rozpakować zawartość archiwum do katalogu, dodać katalog do zmiennej PATH, oraz utworzyć odpowiednie katalogi do zapisu zdjęć. Lustrzanka K-r jest podłączona do komputera przez 4m kabel usb.

[pkr1600b.bat](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Scripts/pkr1600b.bat)

### **Opis:**
Powyższy skrypt rejestruje w katalogu OUT1600 serie zdjęć o maskach ASTRO1*.PEF, ASTRO2*.PEF oraz ASTRO_D1*.PEF, ASTRO_D2*.PEF dla darków.
* z jakością ustawioną w aparacie na 3 (maksymalna dla Pentax K-r) [F]
* ilość klatek rejestrowanych [F]
* odstęp pomiędzy rejestrowaniem klatek [d]
* przysłona [a]
* iso [i]
* czas otwarcia migawki [t]

**Inne:**
* rundll32.exe cmdext.dll,MessageBeepStub - dźwiek BeepStup
* rundll32 user32.dll,MessageBeep - dźwięk Beep

## WYKORZYSTANY KOD PROGRAMU z [partofthething](https://github.com/partofthething/startracker) (ZMODYFIKOWANY O OBSŁUGĘ MODUŁU RADIOWEGO)

[Astromount for Fastronik](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Arduino/astromount.ino)

# Przykładowe zdjęcia z zmontowanej platformy:

2020_11_18_1600_60 - zdjęcie Galaktyka M31 (ANDROMEDA), widoczne chmury, iso 1600, lączny czas ekspozycji 172sek

[2020_11_18_1600_60.jpg](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Photos/2020_11_18_1600_60.jpg)

2020_11_15_3200_30- gwiazdozbiór Łabędź (DENEB), widoczne chmury, iso 3200, lączny czas ekspozycji 240sek

[2020_11_15_3200_30.jpg](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Photos/2020_11_15_3200_30.jpg)

2020_11_21_Mat2- gwiazdozbiór Łabędź (DENEB), iso 1600, czas ekspozycji 60sek, lączny czas ekspozycji 470sek

[2020_11_21_Mat2.jpg](https://github.com/MosEisleyPL/AstroPlatform4Fastronik/blob/master/Photos/2020_11_21_Mat2.jpg)

### PPROBLEMY I PLANOWANE ZMIANY:

* Czasami podłączenie zasilania należy wykonać dwukrotnie. Nie wiem czemu tak się dzieje.
* Dołożenie podgrzewania obiektywu lustrzanki, zapobiegając oszronienie w mroźne dni - drut lantanowy.
* Wykorzystanie modułu Wifi w ESP8266 i postawienie strony www z dodatkowymi informacjami.
