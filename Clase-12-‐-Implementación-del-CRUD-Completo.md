# Implementación del CRUD Completo

## Conectar el formulario de agregar/editar productos con el estado global

### Context API para Estado Global

1. **Crear Contexto**: configurar ProductsProvider para almacenar el estado global de productos.
2. **Integrar en la App**: envolver la aplicación con ProductsProvider para acceso al estado global.
3. **Conectar Componentes**: usar el contexto en FormularioEdicion y ListaProductos para gestionar productos.

#### Creación del Contexto Global

```javascript
import React, { createContext, useState } from 'react';
export const ProductsContext = createContext();
export const ProductsProvider = ({ children }) => {
    const [productos, setProductos] = useState([]);
    
    const agregarProducto = (nuevoProducto) => {
        setProductos([...productos, nuevoProducto]);
    };
    
    const editarProducto = (productoActualizado) => {
        setProductos(
            productos.map((producto) => producto.id === productoActualizado.id ? productoActualizado : producto)
        );
    };
    
    const eliminarProducto = (id) => {
        setProductos(productos.filter((producto) => producto.id !== id));
    };
    
    return (
        <ProductsContext.Provider value={{ productos, agregarProducto, editarProducto, eliminarProducto }}>
            {children}
        </ProductsContext.Provider>
    );
};
```

#### Integración del Contexto en la App

```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { ProductsProvider } from './context/ProductsContex';

ReactDOM.createRoot(document.getElementById('root')).render(
    <ProductsProvider>
        <App />
    </ProductsProvider>
);
```

### Formulario Conectado al Estado Global

1. **Importaciones**: importar useContext y ProductsContext
2. **Estado local**: user useState para manejar el estado del formulario
3. **Contexto Global**: acceder a funciones globales con useContext

#### Estructura del Formulario

```javascript
import React, { useState, useContext } from 'react';
import { ProductsContext } from '../context/ProductsContext';
function FormularioProducto({ productoInicial = {}, modo = 'agregar', onCerrar }) {
    const [producto, setProducto] = useState(productoInicial);

    const { agregarProducto, editarProducto } = useContext(ProductsContext);

    const handleChange = (e) => {
        const { name, value } = e.target;
        setProducto({ ...producto, [name]: value });
    };

    const handleSubmit = (e) => {
        e.preventDefault();
        
        if (modo === 'agregar') {
            agregarProducto({ ...producto, id: Date.now() });
        } else {
            editarProducto(producto);
        }
        
        onCerrar();
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <h2>{modo === 'agregar' ? 'Agregar Producto' : 'Editar Producto'}</h2>
            <div>
                <label>Nombre:</label>
                <input type="text" name="nombre" value={producto.nombre || ''} onChange={handleChange} required />
            </div>
            <div>
                <label>Precio:</label>
                <input type="number" name="precio" value={producto.precio || ''} onChange={handleChange} required min="0" />
            </div>
            <div>
                <label>Descripción:</label>
                <textarea name="descripcion" value={producto.descripcion || ''} onChange={handleChange} required />
            </div>
            
            <button type="submit">{modo === 'agregar' ? 'Agregar' : 'Actualizar'}</button>
        </form>
    );
}

export default FormularioProducto;
```

#### Manejo de Cambios en el Formulario

```javascript
const handleChange = (e) => {
    const { name, value } = e.target;
    setProducto({ ...producto, [name]: value });
};
```

#### Envío del Formulario

```javascript
const handleSubmit = (e) => {
    e.preventDefault();
    
    if (modo === 'agregar') {
        agregarProducto({ ...producto, id: Date.now() });
    } else {
        editarProducto(producto);
    }
    
    onCerrar();
};
```

## Validación de formularios y manejo de errores

### Validación de Formularios

1. **Campos Requeridos**: todos los campos deben completarse
2. **Precio**: debe ser mayor a 0
3. **Descripción**: al menos 10 caracteres

#### Implementación de Validaciones

```javascript
const validarFormulario = () => {
    const nuevosErrores = {};
    
    if (!producto.nombre){
        nuevosErrores.nombre = 'El nombre es obligatorio.';
    }
    
    if (producto.precio <= 0){
        nuevosErrores.precio = 'El precio debe ser mayor a 0.';
    }
    
    if (!producto.descripcion || producto.descripcion.length < 10){
        nuevosErrores.descripcion = 'La descripción debe tener al menos 10 caracteres.';
    }
    
    return nuevosErrores;
};
```

#### Manejo de Errores en el Envío

```javascript
const handleSubmit = (e) => {
    e.preventDefault();
    const nuevosErrores = validarFormulario();
    
    if (Object.keys(nuevosErrores).length > 0) {
        setErrores(nuevosErrores);
        return;
    }
    
    if (modo === 'agregar') {
        agregarProducto({ ...producto, id: Date.now() });
    } else {
        editarProducto(producto);
    }
    
    onCerrar();
};
```

#### Mostrar Errores en el Formulario

```javascript
<div>
    <label>Nombre:</label>
    <input type="text" name="nombre" value={producto.nombre || ''} onChange={handleChange} required />
    {errores.nombre && <p className="error">{errores.nombre}</p>}
</div>
<div>
    <label>Precio:</label>
    <input type="number" name="precio" value={producto.precio || ''} onChange={handleChange} required min="0" />
    {errores.precio && <p className="error">{errores.precio}</p>}
</div>
<div>
    <label>Descripción:</label>
    <textarea name="descripcion" value={producto.descripcion || ''} onChange={handleChange} required />
    {errores.descripcion && <p className="error">{errores.descripcion}</p>}
</div>
```

