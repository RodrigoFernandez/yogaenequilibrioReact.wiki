Welcome to the yogaenequilibrioReact wiki!

## Clases

- [Clase 1 ‐ ReactJS](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-1)
- [Clase 2 ‐ JSX y Componentes](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-2)
- [Clase 3 ‐ Creación de un nuevo proyecto React](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-3-%E2%80%90-Creaci%C3%B3n-de-un-nuevo-proyecto-React)
- [Clase 4 ‐ React Hooks y Eventos](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-4-%E2%80%90-React-Hooks-y-Eventos)
- [Clase 5 ‐ useEffect y Peticiones a APIs](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-5-%E2%80%90-useEffect-y-Peticiones-a-APIs)
- [Clase 6 ‐ Router ‐ Rutas Estáticas y Dinámicas](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-6-%E2%80%90-Router-%E2%80%90-Rutas-Est%C3%A1ticas-y-Din%C3%A1micas)
- [Clase 7 ‐ Rutas Dinámicas y Protegidas](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-7-%E2%80%90-Rutas-Din%C3%A1micas-y-Protegidas)
- [Clase 8 ‐ Introducción a Context API](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-8-%E2%80%90-Introducci%C3%B3n-a-Context-API)
- [Clase 9 ‐ Autenticación de usuarios](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-9-%E2%80%90-Autenticaci%C3%B3n-de-usuarios)
- [Clase 10 ‐ Creación de Productos ‐ Formulario y Validación](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-10-%E2%80%90-Creaci%C3%B3n-de-Productos-%E2%80%90-Formulario-y-Validaci%C3%B3n)
- [Clase 11 ‐ Leer, Actualizar y Eliminar productos](https://github.com/RodrigoFernandez/yogaenequilibrioReact/wiki/Clase-11-%E2%80%90-Leer,-Actualizar-y-Eliminar-productos)

## Postman Mock Servers

**Postman Mock Servers** es una solución muy práctica para esto. Te permite simular la lógica de autenticación (éxito con token vs. fallo con error) sin escribir código backend.

El truco está en usar los **"Ejemplos"** (*Examples*) de Postman junto con la opción de **"Request Body Matching"** (coincidencia del cuerpo de la petición).

Aquí tienes la guía paso a paso:

### Paso 1: Crear una Colección y un Request de Login

Necesitas una Colección de Postman donde vivirán tus peticiones simuladas.

1.  **Abre Postman** y haz clic en **"New"** (Nuevo) o en el menú **Collections** (Colecciones).
2.  Crea una **Nueva Colección** (ej. `MiAppMocks`).
3.  Dentro de esa Colección, crea un **Nuevo Request** (petición).
      * **Método:** `POST`
      * **URL:** `{{base_url}}/api/login` (usa una variable temporal)
      * **Body (Cuerpo):** Selecciona `raw` y `JSON`.
      * Ingresa el cuerpo de la petición que esperarías para un login **exitoso**:
        ```json
        {
          "email": "user1@app.com",
          "password": "password123"
        }
        ```
      * **Guarda** la petición dentro de tu Colección como `POST Login`.

### Paso 2: Crear el Mock Server

Ahora convertirás esa colección en un Mock Server en la nube.

1.  En el menú lateral de Postman, haz clic en **Mock Servers** y luego en **"Create Mock Server"** (Crear Servidor Mock).
2.  **Selecciona la Colección:** Elige la Colección que acabas de crear (`MiAppMocks`).
3.  **Configuración:**
      * **Nombre del Mock Server:** Dale un nombre descriptivo (ej. `Login Mock`).
      * **Simulate a fixed network delay (Opcional):** Puedes añadir un retraso (ej. 1000ms) para simular una latencia de red real.
      * **Make mock server private (Opcional):** Déjalo **desmarcado** si quieres que tu aplicación React pueda acceder a él sin una llave de API (más fácil para el desarrollo inicial).
4.  Haz clic en **"Create Mock Server"**.

Postman te dará una **URL Base** única (ej. `https://[TU_ID].mockapi.postman.io`). **Copia esta URL.** Esta es la URL que tu aplicación React usará.

### Paso 3: Configurar la Simulación de Éxito (El Ejemplo Positivo)

Debes definir cómo se ve una respuesta de login exitosa.

1.  Vuelve a tu Colección y abre la petición `POST Login`.
2.  Asegúrate de que el body de la petición sea el de tu usuario exitoso (Paso 1).
3.  En la pestaña **"Response"** (Respuesta) de esta petición, haz clic en **"Save Response as Example"** (Guardar Respuesta como Ejemplo).
4.  **Configura el Ejemplo Exitoso:**
      * **Nombre del Ejemplo:** `Login Success - 200`
      * **Código de Estado (Status Code):** `200 OK`
      * **Body (Cuerpo):** Ingresa la respuesta JSON que tu servidor real devolvería en un login exitoso (con el token):
        ```json
        {
          "success": true,
          "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiIxMjMiLCJlbWFpbCI6InVzZXIxQGFwcC5jb20ifQ.S0me_MockToken_JWT",
          "user": {
            "id": 123,
            "name": "User Mock",
            "email": "user1@app.com"
          }
        }
        ```
      * **Guarda** el ejemplo.

### Paso 4: Configurar la Simulación de Fallo (El Ejemplo Negativo)

Ahora debes definir qué sucede cuando las credenciales son incorrectas.

1.  Abre de nuevo la petición `POST Login` en tu Colección.
2.  Haz clic en el menú desplegable de **Ejemplos** (a la derecha de la pestaña **Headers**) y haz clic en **"Add Example"** (Añadir Ejemplo).
3.  **Configura el Ejemplo de Fallo:**
      * **Nombre del Ejemplo:** `Login Fail - 401`
      * **Código de Estado (Status Code):** `401 Unauthorized` (o `400 Bad Request`)
      * **Body (Cuerpo):** Ingresa la respuesta JSON de error:
        ```json
        {
          "success": false,
          "message": "Credenciales inválidas. Email o contraseña incorrectos."
        }
        ```
      * **Guarda** el ejemplo.

### Paso 5: Integración en tu Aplicación React

El último paso es usar la URL del Mock Server en tu código React.

1.  **Componente de Login (React):** Reemplaza la URL de MockAPI por la URL del Mock Server de Postman.

    ```javascript
    // ** La URL copiada del Paso 2 **
    const POSTMAN_MOCK_URL = 'https://[TU_ID].mockapi.postman.io/api/login'; 

    const handleSubmit = async (e) => {
      e.preventDefault();
      // ... lógica de estado (loading, error)

      try {
        const payload = { email, password };
        
        // Petición al Mock Server de Postman
        const response = await axios.post(POSTMAN_MOCK_URL, payload);

        // Si Postman devuelve el 200 (Success)
        if (response.status === 200 && response.data.token) {
          localStorage.setItem('userToken', response.data.token);
          // ... Lógica de éxito
        } 
      } catch (error) {
        // Postman devolverá el 401 aquí si no coincide con el body del ejemplo exitoso
        if (error.response && error.response.status === 401) {
             setError(error.response.data.message);
        } else {
             setError('Error de conexión o servidor desconocido.');
        }
      }
    };
    ```

### 🧠 ¿Cómo funciona el Matching?

Cuando envías una petición a la URL del Mock Server:

1.  Postman busca una coincidencia por **Método** (`POST`) y **Ruta** (`/api/login`).
2.  Luego intenta coincidir el **Cuerpo de la Petición (Request Body)** con tus ejemplos guardados.
3.  **Si el `email` y `password` en tu código React coinciden EXACTAMENTE con el cuerpo que guardaste en el Ejemplo "Login Success - 200"** (Paso 3), Postman devuelve ese Ejemplo (Status **200** con el Token).
4.  **Si el cuerpo NO coincide**, Postman usa el algoritmo de "mejor coincidencia", que en este caso será el otro ejemplo que definiste, o un error por defecto (el "Login Fail - 401" o el más cercano).

Esto simula el comportamiento de un servidor real que solo te da un token si envías las credenciales correctas.