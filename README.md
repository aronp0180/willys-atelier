# Willys atelier

Een atelier-app voor de telefoon: een doek samenstellen met kleur, structuur, aders en bladgoud, het bekijken in een lijst en in de woonkamer, ideeën bewaren en een klantprijs uitrekenen.

De app is één statische pagina, zonder server of build-stap.

- `index.html` — de app (opmaak, stijl en script)
- `works.js` — uitsnedes van eigen werk als startpunt
- `scenes.js` — interieurfoto's waarin het doek wordt getoond
- `app-icoon-*.png`, `apple-touch-icon.png`, `favicon.*`, `manifest.json` — het app-icoon, ook voor op het beginscherm van een telefoon
- `.nojekyll` — laat GitHub Pages de bestanden ongewijzigd serveren

## Online zetten met GitHub Pages

1. Maak op GitHub een nieuwe, lege repository aan, bijvoorbeeld `willys-atelier`. Houd hem los van andere projecten.
2. Zet deze map erin:

   ```
   git remote add origin https://github.com/<jouw-naam>/willys-atelier.git
   git push -u origin main
   ```

3. Ga in de repository naar Settings → Pages, kies bij Source "Deploy from a branch", branch `main`, map `/ (root)` en bewaar.
4. Na een minuut staat de app op `https://<jouw-naam>.github.io/willys-atelier/`.

Bewaarde ideeën en prijzen staan in de browser van het toestel waarop je de app gebruikt.
