## Solo con JS

Cuando trabajamos con arrays podemos hacer un forEach que son iteraciones por cada 
elemento del arreglo. Entonces si lo trabajamos serpia algo así:

```js
const letras = ["a", "b", "c", "d"];
```

### Froma tradicional

Esta en una función para facilitar su uso general:
```js
function forEachT1(array) {
    for ( let index = 0; index < array.length; index++ ) {
        const element = array[index];
        console.log(element);
    }
}
forEachT1(letras);
```

Otra manera tradicional es:
```js
function forEachT2(array) {
    for ( element of array ) {
        console.log(element);
    }
}
forEachT2(letras);
```

### Forma actual

Nos da la ventaja de pasarle una arrow function con lo que queremos hacer por cada iteración, y maneja una sintaxis más simple.

```js
letras.forEach( element => console.log(element) );
```

## Con JS y HTML

Ahora si trabajamos con HTML una posible forma de hacerlo sería la siguiente:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Each</title>
</head>
<body>
    <div id="app"></div>
    <script>
        const products = [
            { title: 'Hamburgesa', price: 12000 },
            { title: 'Piza', price: 6000 },
        ];
        const app = document.getElementById('app');
        products.forEach(product => {
            app.innerHTML += `<li>${product.title} - ${product.price}</li>`;
        });
    </script>
</body>
</html>

```
