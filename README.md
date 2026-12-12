# NumHand

<badge>Proyecto legado</badge>

NumHand es una utilidad de escritorio para enumerar archivos y administrarlos mediante operaciones de renombrado y organización.

## Estado del proyecto

**NumHand ya no es el punto de desarrollo activo.** Sus capacidades principales se migraron a [CrayonShell](https://github.com/mhz698a/fb2k-CrayonShell), donde continúan integradas con foobar2000, la playlist, las propiedades, las operaciones de archivos y las herramientas de organización.

A partir de esta declaración:

- No se planifican nuevas funciones para NumHand.
- Las mejoras y correcciones de las capacidades migradas se realizan en CrayonShell.
- NumHand se conserva como referencia histórica y como utilidad independiente para instalaciones existentes.
- No se recomienda iniciar nuevas integraciones con NumHand.
- Este repositorio no se archiva en esta etapa para conservar su código y documentación históricos.

La última publicación de NumHand deberá identificarse como **Legacy**. Las notas preparadas para esa publicación están en [LEGACY_RELEASE_NOTES.md](./LEGACY_RELEASE_NOTES.md). La publicación de la release y su tag se harán al completar la revisión de esta declaración.

## Uso histórico

NumHand es una aplicación PyQt6 para Windows. Su punto de entrada tradicional es `main.py`, que recibe una ruta de archivo o carpeta y abre el explorador de organización correspondiente.

Para nuevas funciones de organización dentro de foobar2000, utilizar CrayonShell en lugar de añadir nuevas llamadas a NumHand.
