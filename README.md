# ISR401-ABR

Repositorio de trabajo de la asignatura Ingeniería de Requerimientos (ISR-401).

## GA-SIM-01 · Priorización y negociación

El informe y sus fuentes están en [`formativas/GA-SIM-01/`](formativas/GA-SIM-01/):

- `main.tex`: informe editable.
- `referencias.bib`: bibliografía IEEE.
- `main.pdf`: informe compilado.
- `compilar.py`: script para regenerar el PDF.

### Compilar

Necesitas Python 3 y Tectonic. Desde la raíz del repositorio ejecuta:

```powershell
python .\formativas\GA-SIM-01\compilar.py
```

El script detecta Tectonic; si no está instalado, pregunta si quieres instalarlo y agregarlo al `PATH` del usuario. La primera compilación requiere conexión a Internet para descargar los paquetes LaTeX que falten. La bibliografía usa BibLaTeX con el backend BibTeX que ejecuta Tectonic.
