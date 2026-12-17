# Just Popping Out: het kantoor (live)

Een live plaatje van wie van het Just Popping Out-team nu aan het werk is. Open de pagina: https://sjorswakka-sketch.github.io/too-easy-office/

- Branch `main`: alleen `index.html` (een enkel bestand, geen build) en deze README. Wordt geserveerd met GitHub Pages.
- Branch `data`: `status.json`, ongeveer elke 35 s bijgewerkt door een script. Bevat teamleden, hun status en taak, pull requests en het sprintbord. Geen gegevens van een computer of lokale paden.
- Elke wijziging op `data` start de workflow `.github/workflows/pages.yml` (staat op beide branches), die `index.html` en `status.json` samen naar GitHub Pages zet. De pagina leest elke 15 s `status.json` van de Pages-site zelf; zijn de gegevens ouder dan 3 minuten, dan zegt de pagina dat.

Alles in deze repo is openbaar. De bron staat in de private repo van het project (`Tools/Office`); wijzig dit hier niet met de hand.
