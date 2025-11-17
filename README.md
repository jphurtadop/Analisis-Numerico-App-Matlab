# Analisis-Numerico-App-Matlab
Aplicación en MATLAB App Designer para métodos numéricos: raíces, sistemas de ecuaciones e interpolación. Trabajo final de Análisis Numérico.
# 📊 Aplicación de Análisis Numérico en MATLAB  
### Proyecto Final – Análisis Numérico  
**Autor:** Juan Pablo Hurtado  
---

## 🧩 Descripción del Proyecto

Esta aplicación fue desarrollada en **MATLAB App Designer** como proyecto final del curso de **Análisis Numérico**.  
Permite ejecutar, comparar y visualizar diferentes métodos numéricos para:

- **Capítulo 1:** Métodos para encontrar raíces de ecuaciones no lineales  
  - Bisección  
  - Regla Falsa  
  - Punto Fijo  
  - Newton-Raphson  
  - Secante  
  - Raíces Múltiples  

- **Capítulo 2:** Métodos iterativos para resolver sistemas de ecuaciones lineales  
  - Jacobi  
  - Gauss-Seidel  
  - SOR (Successive Over-Relaxation)

- **Capítulo 3:** Métodos de interpolación  
  - Vandermonde  
  - Newton  
  - Lagrange  
  - Spline lineal  
  - Spline cúbico  
  - Comparación de errores entre métodos

La aplicación incluye **tablas de iteraciones**, **gráficos dinámicos**, **manejo de errores**, y un **generador de informes comparativos automáticos** en cada capítulo.

---
## 🖥️ Requisitos del Sistema

Para ejecutar correctamente la aplicación se necesita:

- **MATLAB** R2021a o superior (ideal R2022+)
- **App Designer** habilitado  
- Toolboxes necesarias:
  - *MATLAB base*  
  - *Symbolic Math Toolbox* (solo si agregas funciones simbólicas, opcional)

---

## 🚀 Cómo ejecutar la aplicación

1. Descarga este repositorio:
git clone https://github.com/jphurtadop/Analisis-Numerico-App-Matlab.git

markdown
Copiar código
O descarga directamente el botón **Code → Download ZIP**.

2. Abre MATLAB.

3. Desde MATLAB, abre el archivo:
AnalisisNumericoApp.mlapp

markdown
Copiar código

4. Haz clic en **Run** (botón verde).

5. Listo.  
La aplicación se abrirá en una ventana independiente.

---

## 📘 Manual de usuario

El repositorio contiene un documento donde se explica:

- Cómo ingresar los datos correctamente  
- Cómo funciona cada método  
- Ejemplos numéricos para probar  
- Recomendaciones para interpretar los gráficos  
- Posibles errores comunes y cómo evitarlos  

Puedes encontrarlo en:

📁 `/docs/Manual_Analisis_Numerico.pdf`  
o  
📁 `/docs/Manual_Analisis_Numerico.docx`  

---

## 🧪 Ejemplos de prueba incluidos

### **Capítulo 1 – Función recomendada para pruebas**
- **f(x)** = `x^3 − x − 1`
- **g(x)** = `(x^3 − 1)` (para Punto Fijo)
- **f′(x)** = `3x^2 − 1`
- **f″(x)** = `6x`
- Intervalo: `[1, 2]`
- x0 inicial: `1`
- tolerancia: `1e-6`

### **Capítulo 2 – Sistema recomendado**
Matriz A:
[ 10 -1 2;
-1 11 -1;
2 -1 10 ]

css
Copiar código
Vector b:
[6; 25; -11]

makefile
Copiar código

### **Capítulo 3 – Datos de prueba**
X:
0 1 2 3

makefile
Copiar código
Y:
1 2 1 2

yaml
Copiar código

---

## 📈 Funcionalidades destacadas

- Gráficos interactivos que muestran la convergencia de cada método  
- Tablas dinámicas de iteraciones  
- Informes comparativos automáticos entre todos los métodos  
- Manejo de errores y validaciones para evitar fallos  
- Cálculo de errores: relativo, absoluto o por función  
- Interfaz intuitiva y ordenada por capítulos  

---
