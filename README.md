# 📊 Laboratorio de Pandas DataFrames

Este repositorio contiene el desarrollo práctico de la unidad de **DataFrames** con la librería Pandas, basado en la guía del **Profesor. Carlos Navia**. Los ejemplos han sido adaptados utilizando datos reales del equipo de desarrollo del proyecto **AURA**.

## 🚀 Descripción del Proyecto
El objetivo de esta actividad es dominar la manipulación de estructuras de datos bidimensionales en Python. Se recrearon paso a paso los ejercicios del material de formación, aplicándolos a un contexto de desarrollo de software.

## 🛠️ Contenido del Repositorio

### 1. Creación de DataFrames
Se exploraron las diversas formas de inicializar una tabla de datos:
* **Diccionarios:** Método estándar vinculando claves a columnas.
* **Listas de Listas:** Estructura fila por fila con definición manual de encabezados.
* **NumPy Arrays:** Integración de matrices numéricas con Pandas.
* **Series:** Construcción de tablas mediante la unión de columnas independientes.

### 2. Atributos de Estructura
Uso de propiedades intrínsecas para auditoría de datos:
* `.shape`: Dimensiones de la tabla.
* `.columns` e `.index`: Identificación de ejes.
* `.dtypes`: Verificación de tipos de datos (int64, object, datetime).
* `.size` y `.empty`: Metadatos de volumen y estado.

### 3. Métodos de Exploración
Funciones clave para el análisis inicial de grandes volúmenes de datos:
* `head()` y `tail()`: Visualización de extremos.
* `info()`: Resumen técnico de memoria y nulidad.
* `describe()`: Estadísticas descriptivas automáticas.

### 4. Indexación y Selección Avanzada
* **loc**: Selección basada en etiquetas (nombres).
* **iloc**: Selección basada en posiciones enteras.
* **Slicing**: Segmentación de datos para análisis focalizado.
* **Índices Temporales**: Manejo de cronogramas con `pd.date_range`.

## 💻 Ejemplo de Implementación (Contexto AURA)

```python
import pandas as pd

# Representación de los integrantes del equipo
data = {
    'Nombre': ['Adrian', 'Santiago', 'Juan Pablo', 'Jeffry'],
    'Rol': ['Backend', 'Frontend', 'Database', 'Software Lead'],
    'Edad': [22, 19, 24, 34]
}

df_equipo = pd.DataFrame(data)

# Configuración de índice profesional
df_equipo.set_index('Nombre', inplace=True)

# Acceso rápido a información específica
print(df_equipo.loc['Jeffry', 'Rol'])

⚙️ Tecnologías Utilizadas
Lenguaje: Python 3

Librerías: Pandas, NumPy

Entorno: Pop!_OS / VS Code

Control de Versiones: Git & GitHub

Desarrollado por: Jeffry Lopez

Fecha: Marzo 2026