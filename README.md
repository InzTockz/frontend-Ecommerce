# Frontend E-commerce · Tienda en línea con Angular

Frontend en **Angular** de una tienda en línea de productos de tecnología. Tiene dos partes:

- una **vitrina pública**, donde el cliente ve los productos y su detalle;
- un **panel de administración**, para gestionar productos (con imagen) y categorías.

Consume la API REST de [backend-Ecommerce](https://github.com/InzTockz/backend-Ecommerce), hecha con Spring Boot y arquitectura hexagonal.

## Funcionalidades

**Tienda (cliente)**
- Catálogo de productos con imagen, nombre y precio.
- Detalle de producto con selector de cantidad.

**Administración**
- **Productos**: listar, crear, editar y eliminar. Formulario con selección de categoría y subida de imagen (`multipart/form-data`).
- **Categorías**: listar, crear, editar y eliminar.
- Confirmación antes de eliminar (SweetAlert2) y notificaciones al guardar (ngx-toastr).

## Tecnologías

- **Angular 16** (módulos `NgModule`, Router, Forms con `ngModel`, `HttpClient`)
- **TypeScript 5.1**
- **Bootstrap 5**
- **SweetAlert2** y **ngx-toastr**

## Cómo se conecta con el backend

```mermaid
flowchart LR
    subgraph Angular [Frontend · localhost:4200]
        C[Componentes] --> S[Servicios<br/>ProductService<br/>CategoryService]
    end
    S -- HTTP / JSON y multipart --> API[backend-Ecommerce<br/>localhost:8085]
    API --> DB[(PostgreSQL)]
    API -. sirve .-> IMG["/images/..."]
    C -. muestra .-> IMG
```

Los componentes no llaman a la API directamente: lo hacen a través de servicios inyectables, uno por recurso. Las imágenes de los productos las guarda y las sirve el backend.

## Rutas

| Ruta | Pantalla |
|---|---|
| `/` | Catálogo de productos |
| `/cart/detailproduct/:id` | Detalle de un producto |
| `/admin/product` | Lista de productos |
| `/admin/product/addproduct` | Crear producto |
| `/admin/product/update/:id` | Editar producto |
| `/admin/category` | Lista de categorías |
| `/admin/category/addcategory` | Crear categoría |
| `/admin/category/update/:id` | Editar categoría |

Crear y editar usan el mismo componente: si la ruta trae un `id`, el formulario se carga con los datos del registro.

## Estructura del proyecto

```
src/app/
├── common/         # Modelos: Product, Category, ItemCart
├── services/       # ProductService, CategoryService, CartService
├── components/
│   ├── home/               # Catálogo
│   ├── cart/detail-product # Detalle de producto
│   ├── product-list/       # Admin: lista de productos
│   ├── product-add/        # Admin: crear y editar producto
│   ├── category/           # Admin: lista, crear y editar categoría
│   └── header-admin/       # Menú del panel
└── app.module.ts   # Declaración de componentes y rutas
```

## Requisitos

- Node.js 16 o 18 (requisito de Angular 16)
- El backend [backend-Ecommerce](https://github.com/InzTockz/backend-Ecommerce) corriendo en `http://localhost:8085`

## Cómo levantarlo

```bash
npm install
npm start
```

La aplicación queda en `http://localhost:4200`. El backend ya permite peticiones desde ese origen (CORS).

- Tienda: `http://localhost:4200/`
- Administración: `http://localhost:4200/admin/product`

Para generar la versión de producción:

```bash
npm run build
```

## Pendientes y mejoras

- **Carrito de compras**: existe `CartService` con el cálculo del total, pero el botón "Añadir al carrito" aún no lo usa, y falta la pantalla del carrito y el registro de la orden (el backend ya tiene el endpoint).
- **Inicio de sesión y protección del panel**: hoy cualquiera puede entrar a `/admin`. Falta login y un *guard* de rutas.
- **Pantallas de usuarios y órdenes** en el panel (el menú ya tiene los enlaces).
- **URL de la API en `environment.ts`**, en lugar de estar escrita en cada servicio.
- **Manejo de errores HTTP**: mostrar un aviso cuando la API falla. Hoy los mensajes de éxito al eliminar se muestran antes de que el servidor responda.
- Reemplazar los enlaces que quedaron de la plantilla HTML original (`carrito.html`, `login.html`) por rutas de Angular, y mostrar el nombre real del producto en la pantalla de detalle.
- Pruebas unitarias de los servicios y componentes. La prueba por defecto de `AppComponent` busca un texto que ya no existe y falla.

## Autor

**Fredy Hurtado** · [GitHub @InzTockz](https://github.com/InzTockz)
