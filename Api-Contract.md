# API Contract

## Autenticación

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Registrar Usuarios | `/api/auth/register` | POST | `{"username": "ejemplo", "email": "ejemplo@mail.com", "password": "12345", "nombrec": "nombre apellido"}` | `{ "id": 1, "username": "ejemplo", "email": "ejemplo@mail.com" }` |
| Iniciar sesión | `/api/auth/login` | POST | `{ "username": "ejemplo", "password": "12345" }` | `{ "token": "jwt-token", "user": { "id": 1, "username": "ejemplo" } }` |

## Productos

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Listar Productos | `/api/products` | GET | `?category=rolls&q=salmon&page=1` | `{ "count": 25, "results": [ { "id": 10, "title": "Promo Sushi Starter", "price": 9500, "category": "promociones", "ingredients": "Salmón, palta, queso crema", "image_url": "/media/rolls/promo.jpg" } ] }` |
| Obtener producto por ID | `/api/products/{id}` | GET | - | `{ "id": 10, "title": "Promo Sushi Starter", "description": "1 California Roll + 1 Tempura Roll", "price": 9500, "category": "promociones", "ingredients": "Salmón, palta, queso crema", "image_url": "/media/rolls/promo.jpg", "reviews": [ { "id": 1, "user": "jose", "rating": 5, "text": "Muy bueno!", "created_at": "2025-10-19T20:00:00Z" } ] }` |
| Crear producto | `/api/products` | POST | `{ "title": "Tempura Lover", "slug": "tempura-lover", "description": "Combo tempura 20 piezas", "price": 12500, "category": "promociones", "ingredients": "Salmón, queso crema, cebollín", "image": 3 }` | `{ "id": 11, "title": "Tempura Lover", "price": 12500, "category": "promociones" }` |
| Actualizar producto | `/api/products/{id}` | PUT | `{ "title": "Tempura Lover 2x1", "price": 11900 }` | `{ "id": 11, "title": "Tempura Lover 2x1", "price": 11900 }` |
| Eliminar producto | `/api/products/{id}` | DELETE | - | `204 No Content` |

## Categorías

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Listar categorías | `/api/categoríes` | GET | - | `[ { "id": 1, "name": "Rolls", "slug": "rolls" }, { "id": 2, "name": "Bebidas", "slug": "bebidas" } ]` |
| Obtener productos por categoría | `/api/categoríes/{slug}/products` | GET | - | `[ { "id": 3, "title": "California Roll", "price": 7500, "image_url": "/media/rolls/california.jpg" } ]` |

## Reseñas/Opiniones

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Listar opiniones de un producto | `/api/products/{id}/reviews` | GET | - | `[ { "id": 1, "user": "ana", "rating": 5, "text": "Excelente", "created_at": "2025-10-19T20:00:00Z" } ]` |
| Crear opinión | `/api/products/{id}/reviews` | POST | `{ "rating": 4, "text": "Buen sabor, pero algo caro." }` | `{ "id": 2, "user": "username", "rating": 4, "text": "Buen sabor, pero algo caro." }` |
| Actualizar opinión | `/api/products/{id}/reviews/{review_id}` | PUT | `{ "rating": 5, "text": "Excelente combol" }` | `{ "id": 2, "rating": 5, "text": "Excelente combol" }` |
| Eliminar opinión | `/api/products/{id}/reviews/{review_id}` | DELETE | - | `204 No Content` |

## Archivos

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Subir Imagen | `/api/uploads/image` | POST | `multipart/form-data → campo file` | `{ "id": 3, "file_url": "/media/uploads/2025/10/19/tempura.jpg", "mime_type": "image/jpeg", "size": 152300 }` |

## Interno

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Registrar log interno (servicio backend) | `/internal/logs` | POST | `{ "service": "products", "action": "create", "resource_id": 10, "user_id": 1, "payload": { "title": "Promo Sushi Starter" } }` | `201 Created` |

