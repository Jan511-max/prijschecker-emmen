# PrijsChecker Emmen — eerste basisversie

## Wat werkt al?
- Zoeken in zelf ingevoerde producten en prijzen.
- Prijzen apart vastleggen voor fysieke winkels en online.
- Laagste ingevoerde prijs per product tonen.
- Negen aanbieders: Albert Heijn, Jumbo, Lidl, Aldi, Nettorama, PLUS, Trekpleister, Kruidvat en Die Grenze.
- Prijzen lokaal in de browser bewaren.
- Prijslijst exporteren naar CSV.

## Belangrijke beperking
Deze versie haalt nog **geen actuele prijzen automatisch** op bij winkels. De gebruiker voert gecontroleerde prijzen handmatig in. Automatische prijsfeeds of betrouwbare toegestane databronnen moeten later per aanbieder worden onderzocht.

## Publiceren via Vercel
Deze versie bestaat uit één `index.html` en heeft geen buildstap nodig. Upload `index.html` naar de GitHub-repository `prijschecker-emmen`. Importeer daarna die repository in Vercel. Kies bij de projectinstellingen bij voorkeur:
- Framework Preset: Other
- Build Command: leeg laten
- Output Directory: `.` (of leeg, indien Vercel dat accepteert)
- Install Command: leeg laten

## Data
Ingevoerde prijzen worden in localStorage van de gebruikte browser bewaard. Ze worden niet automatisch gedeeld tussen apparaten of gebruikers. Voor een gedeelde database is later een backend nodig.
