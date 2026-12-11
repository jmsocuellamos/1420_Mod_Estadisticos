# Modelos Estadísticos

**Grado en Biotecnología · Universidad Miguel Hernández de Elche**

Web del curso: **https://jmsocuellamos.github.io/1420_Mod_Estadisticos/**

Este repositorio contiene la web y todos los materiales de la asignatura *Modelos Estadísticos*. El curso enseña paso a paso a **analizar datos reales con Python**. Empieza por la estadística descriptiva, sigue con los **modelos clásicos** y termina con el **machine learning** y las **redes neuronales**, siempre con la biología como hilo conductor.

Cada tema combina un cuaderno de Google Colab, que se abre directamente en el navegador, con una presentación o una infografía de apoyo. No hace falta instalar nada: basta con una cuenta de Google.

## Contenidos del curso

| Módulo | Nivel | Contenido |
|---|---|---|
| **01 · Fundamentos de programación Python y ciencia de datos** | Básico | Python en Colab: sintaxis, estructuras, módulos y estadística descriptiva inicial. |
| **02 · Modelos clásicos para el análisis de datos** | Intermedio | Regresión, ANOVA, ANCOVA, modelos lineales mixtos y modelos lineales generalizados (regresión logística y de Poisson). |
| **03 · Modelos de machine learning** | Avanzado | Aprendizaje automático con scikit-learn: aprendizaje supervisado y no supervisado, clasificación y modelos de supervivencia. |
| **04 · Modelos de redes neuronales** | Avanzado | Aprendizaje profundo con Keras: fundamentos, redes densas multicapa y redes convolucionales. |

En total hay **25 cuadernos completos** (teoría, código e interpretación), **4 cuadernos prácticos** (solo código, listo para aplicar a tus datos) y **21 presentaciones PDF e infografías**.

### Competencias

- Programar en Python como herramienta de análisis científico.
- Explorar y describir datos biológicos o biomédicos.
- Ajustar e interpretar modelos clásicos: regresión, ANOVA, ANCOVA, modelos mixtos y GLM.
- Aplicar técnicas de machine learning supervisado y no supervisado.
- Construir redes neuronales densas y convolucionales con Keras.
- Trabajar de forma reproducible en cuadernos de Google Colab.

## Apartados de la web

1. **Sobre el curso**: objetivos, tipos de material y la presentación general *Modelización Estadística en Biotecnología*.
2. **Competencias adquiridas**.
3. **Materiales del curso**: los cuatro módulos, con buscador y filtros por tipo de recurso y por nivel.
4. **Trabajos de evaluación**: estudios de caso en tres bloques (modelos lineales, modelos lineales generalizados y clasificación con machine learning).
5. **Profesorado del curso**.
6. **Preguntas frecuentes**.

## Estructura del repositorio

```
├── index.html      Web del curso (GitHub Pages)
├── cuadernos/      Cuadernos de Google Colab (.ipynb)
│                   NNN_nombre.ipynb     → cuaderno completo
│                   NNN-pr_nombre.ipynb  → cuaderno práctico
├── material/       Presentaciones PDF (NNN-pp_…) e infografías PNG (NNN-inf_…)
│   └── portadas/   Imágenes de portada de la web
├── trabajos/       Estudios de caso de los trabajos de evaluación
└── .nojekyll       Indica a GitHub Pages que publique los ficheros tal cual
```

El número `NNN` de cada fichero es el código del tema y marca el orden recomendado.

## Cómo usar los cuadernos

1. En la web, pulsa **Abrir en Colab** en el cuaderno que quieras.
2. El cuaderno se abre directamente desde este repositorio.
3. Antes de modificarlo, usa **Archivo → Guardar una copia en Drive** y trabaja siempre sobre tu copia. Si no lo haces, tus cambios no se guardan.

## Cómo añadir o actualizar materiales

1. Sube el fichero a su carpeta (`cuadernos/`, `material/` o `trabajos/`) siguiendo la convención de nombres.
2. En `index.html`, busca el bloque `const MODULOS` y añade una línea en el módulo que corresponda:
   - Cuaderno completo: `{"cod": "XX", "titulo": "...", "ruta": "cuadernos/XXX_nombre.ipynb"}`
   - Cuaderno práctico: `{"cod": "XX-pr", "titulo": "...", "ruta": "cuadernos/XXX-pr_nombre.ipynb", "tipo": "practico"}`
   - PDF o infografía: `{"cod": "XX-pp", "titulo": "...", "ruta": "material/XXX-pp_nombre.pdf"}`
3. Guarda los cambios. GitHub Pages actualiza la web en uno o dos minutos.

## Profesorado

**Javier Morales**. Departamento de Estadística, Matemáticas e Informática, Universidad Miguel Hernández de Elche. Área de Estadística e Investigación Operativa.
[ORCID 0000-0002-7814-5176](https://orcid.org/0000-0002-7814-5176)

Material desarrollado por los equipos de trabajo de [IA4LEGOS](https://ia4legos.umh.es/).

## Licencia

El código de este repositorio se distribuye bajo la licencia [GNU GPL v3](LICENSE). Los cuadernos indican en su cabecera la licencia de su contenido (CC BY-SA 4.0).
