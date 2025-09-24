# ReactJS

## Repaso

- HTML (HyperText Markup LAnguage): estructura el contenido de una página web.
- CSS (Cascade Style Sheet): estiliza y da formato visual al contenido definido con HTML.
- Javascript: añade interactividad a las páginas web, y permite manipular datos en estructuras avanzadas (como arrays y objetos).

## Qué es ReactJS

- Biblioteca Javascript
- Permite construir interfaces de usuario dinámicas en forma sencilla y estructurada.
- Divide la interfaz en pequeños bloques reutilizables, llamados componentes, que mejoran la organización y mantenimiento.
- ReactJS no manipula directamente el DOM (Document Object Model), usa el Virtual DOM, que es una representación vitual que optimiza la actualización de la interfaz.
- ReactJS facilita la gestión del estado de la aplicación mediante un flujo de datos unidireccional (los datos fluyen de arriba a abajo) manteniendo un contro claro y predecible de la lógica.

### Ventajas

- Componentización: divide interfaces complejas en pequeñas piezas reutilizables.
- Desempeño optimizado: actualizaciones efcientes gracias al Virtual DOM.
- Gran ecosistema: mucha documentación, herramientas y comunidad.

## Configuración entorno con Vite y Node.js

- Node.js: herramienta esencial para usar npm (Node Package Manager), permite instalar paquetes y ejecutar comandos como: `npm create vite@latest`
- Vite: herramienta de compilación que tiene como objetivo proporcionar una experiencia de desarrollo más rápida y ágil para proyectos web modernos

## Introducción a JSX y creación de componentes funcionales

- JSX (JavaScript XML): extensión de JavaScript para escribir código similar a HTML dentro de archivos JavaScript, facilitando la creación de interfaces en React.
- Los componentes funcionales son bloques reutilizables que devuelven JSX. Por ejemplo:
```jsx
function Bienvenida(){
    return <h1>Bienvenidosa al Curso de ReactJS</h1>;
}
```