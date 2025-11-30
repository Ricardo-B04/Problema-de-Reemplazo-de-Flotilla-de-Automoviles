# 🚗 Problema de Reemplazo de Flotilla - RentCar

Solución al problema de optimización de reemplazo de flotilla de automóviles usando **Algoritmo de Colonia de Hormigas (ACO)** y comparación con método exacto **(PuLP)**.

## 📋 Descripción del Problema

**RentCar** necesita desarrollar una política de reemplazo para su flotilla de automóviles en un horizonte de planeación de **4 años**.

### Reglas
- Al inicio de ciertos años, se adquiere un automóvil nuevo que operará durante 1, 2 o 3 años
- Un automóvil puede estar en servicio **mínimo 1 año** y **máximo 3 años**
- El horizonte debe quedar completamente cubierto (años 1, 2, 3 y 4)

### Tabla de Costos ($)

| Año de compra | 1 año op. | 2 años op. | 3 años op. |
|:-------------:|:---------:|:----------:|:----------:|
| 1 | 4,000 | 5,400 | 9,800 |
| 2 | 4,300 | 6,200 | 8,700 |
| 3 | 4,800 | 7,100 | — |
| 4 | 4,900 | — | — |

> **Interpretación**: Cada celda representa el costo **total acumulado** de comprar un auto en ese año y operarlo durante la cantidad de años indicada.

### Objetivo
Encontrar el plan de reemplazo que **minimice el costo total**.

## 🧮 Modelo Matemático

El problema se modela como un **problema de camino más corto** en un grafo acíclico dirigido (DAG):

- **Nodos**: Años {1, 2, 3, 4, 5} donde el 5 representa el fin del horizonte
- **Arcos**: Decisiones de compra (i, j) = "comprar en año i, operar hasta año j-1"
- **Objetivo**: Encontrar camino de costo mínimo desde nodo 1 hasta nodo 5

## 🐜 Algoritmo de Colonia de Hormigas (ACO)

### Parámetros utilizados

| Parámetro | Valor | Descripción |
|-----------|-------|-------------|
| n_hormigas | 4 | Número de hormigas por iteración |
| max_iter | 100 | Número máximo de iteraciones |
| α | 1.0 | Peso de la feromona |
| β | 2.0 | Peso de la heurística |
| ρ | 0.1 | Tasa de evaporación |
| Q | 100 | Constante de depósito |
| τ₀ | 0.1 | Feromona inicial |

## 📊 Resultados

| Método | Costo Óptimo | Camino | Convergencia |
|--------|-------------|--------|--------------|
| **PuLP (Exacto)** | $12,500 | [(1,3), (3,5)] | Garantizado |
| **ACO (Metaheurístico)** | $12,500 | [(1,3), (3,5)] | Iteración 20 |

### Política Óptima de Reemplazo

1. **Año 1**: Comprar auto nuevo → operar durante años 1 y 2 → **$5,400**
2. **Año 3**: Comprar auto nuevo → operar durante años 3 y 4 → **$7,100**

💰 **Costo total: $12,500**

## 🛠️ Instalación

```bash
# Clonar repositorio
git clone <url-del-repositorio>
cd colonia-de-hormigas

# Crear entorno virtual (opcional)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Instalar dependencias
pip install -r requirements.txt
```

## 🚀 Uso

Abrir el notebook `reemplazo_flotilla_aco.ipynb` en Jupyter o VS Code y ejecutar todas las celdas.

```bash
jupyter notebook reemplazo_flotilla_aco.ipynb
```

## 📁 Estructura del Proyecto

```
colonia-de-hormigas/
├── README.md
├── requirements.txt
└── reemplazo_flotilla_aco.ipynb
```

## 📚 Contenido del Notebook

1. **Descripción del problema** - Contexto y tabla de costos
2. **Modelo matemático** - Formulación ILP
3. **Pseudocódigo ACO** - Algoritmo detallado
4. **Implementación** - Código Python
5. **Solución exacta (PuLP)** - Programación lineal entera
6. **Solución ACO** - Metaheurística bioinspirada
7. **Visualizaciones** - Convergencia y evolución de feromona
8. **Comparación** - Análisis de resultados
9. **Conclusiones** - Recomendaciones finales

## 👨‍💻 Autor

Ricardo B. - Instituto Tecnológico y de Estudios Superiores de Monterrey

## 📄 Licencia

Este proyecto es parte del curso de **Algoritmos Matemáticos Bioinspirados**.
