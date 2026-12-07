# Munkaidő-nyilvántartó rendszer

Webalapú munkaidő-nyilvántartó rendszer prototípusa, amely a munkaidő
rögzítésétől a bérfeladási állomány előállításáig lefedi a folyamatot.
Széchenyi István Egyetem, mérnökinformatikus BSc szakdolgozat, 2026.

## Felépítés

    frontend/   React és TypeScript kliens, Vite fejlesztői kiszolgálóval
    backend/    Node.js és Express REST API
    db/         telepítő, demó és teszt SQL szkriptek, valamint egy mentés
    tests/      egység-, számítási, adatbázis- és végponttesztek

## Követelmények

    Node.js 22 vagy újabb
    MySQL 9
    npm

## Telepítés

### 1. Beállítások

Másold le a két mintafájlt, és töltsd ki a saját adataiddal.

    cp backend/.env.example backend/.env
    cp frontend/.env.example frontend/.env

A `backend/.env` tartalma.

    PORT=3000
    DB_HOST=localhost
    DB_USER=a MySQL felhasználóneved
    DB_PASSWORD=a MySQL jelszavad
    DB_NAME=time_tracking_db_prototype
    JWT_SECRET=egy hosszú, véletlenszerű karakterlánc

A `frontend/.env` tartalma.

    VITE_API_URL=http://localhost:3000/api

### 2. Az adatbázis felépítése

A szkript eldobja a meglévő adatbázist, lefuttatja a telepítőt, betölti a
demó adatokat, és a végén táblánként kiírja a sorok számát. A kapcsolati
adatokat a `backend/.env` fájlból olvassa.

    bash db/ujraepites.sh

### 2/b. Alternatíva, visszatöltés mentésből

Ha a szkript futtatása nem lehetséges, például Windows környezetben, az
adatbázis egyetlen mentésből is visszatölthető. A mentés a sémát és a demó
adatokat egyaránt tartalmazza.

    mysql -u FELHASZNALO -p < db/dump/time_tracking_db_prototype.sql

A `backend/.env` fájlt ebben az esetben is létre kell hozni.

### 3. Függőségek telepítése

    cd backend && npm install && cd ..
    cd frontend && npm install && cd ..

### 4. Indítás

Két külön parancssori ablakban.

    cd backend && npm run dev
    cd frontend && npm run dev

A kiszolgáló a 3000-es porton figyel, a kliens címét a Vite írja ki
indításkor.

## Belépés

A rendszergazda fiók felhasználóneve és jelszava egyaránt `admin`, és az
első belépésnél jelszócserét kér. Ehhez a fiókhoz szándékosan nem tartozik
dolgozó, ezért nem rögzít munkaidőt és nem ad le kérelmet.

A demó fiókok jelszava `Demo1234`, náluk a jelszócsere nincs előírva.
Szerepkörönként egy-egy példa.

    demo.admin        Admin
    demo.hr           HR-Bér
    demo.gyartas      Vezető
    demo.muszakos     Dolgozó, műszakos munkarend
    demo.irodai       Dolgozó, nem műszakos munkarend
    demo.konyveles    Vezető, kötetlen munkarend

A teljes lista a `db/demo/02-dolgozok.sql` fájl végén található.

## Tesztek

Egységtesztek, futó kiszolgáló és adatbázis nélkül.

    cd backend && npm test

A végponttesztek a Bruno API-klienssel futtathatók, a gyűjtemény a
`tests/api` könyvtárban van. Futtatás előtt az adatbázist a
`db/ujraepites.sh` szkripttel kell visszaállítani, majd a
`tests/api/environments/Local.yml` fájlban a dátumokat és a szkript által
kiírt azonosítókat frissíteni. A gyűjtemény sorrendfüggő, ezért elejétől
kell futtatni.
