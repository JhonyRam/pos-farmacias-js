# 💊 Sistema POS & Control Interno para Farmacias

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)

Plataforma web profesional para la gestión de inventario, punto de venta (POS) y control interno de medicamentos en boticas locales. Diseñado bajo una arquitectura desacoplada utilizando **React** para una interfaz de usuario fluida y reactiva tipo Single Page Application (SPA), y **Django REST Framework (DRF)** para un backend seguro, escalable y robusto.

## 🚀 Características Clave

- 📦 **Control de Lotes y Vencimientos:** Monitoreo en tiempo real del stock con semaforización (rojo, amarillo, verde) para la fecha de expiración de fármacos.
- 🛒 **Punto de Venta Integrado (POS):** Carrito de compras veloz con búsqueda indexada por principio activo o nombre comercial del medicamento.
- 🔐 **Roles y Permisos Avanzados:** Control de acceso basado en roles (RBAC) para cajeros, farmacéuticos y administradores mediante autenticación JWT.
- 📊 **Reportes Financieros:** Gráficas analíticas de ingresos diarios, balance de caja y sugerencias automáticas de reabastecimiento (stock mínimo).

## 🏛️ Arquitectura Desacoplada (Decoupled Architecture)

El sistema está completamente estructurado de la siguiente forma:

- **`frontend/`**: Cliente SPA moderno construido con **React, Vite** y gestión de estados con hooks avanzados, estilizado con **Tailwind CSS**.
- **`backend/`**: API REST robusta construida con **Django** y **Django REST Framework (DRF)**, serializadores de datos optimizados y base de datos relacional MySQL.

## 🛠️ Requisitos de Ejecución

### Backend (Django)
1. Instala las dependencias de Python:
   ```bash
   pip install -r requirements.txt
   ```
2. Ejecuta las migraciones:
   ```bash
   python manage.py migrate
   ```
3. Inicia el servidor de desarrollo:
   ```bash
   python manage.py runserver
   ```

### Frontend (React)
1. Instala las dependencias de NodeJS:
   ```bash
   npm install
   ```
2. Inicia el servidor de desarrollo Vite:
   ```bash
   npm run dev
   ```

---
Desarrollado por **[Jhony E. Ramos Ticse](https://github.com/Clun0x)**.
