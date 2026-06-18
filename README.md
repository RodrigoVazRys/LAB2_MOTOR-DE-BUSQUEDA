# Lab 2 — Motor de Búsqueda TF-IDF
**Minería de Datos · Unidad 2 — Del Texto al Significado · UPCh 2026A**

---

## Descripción

Implementación de un motor de búsqueda basado en **TF-IDF + Similitud Coseno** construido desde cero, usando solo Python estándar y la librería `math`. El corpus procesado proviene del Lab 1.

---

## Requisitos previos

- Python 3.11 instalado y en el PATH del sistema
- El archivo `corpus_procesado.json` debe estar en esta misma carpeta (se genera al ejecutar el Lab 1)
- Git Bash **o** CMD (Símbolo del sistema) — **no PowerShell**

---

## Setup del entorno (solo una vez)

### CMD (Símbolo del sistema)

```cmd
:: 1. Crear el entorno virtual (desde la raíz del repositorio)
python -m venv .venv

:: 2. Activarlo
call .venv\Scripts\activate.bat

:: 3. Instalar dependencias
pip install -r requirements.txt

:: 4. Descargar el modelo español de spaCy
python -m spacy download es_core_news_sm
```

### Git Bash

```bash
# 1. Crear el entorno virtual (desde la raíz del repositorio)
python -m venv .venv

# 2. Activarlo
source .venv/Scripts/activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Descargar el modelo español de spaCy
python -m spacy download es_core_news_sm
```

---

## Ejecutar el notebook

### CMD

```cmd
call .venv\Scripts\activate.bat
jupyter lab Lab2_Motor_de_busqueda.ipynb
```

### Git Bash

```bash
source .venv/Scripts/activate
jupyter lab Lab2_Motor_de_busqueda.ipynb
```

> **Si `jupyter` no se reconoce**, usa la ruta directa:
>
> ```cmd
> :: CMD
> .venv\Scripts\jupyter.exe lab Lab2_Motor_de_busqueda.ipynb
> ```
>
> ```bash
> # Git Bash
> .venv/Scripts/jupyter lab Lab2_Motor_de_busqueda.ipynb
> ```

---

## Archivos de este Lab

| Archivo | Descripción |
|---|---|
| `Lab2_Motor_de_busqueda.ipynb` | Notebook principal con todos los TODOs resueltos |
| `corpus_procesado.json` | Corpus tokenizado generado por el Lab 1 |
| `requirements.txt` | Dependencias del entorno virtual |
| `AI_USAGE.md` | Declaración de uso de IA (honestidad académica) |

---

## Algoritmos implementados

| Función | Fórmula | Descripción |
|---|---|---|
| `tf(doc)` | `f(t,d) / \|d\|` | Frecuencia relativa del término en el documento |
| `idf(corpus)` | `ln(N / df(t))` | Rareza global del término en el corpus |
| `tfidf(doc, idf_)` | `tf(t,d) · idf(t)` | Peso combinado |
| `coseno(v1, v2)` | `v1·v2 / (||v1|| ||v2||)` | Similitud angular entre vectores |
| `buscar(consulta, k)` | — | Devuelve top-k documentos más relevantes |

> **Regla del curso:** `TfidfVectorizer` y otras cajas negras están **prohibidas** para el núcleo. `scikit-learn` solo se usa en la celda 5 (opcional) para verificación.

---

## Desactivar el entorno virtual

```bash
deactivate
```
