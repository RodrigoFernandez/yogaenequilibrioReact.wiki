# Estilización con Bootstrap o styled-components

## Introducción a Bootstrap y styled-components

### Bootstrap hasta ahora

Se usa Bootstrap y Bootswatch como base para la estilización de la aplciación si necesidad de escribir mucho código CSS personalizado. Pero se debe optimizar el uso de Bootstrap para lograr un mejor control sobre la apariencia y responsividad de la aplicación.

### Ajustes de responsividad con Bootstrap

1. **Sistema de grillas**: permite dividir el diseño en columnas y hacer que los elementos se ajusten automáticamente según el tamaño de la pantalla.
2. **Clases responsivas**: usar col-12, col-md-6, col-lg-4 para diferentes tamaños de pantalla. Por ejemplo, en la lista de productos.
3. **Navbar responsiva**: usar navbar-toggler para colapsar el menú en dispositivos móviles.

#### Ejemplo de código Bootstrap

```html
<div className="container">
    <div className="row">
        <div className="col-12 col-md-6 col-lg-4">
            <div className="card">
                <img src="producto.jpg" className="card-img-top img-fluid" alt="Producto" />
                
                <div className="card-body">
                    <h5 className="card-title">Producto 1</h5>
                    <p className="card-text">$1000</p>
                    <button className="btn btn-primary w-100">Comprar</button>
                </div>
            </div>
        </div>
    </div>
</div>
```
Usa Bootstrap 5 para un diseño responsive. La tarjeta se adapta con ```col-12 col-md-6 col-lg-4```, ocupando distinto espacio según el tamaño de pantalla. La imagen es ```img-fluid``` para escalar correctamente, y el botón ```w-100``` ocupa todo el ancho.

### Introducción a styled-components

Styled-components es una librería que permite definir estilos directamente dentro de los componentes de React, evitando usar archivos CSS externos, haciendo el código más modular y reutilizable.

#### Instalación de styled-components

1. **Abrir terminal**: abrir la terminal en el proyecto React.
2. **Ejecutar comando**: ```npm install styled-components```
3. **Importar en componente**: ```import styled from "styled-components";```

#### Ejemplo de styled-components

```javascript
import styled from "styled-components";

const BotonCompra = styled.button`
    background-color: #ff5733;
    color: white;
    padding: 10px 15px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    &:hover {
        background-color: #c70039;
    }`;

function Producto() {
    return <BotonCompra>Comprar</BotonCompra>;
}
```
El beneficio de este enfoque es que cada componente tendrá sus propios estilos sin conflictos de clases en CSS. Esto es útil en proyectos grandes o en trabajos en equipo.

#### Beneficios de styled-components

1. **Modularidad**: cada componente tiene sus propios estilos
2. **Evita conflictos**: no hay preocupación por conflictos de clases en CSS
3. **Código más limpio**: estilos y componentes en un solo lugar

## Creación de un diseño básico y responsive

### Diseño básico y responsive

Se usa Bootstrap y styled-components para crear un diseño atractivo y adaptable a diferentes dispositivos.

### Iconos con React Icons

Usar iconos mejora la experiencia del usuario, permite representar visualmente acciones de la aplicación.

1. **Instalar**: ```npm install react-icons```
2. **Importar**: ```import { faShoppingCart } from "react-icons/fa";
3. **Usar**: Carrito

#### Ejemplo de uso de React Icons

```javascript
import { FaShoppingCart } from "react-icons/fa";

<button className="btn btn-warning">
    <FaShoppingCart /> Carrito
</button>
```

### Notificación con React Toastify

Para mejorar la interacción con el usuario, podemos agregar notificaciones cuando se realiza una acción, como al agregar un producto al carrito; se usa React Toastify.

1. **Instalar**: ```npm install react-toastify```
2. **Importar**: ```import { ToastContainer, toast } from "react-toastify";```
3. **Usar**: ```toast.success("Producto agregado al carrito!");```

#### ejemplo de uso de React Toastify

```javascript
import { ToastContainer, toast } from "react-toastify";
import "react-toastify/dist/ReactToastify.css";

const handleAddToCart = () => {
    toast.success("Producto agregado al carrito!");
};

return (
    <>
        <button className="btn btn-success" onClick={handleAddToCart}>Agregar al carrito</button>
        <ToastContainer />
    </>
);
```
Esto hace la aplicación más dinámica y amigable para los usuarios.

## Aplicación de estilos en componentes

### Practicaremos en estos componentes:

1. **Botones**: personalizar apariencia y comportamiento
2. **Formularios**: mejorar diseño y validación
3. **Productos**: crear tarjetas atractivas y responsivas

### Optimización de formularios

```javascript
<form className="p-4 border rounded shadow">
    <div className="mb-3">
        <label className="form-label">Email</label>
        <input type="email" className="form-control" required />
    </div>
    <div className="mb-3">
        <label className="form-label">Contraseña</label>
        <input type="password" className="form-control" required />
    </div>
    
    <button className="btn btn-primary w-100">Ingresar</button>
