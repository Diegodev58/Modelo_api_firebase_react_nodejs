# Guía Universal de Rutas Privadas con Context (React + Node.js)

Te preparé una guía completa, modular y reutilizable para tus futuras aplicaciones. Sigue estos pasos y tendrás un sistema de autenticación robusto en minutos.

---

## 📋 Estructura del Proyecto Completa

```
Proyecto/
├── Server/
│   ├── server.js
│   ├── Router/
│   │   ├── loginRouter.js
│   │   └── privateRouter.js
│   ├── Controles/
│   │   ├── loginControles.js
│   │   └── userControles.js
│   ├── Midewre/
│   │   └── validarToken.js
│   └── Config/
│       └── database.js
│
└── Cliente/
    ├── src/
    │   ├── components/
    │   │   ├── public/
    │   │   │   ├── Login.js
    │   │   │   └── Register.js
    │   │   └── private/
    │   │       ├── Dashboard.js
    │   │       └── Profile.js
    │   ├── context/
    │   │   ├── authContext.js
    │   │   └── authReducer.js
    │   ├── routes/
    │   │   ├── PrivateRoute.js
    │   │   └── AppRoutes.js
    │   ├── config/
    │   │   ├── axios.js
    │   │   └── tokenAuth.js
    │   ├── App.js
    │   └── index.js
```

---

## 🔒 PARTE 1: BACKEND (Node.js + Express)

### 1.1 Instalación de Dependencias

```bash
cd Server
npm init -y
npm install express jsonwebtoken bcrypt cors dotenv
npm install --save-dev nodemon
```

---

### 1.2 Configuración del Servidor (`Server/server.js`)

```javascript
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const loginRouter = require('./Router/loginRouter');
const privateRouter = require('./Router/privateRouter');

const app = express();

// Middleware global
app.use(cors()); // Permite peticiones del frontend
app.use(express.json()); // Parsea JSON del body

// Rutas
app.use('/api/auth', loginRouter);
app.use('/api/private', privateRouter); // Todas las rutas privadas empiezan con /api/private

// Puerto
const PORT = process.env.PORT || 3030;
app.listen(PORT, () => {
    console.log(`✅ Servidor corriendo en http://localhost:${PORT}`);
});
```

---

### 1.3 Middleware de Validación de Token (`Server/Midewre/validarToken.js`)

```javascript
const jwt = require('jsonwebtoken');

/**
 * @function validarToken
 * @description Middleware que verifica si el token JWT es válido
 * @param {Object} req - Request de Express
 * @param {Object} res - Response de Express  
 * @param {Function} next - Función next() para continuar
 */
const validarToken = (req, res, next) => {
    // 1. Buscar el token en el header 'x-auth-token'
    const token = req.header('x-auth-token');

    // 2. Si no hay token, denegar acceso
    if (!token) {
        return res.status(401).json({
            autenticado: false,
            mensaje: '❌ Acceso denegado. No se proporcionó token.'
        });
    }

    try {
        // 3. Verificar el token con la clave secreta
        const decoded = jwt.verify(token, process.env.JWT_SECRET || 'clave-secreta-super-segura');
        
        // 4. Si es válido, guardar datos del usuario en req.user
        req.user = decoded; // { userId: '...', email: '...' }
        
        // 5. Continuar con la siguiente función
        next();
    } catch (error) {
        // 6. Si el token es inválido o expiró
        res.status(401).json({
            autenticado: false,
            mensaje: '❌ Token inválido o expirado.'
        });
    }
};

