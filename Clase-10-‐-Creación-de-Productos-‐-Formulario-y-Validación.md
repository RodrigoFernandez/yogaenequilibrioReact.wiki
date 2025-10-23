# Creación de Productos - Formulario y Validación

## Creación de formulario para agregar productos

### Creación del Formulario

1. **Estado Local**: definimos un estado para almacenar los datos del formulario usando useState.
2. **Manejo de Eventos**: implementamos onChange para actualizar el estado y onSubmit para procesar los datos.

Ejemplo:
```javascript
...
const [producto, setProducto] = useState({
  nombre: '',
  precio: '',
  descripcion: '',
});

const handleChange = (e) => {
  const { name, value } = e.target;
  setProducto({ ...producto, [name]: value });
};
...
```

### Estructura del Formulario

* **Campos**: nombre, precio y descripción del producto
* **Eventos**: onChange para cada campo y onSubmit para el formulario
* **Botón**: para enviar los datos del formulario

#### Componente FormularioProducto

```javascript
import React, { useState } from 'react';

function FormularioProducto({ onAgregar }) {
    const [producto, setProducto] = useState({
        nombre: '',
        precio: '',
        descripcion: '',
    });
    
    const handleChange = (e) => {
        const { name, value } = e.target;
        setProducto({ ...producto, [name]: value });
    };
    
    const handleSubmit = (e) => {
        e.preventDefault();
        onAgregar(producto); // Llamada a la función para agregar el producto
        setProducto({ nombre: '', precio: '', descripcion: '' }); // Limpiar el formulario
    };

    return (
        <form onSubmit={handleSubmit}>
            <h2>Agregar Producto</h2>
            <div>
                <label>Nombre:</label>
                <input type="text" name="nombre" value={producto.nombre} onChange={handleChange} required/>
            </div>
            <div>
                <label>Precio:</label>
                <input type="number" name="precio" value={producto.precio} onChange={handleChange} required min="0"/>
            </div>
            <div>
                <label>Descripción:</label>
                <textarea name="descripcion" value={producto.descripcion} onChange={handleChange} required />
            </div>
            <button type="submit">Agregar Producto</button>
        </form>
    );
}

export default FormularioProducto;
```

## Validación de datos de formularios

### Validación de Datos

1. **Importacia**: asegura consistencia y previene errores en los datos ingresados.
2. **Tipos de Validaciones**: campos requeridos, validación de números, longitud mínima y máxima.

### Implementación de Validaciones

1. **Estado de Errores**: creamos un est ado para almacenar los mensajes de error.
2. **Función de Validación**: implementamos una función para verificar los datos antes del envío.
3. **Mostrar Errores**: renderizamos los mensajes de error junto a los campos correspondientes.

#### Componente ValidarFormulario

```javascript
const validarFormulario = () => {
    const [errores, setErrores] = useState({});
    const nuevosErrores = {};
    
    if (!producto.nombre.trim()) {
        nuevosErrores.nombre = 'El nombre es obligatorio.';
    }
    
    if (!producto.precio || producto.precio <= 0) {
        nuevosErrores.precio = 'El precio debe ser mayor a 0.';
    }
    
    if (!producto.descripcion.trim() || producto.descripcion.length < 10) {
        nuevosErrores.descripcion = 'La descripción debe tener al menos 10 caracteres.';
    }
    
    setErrores(nuevosErrores);
    
    return Object.keys(nuevosErrores).length === 0;
};

const handleSubmit = (e) => {
    e.preventDefault();
    
    if (validarFormulario()) {
        onAgregar(producto);
        setProducto({ nombre: '', precio: '', descripcion: '' });
        setErrores({});
    }
    
    return(
        {errores.nombre && <p style={{ color: 'red' }}>{errores.nombre}</p>}
        {errores.precio && <p style={{ color: 'red' }}>{errores.precio}</p>}
        {errores.descripcion && <p style={{ color: 'red' }}>{errores.descripcion}</p>}
    )
};
```

### Conexión con MockAPI

1. **Configuración**: preparamos la aplicación para realizar solicitudes HTTP con fetch.
2. **Flujo de datos**: enviamos datos del formulario mediante POST a MockAPI.

#### Función para Agregar Productos

```javascript
const agregarProducto = async (producto) => {
    try {
        const respuesta = await fetch('https://mockapi.io/api/v1/productos',
                                       {
                                           method: 'POST',
                                           headers: {
                                               'Content-Type': 'application/json',
                                           },
                                           body: JSON.stringify(producto),
                                       });

        if (!respuesta.ok) {
            throw new Error('Error al agregar el producto.');
        }
        
        const data = await respuesta.json();
        
        console.log('Producto agregado:', data);
    
        alert('Producto agregado correctamente');
    } catch (error) {
        console.error(error.message);
        alert('Hubo un problema al agregar el producto.');
    }
};
```

#### Integración en el Componente Principal

```javascript
import React from 'react';
import FormularioProducto from './FormularioProducto';

function App() {
    const agregarProducto = async (producto) => {
        try {
            const respuesta = await fetch('https://mockapi.io/api/v1/productos', {
                                               method: 'POST',
                                               headers: {
                                                   'Content-Type': 'application/json',
                                               },
                                               body: JSON.stringify(producto),
                                           });
            
            if (!respuesta.ok) {
                throw new Error('Error al agregar el producto.');
            }
            
            const data = await respuesta.json();
            
            console.log('Producto agregado:', data);
            alert('Producto agregado correctamente');
        } catch (error) {
            console.error(error.message);
            alert('Hubo un problema al agregar el producto.');
        }
    };
    
    return (
        <div>
            <h1>Gestión de Productos</h1>
            <FormularioProducto onAgregar={agregarProducto} />
        </div>
    );
}

export default App;
```