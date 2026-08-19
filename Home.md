# Categorias
## GET /tipo-de-mascota (LISTA)
Obtiene todas las categorias del sitio
`[{id: 1, tipo: 'Perro' },{id: 2, tipo: 'Gato' }]`


# Marcas más vendidas
## GET /marca (LISTA)
Obtiene todas las marcas del sitio

# Grafico de productos vendidos por marca
## GET /productos-vendidos-por-marca?cantidadMarcas=5 (LISTA)
Cantidad de productos vendidos para las 5 marcas mas vendidas
```
[{ marca: 1, cantidad: 15 },{ marca: 2, cantidad: 50 }]
```