module.exports = validarToken;
```

---

### 1.4 Controlador de Login (`Server/Controles/loginControles.js`)

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

// Simula usuarios (reemplaza con tu base de datos)
const USUARIOS_FAKE = [
    {
        id: '1',
        email: 'admin@universal.com',
        password: '$2b$10$TuPasswordHasheado' // Usa bcrypt para generar esto
    }
];

/**
 * @function loginUsuario
 * @description Autentica usuario y genera token JWT
 */
const loginUsuario = async (req, res) => {
    try {
        const { email, password } = req.body;

        // 1. Buscar usuario
        const usuario = USUARIOS_FAKE.find(u => u.email === email);
        if (!usuario) {
            return res.status(400).json({
                autenticado: false,
                mensaje: '❌ Credenciales inválidas'
            });
        }

        // 2. Verificar password
        const passwordValido = await bcrypt.compare(password, usuario.password);
        if (!passwordValido) {
            return res.status(400).json({
                autenticado: false,
                mensaje: '❌ Credenciales inválidas'
            });
        }

        // 3. Crear token JWT (expira en 24h)
        const token = jwt.sign(
            { userId: usuario.id, email: usuario.email },
            process.env.JWT_SECRET || 'clave-secreta-super-segura',
            { expiresIn: '24h' }
        );

        // 4. Enviar respuesta
        res.json({
            autenticado: true,
            mensaje: '✅ Login exitoso',
            token: token,
            usuario: {
                id: usuario.id,
                email: usuario.email
            }
        });

    } catch (error) {
        console.error('Error en login:', error);
        res.status(500).json({
            autenticado: false,
            mensaje: '❌ Error del servidor'
        });
    }
};

module.exports = { loginUsuario };
```

---

### 1.5 Controlador de Datos Privados (`Server/Controles/userControles.js`)

```javascript
/**
 * @function obtenerDatosUsuario
 * @description Ruta protegida que devuelve datos del usuario autenticado
 */
const obtenerDatosUsuario = (req, res) => {
    // req.user viene del middleware validarToken
    res.json({
        mensaje: '✅ Acceso a ruta privada concedido',
        usuario: req.user,
        datos: ['Dato secreto 1', 'Dato secreto 2']
    });
};

module.exports = { obtenerDatosUsuario };
```

---

### 1.6 Rutas (`Server/Router/`)

**`loginRouter.js`** - Público
```javascript
const express = require('express');
const { loginUsuario } = require('../Controles/loginControles');
const router = express.Router();

// POST /api/auth/login
router.post('/login', loginUsuario);

module.exports = router;
```

**`privateRouter.js`** - Protegido
```javascript
const express = require('express');
const validarToken = require('../Midewre/validarToken');
const { obtenerDatosUsuario } = require('../Controles/userControles');
const router = express.Router();

// Aplicar middleware a TODAS las rutas de este router
router.use(validarToken);

// GET /api/private/user-data
router.get('/user-data', obtenerDatosUsuario);

module.exports = router;
```

---

## 🎨 PARTE 2: FRONTEND (React)

### 2.1 Context y Reducer (`Cliente/src/context/`)

**`authReducer.js`** - Lógica de estado
```javascript
/**
 * @constant authReducer
 * @description Reducer para manejar el estado de autenticación
 * @param {Object} state - Estado actual
 * @param {Object} action - Acción a ejecutar { type, payload }
 */
export const authReducer = (state, action) => {
    switch (action.type) {
        case 'LOGIN_EXITOSO':
            // Guardar token y usuario
            localStorage.setItem('token', action.payload.token);
            return {
                ...state,
                autenticado: true,
                token: action.payload.token,
                usuario: action.payload.usuario,
                cargando: false
            };

        case 'CERRAR_SESION':
            // Limpiar todo
            localStorage.removeItem('token');
            return {
                ...state,
                autenticado: false,
                token: null,
                usuario: null,
                cargando: false
            };

        case 'VERIFICAR_TOKEN':
            // Verificar si hay token almacenado
            const token = localStorage.getItem('token');
            if (token) {
                return {
                    ...state,
                    token: token,
                    autenticado: true,
                    cargando: false
                };
            }
            return {
                ...state,
                cargando: false
            };

        case 'ERROR_AUTH':
            localStorage.removeItem('token');
            return {
                ...state,
                autenticado: false,
                token: null,
                usuario: null,
                error: action.payload,
                cargando: false
            };

        default:
            return state;
    }
};
```

