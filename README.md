# Reporte de Análisis de Algoritmos de Búsqueda en Laberinto
## Proyecto 2 - Inteligencia Artificial

**Fecha:** 27 de Marzo de 2026  
**Archivo de prueba:** test_maze (1).txt  
**Dimensiones del laberinto:** 64×64  
**Punto de inicio:** (1, 1)  
**Punto de salida:** (43, 47)  

---

## 1. Configuración Experimental

### Descripción del Problema
Se implementó un analizador de desempeño para seis algoritmos de búsqueda de caminos en un laberinto de 64×64 celdas. El objetivo es encontrar la ruta más corta desde el punto inicial (1, 1) hasta el punto de salida (43, 47).

### Algoritmos Evaluados
1. **BFS (Breadth-First Search)** - Búsqueda por amplitud
2. **DFS (Depth-First Search)** - Búsqueda por profundidad
3. **Greedy (Manhattan)** - Búsqueda voraz con heurística Manhattan
4. **Greedy (Euclidiana)** - Búsqueda voraz con heurística Euclidiana
5. **A* (Manhattan)** - Búsqueda A* con heurística Manhattan
6. **A* (Euclidiana)** - Búsqueda A* con heurística Euclidiana

### Heurísticas Utilizadas
- **Manhattan:** Distancia = |Δx| + |Δy|
- **Euclidiana:** Distancia = √(Δx² + Δy²)

### Métricas Registradas
- **Largo del Camino:** Número de pasos en la solución encontrada
- **Nodos Explorados:** Cantidad de nodos visitados durante la búsqueda
- **Tiempo de Ejecución:** Tiempo en milisegundos (ms)
- **Factor de Ramificación:** Promedio de nodos expandidos por nivel

---

## 2. Resultados del Caso Base

Se ejecutó cada algoritmo una sola vez con los puntos fijos (inicio: (1,1), salida: (43,47)).

| Algoritmo | Nodos Explorados | Largo del Camino | Tiempo (ms) |
|-----------|------------------|------------------|------------|
| BFS | 665 | 128 | 11.0765 |
| DFS | 465 | 128 | 2.2228 |
| Greedy (Manhattan) | 240 | 128 | 1.9984 |
| Greedy (Euclidiana) | 402 | 132 | 1.9984 |
| A* (Manhattan) | 547 | 128 | 1.9987 |
| A* (Euclidiana) | 600 | 128 | 1.9996 |

### Observaciones del Caso Base
- **BFS** garantiza optimalidad pero expande el mayor número de nodos (665)
- **DFS** encuentra una solución óptima con menos nodos explorados (465)
- **Greedy (Manhattan)** es muy eficiente con solo 240 nodos explorados
- **Greedy (Euclidiana)** explora más nodos (402) y encuentra una solución subóptima (132 pasos vs 128)
- **A* (Manhattan)** mantiene balance entre optimalidad y eficiencia (547 nodos, 128 pasos)
- **A* (Euclidiana)** explora más nodos que A* (Manhattan) (600 vs 547) para la misma solución

---

## 3. Resultados de Simulaciones Aleatorias

Se ejecutó cada algoritmo con 5 conjuntos de puntos de inicio aleatorios y salida fija en (43, 47). La tabla muestra los valores promedio.

| Algoritmo | Nodos Promedio | Pasos Promedio | Tiempo Promedio (ms) |
|-----------|----------------|----------------|----------------------|
| BFS | 274.60 | 44.20 | 3.1246 |
| DFS | 344.40 | 45.00 | 3.1263 |
| Greedy (Manhattan) | 183.20 | 44.20 | 0.0000 |
| Greedy (Euclidiana) | 195.60 | 45.80 | 0.0000 |
| A* (Manhattan) | 225.40 | 44.20 | 0.0000 |
| A* (Euclidiana) | 233.60 | 44.20 | 0.0000 |

### Observaciones de Simulaciones
- **Greedy (Manhattan)** tiene el mejor desempeño promedio con solo 183.20 nodos explorados
- **BFS y DFS** mantienen consistencia en promedio de pasos (44.20 y 45.00 respectivamente)
- **A* (Manhattan)** es ligeramente más eficiente que A* (Euclidiana) en nodos explorados
- Los algoritmos Greedy y A* muestran tiempo de ejecución registrado como 0.0000 ms, indicando ejecución extremadamente rápida

---

## 4. Factor de Ramificación

El factor de ramificación aproximado se calculó usando la fórmula: b ≈ (nodos_explorados)^(1/profundidad)

| Algoritmo | Factor de Ramificación |
|-----------|----------------------|
| BFS | 1.0461 |
| DFS | 1.0115 |
| Greedy (Manhattan) | 1.0392 |
| Greedy (Euclidiana) | 1.0349 |
| A* (Manhattan) | 1.0426 |
| A* (Euclidiana) | 1.0436 |

