# AI-OnlyFans-Manager-2026 – oversikt

> **Status: tidlig prototype / plassholderkode.** Repoet inneholder ikke et fungerende produkt ennå.
> Denne filen er lagt til 2026-12-08 som standarddokumentasjon. Den beskriver hva som faktisk finnes i koden, ikke hva README-en lover.

## Hva repoet er ment å bli

AI-Powered OnlyFans Content Manager & Growth Tool - Automate posting, engagement and growth for 2026

Se `README.md` for den opprinnelige produktbeskrivelsen. Funksjonene og prisene der er planer.

## Hva koden gjør i dag

`manager.py` har `generate_content_idea()` som returnerer en fast eksempelidé, en fast bildetekst og et fast klokkeslett.

## Kjente mangler

- Ingenting er koblet til noen plattform; ingen innlegg eller meldinger sendes.
- Automatisering mot en plattform må følge plattformens brukervilkår og gjeldende regler for markedsføring og personvern.
- Ingen testdekning av logikk (bare syntakssjekk, se under).

## Slik kjører du

```bash
python3 -m venv .venv && source .venv/bin/activate
python manager.py
```

Nåværende kode importerer ingen eksterne pakker, så `pip install -r requirements.txt` er ikke nødvendig for å kjøre den. Pakkene er listet for planlagt videreutvikling.

## Struktur

```
├── manager.py
├── requirements.txt
│
├── .github/workflows/ci.yml   (ny, standardfil)
├── docs/OVERSIKT.md   (ny, standardfil)
├── tests/test_smoke.py   (ny, standardfil)
├── .gitignore   (ny, standardfil)
└── LICENSE   (ny, standardfil)
```

## Tester og CI

Røyktesten sjekker bare at filene har gyldig syntaks. Den kjører ikke koden.

```bash
python -m pip install pytest
python -m pytest -q tests
```

GitHub Actions kjører det samme ved hver push og pull request (`.github/workflows/ci.yml`).

## Veikart

- [ ] Avklare om prosjektet skal videreføres og i så fall hvilken plattform og hvilke vilkår som gjelder
- [ ] Lage en enkel planlegger for innlegg (uten automatisk sending)
- [ ] Legg til tester

## Lisens

MIT. Se `LICENSE`.
