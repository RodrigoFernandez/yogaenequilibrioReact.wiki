# React Router

Librería estándar para el manejo de rutas en aplicaciones React; permite la navegación entre vistas sin recargar la página, mejorando la experiencia del usuario.
Se debe instalar la librería en el proyecto, así:

```bash
npm install react-router-dom
```

Ejemplo de uso en main.jsx:
```javascript
import ReactDOM from 'react-dom/client';
import App from './App';
import { BrowserRouter as Router } from 'react-router-dom';
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <React.StrictMode>
        <Router>
            <App />
        </Router>
    </React.StrictMode>
);
```

- **BrowserRouter**: habilita el enrutamiento en tu aplicación.
- **Envolviendo App**: permite usar rutas dentro de la aplicación.
- **Componente Router**: proporciona contexto de enrutamiento a la aplicación.

> **Importante**: el Router debe montarse en main.jsx o en App.jsx (no en ambos a la vez).

## Rutas Estáticas

Rutas que no dependen de datos dinámicos y se configuran de forma fija.

Ejemplo:
```javascript
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Inicio from './Inicio';
import Productos from './Productos';
function App() {
    return (
        <Router>
            <div>
                <Routes>
                    <Route path="/" element={<Inicio />} />
                    <Route path="/productos" element={<Productos />} />      
                </Routes>
            </div>
        </Router>
    );
}

export default App;
```

- **Routes**: agrupar las rutas y asegurarse de que solo una coincidda y se renderice.
- **path**: url asociada.
- **element**: componente como un JSX, envuelto en {}
- **Route**: asocia una ruta con un componente.

# Componente Link

Componente usado para crear enlaces de navegación en una aplicación React; permite la navegación sin recargar la página, mejorando la experiencia del usuario.

Ejemplo:
```javascript
import { Link } from 'react-router-dom';
function Navbar() {
    return (
        <nav>
            <ul>
                <li><Link to="/">Inicio</Link></li>
                <li><Link to="/productos">Productos</Link></li>
           </ul>
       </nav>
    );
}

export default Navbar;
```

- **Propiedad to**: define la ruta a la que se debe dirigir.
- **Manejo de Navegación**: React Router maneja la navegación sin recargar la página al hacer click.