**`authContext.js`** - Contexto global
```javascript
import React, { createContext, useReducer, useEffect } from 'react';
import { authReducer } from './authReducer';
import client from '../config/axios';
import tokenAuth from '../config/tokenAuth';

// 1. Crear Context
export const AuthContext = createContext();

// 2. Estado inicial
const initialState = {
    autenticado: false,
    token: null,
    usuario: null,
    cargando: true, // Útil para mostrar spinner mientras verifica token
    error: null
};

// 3. Provider Component
export const AuthProvider = ({ children }) => {
    const [state, dispatch] = useReducer(authReducer, initialState);

    // 4. Verificar token al cargar la app
    useEffect(() => {
        verificarTokenInicial();
    }, []);

    // 5. Función para verificar token al iniciar
    const verificarTokenInicial = async () => {
        const token = localStorage.getItem('token');
        if (token) {
            // Configurar token en headers
            tokenAuth(token);
            
            try {
                // Intentar obtener datos del usuario para validar token
                const res = await client.get('/private/user-data');
                if (res.data.autenticado !== false) {
                    dispatch({
                        type: 'LOGIN_EXITOSO',
                        payload: { token, usuario: res.data.usuario }
                    });
                }
            } catch (error) {
                // Token inválido o expirado
                dispatch({
                    type: 'ERROR_AUTH',
                    payload: 'Sesión expirada. Por favor inicia sesión de nuevo.'
                });
            }
        } else {
            dispatch({ type: 'VERIFICAR_TOKEN' });
        }
    };

    // 6. Función de Login
    const iniciarSesion = async (email, password) => {
        try {
            const res = await client.post('/auth/login', { email, password });
            
            if (res.data.autenticado) {
                // Configurar token en headers
                tokenAuth(res.data.token);
                
                dispatch({
                    type: 'LOGIN_EXITOSO',
                    payload: {
                        token: res.data.token,
                        usuario: res.data.usuario
                    }
                });
                return { exito: true };
            }
        } catch (error) {
            const mensaje = error.response?.data?.mensaje || 'Error al iniciar sesión';
            dispatch({
                type: 'ERROR_AUTH',
                payload: mensaje
            });
            return { exito: false, mensaje };
        }
    };

    // 7. Función de Logout
    const cerrarSesion = () => {
        tokenAuth(null); // Limpiar headers
        dispatch({ type: 'CERRAR_SESION' });
    };

    // 8. Value para provider
    const value = {
        autenticado: state.autenticado,
        token: state.token,
        usuario: state.usuario,
        cargando: state.cargando,
        error: state.error,
        iniciarSesion,
        cerrarSesion
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
};
```

---

### 2.2 Componente de Ruta Privada (`Cliente/src/routes/PrivateRoute.js`)

```javascript
import React, { useContext } from 'react';
import { Navigate } from 'react-router-dom';
import { AuthContext } from '../context/authContext';

/**
 * @component PrivateRoute
 * @description Componente que protege rutas privadas. Si no está autenticado,
 * redirige automáticamente al login.
 * 
 * @param {Object} props
 * @param {React.Component} props.component - Componente a renderizar si está autenticado
 * @param {string} props.path - Ruta (opcional, para debugging)
 */
const PrivateRoute = ({ component: Component, ...rest }) => {
    const { autenticado, cargando } = useContext(AuthContext);

    // Mientras verifica el token, mostrar spinner
    if (cargando) {
        return (
            <div style={{ display: 'flex', justifyContent: 'center', alignItems: 'center', height: '100vh' }}>
                <h2>🔍 Verificando sesión...</h2>
            </div>
        );
    }

    // Si NO está autenticado, redirigir a login
    if (!autenticado) {
        return <Navigate to="/login" replace />;
    }

    // Si está autenticado, renderizar el componente
    return <Component {...rest} />;
};

export default PrivateRoute;
```

---

### 2.3 Configuración de Rutas (`Cliente/src/routes/AppRoutes.js`)

```javascript
import React from 'react';
import { Routes, Route } from 'react-router-dom';
import Login from '../components/public/Login';
import Dashboard from '../components/private/Dashboard';
import Profile from '../components/private/Profile';
import PrivateRoute from './PrivateRoute';

/**
 * @component AppRoutes
 * @description Configuración centralizada de todas las rutas
 */
const AppRoutes = () => {
    return (
        <Routes>
            {/* RUTAS PÚBLICAS - Acceso libre */}
            <Route path="/login" element={<Login />} />
            <Route path="/" element={<Login />} />

            {/* RUTAS PRIVADAS - Requieren autenticación */}
            <Route 
                path="/dashboard" 
                element={<PrivateRoute component={Dashboard} />} 
            />
            <Route 
                path="/profile" 
                element={<PrivateRoute component={Profile} />} 
            />

            {/* RUTA 404 */}
            <Route path="*" element={<div><h1>404 - Página no encontrada</h1></div>} />
        </Routes>
    );
};

export default AppRoutes;
```

