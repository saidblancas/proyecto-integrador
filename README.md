# Atlas de cónicas: equipo 3

Estudio de la cónica rotada

**5x² + 4xy + 2y² − 2 = 0**

Página del proyecto: https://saidblancas.github.io/proyecto-integrador/

## Equipo

| Integrante | Actividad (propuesta por confirmar) |
|---|---|
| Uri Alfonso Guerra | Análisis: pruebas, clasificación, rotación, forma canónica, elementos y comprobaciones |
| Said Alberto Blancas Cuervo | Página de inicio, visualización 2D y 3D, y publicación en GitHub |
| David Israel Noriega | Simulación Monte Carlo, convergencia, conclusiones y revisión de referencias |

## Resultados

| Resultado | Valor |
|---|---|
| Tipo de cónica | Elipse (B² − 4AC = −24) |
| Ángulo de rotación | θ ≈ 26.57° |
| Forma canónica | x′²/(1/3) + y′²/2 = 1 |
| Semiejes | a = √2, b = 1/√3 |
| Distancia focal | c = √(5/3) |
| Excentricidad | e = √30/6 ≈ 0.9129 |
| Focos (en x, y) | ±(−1/√3, 2/√3) |
| Área | √6·π/3 ≈ 2.5651 |

## Contenido del sitio

- **Inicio:** resumen de resultados y calculadora de cónicas.
- **Análisis:** pruebas, clasificación, rotación, elementos y comprobaciones.
- **Visualización:** gráfica 2D, lugar geométrico, matriz de rotación y gráfica 3D.
- **Monte Carlo:** estimación del área y convergencia.
- **Conclusiones:** resultados, distribución del trabajo y referencias.

## Cómo usarlo

La página completa está en `index.html`. Se puede abrir directamente en Chrome, Edge o Firefox, sin instalar nada.

Los cálculos interactivos usan HTML, CSS y JavaScript.

### Código en Python (opcional)

Si el repositorio incluye `conicas.py`, se ejecuta con:

```bash
pip install numpy
python conicas.py
```

## Publicación en GitHub Pages

1. Colocar `index.html` en la raíz o en la carpeta `docs`.
2. Ir a **Settings → Pages → Deploy from a branch**.
3. Elegir la rama `main` y la carpeta correspondiente.
4. Guardar y esperar unos minutos.

## Referencias sugeridas (por confirmar)

- Stewart, J. *Cálculo de varias variables*. Cengage Learning.
- Strang, G. *Introduction to Linear Algebra*. Wellesley-Cambridge Press.
- Lehmann, C. H. *Geometría analítica*. Limusa.
