# Pin cell PWR · Resultados de simulación Monte Carlo (OpenMC)

Visualización interactiva de los resultados de un pin cell de reactor PWR calculado con
[OpenMC](https://docs.openmc.org) (Monte Carlo en energía continua, ENDF/B-VIII.0).

**Ver los resultados:** abrí la página publicada de este repositorio (GitHub Pages).

## Qué muestra la página

- **Indicadores principales:** factor de multiplicación k-eff con su incertidumbre, reactividad,
  factor de pico axial, fuga axial, flujo medio y potencia.
- **Vista 3D interactiva:** la varilla combustible coloreada por densidad de potencia, con la vaina
  y el borde de la celda, y las trayectorias de neutrones coloreadas por energía.
- **Distribuciones:** perfil axial de potencia, depresión del flujo térmico dentro de la pastilla y
  espectro de energía en el combustible y en el agua.
- **Balance neutrónico:** dónde terminan los neutrones y la fórmula de los cuatro factores.
- **Convergencia:** entropía de Shannon de la fuente y k por ciclo.

## Modelo

| Parámetro | Valor |
|---|---|
| Geometría | pin cell 3D: pastilla r = 0,4096 cm, gap, vaina 0,418–0,475 cm, pitch 1,26 cm, altura 100 cm |
| Combustible | UO₂ 3,1 % en peso de U-235, 10,3 g/cm³, 900 K |
| Vaina | Zr, 6,55 g/cm³, 600 K |
| Moderador | H₂O 0,74 g/cm³, 575 K, sin boro |
| Bordes | reflectivos en x e y; vacío en z = ±50 cm |

## Cómo se genera

`index.html` se genera a partir de los resultados de OpenMC con `exportar_web.py`:

```bash
python exportar_web.py --tracks ../Caso1_tracks/tracks.h5
```

El script lee `statepoint.*.h5` y `summary.h5` de la carpeta de la corrida y, opcionalmente, las
trayectorias de `tracks.h5`, y escribe un único `index.html` autocontenido.