---

### 2.4 Componentes de Ejemplo

**`Cliente/src/components/public/Login.js`**
```javascript
import React, { useState, useContext } from 'react';
import { useNavigate } from 'react-router-dom';
import { AuthContext } from '../../context/authContext';

const Login = () => {
    const [email, setEmail] = useState('admin@universal.com');
    const [password, setPassword] = useState('123456');
    const [mensaje, setMensaje] = useState('');
    
    const { iniciarSesion, autenticado } = useContext(AuthContext);
    const navigate = useNavigate();

    const handleSubmit = async (e) => {
        e.preventDefault();
        setMensaje('');
        
        const resultado = await iniciarSesion(email, password);
        
        if (resultado.exito) {
            navigate('/dashboard'); // Redirigir al dashboard
        } else {
            setMensaje(resultado.mensaje || 'Error de login');
        }
    };

    // Si ya está autenticado, redirigir
    if (autenticado) {
        navigate('/dashboard', { replace: true });
    }

    return (
        <div style={{ maxWidth: '400px', margin: '50px auto', padding: '20px', border: '1px solid #ccc' }}>
            <h2>🔐 Iniciar Sesión</h2>
            {mensaje && <p style={{ color: 'red' }}>{mensaje}</p>}
            <form onSubmit={handleSubmit}>
                <div>
                    <label>Email:</label><br/>
                    <input 
                        type="email" 
                        value={email} 
                        onChange={(e) => setEmail(e.target.value)}
                        style={{ width: '100%', padding: '8px', margin: '10px 0' }}
                    />
                </div>
                <div>
                    <label>Password:</label><br/>
                    <input 
                        type="password" 
                        value={password} 
                        onChange={(e) => setPassword(e.target.value)}
                        style={{ width: '100%', padding: '8px', margin: '10px 0' }}
                    />
                </div>
                <button type="submit" style={{ width: '100%', padding: '10px', background: '#007bff', color: 'white', border: 'none' }}>
                    Ingresar
                </button>
            </form>
        </div>
    );
};

export default Login;
```

**`Cliente/src/components/private/Dashboard.js`**
```javascript
import React, { useContext, useEffect, useState } from 'react';
import { AuthContext } from '../../context/authContext';
import { useNavigate } from 'react-router-dom';
import client from '../../config/axios';

const Dashboard = () => {
    const { usuario, cerrarSesion } = useContext(AuthContext);
    const [datos, setDatos] = useState([]);
    const navigate = useNavigate();

    // Obtener datos privados del backend
    useEffect(() => {
        const fetchData = async () => {
            try {
                const res = await client.get('/private/user-data');
                setDatos(res.data.datos);
            } catch (error) {
                console.error('Error al obtener datos:', error);
            }
        };
        fetchData();
    }, []);

    const handleLogout = () => {
        cerrarSesion();
        navigate('/login');
    };

    return (
        <div style={{ padding: '20px' }}>
            <h1>🏠 Dashboard Privado</h1>
            <p>Bienvenido, <strong>{usuario?.email}</strong></p>
            
            <h3>Datos Privados del Backend:</h3>
            <ul>
                {datos.map((dato, i) => <li key={i}>{dato}</li>)}
            </ul>

            <button onClick={handleLogout} style={{ padding: '10px', background: '#dc3545', color: 'white', border: 'none' }}>
                Cerrar Sesión
            </button>
        </div>
    );
};

export default Dashboard;
```

---

### 2.5 App.js Principal (`Cliente/src/App.js`)

```javascript
import React from 'react';
import { BrowserRouter } from 'react-router-dom';
import { AuthProvider } from './context/authContext';
import AppRoutes from './routes/AppRoutes';

/**
 * @component App
 * @description Componente raíz que envuelve toda la app con AuthProvider y Router
 */
function App() {
    return (
        <AuthProvider>
            <BrowserRouter>
                <AppRoutes />
            </BrowserRouter>
        </AuthProvider>
    );
}

export default App;
```

---

## 🚀 PARTE 3: FLUJO DE TRABAJO

### 3.1 Diagrama de Flujo

