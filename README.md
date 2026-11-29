# ISR401-ABR

Repositorio de trabajo de la asignatura Ingeniería de Requerimientos (ISR-401).

## GA-SIM-01 · Priorización y negociación

El informe y sus fuentes están en [`formativas/GA-SIM-01/`](formativas/GA-SIM-01/):

- `main.tex`: informe editable.
- `main.pdf`: informe compilado.
- `compilar.py`: script para regenerar el PDF.

### Compilar con Tectonic

Necesitas Python 3 y Tectonic. Desde la raíz del repositorio ejecuta:

```powershell
python .\formativas\GA-SIM-01\compilar.py
```

El script detecta Tectonic; si no está instalado, pregunta si quieres instalarlo y agregarlo al `PATH` del usuario en Windows x64. La primera compilación requiere conexión a Internet para descargar los paquetes LaTeX que falten. El archivo principal es `main.tex`; el script genera `build/main.pdf` y lo copia a `main.pdf`.

### Compilación alternativa con MiKTeX o TeX Live

Se requiere pdfLaTeX y los paquetes `inputenc`, `fontenc`, `babel` (español), `geometry`, `array`, `tabularx`, `booktabs`, `amsmath` y `hyperref`. Desde la raíz del repositorio:

```bash
cd formativas/GA-SIM-01
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Verifica que `main.pdf` se genere correctamente. No es necesario subir los archivos auxiliares de compilación.
