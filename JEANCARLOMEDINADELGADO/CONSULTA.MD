# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

1.1 Respesta:
Una pila de llamadas (Call Stack)es un mecanismo para que un intérprete (como el intérprete de JavaScript en un navegador web) realice un seguimiento de en que lugar se llama a múltiples funciones, qué función se esta ejecutando actualmente y qué funciones son llamadas desde esa función, etc.

Cuando un script llama a una función, el intérprete la añade a la pila de llamadas y luego empieza a ejecutar la función.
Cualquier función o funciones que sean llamadas por esa función son añadidas arriba de la pila de llamadas y serán ejecutadas cuando su llamada sea alcanzada.
Cuando la función actual termina, el intérprete la elimina de la pila y reanuda la ejecución donde se quedó.
Si la pila necesita más espacio del que se le asignó, se producirá un error de "Maximum call stack size exceeded".

Por ejemplo: Es cuando recibes una llamada de una amiga, y luego llega otra llamada de tu madre, le contestas y pones a la amiga en espera y luego , llega una llamada de el jefe, contestas y pones a tu amiga en espera, asi sucesivamente hasta que el telefono llega a un limite de llamadas que el telefo ya no puede procesar (Maximum call stack size exceeded).

1.2 Respuesta:

En JavaScript, podemos recibir un mensaje de error que dice: "Maximum call stack size exceeded".
Este error ocurre cuando la pila de llamadas (call stack) —el mecanismo que usa JavaScript para llevar un registro de las llamadas a funciones— se vuelve demasiado grande y no puede agregar más llamadas.

La pila de llamadas es un tipo de estructura de datos en forma de pila que guarda un registro de las funciones que se ejecutan en un programa.
Cada vez que se llama a una función, la información de esa llamada se apila (push) en la pila.
Cuando la función termina, esa información se desapila (pop).
Este proceso continúa a medida que se llaman y finalizan más funciones.

En algunos casos, una función puede llamarse a sí misma o llamar a otra función que, a su vez, la llama de nuevo.
Esto crea un bucle de llamadas de funciones, donde cada llamada agrega más información al call stack.
Si ese bucle continúa durante demasiado tiempo o las funciones están demasiado anidadas, la pila de llamadas puede crecer demasiado, y el compilador lanzará el error:
"Maximum call stack size exceeded".

##codigo
function reduce(num) {
    console.log(num);
    reduce(num - 1);
}

reduce(15);
## fin codigo

---

### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.


En JavaScript, los callbacks se utilizaban principalmente para manejar tareas asíncronas, es decir, aquellas que toman tiempo en completarse, como: Leer o escribir un archivo, hacer una petición a un servidor , esperar una respuesta del usuario o un temporizador, etc.

Como JavaScript no puede detenerse mientras espera que algo termine (porque solo ejecuta una cosa a la vez), los callbacks permiten seguir ejecutando el resto del código y luego volver a ejecutar la función callback cuando la tarea termine.

* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.
##Codigo

function getUser(userId, callback) {
  setTimeout(() => {
    console.log('Usuario obtenido');
    callback({ id: userId, name: 'Juan' });
  }, 1000);
}

function getOrders(user, callback) {
  setTimeout(() => {
    console.log('Pedidos obtenidos para', user.name);
    callback(['pedido1', 'pedido2']);
  }, 1000);
}

function processOrders(orders, callback) {
  setTimeout(() => {
    console.log('Pedidos procesados:', orders);
    callback('resultado final');
  }, 1000);
}

// Ejecución en cascada: cada paso depende del anterior
getUser(123, (user) => {
  getOrders(user, (orders) => {
    processOrders(orders, (resultado) => {
      console.log('Resultado final:', resultado);
    });
  });
});

## fin codigo


---

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

3.1 Respuesta:
una API es un mensajero que lleva una solicitud de un programa a otro y luego devuelve la respuesta

3.2 Respuesta:
Una API REST (Representational State Transfer) es un tipo de API que usa el protocolo HTTP (el mismo que usan los sitios web) para comunicarse entre cliente y servidor.
Se basa en principios simples y estándares web, lo que la hace ligera y fácil de usar.
- Usa métodos HTTP como:

    GET -> obtener información

    POST ->  crear algo

    PUT -> actualizar algo

    DELETE -> eliminar algo

- Devuelve los datos normalmente en formato JSON.
- Es stateless (sin estado): cada solicitud se procesa de forma independiente.
- Usa URLs claras para identificar recursos (por ejemplo: /usuarios, /productos/10).

3.3 Respuesta:
Un endpoint es una dirección o URL específica dentro de una API que permite acceder a un recurso o información concreta.
Cada endpoint representa una “puerta” hacia un tipo de dato dentro del sistema.
Por ejemplo:  https://rickandmortyapi.com/api/character/2
El endpoint "/api/character/2" Accede a la información del personaje con ID = 2. y obtendria un JSON con los datos del personaje por ejemplo:

{
  "id": 2,
  "name": "Morty Smith",
  "status": "Alive",
  "species": "Human",
  "gender": "Male"
}

3.4 Respuesta
Herramientas como Postman o Thunder Client (VS Code) sirven para probar APIs sin necesidad de escribir código.

Permiten: Enviar solicitudes HTTP (GET, POST, PUT, DELETE, etc.), ver las respuestas (datos, errores, tiempos, encabezados), probar endpoints antes de conectarlos con una aplicación real, automatizar pruebas o documentar APIs.

en resumen son laboratorios para probar y analizar APIs fácilmente

3.5 Respuesta
100 – 199 (Informativos) ->Indican que el servidor recibió la solicitud y el proceso sigue en curso. -> 100 Continue: el servidor recibió parte de la solicitud y el cliente debe continuar enviando el resto.
200 – 299 (Éxito)-> Indican que la solicitud se procesó correctamente.-> 200 OK: la solicitud fue exitosa y se devolvió la información solicitada.
300 – 399 (Redirección)-> Indican que se necesita otra acción o una nueva URL para completar la solicitud. -> 301 Moved Permanently: el recurso se movió de forma permanente a otra URL.
400 – 499 (Errores del cliente)	Indican que hubo un problema con la solicitud enviada por el cliente.	404 Not Found: el recurso solicitado no existe en el servidor.
500 – 599 (Errores del servidor)	Indican que el servidor falló al procesar una solicitud válida.	500 Internal Server Error: ocurrió un error interno en el servidor.
---

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**

---

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**