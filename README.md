# 🍽️ DigiCard — Sistema Multi-Tenant de Gestión para Restaurantes

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-API-ff1709?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**DigiCard** es una aplicación web fullstack diseñada para la digitalización y gestión integral de restaurantes bajo una arquitectura **multi-tenant**. Permite a múltiples organizaciones operar de forma independiente desde una misma plataforma, administrando sus cartas digitales, mesas, códigos QR, pedidos en tiempo real, historial de pagos y personal.

> **Nota:** Este repositorio funciona como **showcase de portafolio** del proyecto DigiCard, documentando su arquitectura, stack tecnológico y capturas de las vistas principales tanto del panel administrativo como de la experiencia móvil para comensales.

---

## ✨ Características Principales

- **🏢 Arquitectura Multi-Tenant:** Aislamiento completo de datos por organización (`orgSlug`). Cada restaurante gestiona de forma independiente sus categorías, productos, mesas, pedidos y usuarios.
- **📱 Experiencia Mobile-First para Clientes:** Acceso rápido mediante número de mesa o código QR, navegación por categorías, carrito interactivo y seguimiento del estado de pedidos en tiempo real (*En Marcha* → *Entregado*) junto con solicitud de cuenta.
- **🖥️ Panel Administrativo en Tiempo Real:** Monitor visual del estado de las mesas (*Ocupada*, pedidos pendientes, solicitud de *Cuenta*) con recarga automática configurable.
- **🔐 Autenticación y Roles:** Seguridad basada en **JWT** (*Access* y *Refresh Tokens*) con permisos diferenciados para Administradores, Staff y Clientes.
- **☁️ Gestión Multimedia en la Nube:** Carga y optimización de imágenes de platos y categorías con **Cloudinary**.
- **📄 API Documentada:** Endpoints RESTful documentados automáticamente con **Swagger UI** y **ReDoc** (`drf-yasg`).

---

## 📸 Galería del Sistema

### 📱 Vista del Cliente (Mobile)

Flujo optimizado para dispositivos móviles desde el ingreso a la mesa hasta el seguimiento de la orden:

#### 1. Bienvenida, Categorías y Menú
Ingreso por número de mesa, exploración visual de categorías y selección de platos para añadir al carrito.

![Vista móvil de bienvenida, categorías y productos](assets/6.png)

#### 2. Carrito y Seguimiento de Pedidos en Vivo
Resumen del pedido, confirmación de orden y actualización visual de estados (*En Marcha* / *Entregado*) más aviso de cuenta solicitada.

![Vista móvil de carrito e historial de pedidos](assets/7.png)

---

### 🖥️ Panel de Administración (Desktop)

#### 1. Monitor de Restaurante y Mesas
Control centralizado de mesas en tiempo real con indicadores de ocupación, contador de órdenes activas, alertas de solicitud de cuenta y modo de recarga automática.

![Panel de monitoreo de mesas y pedidos](assets/5.png)

#### 2. Gestión de Categorías y Productos
CRUD completo para administrar categorías y catálogo de platos (precios, imágenes alojadas en Cloudinary y disponibilidad).

![Gestión de categorías](assets/1.png)

![Gestión de productos](assets/2.png)

#### 3. Historial de Pagos
Registro detallado de transacciones por mesa, monto total, método de pago (efectivo / tarjeta), fecha y vista de detalle.

![Historial de pagos](assets/4.png)

#### 4. Gestión de Usuarios y Staff
Administración de cuentas del equipo con control de estado activo y permisos de staff.

![Gestión de usuarios](assets/3.png)

---

## 🚀 Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Backend** | Python 3.13, Django 5.2, Django REST Framework, SimpleJWT, `django-filter`, `drf-yasg`, Pillow, Gunicorn, WhiteNoise |
| **Frontend** | React 18, Vite 7, React Router DOM 7, Formik + Yup, Semantic UI React, Sass, Framer Motion, React Toastify, `qrcode.react`, Moment.js, Lodash |
| **Base de Datos & Storage** | PostgreSQL 14, Cloudinary |
| **Infraestructura & DevOps** | Docker, Docker Compose, pgAdmin 4, Railway |

---

## 🏗️ Arquitectura Modular

El sistema está dividido en una API REST desacoplada y una SPA en React:

```text
DigiCard/
├── backend/                  # API REST en Django + DRF
│   ├── icard/                # Configuración global, URLs, WSGI y Swagger/ReDoc
│   ├── organizations/        # Gestión multi-tenant por organización (orgSlug)
│   ├── users/                # Autenticación JWT y roles (Admin / Staff)
│   ├── categories/           # CRUD de categorías con imágenes
│   ├── products/             # CRUD de productos, precios y disponibilidad
│   ├── tables/               # Gestión de mesas y generación de QR
│   ├── orders/               # Ciclo de vida de pedidos por mesa
│   ├── payments/             # Registro e historial de pagos
│   └── Dockerfile
├── frontend/                 # SPA en React + Vite
│   ├── src/
│   │   ├── api/              # Clientes y servicios HTTP hacia DRF
│   │   ├── components/       # Componentes reutilizables (Admin y Client)
│   │   ├── pages/            # Vistas del Panel Admin y Carta del Cliente
│   │   ├── layouts/          # Layouts diferenciados por rol
│   │   ├── hooks/            # Custom hooks para lógica de negocio
│   │   ├── context/          # Manejo de sesión y estado global
│   │   └── routes/           # Enrutamiento protegido y público
│   └── Dockerfile
└── docker-compose.yml        # Orquestación local (PostgreSQL, pgAdmin, Backend, Frontend)
```

---

## 🔌 Endpoints y Documentación de API

La API sigue el estándar RESTful con autenticación Bearer JWT y documentación interactiva autogenerada:

- **Swagger UI:** `/swagger/` — Exploración y pruebas interactivas de endpoints.
- **ReDoc:** `/redoc/` — Referencia técnica limpia de esquemas y modelos.
- **Panel Django Admin:** `/admin/` — Administración interna a nivel de sistema.

---

## 📞 Contacto

**Mirco Calle**  
📧 Email: [mirkex.guitar@gmail.com](mailto:mirkex.guitar@gmail.com)

---

Desarrollado con ❤️ por **Mirco Calle**
