# Google Play: krav til adaptive apps (foldbare telefoner og store skærme)

Artikel: https://developer.android.com/blog/posts/google-play-adaptive-quality-standards
Tier 3-krav: https://developer.android.com/docs/quality-guidelines/adaptive-app-quality/tier-3
Tier 2-krav (frivilligt): https://developer.android.com/docs/quality-guidelines/adaptive-app-quality/tier-2

## Status (28. nov 2026)

Rettet i koden (Tier 3, "Adaptive ready"):
- Dashboard, Log Walk og Set Target kan scrolles i lave vinduer (telefon på langs, delt skærm) i stedet for at blive skåret af (`short:`-varianten i `index.css`).
- Navigationslinjen og toast-beskederne følger app-kolonnen og fylder ikke hele skærmen på tablets.
- Appen holder afstand til kamerahul og systemlinje, når telefonen ligger på langs.
- Appen låser ikke skærmretningen og kan ændre størrelse. Den beholder sin tilstand, når man drejer, folder eller ændrer vinduesstørrelse.

## Mangler

### Inden april 2027
- [ ] **Release** ændringerne ovenfor på Play. Kravene tæller først, når de er udgivet.
- [ ] **Test i emulator** på Pixel Fold og Pixel Tablet: fold og fold ud, drej skærmen, brug delt skærm og ændr vinduesstørrelse.
- [ ] **Test tastatur og mus**: skriv med et fysisk tastatur, klik og scroll med en mus.
- [ ] **Tag 3 skærmbilleder fra en foldbar telefon**, fx i Pixel Fold-emulatoren, og upload dem i Play Console sammen med de 2 telefonbilleder. Fra april 2027 kræves de ved hver opdatering.

### Inden august 2027
- [ ] **Byg til Android 17 (API 37)**: sæt `targetSdkVersion` og `compileSdkVersion` til 37 i `android/variables.gradle`. Det kræver sandsynligvis en Capacitor-opdatering. Test derefter alt igen.

### Frivilligt (Tier 2: giver Googles badge for store skærme og bedre synlighed)
- [ ] Udnyt bredden på tablets og når telefonen ligger på langs, fx med kort ved siden af hinanden i stedet for én smal kolonne.
- [ ] Knapper skal være mindst 48dp. Tilføj hover-tilstande, og gør det muligt at navigere med Tab og piletaster.

## Konsekvens hvis kravene ikke er opfyldt

Fra april 2027 kan appen ikke længere opdateres på Google Play, og den kan blive sværere at finde i butikken. Den nuværende version kan stadig downloades.
