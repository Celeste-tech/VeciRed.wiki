# Guía de Contribución - VeciRed

## Flujo de Trabajo Git

Usamos **Git Flow** con dos ramas principales:

- `main` — Código en producción
- `develop` — Desarrollo activo

## Pasos para Contribuir

### 1. Clonar el repositorio
```bash
git clone https://github.com/Celeste-tech/VeciRed.git
cd VeciRed
```

### 2. Crear rama de feature
```bash
git checkout develop
git checkout -b feature/nombre-funcionalidad
```

### 3. Desarrollar y hacer commits
```bash
git add .
git commit -m "feat: descripción del cambio"
```

### 4. Push y Pull Request
```bash
git push origin feature/nombre-funcionalidad
```
Luego crear un Pull Request hacia `develop` en GitHub.

## Convención de Commits

| Prefijo | Uso |
|---------|-----|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de bug |
| `docs:` | Documentación |
| `test:` | Pruebas |
| `ci:` | CI/CD |
| `chore:` | Tareas de mantenimiento |

## Ejecutar Pruebas Antes de Hacer PR

```bash
cd backend
npm test
```

El pipeline de CI/CD verificará automáticamente que las pruebas pasen.

## Estructura del Proyecto

```
VeciRed/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   └── __tests__/
│   └── index.js
├── frontend/
│   └── src/
│       ├── pages/
│       ├── components/
│       ├── context/
│       └── services/
└── .github/
    └── workflows/
        └── ci.yml
```