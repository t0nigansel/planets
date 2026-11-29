# Planets 3D

3D-Sonnensystem und Deep-Space-Ansicht (three.js), ursprünglich als Claude-Artifact gebaut.

- App: `public/planets/index.html`, Daten: `public/planets/exoplanets.json`
- Live: https://www.tgansel.com/planets/

## Fotos

`public/planets/photos/` enthält je drei echte Aufnahmen für Sonne, Planeten, Ceres und Pluto aus der
[NASA Image and Video Library](https://images.nasa.gov) (auf 1000 px verkleinert). Titel, Bildnachweis und
NASA-ID stehen in `photos/photos.json`; der Dialog zeigt den Nachweis in der Großansicht an.
Für Haumea, Makemake und Eris gibt es keine Nahaufnahmen.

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
