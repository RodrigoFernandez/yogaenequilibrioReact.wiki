# useEffect y Peticiones a APIs

## useEffect

### Efectos secundarios

Son operaciones que ocurren fuera del flujo principal de renderizado de un componente, permiten interactuar con el mundo exterior y manejar operaciones asíncronas, como obtener datos de APIs, manipular el DOM com actualizar el título del documento, establecer y limpiar suscripciones o temporizadores.

### Hook useEffect

Permite gestionar efectos secundarios en los componentes funcionales de React. Permiten controlar cuándo se ejecutan operaciones y cómo afectan al ciclo de vida del componente.

Sintaxis:

```javascript
useEffect(() => {
    // código del efecto secundario
    return () => {
        // limpieza del efecto, es opcional
    };
}, [dependencias]);
```

### Componentes de useEffect

- **Efecto:** función que define el efecto secundario a ejecutar.
- **Limpieza:** función opcional que se ejecuta antes de desmontar o actualizar el efecto.
- **Dependencia:** array opcional que indica cuándo ejecutar el efecto.

## Peticiones a APIs

Permiten cagar dadtos dinámicamente desde un servidor; fundamental para crear aplicaciones que interactúen con datos en tiempo real o contenidos dinámicos.

Pasos:
- **Usar fetch o axios**, para realizar la petición HTTP
- **Gestionar estado local**, almacenar los datos obtenidos
- **Usar useEffect**, realizar la petición al montar el componente.

Ejemplo:

```javascript
import React, { useEffect, useState } from 'react';

function Productos() {
  const [productos, setProductos] = useState([]);

  useEffect(() => {
    fetch('https://api.ejemplo.com/productos')
      .then((respuesta) => respuesta.json())
      .then((datos) => setProductos(datos))
      .catch((error) => console.error('Error:', error));
  }, []);

return (
 <ul>               {productos.map((producto) => (
   <li key={producto.id}>      {producto.nombre}
</li>
  ))}
 </ul>
    );
}
export default Productos;
```

## MockAPI

Herramienta en línea para simular un backend RESTfull. Ideal para proyectos de desarrollo y aprendizaje sin servidor real; pues permite trabaja con datos realistas sin configurar un servidor. Es compatible con fetch y axios para peticiones HTTP.

Características:
- **Creación rápida de endpoints**, para realizar peticiones HTTP simuladas.
- **Interfaz gráfica sencilla**, facilita la gestión de datos.
- **Operaciones CRUD**, simula crear, leer, actualizar y eliminar datos.

### Configuración de MockAPI

1. **Crear cuenta**, accede a MockAPI y regístrate.
2. **Crear proyecto**, define un nuevo proyecto en la plataforma.
3. **Definir recurso**, crear un recurso, por ejemplo "productos".
4. **Obtener endpoint**, MockAPI generará una URL para tu recurso.

## Manejo del Estado de Carga y Errores

Es importante para mejorar la experiencia del usuario al informar sobre el estado de las peticiones. Su implementación usa estados adicionales para controlar la carga y los posibles errores.

### Estado de carga

Indica si los datos están en proceso de ser obtenidos. Muestra un spinner o mensaje mientras se cargan los datos. Implementación:
```javascript
const [cargando, setCargando] = useState(true);
```

### Estado de error

Guarda información sobre posibles fallos en la petición. Informa al usuario si ocurre un problema al cargar los datos. Implementación:
```javascript
const [error, setError] = useState(null);
```

Ejemplo:
```javascript
function Productos() {
    const [productos, setProductos] = useState([]);
    const [cargando, setCargando] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        fetch('https://63f123.mockapi.io/productos')
        .then((respuesta) => respuesta.json())
        .then((datos) => {
            setProductos(datos);
            setCargando(false);
        })
        .catch((error) => {
            setError('Hubo un problema al cargar los productos.');
            setCargando(false);
        });
    }, []);
    
    if (cargando) return <p>Cargando productos...</p>;
    if (error) return <p>{error}</p>;
    
    return (
        <ul>
            {productos.map((producto) => (
                <li key={producto.id}>{producto.nombre}</li>
            ))}
        </ul>
    );
}

export default Productos;
```
