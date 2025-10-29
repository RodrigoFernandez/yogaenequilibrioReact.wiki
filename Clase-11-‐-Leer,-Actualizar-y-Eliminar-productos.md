# Leer, Actualizar y Eliminar productos

## Implementación de la funcionalidad para leer productos desde el estado o API

### Lectura de Productos

1. **Configurar useEffect**: inicializar el estado con datos de la API.
2. **Realizar fetch**: obtener productos de MockAPI.
3. **Actualizar estado**: almacenar productos obtenidos en el estado del componente.

#### Componente ListaProductos

```javascript
import React, { useEffect, useState } from 'react';
function ListaProductos() {
    const [productos, setProductos] = useState([]);
    
    useEffect(() => {
        const fetchProductos = async () => {
            try {
                const respuesta = await fetch('https://mockapi.io/api/v1/productos');
                
                if (!respuesta.ok) {
                    throw new Error('Error al obtener los productos.');
                }
                
                const data = await respuesta.json();
                setProductos(data);
            } catch (error) {
                console.error(error.message);
            }
        };
        
        fetchProductos();
    }, []);
    
    return (
        <div>
            <h2>Lista de Productos</h2>
            <ul>
                {productos.map((producto) => (
                    <li key={producto.id}>
                        <strong>{producto.nombre}</strong>: ${producto.precio}
                        <p>{producto.descripcion}</p>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default ListaProductos;
```

### Manejo de Errores

1. **Try-Catch**: envolver la lógica de tech en un bloque try-catch.
2. **Mensajes de Error**: mostrar mensajes claros al usuario en caso de fallo.
3. **Estado de Carga**: implementar un estado de carga para mejorar la UX.

## Actualización y eliminación de productos

1. **Seleccionar Producto**: el usuario elige un producto a editar.
2. **Abrir Formulario**: mostrar formulario con datos actuales.
3. **Editar Datos**: usuario modifica información.
4. **Enviar Cambios**: actualizar en API y estado local.

### Formulario de Edición

1. **Estado Controlado**: usar useState para manejar datos del formulario.
2. **Población de Datos**: llenar formulario con datos existentes del producto.
3. **Validación**: verificar datos antes de enviar.

#### Código del Formulario

```javascript
function FormularioEdicion({ productoSeleccionado, onActualizar }) {
    const [producto, setProducto] = useState(productoSeleccionado);
    
    useEffect(() => {
        setProducto(productoSeleccionado);
    }, [productoSeleccionado]);
    
    const handleChange = (e) => {
        const { name, value } = e.target;
        setProducto({ ...producto, [name]: value });
    };
    
    const handleSubmit = async (e) => {
        e.preventDefault();
        try {
            const respuesta = await fetch(`https://mockapi.io/api/v1/productos/${producto.id}`, {
                                              method: 'PUT',
                                              headers: {
                                                  'Content-Type': 'application/json',
                                              },
                                              body: JSON.stringify(producto),
                                          });
            
            if (!respuesta.ok) {
                throw new Error('Error al actualizar el producto.');
            }
            
            const data = await respuesta.json();
            
            onActualizar(data);

            alert('Producto actualizado correctamente.');
        } catch (error) {
            console.error(error.message);
            alert('Hubo un problema al actualizar el producto.');
        }
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <h2>Editar Producto</h2>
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
            <button type="submit">Actualizar Producto</button>
        </form>
    );
}
```

#### Actualización en API

1. **Preparar Datos**: formatear datos del formulario.
2. **Enviar Solicitud**: realizar PUT requesta MockAPI.
3. **Manejar Respuesta**: actualizar estado local con datos recibidos.

## Eliminación de Productos

1. **Seleccionar Producto**: usuario elige producto a eliminar.
2. **Confirmar Acción**: mostrar diálogo de confirmación.
3. **Eliminar en API**: realizar DELETE request.
4. **Actualizar Estado**: remover producto del estado local.

#### Código de Eliminación

```javascript
const eliminarProducto = async (id) => {
    const confirmar = window.confirm('¿Estás seguro de eliminar?');
    
    if (confirmar) {
        try {
            const respuesta = await fetch(`https://mockapi.io/api/v1/productos/${id}`, {
                                              method: 'DELETE',
                                          });
            
            if (!respuesta.ok) throw new Error('Error al eliminar');
            
            alert('Producto eliminado correctamente.');
        } catch (error) {
            console.error(error.message);
            alert('Hubo un problema al eliminar el producto.');
        }
    }
};
```

## Validación de los formularios de edición

1. **Nombre Obligatorio**: asegurar que cada producto tenga un identificador claro.
2. **Precio Mayor a 0**: evitar errores con precios inválidos o negativos.
3. **Descripción Mínima**: fomentar descripciones detallas y útiles.

### Mensajes de Error

1. **Ubicación**: mostrar junto a los campos correspondientes.
2. **Claridad**: usar legaje claro y específico.
3. **Estilo**: diseño que destaque sin ser intrusivo.
