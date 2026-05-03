# Clasificación Forestal con ML — Decision Tree + Tests Estadísticos

Descriptive and inferential analysis on a wood classification dataset (n=350). Decision Tree with GridSearchCV + statistical hypothesis tests.

---

## Descripción

Análisis descriptivo e inferencial sobre clasificación de madera de Navarra (n=350). Árbol de Decisión con GridSearchCV 5-fold CV y tests Kruskal-Wallis y Chi².

## Resultados y hallazgos clave

- Modelo descriptivo: boxplots, heatmaps y crosstabs por especie y municipio
- Árbol de Decisión con GridSearchCV (5-fold CV) — mejor config: Gini, max_depth=5
- Feature importance: Municipio (51.7%), Volumen (36.3%), Especie (12%)
- Tests estadísticos: Kruskal-Wallis (p=0.89, no signif.) y Chi² municipios (p=0.003)
- **Conclusión:** El municipio de origen predice la clasificación mejor que la especie

## Archivos

Notebooks: `actividad_2_Modelo_Descriptivo_*.ipynb` y `actividad_2_Modelo_Inferencial_*.ipynb`

## Tecnologías

`Python` `scikit-learn` `pandas` `seaborn` `statistics` `machine-learning`

---

*Proyecto de análisis de datos · [Ver portfolio completo](https://github.com/silviagarcialara05-cloud)*
