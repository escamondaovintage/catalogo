# Catálogo Escamondao Vintage

Web: https://escamondaovintage.github.io/catalogo

## Cómo actualizar el catálogo

Todo se hace desde la web de GitHub, sin programas.

### Añadir o cambiar fotos
1. Entra en la carpeta `fotos` → **Add file → Upload files**.
2. Sube la foto (JPG o PNG). Usa nombres sin tildes ni espacios, por ejemplo `pierre-balmain-1.jpg`.
3. Pulsa **Commit changes**.

### Añadir, editar o quitar corbatas
1. Abre `corbatas.json` → pulsa el lápiz ✏️.
2. Cada corbata es un bloque entre `{ }`. Para añadir una, copia un bloque entero, pégalo después del último (separado por una coma) y cambia sus datos:

```json
{
  "id": "c2",
  "marca": "Valentino",
  "nombre": "Medallones Rojos",
  "tejido": "Seda estampada",
  "desc": "Descripción de la corbata.",
  "ancho": "8",
  "largo": "147",
  "precio": "60",
  "estado": "disponible",
  "nueva": true,
  "fotos": ["fotos/medallones-rojos-1.jpg", "fotos/medallones-rojos-2.jpg"]
}
```

- `id`: un código distinto para cada corbata (c1, c2, c3…).
- `precio`: solo el número; vacío (`""`) muestra «Precio a consultar».
- `estado`: `disponible`, `reservada` o `vendida`.
- `nueva`: `true` la muestra la primera del catálogo.
- `fotos`: la primera es la foto de la página a sangre; las siguientes, las de «Ver producto».
- Para quitar una corbata, borra su bloque entero (y la coma que lo separa).

3. Pulsa **Commit changes**. En uno o dos minutos se ve el cambio en la web.

### Número de WhatsApp
En `corbatas.json`, dentro de `"ajustes"`, escribe el número con prefijo en `"whatsapp"` (por ejemplo `"+34600000000"`). Si lo dejas vacío, «La quiero» abre un mensaje directo de Instagram.

Si algo deja de verse, lo más probable es una coma o unas comillas que faltan en `corbatas.json`.
