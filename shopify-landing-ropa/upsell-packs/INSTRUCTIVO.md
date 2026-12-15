# Packs x1 / x2 / x3 con descuento — cómo instalarlo

## Opción A (recomendada, tema Horizon): bloque dentro de la info del producto
1. Shopify → Tienda online → Temas → ⋯ → **Editar código**.
2. Carpeta **blocks** → **Agregar un nuevo bloque** → nombre: `dw-packs`.
3. Borrá lo que trae y pegá todo `dw-packs.liquid`. Guardar.
4. **Personalizar** → abrí la plantilla de producto → en la parte de información del producto,
   **Agregar bloque → Packs con descuento**. Arrastralo arriba de la descripción.
5. En el bloque, en **Producto**, elegí *Conjunto oversize baggy rose*.
   Así solo aparece en ese producto aunque la plantilla la usen otros.

## Opción B: como sección
Carpeta **sections** → nueva sección `dw-packs` → pegá `dw-packs-seccion.liquid`.
Después, en Personalizar, agregá la sección "Packs con descuento" y elegí el producto.
(La sección va debajo o encima de todo el bloque del producto, no dentro.)

## El descuento real (importante)
El bloque muestra el precio del pack, pero **el descuento lo cobra Shopify en el checkout**.
Elegí una forma:

- **Códigos (lo más simple):** Descuentos → Crear → *Monto de descuento en productos* → Código.
  - `PACK2`: 10% en el conjunto, requisito mínimo **2 artículos**.
  - `PACK3`: 15% en el conjunto, requisito mínimo **3 artículos**.
  - Cargá esos códigos en el bloque (campos "Código de descuento"). Se aplican solos al ir a pagar.
- **Automático:** mismo tipo de descuento pero *Automático*, con los mismos mínimos.
  Dejá vacíos los campos de código del bloque.

Si cambiás el % en el bloque, cambiá también el descuento en Shopify para que coincidan.
