# Practica 22 – El panel del gimnasio: crear y editar clases

---

## Ejercicio 1: guardar con POST

El servicio `ClasesApi` crea la clase con `HttpClient`. `guardar()` manda el POST, recarga el catálogo y regresa a `/clases`. Si el servidor responde 400 se muestran sus mensajes, y el botón se deshabilita mientras se guarda.

### Mensajes del servidor sin Validators

Al quitar los Validators de nombre y duración, el servidor respondió con estos mensajes:

```
El nombre es obligatorio
La duracion minima es de 10 minutos
```

![Mensajes del servidor](./evidencias/mensajes-servidor.png)

### 401 al regresar @Roles(Rol.admin)

Con `@Publico()` en `crear()` el POST sin token funcionó. Al regresar `@Roles(Rol.admin)`, el POST sin token respondió 401.

### Preguntas

**Si el formulario ya valida, ¿por qué también valida el servidor?**
Porque la validación del formulario es solo una comodidad para el usuario y se puede saltar (con curl, con las herramientas del navegador o desde otra aplicación). El servidor nunca debe confiar en lo que manda el cliente: es quien de verdad protege los datos.

**¿Por qué httpResource para leer y HttpClient para crear, editar y eliminar?**
`httpResource` sirve para leer datos: pide solos y expone el valor, la carga y el error como signals. Crear, editar y eliminar son acciones que dispara el usuario en un momento concreto, con un cuerpo que se manda y un resultado que se atiende, y para eso se usa `HttpClient`.

**¿Qué pasa si se olvida el subscribe()?**
No se manda la petición. El Observable de HttpClient no hace nada hasta que alguien se suscribe, así que el POST nunca sale.

---

## Ejercicio 2: el login, los interceptores y el guardia

Se copiaron la sesión, los interceptores, el guardia, el login y el panel. Los interceptores se registraron en `app.config.ts`, las páginas son rutas hijas del panel protegidas por el guardia, el formulario se carga con `loadComponent` y `App` solo tiene el `router-outlet`.

### Login rechazando a la cuenta de miembro

![Login rechaza al miembro](./evidencias/login-rechaza-miembro.png)

### POST 201 con el encabezado Authorization

![POST 201 con Authorization](./evidencias/post-201-authorization.png)

### Preguntas

**¿A qué pieza de React corresponden las rutas hijas (children), el interceptor y el guardia?**
Las rutas hijas corresponden a las rutas anidadas con `<Outlet />` de React Router (el Layout). El interceptor corresponde al interceptor de Axios de la Práctica 16. El guardia corresponde a `<RutaProtegida>` de la Práctica 17.

**¿Cuándo se ejecuta el guardia y por qué salir() tiene que navegar al login?**
El guardia se ejecuta cuando se intenta entrar a una ruta, no cada vez que cambia la sesión. Si `salir()` solo borrara la sesión, la página se quedaría donde está; al navegar al login el router vuelve a revisar y saca a la persona del panel.

---

## Ejercicio 3: editar, eliminar y la guarda de salida

El formulario recibe el `id` de la URL como input. Al editar se llena con `patchValue`, y la misma función `guardar()` manda POST al crear y PATCH al editar. Eliminar pide confirmación y vuelve al catálogo actualizado. La guarda `canDeactivate` pide confirmación al salir con cambios sin guardar.

### Edición con su PATCH

![Edición con PATCH](./evidencias/edicion-patch.png)

### DELETE con su 200

![DELETE con 200](./evidencias/delete-200.png)

### Confirmación de la guarda de salida

![Guarda de salida](./evidencias/guarda-salida.png)

### Preguntas

**¿Cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?**
Por el `id`. La ruta de editar trae `:id` en la URL, que llega al formulario como input. Si hay `id` manda PATCH (actualizar); si no lo hay manda POST (crear).

**¿Por qué el estado del formulario no se puede observar con un computed()?**
Porque el formulario reactivo guarda su estado (valor, válido, modificado) como propiedades normales y no como signals. Un `computed()` solo se entera de cambios en signals, así que no se recalcula cuando el formulario cambia.

**¿Qué diferencia hay entre canActivate y canDeactivate, y qué casos no cubre la guarda de salida?**
`canActivate` se revisa antes de entrar a una ruta y `canDeactivate` antes de salir de la ruta actual. La guarda de salida no cubre cerrar la pestaña, recargar la página ni escribir otra dirección en el navegador, porque esas acciones no pasan por el router.