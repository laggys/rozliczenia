# Rozliczenia

Wspólne rozliczenia wydatków grupy w stylu Splitwise (PLN, MXN, USD, EUR i własne waluty, spłaty, salda w jednej walucie albo osobno w każdej).

- Strona: GitHub Pages z gałęzi `gh-pages`.
- Dane: Firebase Firestore (projekt `rozliczenia-split`), pod `groups/<klucz grupy>/…`. Klucz grupy jest w linku `?g=…` i nie ma go w repozytorium.
- `firestore.rules` — reguły bazy (wklejone w konsoli Firebase → Firestore → Rules).
- `seed.enc.json` — dane z pierwszej wersji, zaszyfrowane kluczem grupy; importuje je `import.html?g=…`.
