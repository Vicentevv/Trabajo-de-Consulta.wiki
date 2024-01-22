# TRABAJO DE CONSULTA
## Programación Reactiva
***
La programación reactiva es un paradigma de programación que aborda el manejo de flujos de datos y eventos de manera eficiente, centrándose en la propagación de cambios y la reactividad ante estos cambios. Se basa en el principio fundamental de que los flujos de datos son eventos, y se pueden observar y responder a ellos de manera reactiva, es decir, en tiempo real.
***
### Manifiesto Reactivo:

El Manifiesto Reactivo fue presentado por primera vez en la Reactive Summit de 2013. 

A continuación, se presentan los principios fundamentales del Manifiesto Reactivo:

**Responsivo:** Los sistemas deben responder de manera rápida a las solicitudes, proporcionando una experiencia de usuario consistente incluso en situaciones de carga elevada o condiciones adversas.

**Resiliente:** Los sistemas deben ser capaces de recuperarse de fallos y errores de manera adecuada, sin comprometer la integridad del sistema.

**Elasticidad:** Los sistemas deben ser capaces de adaptarse a la carga de trabajo, escalando automáticamente hacia arriba o hacia abajo según sea necesario.

**Orientado a Mensajes:** La comunicación entre componentes del sistema debe realizarse mediante mensajes asincrónicos para garantizar la flexibilidad y la escalabilidad.

