# agro-sensores

> **En pausa desde diciembre de 2026.** Este repositorio no recibe trabajo nuevo en 2027 ni en 2028. Lo hecho se conserva tal cual y no se compra equipo. Se reevalúa el 3 de diciembre de 2028 y vuelve solo si se cumplen las cinco condiciones a la vez:
>
> 1. Un cliente privado lo pide.
> 2. El cliente paga el equipo comercial, los desplazamientos, el mantenimiento y el soporte. El nodo artesanal no se vende.
> 3. Es compatible con el empleo del autor.
> 4. Hay capacidad propia para responder por la calidad de la medición: calibración y validación en campo.
> 5. La rentabilidad por hora es comparable con la de los demás servicios.
>
> El trabajo activo de datos y seguridad está en [ciber-lab](https://github.com/Jugaos/ciber-lab).
>
> *On hold since December 2026: no new work in 2027 or 2028. Active work is in ciber-lab.*

Low-cost sensor nodes and data notebooks for digital agriculture: build, calibrate, secure, and explain. On hold (see above), in Spanish, with English summaries.

Nodos de sensores de bajo costo y cuadernos de datos para agricultura digital. Cada pieza cuenta tres cosas: el problema del productor, el dato y la decisión.

## Qué hay aquí
- `nodos/`: código y guía de montaje de cada nodo (ESP32).
- `cuadernos/`: cuadernos que leen, limpian y grafican los datos.
- `datos/`: solo datos propios o públicos. Los datos crudos no se suben.
- `docs/`: guías publicadas.

## Reglas
- Sin claves, contraseñas ni datos de clientes. Nunca.
- Cada cuaderno corre completo con «Reiniciar y ejecutar todo».
- Solo baja tensión: USB o baterías.
## Control de secretos
Antes de cada commit, un programa revisa que no entren claves, contraseñas, nombres de red, direcciones IP públicas ni datos de clientes. Si encuentra algo, detiene el commit y dice en qué archivo y en qué línea está.

- Se activa una vez por cada copia del repositorio: `git config core.hooksPath .githooks`
- El programa es `.githooks/revisar_secretos.py`. GitHub, por su parte, rechaza el push si detecta tokens de servicios conocidos.
- Los nombres de clientes, fincas y redes propias van en `~/.terminos_privados.txt`, fuera del repositorio.

Autor: Juan Gabriel Osorio Rueda. Proyecto personal, independiente de cualquier institución.
