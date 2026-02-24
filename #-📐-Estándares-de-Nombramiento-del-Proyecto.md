## 🧩 Introducción

Con el fin de garantizar la legibilidad, mantenibilidad y consistencia del código a lo largo del proyecto, se han definido estándares de nombramiento basados en las mejores prácticas de la industria para cada una de las tecnologías utilizadas.

Dado que el proyecto utiliza múltiples lenguajes (JavaScript y Python), se adoptan convenciones específicas para cada uno.

---

## 🟢 Estándares para Frontend (React / Next.js)

Se siguen las convenciones recomendadas por la comunidad de JavaScript y React.

### 🔹 Variables y funciones

Se utiliza **camelCase**, donde la primera palabra va en minúscula y las siguientes comienzan con mayúscula.

Ejemplo:

~~~javascript
const totalPrice = 100;

function calculateTotal() {
  return totalPrice;
}
~~~

---

### 🔹 Componentes de React

Se utiliza **PascalCase**, donde cada palabra inicia con mayúscula.

Ejemplo:

~~~javascript
function OrderCard() {
  return <div>Order</div>;
}
~~~

---

### 🔹 Archivos de componentes

Los archivos deben tener el mismo nombre del componente en **PascalCase**.

Ejemplo:

~~~
OrderCard.jsx
UserProfile.jsx
~~~

---

### 🔹 Constantes globales

Se utiliza **UPPER_CASE** con guiones bajos para constantes.

Ejemplo:

~~~javascript
const API_URL = "https://api.example.com";
~~~

---

## 🔵 Estándares para Backend y Procesamiento de Datos (Python / FastAPI)

Se adopta el estándar oficial de Python: **PEP 8**.

### 🔹 Variables y funciones

Se utiliza **snake_case**, donde las palabras se separan con guiones bajos.

Ejemplo:

~~~python
total_price = 100

def calculate_total():
    return total_price
~~~

---

### 🔹 Clases

Se utiliza **PascalCase**.

Ejemplo:

~~~python
class OrderService:
    pass
~~~

---

### 🔹 Archivos

Se utiliza **snake_case** para nombres de archivos.

Ejemplo:

~~~
order_service.py
user_controller.py
~~~

---

## 🟣 Base de Datos (PostgreSQL)

Se siguen buenas prácticas de nombramiento para bases de datos relacionales.

### 🔹 Tablas

Se utiliza **snake_case** y nombres en plural.

Ejemplo:

~~~
users
orders
order_items
~~~

---

### 🔹 Columnas

Se utiliza **snake_case**.

Ejemplo:

~~~
user_id
created_at
total_price
~~~

---

## ⚙️ Consistencia del Proyecto

La adopción de estos estándares permite:

- Mejorar la legibilidad del código  
- Facilitar el trabajo en equipo  
- Reducir errores de interpretación  
- Mantener coherencia entre los diferentes módulos del sistema  

---

## 📚 Referencias

- PEP 8 – Style Guide for Python Code: https://peps.python.org/pep-0008/  
- React Documentation: https://react.dev/  
- JavaScript Naming Conventions: https://developer.mozilla.org/  
