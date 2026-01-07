# Mapa de páginas, flujos y rutas SEO

## 1) Mapa de páginas principales

**Navegación principal**
- Home (`/`)
- Categorías (hub) (`/categorias`)
- PLP listado de productos (`/categoria/:slug`)
- PDP producto (`/producto/:slug`)
- Carrito (`/carrito`)
- Checkout (`/checkout`)
- Confirmación (`/confirmacion`)
- Cuenta (login/registro) (`/cuenta`)
- Mi cuenta (panel) (`/mi-cuenta`)
- Blog/Guías (`/blog`)
- FAQ (`/faq`)
- Políticas (`/politicas`)
- Garantía/Devoluciones (`/garantia-devoluciones`)
- Contacto (`/contacto`)

**Contenido de soporte**
- Página de categoría de nivel 2 (opcional) (`/categoria/:slug/:subslug`)
- Resultado de búsqueda (`/buscar`)

**Mi cuenta**
- Resumen (`/mi-cuenta`)
- Historial de pedidos (`/mi-cuenta/pedidos`)
- Direcciones (`/mi-cuenta/direcciones`)
- Puntos (`/mi-cuenta/puntos`)
- Programa de puntos (detalle) (`/mi-cuenta/programa-de-puntos`)

## 2) Flujo “Guest checkout”

**Objetivo:** comprar sin crear cuenta y ofrecer la creación post-compra para asignar puntos.

1. **Carrito** (`/carrito`)
   - Revisión de items, cantidades, descuentos, costos de envío estimados.
   - CTA: “Ir a pagar”.

2. **Checkout 1 paso** (`/checkout`)
   - Datos de envío, facturación y contacto en un solo formulario.
   - Opciones de envío + resumen de orden.
   - CTA: “Continuar al pago”.

3. **Pago** (`/checkout/pago`)
   - Selección de método de pago.
   - Resumen final y aceptación de términos.
   - CTA: “Pagar ahora”.

4. **Confirmación** (`/confirmacion`)
   - Número de orden, resumen, y tracking.
   - Mensaje: “Crea tu cuenta para asignar puntos a esta compra”.
   - CTA: “Crear cuenta y asignar puntos”.

5. **Crear cuenta post-compra** (`/cuenta/registro?post_compra=1&orden=:orderId`)
   - Validación por email para vincular la orden.
   - Al completar, se acreditan puntos y se muestra confirmación.

## 3) Flujo “Con cuenta”

1. **Login** (`/cuenta`)
   - Acceso con email + contraseña, social login opcional.
   - CTA: “Entrar”.

2. **Checkout 1 paso** (`/checkout`)
   - Datos prellenados (dirección, contacto).
   - Selección de envío + resumen de orden.
   - CTA: “Continuar al pago”.

3. **Pago** (`/checkout/pago`)
   - Métodos de pago + resumen.
   - CTA: “Pagar ahora”.

4. **Confirmación** (`/confirmacion`)
   - Mensaje: “Puntos acreditados en tu cuenta”.
   - CTA: “Ver mis puntos” → `/mi-cuenta/puntos`.

## 4) Programa de puntos (pantallas en “Mi cuenta”)

**Sección principal** (`/mi-cuenta/puntos`)
- Balance actual de puntos.
- Valor estimado en moneda.
- CTA: “Canjear puntos”.

**Detalle del programa** (`/mi-cuenta/programa-de-puntos`)
- Cómo ganar puntos (compras, referidos, reseñas).
- Niveles/tiers (si aplica) y beneficios.
- Vigencia/expiración.
- Historial de movimientos (ganados/canjeados).

## 5) Rutas y URLs SEO-friendly

**Categorías**
- `/categoria/sabanas`
- `/categoria/almohadas`

**Subcategorías (opcional)**
- `/categoria/sabanas/algodon`

**Productos**
- `/producto/sabana-egipcia-500h`
- `/producto/almohada-memory-foam`

**Blog/Guías**
- `/blog/como-elegir-sabanas`
- `/blog/guia-de-almohadas`

**Políticas y soporte**
- `/politicas/privacidad`
- `/politicas/terminos`
- `/garantia-devoluciones`
- `/faq`
- `/contacto`
