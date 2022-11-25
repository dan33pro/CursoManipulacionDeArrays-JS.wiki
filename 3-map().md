## ¿Qué hace el .map()?

Transformar, además **.map()** es INMUTABLE por lo tanto no modifica el array original, sino que crea uno nuevo con la “transformación” aplicada.

Además, mantienes el mismo length que el array original, te devuelve en el nuevo array la misma cantidad que el array que le aplicaste el método.

## Solo con JS

Si usamos estos principios obtenemos algo así:

```js
const letras = ["a", "b", "c", "d"];
```

### Forma tradicional

En este caso no hay problema porque los datos que tenemos dentro del array son inmutables:

```js
const newArray1 = [];
for ( letra of letras ) {
    newArray1.push(letra + '++');
}
```

### Con map()

**.map** es inmutable te retorna un array independiente del array original, y como ya sabes hace transformaciones.

```js
const newArray2 = letras.map(letra => letra + '--');
```

Otro ejemplo sería:

```js
const nums = [2, 4, 5, 6];
function solution(array) {
   const result = array.map(num => num * 2);
   console.log(result);
}; 
solution(nums);
```

## Con HTML y JS

Ahora el mismo principio pero con HTML quedaría:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Map()</title>
    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <div class="card">
        <h2>¿Qué hace .map()</h2>
        <p>
            Transforma además .map() es INMUTABLE por lo tanto
             no modifica el array original, sino que crea uno 
             nuevo con la “transformación” aplicada. 
        </p>
        <p>
            Además, mantienes el mismo length que 
            el array original, te devuelve en el nuevo 
            array la misma cantidad que el array que le 
            aplicaste el método.
        </p>
    </div>
    <div id="app"></div>
    <script>
        const products = [
            { title: 'Hamburgesa', price: 12000 },
            { title: 'Piza', price: 6000 },
        ];
        const app = document.getElementById('app');
        const list = products.map(product => {
            return `<li>${product.title} - ${product.price}</li>`;
        });
        app.innerHTML = list.join('');
    </script>
</body>
</html>
```