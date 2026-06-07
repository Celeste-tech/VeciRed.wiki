# Arquitectura del Sistema - VeciRed

## Diagrama General

┌─────────────────┐     HTTPS      ┌─────────────────┐
│   Frontend      │ ─────────────► │   Backend API   │
│  React + Vite   │                │  Node + Express │
│  (Vercel)       │                │  (Render)       │
└─────────────────┘                └────────┬────────┘
│
┌─────────────┴──────────────┐
│                            │
▼                            ▼
┌─────────────────┐       ┌─────────────────┐
│   PostgreSQL    │       │   Cloudinary    │
│   (Render)      │       │   (Imágenes)    │
└─────────────────┘       └─────────────────┘


## Capas del Sistema

### Frontend (Vercel)
- React 18 + Vite
- React Router para navegación
- Axios para peticiones HTTP
- Context API para estado global (AuthContext)

### Backend (Render)
- Node.js + Express 5
- Arquitectura MVC (Models, Controllers, Routes)
- JWT para autenticación
- Swagger para documentación de API

### Base de Datos (Render)
- PostgreSQL 18
- 7 tablas: usuario, perfil_prestador, categoria, perfil_categoria, zona_cobertura, foto, calificacion
- 1 vista: vista_calificaciones

## Flujo de Autenticación

1. Usuario envía correo y contraseña
2. Backend verifica credenciales con bcrypt
3. Backend genera token JWT (8h de validez)
4. Frontend almacena token en localStorage
5. Cada petición incluye token en header Authorization

## CI/CD Pipeline

Push a main/develop
│
▼
GitHub Actions
│
├── Instalar dependencias backend
├── Ejecutar pruebas Jest
├── Instalar dependencias frontend
└── Build Vite