![](https://edteam-media.s3.amazonaws.com/blogs/original/7d1c1a17-e2ee-4e68-af93-f3f89eb3ae09.png)


***
### Patron Observer

El patrón Observer es un diseño de software que se utiliza comúnmente en programación reactiva. En este contexto, también se conoce como el patrón "Observable" y "Observer". Este patrón proporciona una manera de establecer una dependencia de uno a muchos entre objetos, de modo que cuando un objeto cambia su estado, todos los objetos que dependen de él son notificados y actualizados automáticamente. En el ámbito de la programación reactiva, este patrón se utiliza para manejar eventos y cambios en el estado de manera eficiente.

En términos simples, el patrón Observer consta de dos roles principales:

**Observable (Sujeto):** Es el objeto que lleva a cabo el seguimiento de sus observadores. Cuando hay cambios en el estado del objeto observable, notifica automáticamente a todos sus observadores.

**Observer (Observador):** Es el objeto que está interesado en los cambios de estado del objeto observable. Se registra como observador del objeto observable y recibe notificaciones cuando hay cambios.

En el contexto de la programación reactiva, el patrón Observer se utiliza para construir flujos de datos reactivos. El objeto observable emite eventos o actualizaciones, y los observadores reaccionan a estos eventos.

***
## Ventajas y Desventajas:
La programación reactiva tiene ventajas como la capacidad de manejar flujos de datos asincrónicos, pero también tiene desventajas como la complejidad en la gestión de estados.

### Ventajas:

**Manejo Asíncrono:** 
Facilita la gestión de operaciones asíncronas y eventos en tiempo real.

**Escalabilidad:** 
Permite construir sistemas escalables y eficientes en el manejo de eventos.

**Resiliencia:**
Mejora la resiliencia al proporcionar mecanismos para manejar errores de manera efectiva.

### Desventajas:

**Complejidad:**
Puede introducir complejidad en la lógica de aplicación debido al manejo reactivo de eventos.

**Curva de Aprendizaje:** 
Requiere que los desarrolladores se familiaricen con nuevos conceptos y paradigmas.

**Depuración:**
La depuración de flujos reactivos puede ser más desafiante que en enfoques tradicionales.
**EJEMPLOS:**

```javascript
// Función que simula una operación asíncrona
function simulateAsyncOperation() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve('Operación completada');
    }, 1000);
  });
}

// Función que utiliza async/await para manejar la operación asíncrona
async function handleAsyncOperation() {
  try {
    const result = await simulateAsyncOperation();
    console.log(result);
  } catch (error) {
    console.error('Error en la operación asíncrona:', error);
  }
}

// Llamar a la función que maneja la operación asíncrona
handleAsyncOperation();

```
***
### Frameworks Reactivos:

Los frameworks reactivos son herramientas y bibliotecas que proporcionan soporte para la programación reactiva, lo que facilita la creación de aplicaciones reactivas.

#### Ejemplo de uso de Vue.js, un framework reactivo en JavaScript:

```html
<!-- HTML usando Vue.js -->
<div id="app">
  <p>{{ message }}</p>
  <button @click="changeMessage">Cambiar Mensaje</button>
</div>

<script src="https://cdn.jsdelivr.net/npm/vue@2"></script>
<script>
  new Vue({
    el: '#app',
    data: {
      message: 'Hola, soy reactivo!'
    },
    methods: {
      changeMessage() {
        this.message = '¡Nuevo mensaje reactivo!';
      }
    }
  });
</script>
```
#### Ejemplos básico del uso de angular
``` html
<!-- HTML using Angular -->
<div ng-app="myApp" ng-controller="myController">
  <p>{{ message }}</p>
  <button ng-click="changeMessage()">Change Message</button>
</div>

<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.0/angular.min.js"></script>
<script>
  angular.module('myApp', [])
    .controller('myController', function($scope) {
      $scope.message = 'Hello from Angular!';

      $scope.changeMessage = function() {
        $scope.message = 'New message from Angular!';
      };
    });
</script>

```

#### Ejemplo básico del uso de reactivo: 

``` jsx
// JavaScript using React
import React, { useState } from 'react';

const App = () => {
  const [message, setMessage] = useState('Hello from React!');

  const changeMessage = () => {
    setMessage('New message from React!');
  };

  return (
    <div>
      <p>{message}</p>
      <button onClick={changeMessage}>Change Message</button>
    </div>
  );
};

export default App;
```
***
### Operadores:
En la programación reactiva, los operadores son funciones clave que se aplican a flujos de datos reactivos (observables) para realizar diversas manipulaciones. Estos operadores son esenciales para trabajar de manera efectiva con datos en tiempo real. Aquí se presentan algunos de los operadores más comunes en la programación reactiva:

# Operadores de Transformación:

**1. 'map':**
Transforma cada elemento de un flujo de datos aplicando una función.

``` javascript
observable.pipe(map(value => value * 2));
```

**2. 'pluck':**
Extrae un valor específico de cada elemento de un flujo de datos basándose en una clave.
``` javascript
observable.pipe(pluck('nombre'));
```

**3. 'mergeMap' (o 'flatMap'):**
Aplica una función a cada elemento del flujo y emite los resultados en un único flujo combinado.
``` javascript
observable.pipe(mergeMap(value => getDatosAsincronicos(value)));
```

## Operadores de Filtrado:

**4. 'filter':**
Filtra los elementos de un flujo basándose en una condición.
``` javascript
observable.pipe(filter(value => value > 5));
```

**5. 'distinct':**
Emite solo valores únicos, ignorando repeticiones consecutivas.

``` javascript
observable.pipe(distinct());
```

## Operadores de Combinación:

**6. 'combineLatest':**
Combina los últimos valores emitidos por varios flujos en un único objeto.

``` javascript
combineLatest(observable1, observable2, (value1, value2) => value1 + value2);

```

**7. 'merge':**
Combina varios flujos en uno único, emitiendo valores de cualquiera de ellos.

``` javascript
merge(observable1, observable2);
```

## Operadores de Tiempo:

**8. 'debounceTime':**
Emite un valor solo después de un período de inactividad.

``` javascript
observable.pipe(debounceTime(1000));
```

**9. 'throttleTime':**
Ignora los valores emitidos durante un período de tiempo específico.

''' javascript
observable.pipe(throttleTime(1000));
```
Estos operadores proporcionan herramientas poderosas para manipular y trabajar con flujos de datos reactivos, permitiendo la construcción de aplicaciones eficientes y reactivas. La elección de un operador dependerá de los requisitos específicos de la aplicación y del tipo de manipulación que se desee realizar en los datos reactivos.
***
Los operadores en programación reactiva son funciones que transforman, filtran o combinan flujos de datos reactivos.

#### Ejemplo de uso de operadores en RxJS:

```javascript
const { of } = require('rxjs');
const { map, filter } = require('rxjs/operators');

// Crear un observable de números
const numbersObservable = of(1, 2, 3, 4, 5);

// Aplicar operadores para transformar y filtrar
const transformedObservable = numbersObservable
  .pipe(
    map(num => num * 2),     // Duplicar cada número
    filter(num => num > 5)   // Filtrar números mayores que 5
  );

// Suscribirse para recibir los resultados
transformedObservable.subscribe(result => console.log('Resultado:', result));
```
***
## Ejemplo de Programación Reactiva
``` javascript
// Importar la biblioteca RxJS
const { Observable } = require('rxjs');
const { filter } = require('rxjs/operators');

// Crear un observable que emite números cada segundo
const numbersObservable = new Observable(subscriber => {
  let count = 0;
  setInterval(() => {
    subscriber.next(count++);
  }, 1000);
});

// Crear un observador que muestra los números en la consola
const numbersObserver = {
  next: number => console.log('Número emitido:', number),
  error: error => console.error('Error:', error),
  complete: () => console.log('Observable completado'),
};

// Aplicar un operador para filtrar los números pares
const filteredObservable = numbersObservable.pipe(filter(number => number % 2 === 0));

// Suscribir el observador al observable filtrado
filteredObservable.subscribe(numbersObserver);
```






