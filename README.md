# 🔑 Generatore di Portachiavi 3D Stampabile

Applicazione web **completamente autocontenuta** (singolo file `index.html`) per generare portachiavi personalizzati stampabili in 3D, con preview live e supporto esportazione SVG/STL.

---

## 🚀 Come usare

Apri `index.html` direttamente nel browser. Non è necessario alcun server o build step.

---

## ✨ Funzionalità

| Feature | Dettaglio |
|---|---|
| 🧊 **Preview 3D live** | Canvas Three.js con OrbitControls (ruota, zoom, pan) |
| ✍️ **Testo personalizzato** | Campo input con aggiornamento in tempo reale |
| ⬆️⬇️ **Rilievo / Incisione** | Toggle + slider profondità (0.1 – 5 mm) |
| 🔵 **7 forme libere** | Rettangolo, Ellisse, Goccia, Osso, Cuore, Stella, Esagono |
| 🔤 **6 font custom** | Helvetiker, Optimer, Gentilis, Droid Sans/Serif (da Three.js CDN) |
| 🔩 **Foro personalizzabile** | Posizione (4 opzioni), diametro (1–8 mm), offset dal bordo |
| 📐 **Dimensioni precise** | Larghezza, altezza, spessore, dimensione testo (in mm) |
| 🎨 **Colore materiale** | Color picker con anteprima live |
| 📄 **Esportazione SVG** | Silhouette 2D vettoriale pronta per laser/inkscape |
| 🖨️ **Esportazione STL** | File STL binario pronto per la stampa 3D |

---

## 🎮 Controlli 3D

- **Click + trascina** → ruota la vista
- **Scroll** → zoom avanti/indietro
- **Click destro + trascina** → pan della vista

---

## 🔵 Forme disponibili

- **Rettangolo** – con raggio degli angoli regolabile
- **Ellisse / Cerchio**
- **Goccia** (teardrop)
- **Osso** (bone shape)
- **Cuore**
- **Stella** a 5 punte
- **Esagono**

---

## 💾 Esportazione

### SVG
Genera un file SVG 2D della silhouette del portachiavi con testo e foro. Scaricato automaticamente come `portachiavi.svg`.

### STL (binario)
Genera un file STL binario dalla geometria 3D corrente con `DataView`. Pronto per essere importato in slicer come Cura, PrusaSlicer, ecc. Scaricato automaticamente come `portachiavi.stl`.

> **Nota:** in modalità *incisione* il testo non viene incluso nell'STL (è un effetto visivo nella preview). In modalità *rilievo* il testo è parte integrante della geometria esportata.

---

## 🛠️ Stack tecnico

- **HTML5 + CSS3 + Vanilla JavaScript** – zero dipendenze, zero build step
- **[Three.js r128](https://threejs.org/)** via CDN (unpkg + jsdelivr)
  - `THREE.ExtrudeGeometry` + `THREE.Shape` per il corpo del portachiavi
  - `THREE.FontLoader` + `THREE.TextGeometry` per il testo 3D
  - `THREE.OrbitControls` per la navigazione della scena
- **STL export** – formato binario scritto manualmente con `DataView`
- **SVG export** – generato programmaticamente con path SVG

---

## 📁 Struttura progetto

```
3d-keychain-generator/
├── index.html    ← tutta l'applicazione in un unico file
└── README.md
```
