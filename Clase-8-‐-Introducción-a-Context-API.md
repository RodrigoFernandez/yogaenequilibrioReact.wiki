# Context API

Herramienta integrada en React para manejar estados globales sin pasar props manualmente entre componentes. Es ideal para compartir datos entre componentes sin relación directa en el árbol de la aplicación.

Usos de Context API:
- **Accesos múltiples**: cuando varios componentes necesitan acceder al mismo estado.
- **Evitar prop drilling**: para no pasar props a través de múltiples niveles de componentes.
- **Estados globales**: ideal para manejar autenticación o carritos de compras.

## Creación de Context API

```javascript
import React, { createContext, useState } from 'react';
// Crear el contexto
export const CarritoContext = createContext();
// Proveedor del contexto
export function CarritoProvider({ children }) {
    const [carrito, setCarrito] = useState([]);
    const agregarAlCarrito = (producto) => {
        setCarrito([...carrito, producto]);
    };
    const vaciarCarrito = () => {
        setCarrito([]);
    };
    
    return (
        <CarritoContext.Provider value={{ carrito, agregarAlCarrito, vaciarCarrito }}>
            {children}
        </CarritoContext.Provider>
    );
}
```

## Habilitar el uso de Context API en la aplicación

```javascript
import ReactDOM from 'react-dom/client';
import App from './App';
import { CarritoProvider } from './context/CarritoConext';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <>
        <CarritoProvider>
            <App />
        </CarritoProvider>
    </>
);
```

# Uso de useContext

Pasos:

1. **Importar useContext**: importar el hook useContext de React en el componente.
2. **Importar Contexto**: importar contexto creado.
3. **Consumir Contexto**: usar useContext para acceder a los valores del contexto.
4. **Usar datos**: usar los datos y funciones del contexto en el componente.

Ejemplo Carrito:

```javascript
import React, { useContext } from 'react';
import { CarritoContext } from '../context/CarritoContext';
function Carrito() {
    const { carrito, vaciarCarrito } = useContext(CarritoContext);
    
    return (
        <div>
            <h1>Carrito de Compras</h1>
            {carrito.length > 0 ? (
                <ul>
                    {carrito.map((producto, index) => (
                        <li key={index}>{producto.nombre} - ${producto.precio}</li>
                    ))}
                </ul>
            ) : (
                <p>El carrito está vacío.</p>
            )}
    
            {carrito.length > 0 && <button onClick={vaciarCarrito}>Vaciar Carrito</button>}
        </div>
    );
}
export default Carrito;
```

Ejemplo Producto:
```javascript
import React, { useContext } from 'react';
import { CarritoContext } from '../context/CarritoContext';

function Producto({ producto }) {
    const { agregarAlCarrito } = useContext(CarritoContext);
    return (
        <div>
            <h2>{producto.nombre}</h2>
            <p>Precio: ${producto.precio}</p>
            <button onClick={() => agregarAlCarrito(producto)}>Agregar al Carrito</button>
        </div>
    );
}

export default Producto;
```

Ejemplo App:
```javascript
import React from 'react';
import Producto from './Producto';
import Carrito from './Carrito';

function App() {
    const productos = [
        { id: 1, nombre: 'Producto 1', precio: 100 },
        { id: 2, nombre: 'Producto 2', precio: 200 },
        { id: 3, nombre: 'Producto 3', precio: 300 },
    ];

    return (
        <div>
            <h1>Tienda Online</h1>
            <div style={{ display: 'flex', justifyContent: 'space-between' }}>
                <div>
                    <h2>Productos</h2>
                    {productos.map((producto) => (
                        <Producto key={producto.id} producto={producto} />
                    ))}
                </div>
                <Carrito />
            </div>
        </div>
    );
}

export default App;
```
