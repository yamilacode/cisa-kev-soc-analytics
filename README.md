# Análisis de vulnerabilidades explotadas en el catálogo CISA KEV (2021–2026)

Análisis descriptivo y diagnóstico sobre **1.808 vulnerabilidades con explotación activa confirmada** publicadas por la Agencia de Ciberseguridad y Seguridad de Infraestructura de EE. UU. (**CISA KEV**), con corte al **27 de noviembre de 2026**, orientado a criterios prácticos de priorización para un equipo **SOC** (*Security Operations Center*).

Proyecto final desarrollado para la cátedra **Elementos de Aprendizaje de Máquina y Big Data** — Tecnicatura Universitaria en Tecnología de Programación (**UPSO**).

---

## Preguntas de investigación y hallazgos principales

1. **Endurecimiento de plazos límite y directiva BOD 26-04 (2026):**
   - Tras la puesta al día inicial de 2021 (mediana de **181 días**) y el estándar de **21 días** entre 2022 y 2025, en **2026** la mediana cayó a **3 días** (promedio de **8,67 días**; Kruskal-Wallis `H = 694,78`, `p < 0,001`), impulsada por la directiva **BOD 26-04** vigente desde junio de 2026.
   - Los **123 casos** marcados con `forensicTriage = Yes` (`6,80 %` del catálogo) exigen mitigación e investigación de posible intrusión en **3 días exactos** sin excepción.

   ![Evolución anual del plazo límite y quiebre dentro de 2026](grafico_3_evolucion_plazos_2026.png)

2. **Ransomware, plazos límite y rezago de atribución:**
   - El **20,02 %** del catálogo (**362 fallas**) registra uso confirmado en campañas de ransomware (`Known`).
   - En el catálogo completo, el promedio de `Known` parece mayor (**46,87** vs. **38,88 días**) por el arrastre histórico de 2021–2022. Al aislar el período normativo estable (**2023–2025**), la relación se invierte (**19,14** vs. **20,28 días**; Mann-Whitney `U = 27.114,5`, `p = 0,0013`), aunque la diferencia práctica es acotada (mediana de **21 días** en ambos grupos).
   - La proporción anual de `Known` cae de ~23–27 % (2021–2024) al **12,65 %** en 2025 y **8,64 %** en 2026, señal compatible con rezago en la confirmación pública: `Unknown` debe leerse como *"sin evidencia confirmada todavía"* y no como ausencia de riesgo.

3. **Concentración por fabricante (Pareto) vs. exposición al ransomware:**
   - Apenas **10 de los 303 fabricantes** reúnen el **52,10 %** del catálogo (**942 fallas**), liderados por Microsoft (**391**, `21,63 %`).
   - Volumen y riesgo de ransomware no coinciden: dentro del Top 10 por volumen, Apple (**96**) y Google (**77**) registran **0,00 %**, mientras los equipos de borde y servidores lideran con **Fortinet (43,75 %)**, **Ivanti (31,58 %)**, **Microsoft (29,92 %)** y **Oracle (28,26 %)**. Fuera del Top 10 por volumen, marcas con al menos 10 vulnerabilidades alcanzan tasas aún mayores, como **QNAP (81,82 %)**, **SonicWall (65,00 %)** y **Atlassian (57,14 %)**.

   ![Top 10 fabricantes: volumen frente a porcentaje con ransomware](grafico_5_fabricantes_ransomware.png)

4. **Velocidad de explotación frente a deuda técnica:**
   - Desde 2023 predominan los códigos CVE asignados en el mismo año de incorporación (**71,30 %** en 2026, mediana de **0 años**), pero persiste una cola larga con vulnerabilidades de hasta **18 años** de antigüedad incorporadas en 2025 y 2026 (máximo histórico de **20 años**).

5. **Causas raíz en el código (MITRE CWE) asociadas a ransomware:**
   - Tras excluir los **175** registros sin CWE y desagregar las **119** filas multi-CWE, los errores de memoria e inyección de comandos concentran alto volumen pero tasas moderadas de ransomware (`10,23 %` a `15,09 %`).
   - En cambio, deserialización, salto de directorios y fallas de autenticación superan el 30 % y casi triplican esa tasa: **CWE-502 (39,19 %)**, **CWE-22 (32,53 %)**, **CWE-287 (31,37 %)** y **CWE-306 (30,23 %)**.

   ![Top 10 debilidades CWE: menciones frente a tasa de ransomware](grafico_7_cwes_ransomware.png)

---

## Estructura del repositorio

- `analisis_cisa_kev.ipynb` — Notebook autocontenido con auditoría de calidad, limpieza, ingeniería de variables, pruebas no paramétricas (Kruskal-Wallis y U de Mann-Whitney) y generación de las 7 visualizaciones.
- `known_exploited_vulnerabilities.csv` — Dataset oficial de CISA KEV (corte al 27/11/2026; 1.808 registros y 12 columnas).
- `grafico_1_altas_anio.png` … `grafico_7_cwes_ransomware.png` — Gráficos generados en el análisis.
- `requirements.txt` — Dependencias de Python necesarias para reproducir el estudio.

---

## Cómo ejecutar el proyecto

```bash
pip install -r requirements.txt
jupyter notebook analisis_cisa_kev.ipynb
```

> El notebook lee `known_exploited_vulnerabilities.csv` por ruta relativa desde la misma carpeta, por lo que corre de arriba abajo sin configurar rutas locales.

---

## Autora

**Yamila Gisele Peña**  
Técnica Universitaria en Tecnología de Programación — Universidad Provincial del Sudoeste (UPSO)
