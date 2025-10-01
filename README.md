# calendar_labs

Laboratorio para **explorar** y **entender** los datos del clasificador de eventos de calendario.
Este repo solo contiene **datasets** y **notebooks de exploración**. Nada de entrenamiento ni serving.

## Alcance
- Analizar calidad y estructura de los datos.
- Probar features y reglas simples.
- Dejar un **dataset procesado** estable para el repositorio de entrenamiento.

## Estructura
```
calendar_labs/
├─ data/
│  ├─ raw/               # datos fuente sin tocar
│  └─ processed/         # datasets listos para modelado
├─ notebooks/
│  ├─ initial.ipynb      # primer vistazo: esquema, nulos, duplicados, stats básicas
│  └─ exploration.ipynb  # EDA en profundidad y pruebas rápidas
├─ requirements.txt
└─ README.md
```

## Puesta en marcha
```bash
python -m venv .venv && source .venv/bin/activate   # o conda/mamba
pip install -r requirements.txt
jupyter lab   # o jupyter notebook
```

## Notebooks
- **initial.ipynb**  
  Carga mínima, tipado explícito, distribución de etiquetas, tamaños, outliers, primeras validaciones.
- **exploration.ipynb**  
  EDA avanzada: correlaciones, drift temporal, balance de clases, ingeniería de features candidata y reglas base.

> Regla: limpia las **salidas de celdas** antes de commitear. `Edit → Clear All Outputs`.