## Productos Detallados

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Obtener detalle de producto con relacionados | `/api/products/{id}/detail` | GET | - | `{ "id": 4, "title": "California Roll", "description": "Ingredientes: arroz, alga nori, cangrejo, paita, pepino:", "price": 4500, "image_url": "/media/rolls/california.jpg", "related_products": [ { "id": 12, "title": "Cerveza Japonesa", "price": 3000, "image_url": "/media/bebidas/cerveza.jpg" }, { "id": 13, "title": "Té verde frío", "price": 1500 } ] }` |

## Carrito de Compras

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Agregar producto al carrito | `/api/cart/add` | POST | `{ "product_id": 4, "quantity": 2 }` | `{ "cart_id": 25, "product": "California Roll", "quantity": 2, "subtotal": 9000 }` |
| Obtener carrito actual | `/api/cart` | GET | - | `{ "id": 25, "user_id": 1, "items": [ { "product_id": 4, "name": "California Roll", "price": 4500, "quantity": 1, "total": 4500 } ], "subtotal": 4500, "shipping": 3500, "total": 8000 }` |
| Actualizar cantidad de un producto | `/api/cart/item/{item_id}` | PUT | `{ "quantity": 3 }` | `{ "id": 5, "product_id": 4, "quantity": 3, "subtotal": 13500 }` |
| Eliminar producto del carrito | `/api/cart/item/{item_id}` | DELETE | - | `204 No Content` |
| Vaciar carrito completo | `/api/cart/clear` | DELETE | - | `{ "message": "Carrito vacío" }` |
| Cambiar método de pago (antes de pagar) | `/api/cart/payment-method` | PUT | `{ "method": "transferencia" }` | `{ "message": "Método de pago actualizado", "method": "transferencia" }` |

## Pedidos y Pagos

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Procesar pago (checkout) | `/api/cart/checkout` | POST | `{ "payment_method": "card", "card_number": "1111222233334444", "card_name": "Nombre Apellido", "expiration_date": "12/27", "cvv": "123", "shipping_address": "Av. Los Sushis 1234" }` | `{ "order_id": 102, "total_paid": 8000, "status": "success", "payment_reference": "PAY-8A12BC34" }` |
| Ver historial de pedidos | `/api/orders` | GET | - | `[ { "id": 102, "date": "2025-10-19", "total": 8000, "status": "Paid", "items": [ { "product": "California Roll", "quantity": 1 } ] } ]` |
| Obtener detalles de un pedido | `/api/orders/{id}` | GET | - | `{ "id": 102, "total": 8000, "status": "Paid", "payment_method": "card", "created_at": "2025-10-19T20:00:00Z", "items": [ { "name": "California Roll", "price": 4500, "quantity": 1 } ] }` |

## Envíos

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Simular costo de envío | `/api/shipping/calculate` | POST | `{ "postal_code": "8320000", "items": [ { "product_id": 4, "quantity": 1 } ] }` | `{ "shipping_cost": 3500, "estimated_days": 2 }` |
| Verificar Disponibilidad de Delivery | `/api/delivery/status/{address}` | GET | - | `{ "address": "El Pinar 36, San Joaquín", "available": true, "estimated_time": 30 }` |

## Contacto

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Enviar Mensaje de Contacto | `/api/contact` | POST | `{ "nombre": "Nicolás", "apellido": "Muñoz", "email": "ejemplo@gmail.com", "mensaje": "Introduce tu pregunta o mensaje" }` | `{ "message": "Mensaje recibido, gracias por contactarnos.", "status": "sent" }` |

## Administración - Usuarios

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Listar Usuarios (Admin) | `/api/admin/users` | GET | `?role=cajero&search=tomas&page=1` | `[ { "id": 2730748264, "name": "Tomas Cano", "role": "Admin", "email": "tomas@mail.com" } ]` |
| Obtener Detalle de Usuario (Admin) | `/api/admin/users/{id}` | GET | - | `{ "id": 2730748264, "username": "tomasc", "email": "tomas@mail.com", "name": "Tomas Cano", "role": "Admin", "created_at": "2024-01-10T10:00:00Z" }` |
| Crear Nuevo Usuario (Admin) | `/api/admin/users` | POST | `{ "username": "nuevo_user", "email": "new@mail.com", "password": "secure123", "name": "Nuevo Usuario", "role": "delivery" }` | `{ "id": 4, "username": "nuevo_user", "role": "delivery" }` |
| Actualizar Usuario (Admin) (Editar) | `/api/admin/users/{id}` | PUT | `{ "name": "Tomás Cano Modificado", "role": "cajero" }` | `{ "id": 2730748264, "name": "Tomás Cano Modificado", "role": "cajero" }` |
| Eliminar Usuario (Admin) | `/api/admin/users/{id}` | DELETE | - | `204 No Content` |
| Obtener Roles de Usuario Disponibles | `/api/admin/user-roles` | GET | - | `[ "admin", "cajero", "delivery", "cliente" ]` |

