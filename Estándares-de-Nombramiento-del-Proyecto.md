## Introduction

In order to ensure readability, maintainability, and consistency of the code throughout the project, naming standards have been defined based on industry best practices for each of the technologies used.

Since the project uses multiple languages (JavaScript and Python), specific conventions are adopted for each one.

---

## Standards for Frontend (React / Next.js)

The conventions recommended by the JavaScript and React community are followed.

### Variables and functions

**camelCase** is used, where the first word is lowercase and the following words start with uppercase letters.

Example:

~~~javascript
const totalPrice = 100;

function calculateTotal() {
  return totalPrice;
}
~~~

---

### React Components

**PascalCase** is used, where each word starts with an uppercase letter.

Example:

~~~javascript
function OrderCard() {
  return <div>Order</div>;
}
~~~

---

### Component files

Files must have the same name as the component in **PascalCase**.

Example:

~~~
OrderCard.jsx
UserProfile.jsx
~~~

---

### Global constants

**UPPER_CASE** with underscores is used for constants.

Example:

~~~javascript
const API_URL = "https://api.example.com";
~~~

---

## Standards for Backend and Data Processing (Python / FastAPI)

The official Python standard is adopted: **PEP 8**.

### Variables and functions

**snake_case** is used, where words are separated by underscores.

Example:

~~~python
total_price = 100

def calculate_total():
    return total_price
~~~

---

### Classes

**PascalCase** is used.

Example:

~~~python
class OrderService:
    pass
~~~

---

### Files

**snake_case** is used for file names.

Example:

~~~
order_service.py
user_controller.py
~~~

---

## Database (PostgreSQL)

Best practices for naming in relational databases are followed.

### Tables

**snake_case** and plural names are used.

Example:

~~~
users
orders
order_items
~~~

---

### Columns

**snake_case** is used.

Example:

~~~
user_id
created_at
total_price
~~~

---

## References

- PEP 8 – Style Guide for Python Code: https://peps.python.org/pep-0008/  
- React Documentation: https://react.dev/  
- JavaScript Naming Conventions: https://developer.mozilla.org/  