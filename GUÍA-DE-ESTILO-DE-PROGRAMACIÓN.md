# La guía de estilo de codificación que usamos fue la de Google para Python:

Puedes encontrar la **Guía de Estilo de Google para Python** en este enlace oficial:  
🔗 **Google Python Style Guide:(https://google.github.io/styleguide/pyguide.html)](https://google.github.io/styleguide/pyguide.html)

## 📌 **Principales Reglas de la Guía de Estilo de Google para Python**  

### 🔹 **Formato y Convenciones**  
✅ **Indentación:** 4 espacios por nivel, sin tabulaciones.  
✅ **Límite de longitud de línea:** 80 caracteres (excepto en casos especiales).  
✅ **Espacios en blanco:**  
- 1 espacio después de comas y operadores (`x = y + 1`).  
- No espacio dentro de paréntesis, corchetes o llaves (`funcion(arg1, arg2)`). 

```
# Correcto
x = 5
if x > 0:
print("Positivo")

# Incorrecto
x=5
if(x>0) :
print ("Positivo")
```



### 🔹 **Nombres de Variables y Funciones**  
✅ **Variables y funciones en `snake_case`** (`nombre_variable`).  
✅ **Clases en `PascalCase`** (`NombreClase`).  
✅ **Constantes en `MAYÚSCULAS_CON_GUIONES_BAJOS`** (`MI_CONSTANTE`).  

```
# Correcto
def calcular_area(base, altura):
    return base * altura / 2

class Circulo:
    def __init__(self, radio):
        self.radio = radio

PI = 3.1416
```

### 🔹 **Uso de Strings y Comentarios**  
✅ **Strings:** Usar comillas simples (`'`) o dobles (`"`) de manera consistente.  
✅ **Comentarios:**  
   - **Docstrings (`"""` o `'''`)** para módulos, clases y funciones.  
   - **Comentarios `#` en línea** para aclaraciones.  

```
# Incorrecto
def suma(a,b):
  return a+b #Suma dos números

# Correcto
def suma(a, b):
    """Devuelve la suma de dos números."""
    return a + b
```

### 🔹 **Espaciado en Expresiones**  
✅ **Siempre usar espacios alrededor de operadores** (`x = a + b`).  
✅ **No dejar espacios antes de comas, paréntesis o corchetes**.  

```
# Correcto
x = (a + b) * (c - d)

# Incorrecto
x=( a+b )*( c - d )
```

### 🔹 **Estructuras de Control**  
✅ **Siempre usar `:` y `{}` en estructuras de control**.  
✅ **Evitar líneas excesivamente largas en `if`, `for`, `while`**.  

```
# Correcto
if valor > 0:
    print("Positivo")
elif valor < 0:
    print("Negativo")
else:
    print("Cero")

# Incorrecto
if valor>0: print("Positivo") 
elif valor<0: print("Negativo") 
else: print("Cero")
```

### 🔹 **Importaciones**  
✅ **Siempre poner las importaciones al inicio del archivo**.  
✅ **Usar `import` en líneas separadas** (no `import os, sys`).  
✅ **Evitar `from module import *`** (usar `from module import especifico`).  

```
# Correcto
import os
import sys

# Incorrecto
import os, sys
```

### 🔹 **Manejo de Excepciones**  
✅ **Usar `try-except` en lugar de comprobar errores manualmente**.  
✅ **Especificar la excepción en el `except`** (evitar `except:` a secas).  

```
# Correcto
try:
    resultado = 10 / x
except ZeroDivisionError:
    print("No se puede dividir por cero.")
```
