Solo se trabajó algunos de los que son conocidos puesto que la mayoría ya se han trabajado en otros cursos.

## .push() y .splice

### Ejemplo 1

Supongamos que tenemos el siguiente array de products:

```js
const products = [
    {
        name: 'Pizza',
        price: 12,
        id: '🍕',
    },
    {
        name: 'Burger',
        price: 23,
        id: '🍔',
    },
    {
        name: 'Hot dog',
        price: 34,
        id: '🌭',
    },
    {
        name: 'Hot cakes',
        price: 35,
        id: '🥞',
    },
];
```

Y nos interesa buscar un elemento de este y pasarlo a otro array, para esto podríamos hacer lo siguiente:

```js
const myProducts = [];

const searchProduct = (query) => products.findIndex(product => product.id === query);
let myProductIndex = searchProduct('🍔');
if (myProductIndex != -1) {
    // Empuja un elemento al array
    myProducts.push(products[myProductIndex]);
    // Remueve un elemento del array
    products.splice(myProductIndex, 1);
}
```
## Spread operator

### Ejemplo 2

Supongamos que tenemos el siguiente array de productos:

```js
const productsV2 = [
    {
        name: 'Pizza',
        price: 12,
        id: '🍕',
    },
    {
        name: 'Burger',
        price: 23,
        id: '🍔',
    },
    {
        name: 'Hot dog',
        price: 34,
        id: '🌭',
    },
    {
        name: 'Hot cakes',
        price: 35,
        id: '🥞',
    },
];
```

Y quiero actualizar uno de mis productos y añadirle una descripción:

```js
const hamburger = {
    id: '🍔',
    changes: {
        price: 200,
        description: 'delicioso',
    }
}
```

Para esto podríamos usar:

```js
const searchProductUpdate = (update) => productsV2.findIndex(item => item.id === update.id);
const myIndexUpdate = searchProductUpdate(hamburger);
productsV2[myIndexUpdate] = {
    ...productsV2[myIndexUpdate],
    ...hamburger.changes,
}
```
