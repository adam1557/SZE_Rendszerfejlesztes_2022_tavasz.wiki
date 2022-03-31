# Könyvtári rendszer - Projekt útmutató
Útmutató, mely központi forrásként és segítségként szolgál a csapatnak, a projekttel kapcsolatos információkről, bizonytalanságokról, életciklus fázisokról és definíciókról.

## Általános, absztrakt folyamatkeretrendszer
A projektet megalapozó, annak előrehaladását biztosító általános tevékenységek felsorolása, vizualizálása.

### Általános főtevékenységek
Általános főtevékenységek (general activities), melyek elengedhetetlenek a projekt során.

1.	Kommunikáció
2.	Tervezés
3.	Modellezés
4.	Implementálás
5.	Telepítés

### Általános résztevékenységek
Általános résztevékenységek (general actions) az egyes főtevékenységekre lebontva.

[Ábra](../blob/main/2.%C3%B3ra/miro/altalanos_folyamatkeretrendszer.jpg) [✍](https://miro.com/welcomeonboard/S3R0Vkh3MURGUlpaUHdyUlRENGZZYWZZSFdoSzJNM21kUHo3WWwycUlBQk1MR1JzSVR2d3dPdUJHUTdBVkpJcXwzNDU4NzY0NTE5MzEwNjE3ODAx?invite_link_id=678910899248)

#### 1. Kommunikáció
- követelmények meghatározása
#### 2. Tervezés
- szükséges források beazonosítása
- fejlesztési feladatok körvonalazása
- fejlesztési termékek meghatározása
- kockázatok áttekintése
- menetrend felállítása
#### 3. Modellezés
- modellek, központi elemek meghatározása
- tervek ekészítése a modelleken alapulva
- tervek felülvizsgálata, módosítása, finomítása
#### 4. Implementálás
- az elkészült tervek implementálása
- az elkészült kód tesztelése
#### 5. Telepítés
- az elkészült rendszer eljuttatása a megrendelőhöz
- megrendelői és felhasználói visszajelzések kiértékelése

### Általános feladathalmazok, általános kockázatok
Általános feladathalmazok (general task sets) az egyes résztevékenységek alatt, továbbá a tevékenység potenciális kockázatainak, akadályainak és kihivásainak szemléltetése vizuális formában.

## Konkrétumok

### 1. Kommunikáció
#### Kapcsolatteremtés a megrendelővel
**Megrendelő ismertette a problémát**: A könyvtárban jelenleg sok a manuális, ismétlődó, monoton folyamat, mely egyben a szolgáltatásokat és a munkakörülményeket érintő rugalmatlanságot és a magas hibafaktor meglétét is jelenti.

#### Célok megértése
- **Projekt célja**:
<br/>Olyan informatikai rendszer megtervezése és kiépítése, melynek központjában a könyvtár üzemeltetői és döntéshozóinak célja áll, miszerint meg kell könnyíteni a könyvtárba járó és a könyvtárban dolgozó emberek mindennapi nehézségeit. Gördülékennyé és egyértelművé kell tenni a könyvek kereshetőségét, kikölcsönzésének módjait, lefoglalását, azok státuszának nyomon követését, visszavételének körülményeit, illetve az ezekkel járó adminisztratív munkák leegyszerűsítését és automatizálását.<br/><br/>Továbbá az egyéb szolgáltatások nyújtását, mint például a számítógép elérés, nyomtatás, szkennelés, selejtezett könyvek megvásárlásának lehetőségeit az olvasók számára az előre definiált szabályok szerint biztosítani.<br/><br/>A célok elérésével egy olyan szolgáltatás funkcióhalmaz az elvárt, mely rugalmas, egyértelmű, könnyen használható és elrejti a komplexitást növelő részleteket a rendszert igénybe vevő és azzal dolgozó emberek elől.

- **Kik az érdekeltek?**:
<br/>A megrendelő (Fiktív Könyvtár) üzemeltetői, döntéshozói akik a projektet elindították és támogatják, továbbá a könyvtárban dolgozó alkalmazotti felhasználók, a könyvtári felhasználók (könyvtárba járó olvasók, felhasználók és a könyvtár szolgáltatásait távolról igénybe vevő felhasználók).

### 2. Tervezés

#### Ötletek

[Könyvtárműködés](../blob/main/2.%C3%B3ra/k%C3%A9zzel%20k%C3%A9sz%C3%ADtett%20rajzok,modellek,tervek/konyvtarMukodes_v01.docx)


[Könyvtárhasználati szabályzat](https://www.vmk.hu/_upload/editor/Alapdokumentumok/Konyvtarhasznalati_szabalyzat_20180801.pdf)

[Olvasójegy típusok](https://lib.unideb.hu/hu/olvasojegy-tipusok)
### 3. Modellezés
Lásd: [Fejlesztési termékek](Fejlesztési-termékek)

# Glossary
- **Fiktív Könyvtár**: Egy fiktív városi könyvtár neve.
- **Megrendelő**: A Fiktív Könyvtár üzemeltetői, döntéshozói akik a projektet elindították és támogatják.
- **Könyvtári felhasználók**: A könyvtárba járó olvasók és a könyvtár szolgáltatásait távolról igénybe vevő személyek.
- **Alkalmazotti felhasználók**: A könyvtárban dolgozó személyek (például: könyvtáros).
- **Automatizált felhasználó**: Gépi felhasználó, ami a rendszer nevében operál az automatizált tevékenységek esetén.
- **Könyvkölcsönzés**: Könyv ideiglenes elvitele a könyvtárból, meghatározott időre és feltételek mellett.
- **Könyvfoglalás**: Kölcsönzési igény azokra a példányokra, amik a könyvtárban vannak az adott pillanatban és kölcsönzésre alkalmassá lettek nyilvánítva.
- **Előjegyzés**: Kölcsönzési igény a könyvfoglaláshoz hasonlóan, viszont olyan példányokra vonatkozóan, amike jelenleg nem találhatók a könyvtárban.