## Administración - Productos

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Listar Productos (Admin View) | `/api/admin/products` | GET | - | `[ { "id": 1, "name": "Dragon Roll", "price": 6500, "is_available": true }, ... ]` |
| Crear Producto | `/api/admin/products` | POST | `{ "name": "...", "price": 9999, "description": "...", "is_available": true }` | `{ "id": 25, "name": "Nuevo Roll", "price": 9999 }` |
| Actualizar Producto (Editar) | `/api/admin/products/{id}` | PUT | `{ "price": 7000, "is_available": false }` | `{ "id": 1, "name": "Dragon Roll", "price": 7000, "is_available": false }` |
| Eliminar Producto | `/api/admin/products/{id}` | DELETE | - | `204 No Content` |
| Cambiar Disponibilidad | `/api/admin/products/{id}/availability` | PUT | `{ "is_available": true }` | `{ "id": 1, "is_available": true }` |

## Administración - Pedidos

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Listar Pedidos | `/api/admin/orders` | GET | - | `[ { "id": 1, "status": "preparando", "order_details_url": "/api/admin/orders/1" }, ... ]` |
| Obtener Detalle de Pedido | `/api/admin/orders/{id}` | GET | - | `{ "id": 1, "status": "preparando", "user": "Tomas Cano", "tiems": [...] }` |
| Actualizar Estado de Pedido | `/api/admin/orders/{id}/status` | PUT | `{ "status": "enviado" }` | `{ "id": 1, "status": "enviado" }` |
| Anular Pedido (Control de Error) | `/api/admin/orders/{id}/cancel` | POST | - | `{ "message": "Pedido 1 cancelado." }` |

## Caja/Despacho

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Listar Pedidos (Caja/Despacho) | `/api/admin/orders/pending` | GET | `?status=pending_payment` | `[ { "id": 39571, "content": "1 x Maki Roll, 2 x California Roll", "status": "Pago Pendiente", "total": 21000 } ]` |
| Obtener Detalle de Pedido (Boleta) | `/api/orders/{id}` | GET | - | `{ "id": 39571, "items": [ { "name": "Maki Roll", "qty": 1, "price": 7000 }, ... ], "total": 21000 }` |
| Emitir Boleta (Simular Pago/Confirmación) | `/api/orders/{id}/issue-receipt` | POST | - | `{ "order_id": 39575, "status": "Pago Aceptado", "receipt_number": "B-39575" }` |
| Enviar a Cocina (Cambiar Estado) | `/api/orders/{id}/cook` | PUT | - | `{ "order_id": 39575, "status": "Pedido en Cocina" }` |
| Marcar como Despachado (Módulo Despacho) | `/api/orders/{id}/dispatch` | PUT | - | `{ "order_id": 1452, "status": "Despachado", "delivery_time": "20:45" }` |
| Cancelar Pedido (Módulo Despacho) | `/api/orders/{id}/cancel` | POST | - | `{ "order_id": 1452, "status": "Cancelado" }` |

## Seguimiento de Pedidos

| Acción | Endpoint | Método | Request | Response |
|--------|----------|---------|---------|----------|
| Consultar Estado de Pedido por Código QR | `/api/orders/track/{order_id}` | GET | - | `{ "order_id": 39572, "status": "Pedido en Cocina", "last_update": "2025-10-20T10:15:00Z", "estimated_delivery": "30 mins", "items": [ {"name": "Maki Roll", "qty": 1}, {"name": "California Roll", "qty": 2} ] }` |
