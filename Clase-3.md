# Clase 3

## Creación de un nuevo proyecto React

```bash
npm create vite@latest <nombre_proyecto> --template react
```

Luego accedemos al directorio del proyecto creado:

```bash
cd <nombre_proyecto>
```

Luego instalamos las dependencias:

```bash
npm install
```

Luego inicio el servidor:

```bash
npm run dev
```

En la consola, se muestra el link para acceder a la aplicación desde el navegador (usualmente el link es: http://localhost:5173)

## Cómo organizar el proyecto

En la creación del proyecto se generan una serie de archivos y carpetas, con la estructura e información necesaria para levantar el proyecto. Entonces hay que crear una serie de carpetas para que queden bien organizados los archivos que cree.

Una forma de organización sería crear las carpetas components y styles, dentro de la carpeta src. Donde en la carpeta components se crean los archivos de extensión jsx; y en styles van los archivos css de cada componente.

## Reflexión final

### Modularidad

Crear componentes reutilizables mejora la organización del código y facilita el mantenimiento de la aplicación.

### Escalabilidad

Usar componentes facilita expandir y modificar la aplicación en el futuro.
