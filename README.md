# POW – offentlig designpreview

Dette repository indeholder **kun en statisk, offentlig designprototype med fiktive testdata** til POW (Privatøkonomi Webapp). Det private projekt og dets Google Apps Script-backend ligger et andet sted og må ikke offentliggøres her.

## Fast hjemmeside

GitHub Pages skal konfigureres én gang i **Settings → Pages**:
- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/(root)`

Efter aktivering publiceres `index.html` automatisk på den **samme adresse**, hver gang filen opdateres på main. Den kan bruges på både computer og Android.

## Opdateringsprocedure

1. Udvikling/test af designversion med anonymiserede fiktive data.
2. Kontroller at ingen bankkontonumre, e-mailadresser, bank-CSV-filer, OAuth-nøgler, Google Apps Script-adgang eller netværkskald er med.
3. Opdater `index.html` på `main` via den tilknyttede GitHub-integration.
4. GitHub Pages publicerer automatisk denne revision på den samme webadresse. Ved gammel browsercache: genindlæs siden.

**Ingen automatisk synkronisering fra det private POW-repository er aktiveret.** Hver ny prototyperevision overføres bevidst efter kontrol, hvorefter publicering sker automatisk via Pages.

## Datasikkerhed

Dette er et **offentligt repository**. Intet her må indeholde private økonomioplysninger, bank-CSV, faktiske posteringer, loginoplysninger, brugeres e-mails eller andre hemmeligheder.

Den aktuelle `index.html` er baseret på POW designpreview v7 med 500 fiktive posteringer. Den bruger ingen ekstern tjeneste og har en Content Security Policy, der blokerer udgående netværksforbindelser.
