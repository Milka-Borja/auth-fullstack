### Tarea 3:
#### Backend + Frontend + MongoDB + Registro


## Características 

- **Registro de usuarios** con validación
- **Verificación de cuenta** por email
- **Olvido de contraseña** con enlace de recuperación
- **Reset de contraseña** seguro
- **Autenticación con JWT** (JSON Web Tokens)
- **Contraseñas encriptadas** con bcryptjs
- **CORS** habilitado
- **Interfaz moderna** con React
- **Validaciones en cliente y servidor**

## Stack Tecnológico 

### Backend
- **Node.js** + **Express.js** - Framework web
- **MongoDB** + **Mongoose** - Base de datos
- **JWT** - Autenticación segura
- **bcryptjs** - Encriptación de contraseñas
- **Nodemailer** - Envío de emails
- **CORS** - Manejo de solicitudes cruzadas

### Frontend
- **React 19** - Librería UI
- **Vite** - Bundler y dev server
- **React Router** - Enrutamiento
- **Axios** - Cliente HTTP
- **ESLint** - Linting de código

## Estructura del Proyecto 📁

```
auth-fullstack/
├── backend/
│   ├── controllers/
│   │   └── auth.controller.js      # Lógica de autenticación
│   ├── models/
│   │   └── User.js                 # Modelo de usuario
│   ├── routes/
│   │   └── auth.routes.js          # Rutas de autenticación
│   ├── utils/
│   │   └── sendEmail.js            # Configuración de emails
│   ├── server.js                   # Entrada del servidor
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── pages/
    │   │   ├── Register.jsx         # Página de registro
    │   │   ├── VerifyAccount.jsx    # Página de verificación
    │   │   ├── ForgotPassword.jsx   # Página de olvido de contraseña
    │   │   └── ResetPassword.jsx    # Página de reset de contraseña
    │   ├── services/
    │   │   └── authService.js       # Servicios de API
    │   ├── App.jsx
    │   └── main.jsx
    ├── index.html
    └── package.json
```

## Requisitos Previos 

- **Node.js** (v14 o superior)
- **npm** o **yarn**
- **MongoDB** (instancia local o Atlas)
- **Cuenta de email** (para Nodemailer - Gmail, SendGrid, etc.)

## API Endpoints 

### Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Registrar nuevo usuario |
| `GET` | `/api/auth/verify/:token` | Verificar cuenta con token |
| `POST` | `/api/auth/forgot-password` | Solicitar recuperación de contraseña |
| `POST` | `/api/auth/reset-password/:token` | Reset de contraseña con token |

### Ejemplos de Solicitudes

**Registro:**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "usuario@example.com",
    "password": "MiContraseña123",
    "name": "Juan Pérez"
  }'
```

**Verificación de Cuenta:**
```bash
curl -X GET http://localhost:3000/api/auth/verify/token_aqui
```

**Olvido de Contraseña:**
```bash
curl -X POST http://localhost:3000/api/auth/forgot-password \
  -H "Content-Type: application/json" \
  -d '{"email": "usuario@example.com"}'
```

**Reset de Contraseña:**
```bash
curl -X POST http://localhost:3000/api/auth/reset-password/token_aqui \
  -H "Content-Type: application/json" \
  -d '{"password": "NuevaContraseña123"}'
```

## Flujo de Autenticación 

1. **Registro**: El usuario se registra con email y contraseña
2. **Verificación**: Se envía un email con enlace de verificación
3. **Activación**: El usuario verifica su cuenta haciendo clic en el enlace
4. **Acceso**: El usuario puede iniciar sesión
5. **Recuperación**: Si olvida su contraseña, puede solicitar reset
6. **Reset**: El usuario recibe email con enlace para resetear contraseña

## Notas Importantes ⚠️

- Las contraseñas se encriptan con **bcryptjs** (nunca se almacenan en texto plano)
- Los **tokens JWT** tienen expiración configurada
- Los **enlaces de verificación** incluyen tokens únicos y seguros
- Se validan emails y contraseñas en cliente y servidor
- CORS está habilitado para desarrollo local


<img width="1537" height="616" alt="image" src="https://github.com/user-attachments/assets/49038a6c-cc46-4dee-bd8d-7cbad6776199" />


<img width="906" height="550" alt="image" src="https://github.com/user-attachments/assets/53dc041e-e903-41e6-b466-e677fa4a64c0" />


<img width="915" height="529" alt="image" src="https://github.com/user-attachments/assets/b3ff29d1-36d1-4fde-9714-961a376009bf" />


