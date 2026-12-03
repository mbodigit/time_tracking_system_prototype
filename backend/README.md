# Backend

Node.js és Express alapú REST API, MySQL adattárolással. A telepítés és az
indítás lépéseit a tároló gyökerében lévő README írja le.

## Parancsok

    npm install      függőségek telepítése
    npm run dev      fejlesztői indítás, nodemon figyeléssel
    npm start        indítás figyelés nélkül
    npm test         egységtesztek

## Felépítés

    index.js             belépési pont, a kiszolgáló indítása
    src/config/          adatbázis-kapcsolatkészlet
    src/middlewares/     hitelesítés és jogosultság
    src/routes/          végpontok és a hozzájuk tartozó jogosultsági kulcsok
    src/controllers/     bemenet ellenőrzése és adatbázis-műveletek
    src/services/        üzleti logika, pótlékszámítás, hatóköri szűrés
    src/utils/           dátum- és válaszkezelő segédfüggvények

Minden végpont az `/api` előtag alatt érhető el. A védett végpontok három
ellenőrzésen mennek át, a hitelesítésen, a szerepkörhöz rendelt
jogosultságon, végül a vezérlőben a szervezeti hatókör vizsgálatán.

A `.env` fájl nincs verziókövetve, a szükséges változókat a `.env.example`
sorolja fel.
