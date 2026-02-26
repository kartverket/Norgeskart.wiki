# Endringslogg for Norgeskart

Alle vesentlige endringer for norgeskart vil bli dokumentert i denne filen. Alle vesentlige endringer skal refereres til en sak i vårt internt issue tracker system. 
Sakene i parentes er i dev miljøet og skal bli flyttet til produksjon i løpet av den påfølgende uken.

## Uke 9
- (TNT-525): Fikset kartnavigering/scrolling på Android (touch-action og overscroll)
- (TNT-529): Justert størrelser/layout på UI-elementer
- (TNT-534): Bytte bakgrunnskart automatisk når sjøkart er aktivt
- (TNT-540): Fikset at nautisk kart lastet på nytt ved klikk i kartet
- (TNT-541): Fikset uskarpt kart
- Sjøkart lagt til som temavalg
- Justerte temalag
- Fix: korrekt tildeling av bredde- og lengdegrad ved koordinatparsing
- Fix: håndtering av manglende feltkonfigurasjon i FeatureProperties-validering

## Uke 8
- (TNT-508): Forbedringer på tegneverktøy for mobil
- (TNT-443): Fuzzy-søk for stedsnavn aktivert; viser nå totalt antall treff
- (TNT-528): Fikset tekst-visningsfeil
- Lagt til cookies-knapp i grensesnittet
- Endret "print"-knapp til "Skriv ut"
- Fix: dobbel skråstrek i utskrift-URL
- Justert layout på kartkontrollknapper (lg-skjerm)

## Uke 7
- (TNT-469): Refaktorert EPSG-koordinatparsing; støtter nå alle tillatte koordinatsystem og prefikser
- (TNT-517): Tegninger inkludert ved utskrift
- (TNT-530): Fikset kartinteraksjonsfeil (layout, overflow, pekerbegivenheter)
- Nautisk bakgrunnskart lagt til
- Temalag inkluderes nå i utskrift
- Fix: søk fungerer nå korrekt uten komma i koordinater
- Fix: oppdatert Content-Security-Policy for å tillate data-URI-bilder

## Uke 6
- (TNT-418): Splitte merket og ikke merket sti
- (TNT-510): Å kunne bruke tastatur for å zoome/panorer
- (TNT-511): Fiksed at bilde i featureInfo for tilgjenglighet ikke vises
- (TNT-496): Koordinater øverst på resultatboks
- (TNT-493): Tegnforklaring --> drawer ref kartverkets designsystem
- (TNT-480): Få inn antall kartlag som "varsling" på temakart
- (TNT-481): Mulighet å nullstille valgte kartlag med ett klikk

## Uke 5
- (TNT-473): Språkvelger i toolbar
- (TNT-458): Forbedringer på tegneverktøy
- (TNT-451): Endringer på infoboksen
- (TNT-488): Bugfix på tegning og redigering av disse
- (TNT-452): Nødplakat fiksing.
- (TNT-455): Høydeprofil. Lage og laste ned som bilde og csv

## Uke 4
- (TNT-435): Rette nynorsken

## Uke 3
- (TNT-452): Lagt til nødplakat
- (TNT-448): Lagt til utvalgsdialog for utskift

## Uke 2
- (TNT-436: Lagt til lenke til status.kartverket under (info/hjelp))
- (TNT-428: Fikset: Rød pin blir låst når bakgrunnskart boksen er åpen)
- (TNT-437: Utvide venstre panel til full høyde)
- (TNT-433: Kartvelger dukker opp så fort markøren er over, ingen klikk nødvendig.)

## Uke 1
- TNT-424: Forbedret layout for "Informasjon" boks på mobilen
- TNT-440: Fikset scrollhjul i kart etter endring av CRS

## 2025 – Loggføring startet i 2026
(Loggføring blir startet 2026-01-01)
