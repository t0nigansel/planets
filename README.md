# Planets 3D

3D-Sonnensystem und Deep-Space-Ansicht (three.js), ursprünglich als Claude-Artifact gebaut.

- App: `public/planets/index.html`, Daten: `public/planets/exoplanets.json`
- Live: https://www.tgansel.com/planets/

## Fotos

`public/planets/photos/` enthält echte Aufnahmen aus der
[NASA Image and Video Library](https://images.nasa.gov) (auf höchstens 1000 px verkleinert): je drei für Sonne,
Planeten, Ceres und Pluto, für die Monde ein bis drei, je nachdem, was es gibt. Titel, Bildnachweis und NASA-ID
stehen in `photos/photos.json`; der Dialog zeigt den Nachweis in der Großansicht an. Einige Juno-Bilder sind von
Freiwilligen bearbeitet und stehen unter CC BY; deren Namen stehen im Nachweis.
Für Haumea, Makemake, Eris und Dysnomia gibt es keine Nahaufnahmen.
`photos/t/` enthält kleine Vorschaubilder (kürzere Seite 240 px) für den Dialog; bei neuen Fotos mit
erzeugen.

In der Deep-Space-Ansicht haben Sterne und die zwei abgebildeten Schwarzen Löcher Fotos, zusätzlich zu NASA auch
von ESA/Hubble, ESO und dem Event Horizon Telescope (CC BY 4.0, Nachweis und Quelllink in `photos.json` unter `src`).
Die übrigen Schwarzen Löcher und punktförmige Sterne zeigen stattdessen einen erklärenden Hinweis.

Exoplaneten zeigen künstlerische Darstellungen von NASA, ESO und ESA/Hubble (in `photos.json` mit `"art": 1`
markiert). Der Dialog weist darauf hin, dass es keine Fotos sind. Für Kepler-442b und Teegarden's Star b gibt es
keine frei nutzbare Darstellung; dort steht nur der Hinweis.

## Lokal starten

```powershell
npx wrangler dev
```

Dann http://localhost:8787/planets/ öffnen.

## Deployen

```powershell
npx wrangler deploy
```

Der Worker `planets` hängt nur an der Route `www.tgansel.com/planets*`; der Rest der Domain ist davon nicht betroffen.
