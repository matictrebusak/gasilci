# Navodila: objava strani na GitHub Pages (brezplačno)

Stran dobi naslov oblike `https://TVOJE-IME.github.io/gasilci/`. Objava in urejanje sta brezplačna in ne potrebuješ nobenega programa, samo brskalnik.

## 1. Ustvari račun (enkrat, 2 minuti)

1. Odpri https://github.com/signup in ustvari brezplačen račun.
2. Uporabniško ime izberi premišljeno, ker bo del naslova strani (npr. `matic-gasilci`).

## 2. Ustvari repozitorij in naloži stran (3 minute)

1. Desno zgoraj klikni **+** in nato **New repository**.
2. **Repository name:** `gasilci`.
3. Izberi **Public**. GitHub Pages je brezplačen samo za javne repozitorije.
4. Klikni **Create repository**.
5. Na naslednji strani klikni povezavo **uploading an existing file**.
6. Povleci datoteko `index.html` iz tega paketa v okno in klikni **Commit changes**.

## 3. Vklopi spletno stran (1 minuta)

1. V repozitoriju odpri **Settings**, nato v levem meniju **Pages**.
2. Pod **Build and deployment** izberi **Source: Deploy from a branch**.
3. Pod **Branch** izberi `main` in mapo `/ (root)`, nato klikni **Save**.
4. Počakaj 1 do 2 minuti in osveži stran. Zgoraj se prikaže naslov, npr. `https://matic-gasilci.github.io/gasilci/`.

## 4. Kako popraviš besedilo

1. V repozitoriju klikni na `index.html`.
2. Desno zgoraj klikni ikono svinčnika (**Edit this file**).
3. Poišči besedilo s **Ctrl + F**, ga popravi in klikni **Commit changes**.
4. Stran se posodobi v 1 do 2 minutah. Če vidiš staro različico, osveži s **Ctrl + F5**.

Kje je kaj v datoteki:

| Kaj želiš spremeniti | Poišči v datoteki |
| --- | --- |
| Ime društva v glavi | `Gasilsko društvo<small>` |
| Opozorilo na vrhu (demo) | `demo-bar` (celo vrstico `<div class="demo-bar">...</div>` lahko izbrišeš) |
| Številke (leta, intervencije, člani) | `class="stat"` |
| Novice | `id="novice"` |
| Intervencije | `id="intervencije"` |
| Dogodki | `id="dogodki"` |
| Davčna številka in račun | `Davčna številka` |
| Naslov, e-pošta, uradne ure | `id="kontakt"` |
| Barve | na začetku datoteke `--red:#c8102e` |

Nasvet: preden spremeniš večji kos, kopiraj celotno vsebino datoteke v beležnico, da imaš varnostno kopijo. GitHub tudi sam hrani vse prejšnje različice (zavihek **History**).

## 5. Logotip

1. V repozitoriju klikni **Add file**, nato **Upload files** in naloži `logo.png`.
2. V `index.html` poišči `<svg width="44" height="44"` (prvi znak v glavi) in celoten `<svg ...>...</svg>` blok zamenjaj z:
   `<img src="logo.png" alt="Logotip" width="44" height="44">`
3. **Commit changes**.

## Pomembno

- Kontaktni obrazec na strani je samo za prikaz in sporočil ne pošilja nikamor. Za pravo pošiljanje ga je treba povezati s storitvijo, kot je Formspree, ali ga nadomestiti z e-poštnim naslovom.
- Preden stran pokažeš javno pod imenom društva, se dogovori z vodstvom društva, ker gre za njihovo ime in znak.
- Stran ima oznako `noindex`, zato je Google ne bo prikazoval v iskanju. Ko bo stran uradna, to vrstico (`<meta name="robots" ...>`) izbriši.