```
1. USUARIO INGRESA APP
   ↓
2. authContext.js → useEffect()
   ↓
3. Verifica localStorage → ¿Hay token?
   ├─ SÍ → tokenAuth(token) + Llama /private/user-data
   │       └─ Válido → autenticado: true
   │       └─ Inválido → autenticado: false + Borra token
   └─ NO → autenticado: false
   ↓
4. Ruta Solicitada
   ├─ Pública (/login) → Renderiza componente
   └─ Privada (/dashboard) → PrivateRoute.js verifica
       ├─ autenticado: true → Renderiza componente
       └─ autenticado: false → Navigate to="/login"
   ↓
5. LOGIN
   ├─ Usuario envía credenciales
   └─ authContext → iniciarSesion() → POST /auth/login
       ├─ Éxito → Guarda token + autenticado: true
       └─ Error → Muestra mensaje
   ↓
6. ACCESO PRIVADO
   ├─ client.js → Añade x-auth-token automáticamente
   └─ Backend validarToken.js → Verifica
       ├─ Válido → Continúa
       └─ Inválido → 401 Unauthorized
   ↓
7. LOGOUT
   └─ cerrarSesion() → Borra token + autenticado: false
```

---

## 🔐 PARTE 4: SEGURIDAD Y MEJORES PRÁCTICAS

### 4.1 Variables de Entorno

**Backend** (`.env`)
```env
JWT_SECRET=mi_clave_super_secreta_y_larga_minimo_32_caracteres
PORT=3030
```

**Frontend** (`.env`)
```env
REACT_APP_BACKEND_URL=http://localhost:3030
```

### 4.2 Consideraciones Clave

| Feature | Implementación | ¿Por Qué? |
|---------|----------------|-----------|
| **Token en Headers** | `x-auth-token` | Estándar, fácil de interceptar con Axios |
| **HTTP Only Cookie** | Opción más segura | Previene XSS, pero requiere configuración CORS |
| **Refresh Token** | Implementar pronto | Mejora seguridad sin pedir login constante |
| **Bcrypt Salt** | `>= 10 rounds` | Protege contraseñas |
| **JWT Expiration** | `24h` o menos | Reduce ventana de ataque |
| **CORS** | Configurar dominios específicos | No usar `*` en producción |

---

## 🎯 PARTE 5: CÓMO USAR ESTO EN TU PRÓXIMA APP

### 5.1 Instalación Rápida

```bash
# Backend
cd Server
npm install
echo "JWT_SECRET=tu_clave_secreta_aleatoria" > .env
npm run dev

# Frontend
cd Cliente
npm install
npm start
```

### 5.2 Para Añadir Nuevas Rutas Privadas

**Backend:**
```javascript
// Server/Controles/nuevoControles.js
const nuevaFuncion = (req, res) => {
    res.json({ mensaje: 'Datos privados', user: req.user });
};

// Server/Router/privateRouter.js
router.get('/nueva-ruta', nuevoControles.nuevaFuncion);
```

**Frontend:**
```javascript
// Cliente/src/routes/AppRoutes.js
<Route 
    path="/nueva-ruta" 
    element={<PrivateRoute component={NuevoComponente} />} 
/>
```

### 5.3 Para Acceder al Usuario en Cualquier Componente

```javascript
import { useContext } from 'react';
import { AuthContext } from '../context/authContext';

const MiComponente = () => {
    const { usuario, autenticado } = useContext(AuthContext);
    
    return <div>{usuario?.email}</div>;
};
```

---

## 📦 Resumen de Archivos Clave

| Archivo | Propósito | ¿Qué Hace? |
|---------|-----------|------------|
| **`validarToken.js`** | Middleware | Verifica JWT en cada petición |
| **`authContext.js`** | Estado Global | Maneja login, logout, verificación |
| **`PrivateRoute.js`** | Protección Rutas | Redirige si no está autenticado |
| **`tokenAuth.js`** | Axios Headers | Configura token automáticamente |
| **`.env`** | Seguridad | Almacena claves secretas |

---

## 🎓 Conclusión

Este sistema es **100% reutilizable**. Para tu próxima app:

1. **Copia la estructura** de carpetas
2. **Adapta los modelos** de usuario a tu base de datos
3. **Añade rutas** en `AppRoutes.js` y `privateRouter.js`
4. **Usa `useContext(AuthContext)`** para acceder al usuario en cualquier componente

El flujo es **automático**: verifica, redirige y protege sin intervención manual en cada componente.
