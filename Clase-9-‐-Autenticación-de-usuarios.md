# Clase 9 - Autenticación de usuarios

## Autenticación de usuario

Es el proceso de verificar la identidad de un usuario en una aplicación. En general se hace mediante un formulario de login donde el usuario ingresa sus credenciales.

### Importancia de proteger rutas

1. **Seguridad**: evita accesos no autorizados a secciones privadas de la aplicación.
2. **Personalización**: permite mostrar contenido específico para usuarios autenticados.
3. **Experiencia de Usuario**: mejora la experiencia al dirigir a los usuarios a las áreas correctas.

## Implementación de Formulario de Login

1. **Crear Componente**: desarrollar un componente React para el formulario de login.
2. **Estado Local**: usar useState para manejar los valores de usuario y contraseña.
3. **Manejo de Envío**: implementar función handleSubmit para procesar el envío del formulario.

Ejemplo:

```javascript
import { useNavigate } from 'react-router-dom';
import { useAuthContext } from '../context/AuthContext';

function Login() {
    const [usuario, setUsuario] = useState('');
    const [password, setPassword] = useState('');
    const { login } = useAuthContext();
    const navigate = useNavigate();
    
    const handleSubmit = (e) => {
        e.preventDefault();
        // Simulación de autenticación
        if (usuario === 'admin' && password === '1234') {
            login(usuario);
            navigate('/dashboard');
        } else {
            alert('Credenciales incorrectas');
        }
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <h2>Iniciar sesión</h2>
            <div>
                <label>Usuario:</label>
                <input type="text" value={usuario} onChange={(e) => setUsuario(e.target.value)} />
            </div>
            <div>
                <label>Contraseña:</label>
                <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} />
            </div>
            <button type="submit">Iniciar sesión</button>
        </form>
    );
}

export default Login;
```

## Manejo de Autenticación con Tokens (Simulada)

### Simulación de Autenticación

1. **Verificar Credenciales**: verificar si el usuario y contraseña son correctos.
2. **Generar Token**: crear un token simulado para el usuario autenticado.
3. **Actualizar Estado**: cambiar el estado global de autenticación.
4. **Redireccionar**: enviar al usuario a la página de dashboard.

### Manejo de Tokens Simulados

1. **Creación de Token**: generar un token simulado al autenticar al usuario.
2. **Almacenamiento**: guardar el token en localStorage para persistencia.

### Context API para Autenticación

1. **Crear Contexto**: definir AuthContext para manejar el estado global de autenticación.
2. **Proveedor de Contexto**: implementar AuthProvider para envolver la aplicación.
3. **Hook Personalizado**: crear useAuthContext para acceder al estado de autenticación.

```javascript
import React, { createContext, useState, useContext } from 'react';

// Crear el contexto de autenticación
const AuthContext = createContext();

export function AuthProvider({ children }) {
    const [user, setUser] = useState(null);

    const login = (username) => {
        // Simulando la creación de un token (en una app real, esto sería generado por un servidor)
        const token = `fake-token-${username}`;
        localStorage.setItem('authToken', token);
        setUser(username);
    };

    const logout = () => {
        localStorage.removeItem('authToken');
        setUser(null);
    };

    return (
        <AuthContext.Provider value={{ user, login, logout }}>
            {children}
        </AuthContext.Provider>
    );
}

export const useAuthContext = () => useContext(AuthContext);
```

## Protección de Rutas usando Context API

1. **Componente ProtectedRoute**: crear un componente para envolver rutas protegidas.
2. **Verificación de Autenticación**: comprobar si el usuario está autenticado.
3. **Redirección**: redirigir a login si no está autenticado.

### Implementación de ProtectedRoute

```javascript
import { Navigate } from 'react-router-dom';
import { useAuthContext } from '../context/AuthContext';

function ProtectedRoute({ children }) {
    const { user } = useAuthContext();
    if (!user) {
        return <Navigate to="/login" />;
    }

    return children;
}

export default ProtectedRoute;
```

## Integración en la Aplicación

1. **Envolver con AuthProvider**: aplicar AuthProvider al componente principal.
2. **Definir Rutas**: configurar rutas en App.js usando React Router.
3. **Proteger Rutas**: usar ProtectedRoute para rutas que requieren autenticación.

### Estructura de App.js
```javascript
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import Login from './components/Login';
import Dashboard from './components/Dashboard';
import ProtectedRoute from './components/ProtectedRoute';

function App() {
    return (
        <AuthProvider>
            <Router>
                <Routes>
                    <Route path="/login" element={<Login />} />
                    <Route path="/dashboard" element={ <ProtectedRoute> <Dashboard /> </ProtectedRoute>} />
                </Routes>
            </Router>
        </AuthProvider>
    );
}

export default App;
```
