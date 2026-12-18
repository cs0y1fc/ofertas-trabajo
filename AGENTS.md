# Ofertas de trabajo

`ofertas.json` es la única fuente de datos. `index.html` la lee y la muestra, así que para actualizar la web basta con editar el JSON.

## Qué ofertas buscar
- Barcelona y alrededores. Remoto preferible; híbrido y presencial también valen.
- Helpdesk y soporte informático, administración, conserje, recepción, atención al cliente y vendedor en tienda.
- Nada de contable ni contabilidad.
- Desde 1.200 € netos al mes (unos 15.500 € brutos al año en 12 pagas).
- Que no exijan muchos estudios.

## Cómo añadir una oferta
1. Comprueba que no esté: compara `url` y, si cambia, `empresa` y `puesto`.
2. Añade un objeto al final de `ofertas` con el `id` siguiente y los mismos campos.
3. `sueldo_min` y `sueldo_max` son números en euros brutos al año, o `null` si el anuncio no lo dice.
4. `publicada` y `enviada` van en formato AAAA-MM-DD. `estado`: Por enviar, Enviada, Me han llamado, Entrevista, Oferta recibida o Descartada.
5. `enviada` es `null` hasta que se envíe la solicitud.
6. `respuestas` resume, en primera persona, lo que se contestó de verdad en esa solicitud. Si aún no se ha enviado, `null`.
7. Actualiza `actualizado` con la fecha de hoy.

## Qué no hacer
- No inventes datos: si falta algo, usa `null`.
- No añadas nombre, correo, teléfono ni otros datos personales. La web es pública.
- No envíes solicitudes sin permiso.
