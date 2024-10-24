Welcome to the M08_Hector wiki!

En este ejemplo, explicaremos cómo funciona una simulación de compra en línea utilizando tres clases fundamentales: Producto, Carrito y Usuario. Estas clases simulan un flujo básico de un sistema de compras donde los usuarios agregan productos a un carrito y luego realizan la compra.

Clase Producto
La clase Producto representa un artículo que puede ser agregado al carrito. Cada producto tiene un nombre, un precio y una cantidad.

Atributos:

nombre: El nombre del producto.
precio: El precio por unidad del producto.
cantidad: La cantidad del producto que se va a comprar.
Método:

calcularTotal(): Calcula el costo total multiplicando el precio por la cantidad de productos.

Clase Carrito
La clase Carrito gestiona los productos que un usuario desea comprar. Permite agregar productos, calcular el total del carrito y vaciarlo después de la compra.

Atributos:

productos: Un arreglo que almacena todos los productos agregados al carrito.
Métodos:

agregarProducto(producto): Agrega un producto al carrito.
calcularTotalCarrito(): Calcula el costo total de todos los productos en el carrito.
vaciarCarrito(): Elimina todos los productos del carrito.

Clase Usuario
La clase Usuario representa a una persona que compra productos. Cada usuario tiene un nombre, un correo electrónico y un carrito de compras.

Atributos:

nombre: El nombre del usuario.
correo: El correo electrónico del usuario.
carrito: Un objeto de la clase Carrito que contiene los productos seleccionados.
Métodos:

agregarProductoAlCarrito(producto): Agrega un producto al carrito del usuario.
finalizarCompra(): Calcula el total de la compra, muestra un mensaje con el total y vacía el carrito.