</form>
```
El formulario tiene ```p-4 border rounded shadow``` para mejorar la apariencia con espaciado, bordes redondeados y sombra. Los campos usan ```form-control``` para ocupar todo el ancho, y el botón ```w-100``` se extiende completamente.

## Optimización para SEO

el SEO (Search Engine Optimization) ayuda a que nuestra aplicación aparezca en los resultados de búsqueda de Google. React es excelente para construir interfaces dinámicas, pero no es bueno para el SEO, pues la mayoría del contenido se genera en el navegador en vez de en el servidor. PAra solucionar esto se usa React Helmet, que permite modificar las etiquetas <title> y <meta> de cada página.

### Instalación de Ract Helmet

1. **Abrir terminal**: abrir la terminal en el proyecto
2. **Ejecutar comando**: ```npm install react-helmet-async```
3. **Importar en componente**: ```import { Helmet } from "react-helmet-async";```

### Ejemplo de uso de React Helmet

```javascript
import { Helmet } from "react-helmet-async";

function Productos() {
    return (
    <>
        <Helmet>
            <title>Productos | Mi Tienda</title>
            <meta name="description" content="Explora nuestra variedad de productos." />
        </Helmet>
        <h1>Lista de productos</h1>
    </>
    );
}
```

## Implementación de una barra de búsqueda en el eCommerce

### Implementación de Barra de Búsqueda

Opciones de implementación:

1. Búsqueda con useState en el componente de productos.
2. Búsqueda global usando Context API.

### Búsqueda con useState

Se modifica AllProducts.jsx para agregar una barra de búsqueda y filtrar los productos en tiempo real.

```javascript
import { useState } from "react";

export default function AllProductos({ productos }) {
    const [busqueda, setBusqueda] = useState("");
    
    const productosFiltrados = productos.filter((producto) =>
        producto.name.toLowerCase().includes(busqueda.toLowerCase())
    );
    
    return (
        <>
            <input type="text" placeholder="Buscar productos..." className="form-control mb-3" value={busqueda} onChange={(e) =>  setBusqueda(e.target.value)} />
            {/* Renderizar productosFiltrados */}
        </>
    );
}
```
Así cada vez que el usuario escriba el input, se actualizará la lista de productos mostrados en pantalla.

### Búsqueda global con Context API

Para que la búsqueda se pueda usar en diferentes partes de la app, hay que almacenarla en Context API.

#### Crear el Contexto de Búsqueda - context/SearchContext.jsx

```javascript
import { createContext, useState, useContext } from "react";

const SearchContext = createContext();

export function SearchProvider({ children }) {
    const [busqueda, setBusqueda] = useState("");
    
    return (
        <SearchContext.Provider value={{ busqueda, setBusqueda }}>
            {children}
        </SearchContext.Provider>
    );
}

export function useSearch() {
    return useContext(SearchContext);
}
```

#### Envolver la app con el SearchProvider - App.jsx

```javascript
import { SearchProvider } from "./context/SearchContext";

function App() {
    return (
        <SearchProvider>
            <Router>
                <Navbar />
                <Routes>
                    <Route path="/" element={<AllProductos />} />
                    {/* Otras rutas */}
                </Routes>
                <Footer />
            </Router>
        </SearchProvider>
    );
}
```

#### Modificar AllProducts.jsx para usar Context API

```javascript
import { useSearch } from "../context/SearchContext";

export default function AllProductos({ productos }) {
    const { busqueda, setBusqueda } = useSearch();
    
    const productosFiltrados = productos.filter((producto) =>
        producto.name.toLowerCase().includes(busqueda.toLowerCase())
    );

    return (
        <>
            <input type="text" placeholder="Buscar productos..." className="form-control mb-3" value={busqueda} onChange={(e) => setBusqueda(e.target.value)} />
            
            {productosFiltrados.length > 0 ? (
                productosFiltrados.map((producto) => (
                    <div key={producto.id} className="card product-card mx-2">
                        <img src={producto.img} className="card-img-top" alt={producto.name} />
                        <div className="card-body text-center">
                            <h5 className="card-title">{producto.name}</h5>
                            <p className="card-text">{producto.price}</p>
                            <p className="card-text">{producto.description}</p>
                        </div>
                    </div>
                ))
            ) : (
                <p>No hay productos que coincidan con la búsqueda.</p>
            )}
        </>
    );
}
```
Ventanas de este método:
1. Se puede acceder al estdo de búsqueda desde cualquier parte de la app.
2. Permite compartir el término de búsqueda entre diferentes componentes.
