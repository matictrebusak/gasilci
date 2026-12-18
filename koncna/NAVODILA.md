# Navodila za urejanje spletne strani PGD Brežice

Stran je ena sama datoteka: `koncna/index.html`. Nima baze, gesel ne administracije. Spremembo narediš kar v brskalniku na GitHubu in čez približno minuto je objavljena.

## Kako popravim besedilo

1. Odpri https://github.com/matictrebusak/gasilci/blob/main/koncna/index.html (prijavljen v GitHub).
2. Klikni ikono svinčnika (Edit this file) desno zgoraj.
3. S Ctrl+F (na Macu Cmd+F) poišči besedilo, ki ga želiš spremeniti, in ga popravi. Pazi, da ne izbrišeš znakov `<` `>` ali narekovajev okoli besedila.
4. Klikni zeleni gumb **Commit changes**, na kratko napiši, kaj si spremenil (npr. »Statistika 2027«), in potrdi.
5. Po minuti osveži stran (Ctrl+F5).

Če se kaj pokvari: na GitHubu odpri zavihek **History** datoteke in prejšnjo različico povrni (ali pokliči Matica).

## Kaj posodobimo vsako leto (januarja)

Iskani niz v datoteki → kaj spremeniš:

- `v letu 2026` → novo leto (pojavi se v statistiki večkrat, zamenjaj vse).
- `>80<` (dvakrat) in številke ob vrstah intervencij (`61`, `11`, `6`, `2`) → nove številke iz SPIN, poročilo »Aktivnosti enot«.
- `nujnih odpiranj vrat`, `požarov v objektih`, `posredovanji ob udaru strele`, `reševanja ljudi` → številke pred temi besedili.
- `članic in članov` → število članov (pred besedilom).

Po volitvah: poišči `Predsednik` in `Poveljnik` ter zamenjaj ime in telefonsko številko (dvakrat: prikazana številka in tista v `tel:+386…`).

## Fotografije

- Fotografije so v mapi `slike/` (`ozadja`, `vozila`, `zgodovina`).
- Sliko zamenjaš tako, da v mapi naložiš novo datoteko z **enakim imenom** (Add file → Upload files). Naj bo široka največ okoli 1600 px in pod 500 KB.
- Za ljudi na fotografijah poskrbite, da se strinjajo z objavo.

## Slika za deljenje na Facebooku

- Datoteka `koncna/og.jpg` (1200 × 630). Zamenjaš jo z novo sliko enake velikosti in enakega imena.
- Ko bo stran na domeni pgd-brezice.si, v `index.html` poišči `matictrebusak.github.io/gasilci/koncna/` in ga zamenjaj z `pgd-brezice.si/`. Takrat odstrani tudi vrstico `<meta name="robots" content="noindex">`, da jo Google najde.

## Varnost

- Dostop do repozitorija imata samo 2 administratorja. Oba imata vklopljeno dvostopenjsko prijavo (2FA) na GitHubu.
- Pri registrarju domene pgd-brezice.si: 2FA, samodejno podaljševanje in kartica ali račun društva, ki ne poteče.
- Na strani ni zunanjih skript ne piškotkov. Pisave so v mapi `koncna/pisave/`. Obrazec samo pripravi e-pošto v programu obiskovalca, zato podatkov nikjer ne shranjujemo.
