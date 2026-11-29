# Planets 3D

3D-Sonnensystem und Deep-Space-Ansicht (three.js), ursprünglich als Claude-Artifact gebaut.

- App: `public/planets/index.html`, Daten: `public/planets/exoplanets.json`
- Live: https://www.tgansel.com/planets/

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
