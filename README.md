<<<<<<< HEAD
# MSANA-DualGuard

Repositorio de los materiales reproducibles del proyecto MSANA-DualGuard para la evaluacion de envenenamiento lento en flujos IIoT. El notebook fue preparado en Google Colab; el dataset se encuentra en la carpeta Data.

## Contenido

```text
MSANA-DualGuard/
|-- README.md
|-- LICENSE
|-- requirements.txt
|-- .gitignore
|-- notebooks/
|   `-- MSANA_DualGuard_XIIoTID.ipynb
|-- Data/
|   |-- Reformatted_XIIoTID.csv
|   `-- XIIoTID.csv
|-- diagrams/
|   |-- fig1_modelo_amenaza.png
|   `-- fig2_arquitectura_dualguard.png
`-- results/
    |-- tabla_comparativa_5semillas.csv
    `-- exp1_comparativa_multimetrica.png
```

## Requisitos y ejecucion

1. Instala Python 3.10 o posterior.
2. Instala dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Abre `notebooks/MSANA_DualGuard_XIIoTID.ipynb` en Google Colab o Jupyter y ejecuta las celdas en orden. El notebook busca el dataset en el directorio de trabajo (`Path.cwd()`) y guarda sus archivos generados en `resultados_ieee/`.


## Resultados incluidos

`results/tabla_comparativa_5semillas.csv` conserva los resultados por corrida para las semillas 42, 101, 202, 303 y 404: seis configuraciones bajo envenenamiento lento y tres bajo deriva benigna por semilla (45 filas). Son observaciones individuales, no una tabla agregada de media y desviacion estandar.

`results/exp1_comparativa_multimetrica.png` es la figura comparativa incluida. Los dos diagramas del escenario y la arquitectura estan en `diagrams/`.

## Cita

Si utilizas el marco MSANA como antecedente, cita el trabajo original:

```bibtex
@article{yang2023msana,
  author  = {Yang, L. and Shami, A.},
  title   = {A Multi-Stage Automated Online Network Data Stream Analytics Framework for IIoT Systems},
  journal = {IEEE Transactions on Industrial Informatics},
  volume  = {19},
  number  = {2},
  pages   = {2107--2116},
  year    = {2023},
  doi     = {10.1109/TII.2022.3212003}
}
```
=======
# MSANA-DualGuard
>>>>>>> origin/main
