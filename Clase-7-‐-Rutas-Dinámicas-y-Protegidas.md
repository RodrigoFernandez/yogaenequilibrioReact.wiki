# Rutas dinámicas

Contienen parámetros variables, permiten mostrar contenido específico basado en la URL.

## Beneficios

- **Flexibilidad**: permiten crear páginas con contenido variable en base a parámetros de URL.
- **Reutilización**: un componente puede manejar múltiples variaciones de contenido.
- **SEO**: mejora la indexación de páginas individuales en motores de búsqueda.

Ejemplo:

```javascript
import { Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import Productos from './pages/Productos';
import ProductoDetalle from './pages/ProductoDetalle';
function App() {
    return (
    <div>
        <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/productos" element={<Productos />} />
            <Route path="/productos/:id" element={<ProductoDetalle />} />
        </Routes>
    </div> );}
export default App;
```

## Uso del hook useParams

Permite acceder a los parámetros de la URL dentro del componente.

Ejemplo:

```javascript
import React from 'react';
import { useParams } from 'react-router-dom';
function ProductoDetalle() {
    const { id } = useParams();
    return (
        <div>
            <h1>Detalle del Producto</h1>
            <p>Este es el detalle del producto con ID: {id}</p>
        </div>
    );
}
export default ProductoDetalle;
```

# Rutas protegidas

Las rutas protegidas restringen el acceso a ciertas partes de la aplicación según condiciones específicas. Se suele usar para áreas que requieren autenticación o permisos especiales del usuario.

## Ventajas

- **Seguridad**: restringen el acceso a áreas sensibles de la aplicación.
- **Experiencia de Usuario**: dirigen a los usuarios a las áreas apropiadas según su estado de autenticación.
- **Control de Acceso**: permiten implementar niveles de acceso para distintos tipos de usuarios.

## Implementación

1. **Crear componente**: desarrollar un componente que verifique la autenticación del usuario.
2. **Verificar Autenticación**: comprobar si el usuario está autenticado antes de renderizar el contenido.
3. **Redireccionar**: si no está autenticado, redirigir a la página de inicio de sesión.

Ejemplo:
```javascript
import { Navigate } from 'react-router-dom';

function RutaProtegida({ isAuthenticated, children }) {
    if (!isAuthenticated) {
        return <Navigate to="/login" replace />;
    }
    return children;
}

export default RutaProtegida;
```

1. **Componente Navigate**: se usa para redirigir usuarios a otra página si no cumplen las condiciones.
2. **Return children**: renderiza los componentes hijos que se envuelven dentro de este componente.
3. **Return Navigate**: si el usuario no está autenticado será redirigido a la página de inicio de sesión.

Ejemplo de uso:

```javascript
<Route
path="/carrito"
element={ <RutaProtegida isAuthenticated={isAuthenticated}> <Carrito /> </RutaProtegida> } />

<Route
path="/admin"
element={ <RutaProtegida isAuthenticated={isAuthenticated}> <Admin /> </RutaProtegida> } />
```

