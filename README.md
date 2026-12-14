# Estación Meteorológica Automática — Abra Pampa (SIGA INTA)

Proyecto independiente listo para publicar en GitHub Pages con actualización automática cada 30 minutos desde el portal **SIGA INTA** (`https://siga.inta.gob.ar/`).

- **Estación:** Abra Pampa - EEA Abra Pampa (`id: 516`, `idInterno: A872923`)
- **Ubicación:** Abra Pampa, Jujuy (`-22.8`, `-65.83`, Altitud `3463 msnm`)
- **Modelo:** Nimbus THP (Termo-higro-pluviométrica + Suelo 10 cm + Horas de Frío + Viento 2 m)
- **Fuente oficial:** https://siga.inta.gob.ar/#/data
- **Serie histórica oficial (.xls):** https://siga.inta.gob.ar/document/series/A872923.xls

## Archivos generados automáticamente

- `current.json`: Condiciones actuales, extremos diarios/mensuales/anuales, suelo 10 cm y horas de frío.
- `downld02.txt` / `.csv` / `.xlsx`: Registros cada 10 min de las últimas 48 horas.
- `downld08.txt` / `.csv` / `.xlsx`: Registros cada 10 min de los últimos 8 días.
- `datos_diarios.json` / `datos_diarios.csv`: Acumulado diario histórico persistente.
- `NOAAMO.TXT` y `NOAAYR.TXT`: Resúmenes mensuales y anuales en formato NOAA.
- `YYYY_MM.pdf` e `informes.json`: Informes climatológicos mensuales en PDF generados automáticamente a mes vencido.
- `index.html`, `resumen.html`, `tiempo_hoy.html`: Tablero principal, resumen mensual/anual con descargas PDF e interfaz móvil PWA.

## Configuración en GitHub

1. Crear un repositorio en GitHub y subir el contenido completo de esta carpeta.
2. En **Settings → Pages**, habilitar **Deploy from a branch** (`main` / `root`).
3. En **Settings → Actions → General**, asegurarse de que **Workflow permissions** tenga habilitado **Read and write permissions**.
4. El workflow `.github/workflows/actualizar_clima.yml` actualizará los datos cada 30 minutos automáticamente sin requerir claves ni secrets.

## Ejecución local

```bash
pip install pandas openpyxl reportlab
python backfill_anio.py --start 2026-01-01
python actualizar_clima.py
```
