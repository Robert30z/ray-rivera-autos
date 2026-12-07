# Cómo mantener el inventario de Ray

El inventario vive en `inventario.json`. No hace falta editar `index.html` para añadir o retirar carros.

## Antes de añadir un carro

Pídele a Ray estos datos, sin completar nada por cuenta propia:

- estado: `nuevo` o `usado`
- marca y modelo
- año
- millaje, si es usado; si no se conoce, se deja `""`
- color
- precio como texto; si no se conoce, se deja `""` y la página dirá “Pregúntame el precio”
- notas internas breves
- fecha de entrada en formato `AAAA-MM-DD`
- confirmación de que todavía no está vendido

Pídele fotos propias del carro: exterior frontal en tres cuartos, exterior trasero, laterales e interiores identificados. No mezcles interiores con un carro hasta que Ray confirme a cuál pertenecen. Cada JPG debe pesar menos de 200 KB y guardarse dentro de `fotos-inventario/`.

## Añadir un carro

1. Copia las fotos optimizadas a `fotos-inventario/` con nombres únicos y claros.
2. Abre `inventario.json` y copia un objeto existente, incluida la coma entre objetos.
3. Cambia todos sus datos. `id` debe ser único, por ejemplo `marca-modelo-color-AAAAMMDD`.
4. En `fotos`, escribe las rutas relativas, por ejemplo `"fotos-inventario/carro-frente.jpg"`.
5. Usa `vendido: false` mientras siga activo.
6. Sirve la carpeta por HTTP y revisa la página. `fetch` no funciona correctamente desde `file://`.

## Marcar un carro vendido

Cambia solamente:

```json
"vendido": true
```

La página dejará de mostrarlo. También se ocultan automáticamente los carros cuya `fecha_entrada` tenga más de 45 días. Para reactivar uno, confirma primero que siga disponible, actualiza `fecha_entrada` y deja `vendido` en `false`.

## Estado vacío

Si no queda ningún carro vigente, la página muestra “Escríbeme y te digo qué hay hoy” con un botón de WhatsApp. Ese mismo mensaje queda visible si JavaScript está apagado o falla la lectura del JSON.
