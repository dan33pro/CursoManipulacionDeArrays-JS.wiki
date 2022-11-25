Este método nos permite crear un array a partir de otro y que sea inmutable, es decir independientes, pero nos permite filtrar con base en una condición y nos creara un array solo con los que la cumplan, ya sea:

- Un array vacío, cuando ninguno cumple la condición.
- Un array del mismo tamaño que el original, si todos los elementos cumplen la condición.
- Un array con solo algunas coincidencias.

```js
const words = ['Hola', 'mi', 'nombre', 'es', 'frailejon', 'Hernesto', 'Perez'];
```

## Antes

```js
const newArray = [];
for ( word of words ) {
    if( word.length >= 6 ) {
        newArray.push(word);
    }
}
```

## Ahora

```js
const newArray2 = words.filter(word => word.length >= 6);
```

### Ejemplo 1

También nos permite hacer condiciones más complejas:

```js
const orders = [
    {
        customerName: 'Lucas',
        total: 89,
        delivered: true,
    },
    {
        customerName: 'Juana',
        total: 120,
        delivered: false,
    },
    {
        customerName: 'Simon',
        total: 56,
        delivered: false,
    },
    {
        customerName: 'Sol',
        total: 80,
        delivered: true,
    },
];
```

Ordenes entregadas y mayores o iguales a 80:

```js
const deliveredTrue = orders.filter( order => order.delivered || order.total >= 80 );
```

Si quisieramos un buscador pordía ser:

```js
const search = (customerName) => {
    return orders.filter( order => order.customerName.includes(customerName));
};
```

> El método includes ya lo hemos trabajado antes, con arreglos, pero también se puede con cadenas de caracteres.

Eso sí, tratar de que las búsquedas y los filtros sean trabajados por el motor de DB si es que estamos usando alguno.