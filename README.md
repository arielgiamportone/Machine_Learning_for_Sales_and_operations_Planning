<p align="center"><img src="assets/banner.webp" alt="Machine learning for sales and operations planning (S&OP)" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/-Learning%20project%202024-0b1120?style=flat-square" alt="Learning project 2024"> <img src="https://img.shields.io/badge/license-MIT-22d3ee?style=flat-square&labelColor=0b1120" alt="License"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

# Machine learning for sales and operations planning (S&OP)

> **Learning project (2024).** Kept as a record of how I learned. It is not maintained; see my [current work](https://arielgiamportone.github.io/en/).

A teaching exercise that combines S&OP with demand forecasting on simulated monthly data. It builds an initial production plan against capacity and starting inventory, then fits and compares several regression models to forecast demand. With only 12 random data points, all models score a negative R² on the test set.

### What it does

- Generation of synthetic demand, capacity and starting inventory (random numbers, Faker)
- Net demand and capacity-constrained production plan with shortage messages
- Comparison of linear regression, decision tree, random forest, SVR, gradient boosting and MLP (MSE, R²)
- Feature scaling, cross-validation plot and a 10% safety-stock production plan

### Results

- Linear regression: MSE 7,726,744, R² -2.362
- Random forest (best of the six): MSE 5,443,790, R² -1.368
- Second notebook, linear regression: MSE 19,297, R² -0.7581
- Adjusted 3-month plan 'Demanda Total: 1,055' vs capacity 339 -> exceeds capacity

<p align="center"><img src="assets/figure.webp" alt="Simulated forecast demand vs production capacity (notebook figure, synthetic data)." width="80%"></p>

<p align="center"><sub>Simulated forecast demand vs production capacity (notebook figure, synthetic data).</sub></p>

### Data

Synthetic data generated in the notebook (demand_forecast.csv, production_capacity.csv, starting_inventory.txt)

### Stack

`pandas` · `numpy` · `matplotlib` · `seaborn` · `faker` · `scikit-learn`

### Run it

```bash
pip install pandas numpy matplotlib seaborn faker scikit-learn
jupyter notebook planteos_SOP_SCM.ipynb
jupyter notebook SOP_DSC_LinearRegression.ipynb
```

### Notes and limitations

Synthetic random data with no real pattern, so the models cannot learn anything (all R² values are negative). The README claims 'un MSE bajo y un alto R²', which contradicts the notebook outputs.

## Español

# Machine learning para la planificación de ventas y operaciones (S&OP)

> **Proyecto de aprendizaje (2024).** Lo conservo como registro de cómo aprendí. No se mantiene; mi [trabajo actual](https://arielgiamportone.github.io/) está en el portfolio.

Ejercicio didáctico que combina S&OP con la previsión de demanda sobre datos mensuales simulados. Construye un plan de producción inicial frente a la capacidad y el inventario inicial, y después ajusta y compara varios modelos de regresión para prever la demanda. Con solo 12 puntos aleatorios, todos los modelos obtienen un R² negativo en el conjunto de prueba.

### Qué hace

- Generación de demanda, capacidad e inventario inicial sintéticos (números aleatorios, Faker)
- Demanda neta y plan de producción limitado por capacidad, con avisos de escasez
- Comparación de regresión lineal, árbol de decisión, random forest, SVR, gradient boosting y MLP (MSE, R²)
- Escalado de variables, gráfico de validación cruzada y plan de producción con un 10 % de stock de seguridad

### Resultados

- Regresión lineal: MSE 7.726.744; R² -2,362
- Random forest (el mejor de los seis): MSE 5.443.790; R² -1,368
- Segundo cuaderno, regresión lineal: MSE 19.297; R² -0,7581
- Plan ajustado a 3 meses «Demanda Total: 1.055» frente a capacidad 339 -> la supera

<p align="center"><img src="assets/figure.webp" alt="Demanda pronosticada frente a capacidad de producción (figura del notebook, datos simulados)." width="80%"></p>

<p align="center"><sub>Demanda pronosticada frente a capacidad de producción (figura del notebook, datos simulados).</sub></p>

### Datos

Datos sintéticos generados en el notebook (demand_forecast.csv, production_capacity.csv, starting_inventory.txt)

### Tecnologías

`pandas` · `numpy` · `matplotlib` · `seaborn` · `faker` · `scikit-learn`

### Cómo ejecutarlo

```bash
pip install pandas numpy matplotlib seaborn faker scikit-learn
jupyter notebook planteos_SOP_SCM.ipynb
jupyter notebook SOP_DSC_LinearRegression.ipynb
```

### Notas y limitaciones

Datos sintéticos aleatorios sin patrón real, así que los modelos no pueden aprender nada (todos los R² son negativos). El README afirma «un MSE bajo y un alto R²», lo que contradice las salidas de los cuadernos.

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · MIT</sub></p>
