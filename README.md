# NIV sajt

Ceo sajt su `index.html` i folder `a` (slike i video). Ništa ne treba da se instalira ili gradi.

## Postavljanje na GitHub Pages

1. Raspakuj ZIP.
2. Na GitHubu napravi novi repozitorijum, na primer `niv-sajt`. Na besplatnom nalogu mora da bude **Public**.
3. Izaberi **Add file > Upload files** i prevuci `index.html`, `README.md` i ceo folder `a`. `index.html` mora da bude u korenu repozitorijuma, ne u podfolderu.
4. Klikni **Commit changes**.
5. Otvori **Settings > Pages**. Za Source izaberi **Deploy from a branch**, zatim granu `main` i folder `/ (root)`, pa **Save**.
6. Posle nekoliko minuta sajt je na `https://KORISNICKO-IME.github.io/niv-sajt/`.

## Pre nego što link ode kupcima

Podaci se upisuju u `index.html`, u delu `Podaci studija`:

- `TELEFON`: u obliku `+381601234567`. Dugmad za poziv, Viber i WhatsApp se tada pojave sama.
- `LJUDI`: opis (uloga i jedna rečenica) za svakog. Dok je opis prazan, vidi se samo ime.
- `CENA` i `ROK`: npr. `Sajt za firmu od 500 evra.` Pojave se na dnu odeljka „Šta pravimo". Dok su prazni, ne vide se.
- `FORMA`: adresa servisa za forme.

**Forma za upit ne šalje poruke dok `FORMA` ne bude upisana.** GitHub Pages ne može sam da prima forme. Napravi nalog na servisu kao što je Formspree, napravi formu, pa njenu adresu (`https://formspree.io/f/...`) upiši u `FORMA`. Zatim pošalji sebi probni upit.

Slika koja se vidi kad se link podeli je `a/og.jpg`. Ako sajt pređe na svoj domen, promeni adrese `og:url` i `og:image` na vrhu `index.html`.

Pekara Zora je izmišljen primer.

## Svoj domen

U **Settings > Pages > Custom domain** upiši domen i podesi DNS po uputstvu koje GitHub prikaže.