### Análisis del Factor de Ramificación
- Todos los algoritmos presentan un factor de ramificación cercano a 1.0 (rango 1.0115 - 1.0461)
- Esto indica un espacio de búsqueda **altamente restringido** debido a la estructura del laberinto
- **DFS** tiene el factor más bajo (1.0115), seguido por **Greedy (Euclidiana)** (1.0349)
- **BFS** tiene el factor más alto (1.0461), lo que explica por qué explora más nodos
- Un factor cercano a 1.0 significa que en promedio solo hay ~1 nodo viable por nivel de profundidad

---

## 5. Discusión de Implementación y Resultados

### Desafíos de Implementación

1. **BFS (Búsqueda por Amplitud)**
   - **Desafío:** Requiere mantener una cola de todos los nodos visitados, consumiendo memoria
   - **Solución:** Uso de deque de Python para operaciones O(1) en ambos extremos
   - **Resultado:** Garantiza solución óptima pero con alto costo computacional

2. **DFS (Búsqueda por Profundidad)**
   - **Desafío:** Riesgo de explorar caminos muy profundos antes de encontrar la salida
   - **Solución:** Implementación común con pila implícita (recursión)
   - **Resultado:** No garantiza optimalidad pero explora menos nodos que BFS en este caso

3. **Greedy Search**
   - **Desafío:** La heurística puede llevar hacia direcciones subóptimas localmente
   - **Desafío:** La heurística Euclidiana a veces es menos precisa que Manhattan en mazos
   - **Solución:** Implementación de ambas heurísticas para comparación
   - **Resultado:** Greedy (Manhattan) es la más eficiente pero ocasionalmente subóptimo

4. **A* Search**
   - **Desafío:** Balance entre costo del camino (g) y heurística (h)
   - **Solución:** F(n) = g(n) + h(n), priorizando nodos por valor F menor
   - **Resultado:** Garantiza optimalidad similar a BFS pero con exploración similar a Greedy

### Observaciones Clave
- La **estructura del laberinto** (64×64 con paredes) favorece algoritmos con heurísticas
- El **tiempo de ejecución** como métrica es engañoso en laberintos pequeños (todos < 12ms)
- Los algoritmos Greedy y A* tienen tiempo registrado como 0.0000ms, sugiriendo ejecuciones extremadamente rápidas
- La **diferencia real** en eficiencia se refleja mejor en "nodos explorados"

---

## 6. Análisis Comparativo de Algoritmos

### ¿En qué casos es mejor cada algoritmo?

#### BFS es mejor cuando:
- **Se requiere garantía de optimalidad absoluta**
- **La solución más corta es crítica**
- **El espacio de búsqueda es pequeño a mediano**
- **Ejemplo:** Navegación robótica que no puede permitir caminos subóptimos

#### DFS es mejor cuando:
- **Se necesita explorar rápidamente el espacio de estados**
- **La memoria es limitada** (usa menos que BFS)
- **Se requiere solución aceptable, no necesariamente óptima**
- **Ejemplo:** Juegos de estrategia con límites de tiempo

#### Greedy (Manhattan) es mejor cuando:
- **Se necesita máxima velocidad de ejecución**
- **La proximidad a la meta es clara** (edificios con pasillos ortogonales)
- **Se acepta solución subóptima por velocidad**
- **Ejemplo:** Videojuegos, navegación en tiempo real
- **Hallazgo:** En este laberinto, Greedy (Manhattan) encontró soluciones óptimas

#### Greedy (Euclidiana) es mejor cuando:
- **El movimiento es continuo** (no restringido a cuadrículas)
- **La distancia euclidiana es realmente relevante**
- **Resultado en maze:** Ligeramente peor que Manhattan (132 vs 128 pasos)

#### A* (Manhattan) es mejor cuando:
- **Se requiere optimalidad sin exploración exhaustiva**
- **Se necesita balance velocidad-optimalidad**
- **La heurística Manhattan es confiable** (laberintos con paredes ortogonales)
- **Ejemplo:** Planificación de rutas en ciudades, pláne

#### A* (Euclidiana) es mejor cuando:
- **El espacio es continuo o casi continuo**
- **Se prefiere la distancia geométrica directa**
- **Resultado:** Ligeramente menos eficiente que A* (Manhattan) en laberintos

---

## 7. Interpretación de Métricas

### Largo del Camino
- **Métrica de Optimalidad:** Mide qué tan eficiente es la solución
- **En este laberinto:** 
  - Solución óptima encontrada: **128 pasos** (BFS, DFS, Greedy Manhattan, A*)
  - Greedy Euclidiana: **132 pasos** (subóptimo por +4 pasos)
- **Conclusión:** Greedy (Manhattan) logró optimalidad a costo computacional mínimo

