# Frontend

React és TypeScript alapú kliens, Vite fejlesztői kiszolgálóval, Tailwind
CSS és daisyUI megjelenéssel. A telepítés és az indítás lépéseit a tároló
gyökerében lévő README írja le.

## Parancsok

    npm install      függőségek telepítése
    npm run dev      fejlesztői kiszolgáló
    npm run build    éles fordítás
    npm run preview  a lefordított változat kipróbálása
    npm run lint     kódellenőrzés

## Felépítés

    src/main.tsx     belépési pont
    src/App.tsx      útvonalfa és a védelmi rétegek
    src/api/         a REST hívások burkolói
    src/components/  újrahasznosított komponensek
    src/pages/       az alkalmazás lapjai
    src/utils/       hitelesítés, jogosultság, dátumkezelés

Minden hálózati hívás az `src/api/client.ts` modulon halad át, amely a
tokent csatolja, az időtúllépést kezeli, és a lejárt munkamenet esetén
kilépteti a felhasználót.

A kiszolgáló címét a `.env` fájl `VITE_API_URL` változója adja meg, a
mintát a `.env.example` tartalmazza.
