# React Hooks y Eventos

## useState

Hook de React para manejar el estado local en componentes funcionales. Se declara una variable de esatdo y una función para actualizarla. Por ejemplo:
```javascript
function Contador() {
    const [contador, setContador] = useState(0);

    return (
        <div>
            <p>Valor del contador: {contador}</p>
 <button onClick={() => setContador(contador + 1)}>Incrementar</button>
        </div>
    );
}
export default Contador;
```

### Reglas de useState

- **No modificar directamente**: usar siempre la función devuelta por useState para actualizar el estado.
- **No combina estados**: declarar múltiples variables de estado por separado si se necesita.
- **Ejecución en cada renderizado**: el componente se vuelve a renderizar cuando cambia el estado.

## Eventos

Los eventos en React se basan en JavaScript, pero con particularidades para mayor consistencia y seguridad.

- Usa sintaxis camelCase, ejemplo, onClick en vez de onclick.
- Se definen dentro de componente.
- Delegación de eventos, mejora el rendimiento al no adjuntar listeners directamente al DOM.

Ejemplo:
```javascript
export default function Boton() {
  function manejarClick() {
    alert('Botón clickeado!');
  }
  return <button onClick={manejarClick}>Hacer clic</button>;

}
```

### Eventos comunes

- onClick: se activa cuando un elemento es clickeado.
- onChange: detecta cambios en inputs de formularios.
- onSubmit: se dispara cuando un formulario es enviado.
- onMouseOver/onMouseOut: para manejar eventos del mouse.

# Formulario

Son formularios donde el estado de los elementos se maneja a través de variables de estado.

## Ventajas
- Facilita la validación en tiempo real.
- Permite formatear datos antes de enviarlos.
- Centraliza la lógica en el estado del componente.

Por ejemplo:
```javascript
export default function Formulario() {
  const [nombre, setNombre] = useState('');
  function manejarEnvio(evento) {
      evento.preventDefault();
      alert(`Formulario enviado por: ${nombre}`);
  }
  return (
      <form onSubmit={manejarEnvio}>
          <input
              type="text"
              value={nombre}
              onChange={(e) => setNombre(e.target.value)}
              placeholder="Ingresa tu nombre"
          />
          <button type="submit">Enviar</button>
      </form>
  );
}
```

