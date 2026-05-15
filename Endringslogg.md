Alle vesentlige endringer for norgeskart vil bli dokumentert i denne filen. Alle vesentlige endringer skal refereres til en sak i vårt internt issue tracker system. 

## Uke 20
- (TNT-698): Fikset manglende målinger i PDF-eksport
- (TNT-709): Flyttet «Vis eiendom»-bryter til bedre plassering
- (TNT-713): Bedre treffsikkerhet ved valg og dra av objekter på kartet
- (TNT-715, TNT-716): Lagt til adressetype i veisøkeresultater; fikset husnummervalg
- (TNT-717): Oppdatert tekst i «Rett i kartet»-dialogen
- Fikset tekst i «Rett i kartet»-dialogen

## Uke 19
- (TNT-636): Forbedret redigering av objektinfo i infobox
- (TNT-643): Bakgrunnskart kan nå velges selv om ingen kartlag er aktive
- (TNT-696): Nynorsk-rettinger
- (TNT-699): Fikset at måleoverlegg ble slettet korrekt
- (TNT-700): Fikset at punktoverlegg ble slettet korrekt
- (TNT-703): Fikset tips og triks-import og ugyldige UI-elementer
- Fjernet brukerundersøkelses-lenke
- Fikset utskrift-API-URL for produksjon
- Fikset inkludering av API-token i utskrift-URL

## Uke 18
- (TNT-498): Forbedret søk: fjernet kommaer fra adresseforespørsel og fikset rekkefølge på søkeresultater
- ECC lagt tilbake i nautisk kart
- Fix: oppdatert linjestil-håndtering for å bevare original linjedash ved valg

## Uke 17
- (TNT-676): Ny popover for bakgrunnskart-velger
- Fikset eksport av tegninger
- Fikset at solide linjer ble skrevet ut som stiplete i PDF
- Støtte for multi-geometrier i GeoJSON og normalisering til 2D-koordinater

## Uke 16
- (TNT-679): Oppdatert tips og triks
- Matrikkelen bruker nå singleImage for bedre ytelse
- Lagt til brukerundersøkelses-lenke (midlertidig)

## Uke 15
- (TNT-612): Lagt til mulighet for å velge stiplet linje i tegnefunksjonen
- (TNT-619): U-tasten skjuler/viser menyen; tips om dette lagt til i tips og triks
- (TNT-628): Oppdatert tekst og lenker i tips og triks
- (TNT-668): Refaktorert koordinatparser; forbedret DM-parsing med norske retningssuffikser og utvidet EPSG-håndtering
- (TNT-678): Lagt til mulighet for å minimere innholdet i infobox
- Fikset henting av bakgrunnskartlag basert på valgt projeksjon
- Forbedret WMS-lagspørring for ImageWMS-lag
- Fjernet ECC fra nautisk kart midlertidig
- Fikset kompass som ikke viste nord i henhold til valgt projektion

## Uke 14
- Oppdatert layout-skalering for A3-formater i utskrift
- Fikset dobbel URL-encoding i kommunesøk
- Lagt til tooltip for bakgrunnskartvelger

## Uke 13
- Lagt til versjonsnummer og byggdato i "Om oss"-dialogen
- Fikset feil i plakatkomponent (nødplakat)

## Uke 12
- (TNT-608): Fikset geocaching-koordinater og utvidet koordinattester
- (TNT-613): Sjøgrense-lag flyttet til eget tema i temakart
- (TNT-616): Fikset uønsket scroll på hele siden ved åpning av infobox; justert høyde på kartvelger og tegneverktøy på mobil
- (TNT-617): Navneendringer i grensesnittet
- (TNT-618): Fikset manglende bakgrunnskart-bug; refaktorert logikk for kartlag og projeksjoner med atom-effekter
- (TNT-621): Fikset posisjonering i "Rett i kartet"-dialog
- (TNT-635): Remappet temalag
- (TNT-637, TNT-638): Koordinatvisning bruker nå EUREF89 (ikke ETRS89); forbedret format og visning av koordinater
- (TNT-639, TNT-640): Fikset rekkefølge på features i featureInfo
- (TNT-645): Sjøkartraster bruker nå WMS i stedet for WMTS
- (TNT-646): Automatisk navigering til egenskapsfanen i infobox
- (TNT-647): Tekst- og ordlydforbedringer for utskrift (norsk og engelsk)
- (TNT-650): Fikset kartlag-logikk i atom
- (TNT-654): Fikset CRS-bug i projeksjonsvelger
- Lagt til adressevisning i eiendomsinfo
- Oppdatert navn på dybdedatakvalitet i sjøkart
- Fikset høyde på cookie-banner på mobil
- Forbedret WMS-lagkonfigurasjon for utskrift

## Uke 11
- (TNT-431): Import av GML, GPX og GeoJSON til tegnelaget
- (TNT-584): Forbedringer av koordinatvisning i infobox
- (TNT-594): Snapping i tegnefunksjonen
- (TNT-603): Oppdatert navn på topografiske kartlag
- (TNT-609): Lagt til Svalbard og Jan Mayen som bakgrunnskart
- (TNT-610): Fjernet hover-effekt fra bakgrunnskartvelgeren
- (TNT-611): Fikset skrivefeil i grensesnittet
- Fikset ødelagt projeksjonsvelger
- Lagt til geoportal-videresending i Caddyfile

## Uke 10
- (TNT-489): Opplasting av GPX-fil som høydeprofil
- (TNT-524): Fikset visning og overvåking av brukers GPS-posisjon
- (TNT-546): Forbedret feilsporing (Posthog) for søk, kartlag og utskrift
- (TNT-556): Målinger forsvinner nå ved Esc-trykk under tegning
- (TNT-561): Mulighet for å bytte om bredde- og lengdegrad i koordinatvisning
- (TNT-567): Fjernet standard rotasjonsknapp ved kartrotasjon
- (TNT-568): Lenke til arkivversjonen av Norgeskart i toolbar med koordinattransformasjon
- (TNT-575): Forbedringer av tegneverktøy: sletteknapp i toolbar, tooltips og bedre mobilvisning
- (TNT-588): Fikset geolokasjon (Min posisjon)
- Fikset koordinatrekkefølge (lat/lon) i koordinatvisning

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
