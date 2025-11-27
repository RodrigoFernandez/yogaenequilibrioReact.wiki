# Despliegue de la Aplicación en Vercel o Netlify

## Preparación para el Despliegue

Finalizada y optimizada la aplicación, se debe publicar en un servidor. Para esto es importante asegurarse que el código está limpio y sin errores.

1. **Revisar código**: asegurar que todo funcione en el entorno local.
2. **Instalar dependencias**: ejecutar npm install para acutlaizar los módulos.
3. **Configurar variables**: establecer correctamente las variables de entorno.
4. **Commit final**: realizar un último commit en Github.

### Despliegue en Vercel

1. **Instalar CLI**: ```npm install -g vercel```
2. **Autenticarse**: vercel login
3. **Desplegar**: vercel
4. **Seguir instraucciones en consola**: seguir instrucciones hasta completar el proceso, y al final Vercel da una URL donde la aplicación estará en línea.

### Desplegar en Netlify

1. **Crear cuenta**: registrarse en Netlify y conectar con Github.
2. **subir proyecto**: asegurar que el proyecto esté en Github.
3. **Nuevo sitio**: seleccionar "New site from Git" en Netlify.
4. **configurar Build**: establecer comandos de build y directorio público.

## Pruebas en Producción

1. **Cargas de Página**: verificar que las rutas funcionen bien.
2. **Responsividad**: probar en diferentes dispositivos y navegadores.
3. **Interacciones**: validar formularios, botones y funcionalidades.
4. **Rendimiento**: analizar tiempos de carga con DevTools.

### Herramientas de Análisis

1. **Google lighthouse**: evalúa rendimiento y accesibilidad.
2. **PageSpeed Insights**: analiza velocidad de carga.
3. **DevTools Responsive**: simula diferentes dispositivos.

## Revisión final y configuración

### Errores Comunes y Soluciones

#### App No carga
* Revisar el build (npm run build) se haya generado correctamente.
* Asegurar que la carpeta de salida (dist o build) es la correcta en la configuración del hosting.

### Problemas de Rutas
* En vercel y Netlify, asegurarse de usar react-router-dom en modo BrowserRouter con una configuración adecuada.
* Para Netlify, agregar un archivo _redirects en public/ con el contenido: ```/* /index.html 200```

### Variables de entorno
* En Vercel o Netfily, configurar manualmente las variables en la sección de "Environment Variables"

