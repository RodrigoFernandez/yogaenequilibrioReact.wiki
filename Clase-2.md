# JSX y Componentes

## JSX

- Permite combinar HTML y Javascript para describir la interfaz de usuario.
- Es un atajo elegante e intuitivo al `React.createElement`.

## Componentes Funcionales

- Piezas fundamentales de una aplicación React.
- Componente funcional es una función Javascript que devuelve un bloque JSX.
- Simplicidad: permite crear interfaces de usuario de forma declarativa y eficiente.
- Reutilización: facilitan la creación de código modular y reutilizable en toda la aplicación.

## Patrón contenedor

Este patrón permite dividir las responsabilidades entre componentes, haciendo el código más ordenado y fácil de mantener.

Tipos de componentes en React:

- Componentes presentacionales (o dumb)
> + Se enfocan en cómo se ve la interfaz
> + Renderizan la UI basándose en props
> + Solo muestran datos, no contienen lógica de negocio

- Componentes contenedores (o smart)
> + Se encargan de la lógica y de manejar el estado
> + Obtienen datos (desde APIm hoo, store, etc.) y definen cómo pasarlos a los presentadores
> + Deciden qué mostrar o qué acciones ejecutar

### Esqueleto de un contenedor

```
export const ComponenteContainer = () => {
// 1. Acá declararíamos un "estado" para guardar datos

// 2. Acá iría la lógica para obtener los datos cuando el componente se monta (por ejemplo, llamado a API)

// 3. Obtenidos los datos, se los pasa al componente presentacional

return ();
};
```

- El componente *container* concentra la lógica y la peticiones de datos.
- Todo el procesamiento ocurre antes del return, donde se define qué se va a renderizar.
- Con los datos procesados, se transfiere la información al componente presentacional.
- El componente presentacional solo recibe los datos mediente props y los renderiza en la interfaz.

## Props

- Los props son propiedades que se pasan a los componentes como argumentos.
- Función: permiten la comunicación y personalización de componentes.
- Flexibilidad: hacen los componentes más reutilizables y adaptables.

### Ventajas

- Reutilización: permite crear componentes genéricos adaptables a diferentes contextos.
- Modularidad: facilita la creación de interfaces complejas a partir de piezas simples.
- Mantenibilidad: mejora la organización del código y simplifica las actualizaciones.

### PropTypes

Es una herramienta de validación en tiempo de desarrollo, si una prop tiene un tipo incorrecto, se ve una advertencia en la consola.
Permite asegurar que los componentes reciben las props con el tipo correcto; facilitando el debugging. Además documenta el componente, para los desarrolladores que puedan necesitar usar el componente. Suele usarse con Javascript, si se usa TypeScript se usan los tipos de TypeScript.

#### Como usar PropTypes

Se debe instalar el paquete prop-types:
```bash
npm install prop-types
```

Ejemplo:
```javascript
import PropTypes from 'prop-types';

function Saludo({ nombre, edad }) {
  return <h1>Hola {nombre}, tenés {edad} años</h1>;
}

// Definición de tipos
Saludo.propTypes = {
  nombre: PropTypes.string.isRequired,
  edad: PropTypes.number
};
```

#### Tipos más comunes

```javascript
PropTypes.string       // Cadena de texto
PropTypes.number       // Número
PropTypes.bool         // Booleano
PropTypes.func         // Función
PropTypes.array        // Array
PropTypes.object       // Objeto
PropTypes.node         // Cualquier cosa que se pueda renderizar (elemento, string, número, etc.)
PropTypes.element      // Un elemento de React
PropTypes.oneOf([...]) // Uno de estos valores
PropTypes.shape({})    // Objeto con una forma específica
PropTypes.arrayOf(...) // Array con elementos de un tipo específico
```