### Nodos Explorados
- **Métrica de Eficiencia de Búsqueda:** Menos nodos = búsqueda más dirigida
- **Ranking por eficiencia:**
  1. Greedy (Manhattan): 240 nodos
  2. Greedy (Euclidiana): 402 nodos
  3. A* (Manhattan): 547 nodos
  4. BFS: 665 nodos (exhaustivo pero óptimo)
  5. DFS: 465 nodos
- **Hallazgo:** Greedy explora 2.8× menos nodos que BFS

### Tiempo de Ejecución
- **Métrica variable por máquina:** En este proyecto, tiempos absolutos < 12ms
- **Más relevante:** Tiempo relativo entre algoritmos
- **Tendencia:** Mayoría cerca de 2ms, excepto BFS (11ms) y DFS (2.2ms)
- **Conclusión:** Para laberintos pequeños, tiempo es menos discriminante que nodos explorados

### Factor de Ramificación
- **Métrica de estructura del árbol de búsqueda**
- **Valor ~1.0:** Indica espacio altamente restrictivo (pocas alternativas por nivel)
- **Implicación:** El laberinto tiene estructura lineal (pocos caminos alternativos)
- **Beneficio:** Favorece algoritmos con heurísticas que cierren rápidamente

---

## 8. Análisis de Optimalidad

### Soluciones Encontradas
- **BFS:** 128 pasos ✓ **Óptima**
- **DFS:** 128 pasos ✓ **Óptima** (por suerte, no garantizado)
- **Greedy (Manhattan):** 128 pasos ✓ **Óptima**
- **Greedy (Euclidiana):** 132 pasos ✗ **Subóptima** (+4 pasos)
- **A* (Manhattan):** 128 pasos ✓ **Óptima**
- **A* (Euclidiana):** 128 pasos ✓ **Óptima**

### Hallazgo Sorprendente
**Greedy (Manhattan) encontró la solución óptima de 128 pasos**, demostrando que para este laberinto:
- Una heurística simple y rápida es suficiente
- Los algoritmos más "sofisticados" no necesariamente mejoran

### ¿Por qué DFS encontró óptima?
- DFS no garantiza optimalidad, pero en este caso fue afortunado
- Probablemente exploró caminos que conducían directamente hacia la meta
- En laberintos más complejos, DFS sería subóptimo

---

## 9. Conclusiones

### Recomendaciones Algorítmicas

1. **Para máxima velocidad:** 
   - **Usar Greedy (Manhattan)**
   - Ventaja: 183.20 nodos promedio, ejecución instantánea
   - Riesgo: Puede ser subóptimo en laberintos complejos

2. **Para balance óptimo:**
   - **Usar A* (Manhattan)**
   - Ventaja: Optimalidad garantizada, exploración razonable (225.40 nodos)
   - Ideal para aplicaciones de tiempo real

3. **Para garantía absoluta de optimalidad:**
   - **Usar BFS**
   - Ventaja: Optimalidad garantizada (128 pasos siempre)
   - Desventaja: Alto consumo de memoria y nodos (665 en caso base)

4. **Evitar:**
   - **Greedy (Euclidiana):** Menos eficiente que Manhattan sin ventaja aparente
   - **DFS:** No garantiza optimalidad y no es significativamente más rápido que BFS

### Insights sobre el Laberinto

- **Estructura altamente restringida** (factor ramificación ~1.0)
- **Pocos caminos alternativos** disponibles en cada punto
- **Las heurísticas son muy efectivas** porque hay direcciones claramente mejores
- **Tamaño (64×64) es manejable** para todos los algoritmos

### Oportunidades de Mejora

1. Implementar **IDA* (Iterative Deepening A*)** para mejor uso de memoria
2. Probar heurísticas **diagonales** o **chebyshev** en laberintos más grandes
3. Implementar **Jump Point Search** para optimizar en laberintos uniform-cost
4. Evaluar **algoritmos probabilísticos** como RRT para espacios muy grandes

---

## 10. Referencias Metodológicas

- **BFS:** Garantiza camino más corto; complejidad O(V+E)
- **DFS:** Explora primero en profundidad; complejidad O(V+E)
- **Greedy:** Utiliza heurística h(n); O(b^d) con heurística efectiva
- **A*:** Combines g(n) + h(n); óptimo si h es admissible
- **Heurística Manhattan:** Válida para movimiento en 4 direcciones (arriba/abajo/izquierda/derecha)
- **Heurística Euclidiana:** Válida para movimiento diagonal/continuo

---

**Documento generado:** 27 de Marzo de 2026  
**Datos experimentales:** Extraídos en vivo del notebook MazeAlgorithms.ipynb  
**Laberinto utilizado:** test_maze (1).txt (64×64 celdas)
