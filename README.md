# 🎬 Blatubew - Full Stack Video Platform

> **La plataforma de videos sin anuncios de SegaSonicDark Corporation**

Blatubew es una completa plataforma de streaming de videos construida con **React** (frontend) y **Node.js/Express** (backend) que ofrece una experiencia de usuario limpia, rápida y sin interrupciones de anuncios.

![Status](https://img.shields.io/badge/status-active-success)
![React](https://img.shields.io/badge/React-18.2.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-Express-green)
![MongoDB](https://img.shields.io/badge/MongoDB-7.0-green)
![License](https://img.shields.io/badge/license-MIT-orange)

---

## ✨ Características Principales

### 🎥 Plataforma Completa
- ✅ **Sin Anuncios** - Disfruta de contenido puro
- 🎨 **Diseño SEGA Sonic Dark** - Interfaz elegante y moderna
- 📱 **Responsive** - Funciona en cualquier dispositivo
- ⚡ **Rendimiento Optimizado** - Carga rápida y fluida

### 👥 Sistema de Usuarios
- ✅ **Autenticación JWT** - Login y registro seguros
- 👤 **Perfiles de usuario** - Personaliza tu perfil
- 🔔 **Sistema de suscriptores** - Sigue a tus creadores favoritos
- 📊 **Estadísticas** - Datos de visualizaciones y likes

### 🎬 Gestión de Videos
- ✅ **Subida de videos** - Con validación de archivos
- 🔍 **Búsqueda en tiempo real** - Encuentra videos al instante
- 📁 **Categorización** - Organiza por categorías
- ⭐ **Sistema de likes** - Valida el contenido

### 💬 Interacción Social
- ✅ **Sistema de comentarios** - Comenta en videos
- 👍 **Like a comentarios** - Valida comentarios
- 🎯 **Replies** - Responde a comentarios
- 📊 **Contadores** - Vistas, likes, comentarios

---

## 🏗️ Arquitectura del Proyecto

### Frontend (React)
```
src/
├── components/          # Componentes reutilizables
├── pages/              # Páginas (Home, Login, Upload, etc)
├── context/            # Context API (Autenticación)
└── styles/             # CSS personalizado
```

### Backend (Express + MongoDB)
```
server/
├── models/             # Esquemas MongoDB
├── routes/             # Rutas API
├── middleware/         # Autenticación y validación
├── utils/              # Funciones auxiliares
└── index.js            # Servidor principal
```

---

## 🚀 Quick Start

### Requisitos
- Node.js 14+
- MongoDB 4.4+

### Instalación en 5 pasos

1. **Clonar repositorio**
   ```bash
   git clone https://github.com/SegaSonicDark/Blatubew-.git
   cd Blatubew-
   ```

2. **Instalar dependencias**
   ```bash
   npm install              # Frontend
   cd server && npm install # Backend
   cd ..
   ```

3. **Configurar variables de entorno**
   ```bash
   # .env (raíz)
   REACT_APP_API_URL=http://localhost:5000/api

   # server/.env
   MONGODB_URI=mongodb://localhost:27017/blatubew
   JWT_SECRET=tu_secret_key
   ```

4. **Iniciar MongoDB**
   ```bash
   mongod
   ```

5. **Ejecutar la aplicación**
   ```bash
   # Terminal 1: Backend
   cd server && npm run dev

   # Terminal 2: Frontend
   npm start
   ```

➡️ **La app estará en** `http://localhost:3000`

---

## 📚 Documentación

- [Guía de Instalación Completa](./INSTALLATION.md)
- [API Documentation](./API.md) *(próximamente)*
- [Guía de Contribución](./CONTRIBUTING.md) *(próximamente)*

---

## 🎨 Tema y Diseño

### Colores Corporativos (SEGA Sonic Dark)
```css
--primary: #8B5CF6          /* Púrpura */
--secondary: #EC4899        /* Rosa/Magenta */
--accent: #06B6D4           /* Cyan */
--dark-bg: #0F172A          /* Fondo Oscuro */
--card-bg: #1E293B          /* Tarjetas */
```

### Componentes
- **Navbar** - Navegación con búsqueda
- **Hero** - Sección destacada con animaciones
- **VideoGrid** - Grid responsivo de videos
- **VideoCard** - Tarjeta de video con modal reproductor
- **Comments** - Sistema de comentarios
- **AuthForms** - Login y registro
- **Profile** - Perfil de usuario

---

## 📡 API REST

### Autenticación
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/verify
PUT    /api/auth/profile
```

### Videos
```
GET    /api/videos              # Listar videos
GET    /api/videos/:id          # Obtener video
POST   /api/videos/upload       # Subir video
POST   /api/videos/:id/like     # Like a video
DELETE /api/videos/:id          # Eliminar video
```

### Comentarios
```
GET    /api/videos/:id/comments        # Obtener comentarios
POST   /api/videos/:id/comments        # Agregar comentario
POST   /api/comments/:id/like          # Like a comentario
DELETE /api/comments/:id               # Eliminar comentario
```

### Usuarios
```
GET    /api/users/:username            # Perfil público
POST   /api/users/:id/subscribe        # Suscribirse
GET    /api/users/:id/videos           # Videos del usuario
```

---

## 🔐 Seguridad

- ✅ Contraseñas hasheadas con **bcrypt**
- ✅ Autenticación con **JWT**
- ✅ Validación de entrada
- ✅ CORS habilitado
- ✅ Rutas protegidas

---

## 📊 Base de Datos

### Modelos MongoDB
- **User** - Usuarios y autenticación
- **Video** - Metadatos y URL de videos
- **Comment** - Comentarios en videos

### Relaciones
- User → muchos Videos
- Video → muchos Comments
- Comment → un User

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías |
|------|------------|
| **Frontend** | React 18, React Router, Axios, CSS3 |
| **Backend** | Node.js, Express, MongoDB, Mongoose |
| **Autenticación** | JWT, Bcrypt |
| **Base de datos** | MongoDB |
| **APIs** | RESTful |

---

## 📈 Roadmap

### V1.0 ✅ (Actual)
- [x] Autenticación de usuarios
- [x] Subida de videos
- [x] Sistema de comentarios
- [x] Like a videos
- [x] Búsqueda y filtrado
- [x] Perfiles de usuario

### V2.0 🔜 (Próximo)
- [ ] Sistema de suscriptores
- [ ] Recomendaciones personalizadas
- [ ] Notificaciones en tiempo real
- [ ] Live streaming
- [ ] Analytics de videos

### V3.0 💡 (Futuro)
- [ ] Sistema de monetización
- [ ] Chat en tiempo real
- [ ] Playlists personalizadas
- [ ] GraphQL API
- [ ] Mobile app

---

## 🐛 Reporting Bugs

Encuentra un bug? [Abre un Issue](https://github.com/SegaSonicDark/Blatubew-/issues) con:
- Descripción clara
- Pasos para reproducir
- Resultado esperado vs actual

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! 

```bash
1. Fork el proyecto
2. Crea una rama (git checkout -b feature/AmazingFeature)
3. Commit tus cambios (git commit -m 'Add AmazingFeature')
4. Push a la rama (git push origin feature/AmazingFeature)
5. Abre un Pull Request
```

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT** - Ver [LICENSE](./LICENSE) para detalles.

---

## 👨‍💼 Contacto

**SegaSonicDark Corporation**

- 🐙 GitHub: [@SegaSonicDark](https://github.com/SegaSonicDark)
- 📧 Email: contact@segasonicdarkcorp.com
- 🌐 Web: [segasonicdarkcorp.com](https://segasonicdarkcorp.com)

---

## 🙏 Agradecimientos

- React y comunidad open source
- MongoDB y Mongoose
- Express.js
- Todos los contribuidores

---

<div align="center">

**Hecho con 💜 por SegaSonicDark Corporation**

*Blatubew - La plataforma de videos sin anuncios que mereces*

[⬆ Volver al inicio](#-blatubew---full-stack-video-platform)

</div>
