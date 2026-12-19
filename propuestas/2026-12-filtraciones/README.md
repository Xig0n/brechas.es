# Propuesta editorial: once incidentes antiguos o sin ficha

**Revisión:** 19 de diciembre de 2026. **Estado:** propuesta para revisión humana, no publicada en el registro.

[Registro público](https://brechas.es/datos/registro.json) · [Criterios editoriales](https://github.com/midudev/brechas.es/blob/main/src/pages/criterios.astro) · [Propuesta del issue #26](https://github.com/midudev/brechas.es/pull/27).

## Resultado

11 candidatos revisados: 6 fichas con fuente suficiente, 4 reivindicaciones sin confirmar (con revisión propuesta) y 1 caso límite. El índice público consultado contiene 441 incidentes de 391 entidades y no incluye ninguna de estas once.

Las migraciones D1 son privadas según [DEVELOPMENT.md](../../DEVELOPMENT.md). El JSON adjunto sigue el formato de la propuesta del issue #26, con las columnas añadidas después (`expuestos`, `incidente`, `deteccion`, `aviso`, `origen` y `proveedor_anonimo`). Son propuestas de fichas, no un registro operativo. No se deben importar automáticamente; preparar las filas en una nueva migración local cuando se aprueben. No se cambia el código ni se aplica D1.

## Decisiones editoriales

- Los candidatos salen de cruzar el índice público del registro con nombres de archivo de filtraciones que circulan. Un nombre de archivo es una pista, no una prueba: las fichas se apoyan solo en las fuentes públicas enlazadas y no trasladan ningún dato de esos archivos.

- Seis fichas tienen fuente suficiente: comunicado o aviso de la entidad (Freepik, HTCMania, Jobandtalent), prensa con verificación de un tercero (MobiFriends) o ficha verificada de Have I Been Pwned sin comunicado (Pampling y Exvagos, como IDC Games en la propuesta del issue #26).

- Cuatro fichas (RFEF, Bambuy, Foro del Guardia Civil y Wegow) solo las ha publicado la prensa. Los criterios admiten estos casos con la etiqueta de alcance por confirmar si la ficha indica que falta la confirmación oficial: las cuatro lo dicen en el título y en los hechos. Aun así, la prensa recoge aquí lo que afirma un actor, no un ataque comprobado: decidir si basta o se aplazan.

- En esas cuatro, el riesgo Alto es provisional y se apoya en lo que describe el medio (DNI o hashes de contraseña), no en datos verificados. Puede bajarse a Medio si se prefiere no apoyarse en esa descripción. Por el mismo motivo `expuestos` va vacío: la entidad no lo ha aclarado y no se supone.

- ONU Turismo es un caso límite y se recomienda valorar su descarte: organismo internacional, foro antiguo con altas de spam y sin personas afectadas en España acreditadas.

- Las fechas son las de la comunicación o publicación citada. En Pampling y Exvagos es la del alta en Have I Been Pwned. `incidente` y `deteccion` solo se rellenan con días exactos que da una fuente; en HTCMania, Pampling y Exvagos el día del incidente es el que publica Have I Been Pwned.

- Las cifras son cuentas o correos de todos los países, no personas ni residentes en España. Los identificadores y sectores son propuestas. Falta el correo de protección de datos de cada entidad (`privacidad`). No consta ninguna sanción.

- Los iconos de las once entidades están en `public/logos/`. Salen de la web de cada entidad, de su app oficial en Google Play (HTCMania y MobiFriends) o de Internet Archive (Foro del Guardia Civil, logo de 2010). El de Freepik es el que sirve hoy freepik.com y el de Exvagos, su favicon de 32 px ampliado.

- Instantánea pública del 19-12-2026: 441 incidentes y 391 entidades. Ninguna de las once entidades figura en el índice y no hay colisión de empresa + fecha.

## Índice de fichas

| Entidad | Fecha | Riesgo estimado | Alcance por confirmar | Valoración |
|---|---|---|---|---|
| Freepik | 2020-08-21 | Alto | No | Fuente suficiente |
| HTCMania | 2020-03-01 | Alto | No | Fuente suficiente |
| Jobandtalent | 2018-07-12 | Alto | No | Fuente suficiente |
| MobiFriends | 2020-05-09 | Alto | No | Fuente suficiente |
| Pampling | 2023-08-31 | Alto | No | Fuente suficiente |
| Exvagos | 2024-03-28 | Alto | No | Fuente suficiente |
| Real Federación Española de Fútbol | 2026-07-16 | Alto (provisional) | Sí | Sin confirmar |
| Bambuy | 2026-06-06 | Alto (provisional) | Sí | Sin confirmar |
| Foro del Guardia Civil | 2026-02-25 | Alto (provisional) | Sí | Sin confirmar |
| Wegow | 2025-09-10 | Alto (provisional) | Sí | Sin confirmar |
| ONU Turismo | 2016-02-25 | Alto | No | Caso límite |

## Fichas propuestas

### Freepik - 2020-08-21

**Extracción de correos y hashes de contraseñas de Freepik y Flaticon**

Freepik confirmó que un atacante extrajo el correo de 8,3 millones de usuarios y el hash de la contraseña de 3,77 millones a través de una inyección SQL en Flaticon.

- **Resumen breve:** Correo y hash de contraseña
- **Datos:** Correo electrónico de 8,3 millones de usuarios y, en 3,77 millones de ellos, el hash de la contraseña (bcrypt en 3,55 millones y MD5 con sal en 229.000).
- **Hechos:** Freepik Company, con sede en Málaga, comunicó el 21 de agosto de 2020 que un atacante había extraído datos de sus 8,3 millones de usuarios más antiguos. Aprovechó una inyección SQL en Flaticon. De ellos, 4,5 millones solo entraban con Google, Facebook o Twitter y no tenían contraseña guardada. Las cifras son mundiales: no hay desglose de España.
- **Respuesta:** Avisó a los usuarios afectados y a las autoridades, anuló las contraseñas guardadas con MD5, pasó todos los hashes a bcrypt, amplió el trabajo con consultores de seguridad externos y revisó sus medidas.
- **Consejo:** Si tenías cuenta en Freepik o Flaticon antes de agosto de 2020, cambia la contraseña y todas las que reutilizaste. Desconfía de correos que te pidan iniciar sesión desde un enlace.
- **Riesgo:** Alto. **Revisar:** No requiere etiqueta de alcance por confirmar.
- **Datos expuestos:** contrasena, contacto. **Incidente:** sin día exacto. **Detección:** sin día exacto.
- **Entidad propuesta:** `freepik` · Tecnología.
- **Valoración:** Fuente suficiente.
- **Control editorial:** El comunicado original devolvió 403 a la descarga automática: abrirlo en un navegador y, si sigue publicado, enlazarlo en lugar de la copia archivada. No convertir los 8,3 millones en personas ni atribuirlos a España. Have I Been Pwned no tiene ficha de este incidente.
- **Fuentes:** [Comunicado de Freepik (copia de Internet Archive)](https://web.archive.org/web/20200824172905/https://www.freepik.com/blog/statement-on-security-incident-at-freepik-company/) · [Silicon Republic: 8,3 millones de usuarios de Freepik expuestos](https://www.siliconrepublic.com/enterprise/freepik-stock-photo-data-breach)

### HTCMania - 2020-03-01

**Filtración de la base de datos de usuarios del foro HTCMania**

HTCMania reconoció la filtración de datos de su base de usuarios, INCIBE avisó a los afectados y Have I Been Pwned incorporó cerca de 1,5 millones de cuentas con hashes de contraseña.

- **Resumen breve:** Correo, usuario y hash de contraseña
- **Datos:** Correo electrónico, nombre de usuario, dirección IP, fecha de nacimiento y contraseñas en hash MD5 con sal, incluido el historial de contraseñas (categorías según Have I Been Pwned).
- **Hechos:** El administrador del foro comunicó el 1 de marzo de 2020 un posible acceso no autorizado a la base de usuarios. Había aparecido información suya en un portal de descargas. Atribuyó el acceso a los servidores de su proveedor y no al software del foro. Have I Been Pwned fecha la extracción el 4 de enero de 2020 y cuenta 1.488.089 cuentas. No hay desglose por países.
- **Respuesta:** Recomendó cambiar la contraseña, informó a la Guardia Civil y trasladó el caso a su proveedor. No envió correos individuales porque durante años el registro no exigió un correo real. INCIBE publicó un aviso para los usuarios el 5 de marzo de 2020.
- **Consejo:** Si tenías cuenta en HTCMania antes de 2020, cambia la contraseña y todas las que reutilizaste. Usa una distinta en cada servicio.
- **Riesgo:** Alto. **Revisar:** No requiere etiqueta de alcance por confirmar.
- **Datos expuestos:** contrasena, contacto. **Incidente:** 2020-01-04. **Detección:** sin día exacto. **Proveedor:** sin nombrar.
- **Entidad propuesta:** `htcmania` · Tecnología.
- **Valoración:** Fuente suficiente.
- **Control editorial:** El aviso del foro decía que las contraseñas no estaban comprometidas por estar cifradas; Have I Been Pwned confirma que los hashes MD5 con sal formaban parte de los datos, así que se tratan como expuestos. El hilo original está tras un bloqueo antibots y se enlaza la copia del 26 de marzo de 2020. La cifra son cuentas, no personas.
- **Fuentes:** [Aviso de HTCMania en su foro (copia de Internet Archive)](https://web.archive.org/web/20200326161605/https://www.htcmania.com/showthread.php?t=1540312) · [INCIBE: actualiza tus contraseñas de acceso al foro HTCMania](https://www.incibe.es/index.php/ciudadania/avisos/actualiza-tus-contrasenas-de-acceso-al-foro-htcmania) · [Genbeta: HTCMania fue hackeada en enero](https://www.genbeta.com/seguridad/htcmania-fue-hackeada-enero-exponiendo-casi-1-5-millones-cuentas-asi-puedes-ver-tus-datos-estan-comprometidos) · [Have I Been Pwned: HTCMania](https://haveibeenpwned.com/Breach/HTCMania)

### Jobandtalent - 2018-07-12

**Acceso no autorizado a un servidor de Jobandtalent con datos de usuarios**

Jobandtalent comunicó a sus usuarios y a la AEPD un acceso no autorizado a su servidor. Have I Been Pwned incorporó después unos 11 millones de cuentas con nombres, correos, IP y hashes de contraseña.

- **Resumen breve:** Correo, nombre y hash de contraseña
- **Datos:** Nombre y apellidos, correo electrónico, dirección IP y contraseña cifrada (hash SHA-1 con sal, según Have I Been Pwned).
- **Hechos:** Jobandtalent avisó por correo a sus usuarios de que el 5 de julio de 2018 detectó el acceso de un tercero a su servidor; Genbeta lo publicó el 12 de julio. Have I Been Pwned sitúa la extracción hacia febrero de 2018, cuenta unos 11 millones de cuentas y señala que los datos se pusieron a la venta un año después. La plataforma operaba en varios países y no hay cifra de España.
- **Respuesta:** Cortó el acceso, restableció las contraseñas de los usuarios y comunicó el incidente a la AEPD. Dijo no tener indicios de que otra información sensible se hubiera visto afectada.
- **Consejo:** Si tenías cuenta en 2018 o antes, cambia la contraseña y todas las que reutilizaste. Desconfía de ofertas de empleo por correo que pidan datos o pagos.
- **Riesgo:** Alto. **Revisar:** No requiere etiqueta de alcance por confirmar.
- **Datos expuestos:** contrasena, contacto. **Incidente:** sin día exacto. **Detección:** 2018-07-05.
- **Entidad propuesta:** `jobandtalent` · Servicios.
- **Valoración:** Fuente suficiente.
- **Control editorial:** La fecha es la de la publicación de Genbeta, que reproduce el correo de la empresa; no se ha localizado un comunicado en su web. La empresa y Have I Been Pwned difieren en la fecha del acceso (julio frente a febrero de 2018): podrían ser el mismo incidente detectado tarde, no darlo por hecho. Los 11 millones son cuentas de todos los países. Comprobar la etiqueta de facturación antes de cargar.
- **Fuentes:** [Genbeta: datos de usuarios de Jobandtalent comprometidos](https://www.genbeta.com/seguridad/millones-datos-usuarios-web-empleo-espanola-jobandtalent-han-sido-comprometidos) · [INCIBE-CERT: fuga de información en Jobandtalent (inglés)](https://www.incibe.es/en/incibe-cert/publications/cybersecurity-highlights/information-leak-jobandtalent) · [Have I Been Pwned: Jobandtalent](https://haveibeenpwned.com/Breach/JobAndTalent)

### MobiFriends - 2020-05-09

**Filtración de datos de usuarios de la aplicación de citas MobiFriends**

Los datos de unos 3,7 millones de usuarios de MobiFriends, con teléfonos y hashes MD5 de contraseñas, se vendieron y después se difundieron gratis en foros. No consta comunicado de la empresa.

- **Resumen breve:** Correo, móvil y hash de contraseña
- **Datos:** Correo electrónico, nombre de usuario, teléfono móvil, fecha de nacimiento, género, actividad en la web y la aplicación y contraseñas en hash MD5. Las fuentes excluyen mensajes privados e imágenes.
- **Hechos:** Security Affairs publicó el 9 de mayo de 2020 que los datos de 3.688.060 usuarios de MobiFriends, servicio de citas de Barcelona, estaban disponibles en un foro. Los localizó la firma Risk Based Security. Se ofrecieron a la venta el 12 de enero de 2020 y se difundieron sin restricciones el 12 de abril. Have I Been Pwned cuenta 3,5 millones de correos únicos. No hay cifra de España.
- **Respuesta:** No se ha localizado un comunicado público de MobiFriends. Según Security Affairs, la empresa no había informado del incidente.
- **Consejo:** Cambia la contraseña y las que reutilizaste: un hash MD5 se descifra con facilidad. Desconfía de mensajes que mencionen tu perfil o intenten extorsionarte por haber usado el servicio.
- **Riesgo:** Alto. **Revisar:** No requiere etiqueta de alcance por confirmar.
- **Datos expuestos:** contrasena, contacto. **Incidente:** sin día exacto. **Detección:** sin día exacto.
- **Entidad propuesta:** `mobifriends` · Tecnología.
- **Valoración:** Fuente suficiente.
- **Control editorial:** Have I Been Pwned marca esta brecha como sensible por ser un servicio de citas: no añadir más detalle que el de las fuentes. Las fechas del incidente difieren (enero de 2019 según el vendedor, 6 de enero de 2020 en Have I Been Pwned). No se abrió el informe original de Risk Based Security; se cita a través de Security Affairs.
- **Fuentes:** [Security Affairs: datos de 3,68 millones de usuarios de MobiFriends (inglés)](https://securityaffairs.com/102970/data-breach/mobifriends-data-breach.html) · [Have I Been Pwned: MobiFriends](https://haveibeenpwned.com/Breach/MobiFriends)

### Pampling - 2023-08-31

**Exposición de cuentas de clientes de Pampling con hashes de contraseñas**

Have I Been Pwned incorporó unos 383.000 correos de clientes de Pampling con nombres y hashes MD5 sin sal. No se ha encontrado comunicado de la empresa.

- **Resumen breve:** Correo, nombre y hash de contraseña
- **Datos:** Correo electrónico, nombre, nombre de usuario y contraseña en hash MD5 sin sal.
- **Hechos:** Have I Been Pwned incorporó el 31 de agosto de 2023 una brecha de la tienda de camisetas Pampling con 383.468 correos únicos de clientes. La sitúa en enero de 2020 y señala que los datos se compartieron después en un foro. No existe desglose de clientes en España.
- **Respuesta:** No se ha localizado respuesta pública de Pampling ni confirmación de medidas aplicadas.
- **Consejo:** Si tenías cuenta en Pampling antes de 2020, cambia la contraseña y todas las que reutilizaste: el MD5 sin sal se descifra con facilidad.
- **Riesgo:** Alto. **Revisar:** No requiere etiqueta de alcance por confirmar.
- **Datos expuestos:** contrasena, contacto. **Incidente:** 2020-01-04. **Detección:** sin día exacto.
- **Entidad propuesta:** `pampling` · Comercio.
- **Valoración:** Fuente suficiente.
- **Control editorial:** Evidencia independiente de datos, no confirmación de la empresa: mismo criterio que IDC Games en la propuesta del issue #26. La fecha es la del alta en Have I Been Pwned. No se han encontrado prensa ni comunicado.
- **Fuentes:** [Have I Been Pwned: Pampling](https://haveibeenpwned.com/Breach/Pampling)

### Exvagos - 2024-03-28

**Exposición de cuentas del sitio de descargas Exvagos**

Have I Been Pwned incorporó unos 2,1 millones de cuentas de Exvagos con IP, fecha de nacimiento y hashes MD5. No se ha encontrado comunicado del sitio.

- **Resumen breve:** Correo, usuario y hash de contraseña
- **Datos:** Correo electrónico, nombre de usuario, dirección IP, fecha de nacimiento y contraseña en hash MD5.
- **Hechos:** Have I Been Pwned incorporó el 28 de marzo de 2024 una brecha del sitio de descargas directas Exvagos con 2.121.789 correos únicos. La sitúa en julio de 2022 y señala que circuló después dentro de una recopilación mayor. El sitio está en español y tiene usuarios de varios países: no hay cifra de España.
- **Respuesta:** No se ha localizado respuesta pública de los responsables del sitio.
- **Consejo:** Si tenías cuenta en Exvagos, cambia la contraseña y todas las que reutilizaste. Activa el doble factor donde puedas.
- **Riesgo:** Alto. **Revisar:** No requiere etiqueta de alcance por confirmar.
- **Datos expuestos:** contrasena, contacto. **Incidente:** 2022-07-21. **Detección:** sin día exacto.
- **Entidad propuesta:** `exvagos` · Ocio.
- **Valoración:** Fuente suficiente.
- **Control editorial:** Evidencia independiente de datos, sin prensa ni comunicado. Antes de cargar, confirmar que el caso entra en el alcance del registro: es un sitio en español sin titular identificado y no consta cuántos usuarios son de España.
- **Fuentes:** [Have I Been Pwned: Exvagos](https://haveibeenpwned.com/Breach/Exvagos)

### Real Federación Española de Fútbol - 2026-07-16

**Supuesto acceso a archivos de la Academia de Entrenadores de la RFEF**

Un medio especializado recogió la afirmación de un actor de haber descargado archivos, entre ellos escaneos de DNI, de la plataforma de la Academia de Entrenadores de la RFEF. No hay confirmación.

- **Resumen breve:** Posibles DNI escaneados y facturas
- **Datos:** Sin confirmar. Según el autor de la publicación: escaneos de DNI por ambas caras, fotografías de perfil, facturas, documentos administrativos y material de cursos. La muestra se vincularía con al menos 16 usuarios.
- **Hechos:** Escudo Digital publicó el 16 de julio de 2026 que alguien afirmaba haber accedido a la plataforma de la Academia Nacional de Entrenadores de la RFEF. El autor, con el alias «misere», lo atribuyó a una mala configuración de Firebase en academia.rfef.es y dijo haber extraído 504 archivos y enumerado 113.681 identificadores de usuario. La RFEF no lo ha confirmado.
- **Respuesta:** No consta respuesta pública de la RFEF.
- **Consejo:** Si has enviado tu DNI a la Academia de Entrenadores, vigila contrataciones o altas que no reconozcas y desconfía de mensajes sobre cursos o pagos que no esperabas.
- **Riesgo:** Alto (provisional). **Revisar:** 2026-12-26.
- **Datos expuestos:** sin rellenar,  no hay confirmación. **Incidente:** sin día exacto. **Detección:** sin día exacto.
- **Entidad propuesta:** `rfef` · Deporte.
- **Valoración:** Sin confirmar.
- **Control editorial:** Reivindicación recogida por un medio, sin confirmación de la RFEF ni verificación independiente. Los 113.681 identificadores son cuentas enumeradas, no personas con datos expuestos: no usarlos como cifra de afectados. Es un incidente distinto del ciberataque a la web de la RFEF de junio de 2021, del que informó Vozpópuli y que podría ser otra ficha (no revisado aquí). Las federaciones deportivas no llevan etiqueta de sector público.
- **Fuentes:** [Escudo Digital: supuesta filtración de datos de la Academia de la RFEF](https://www.escudodigital.com/ciberseguridad/rfef-escuela-entrenadores-brecha-datos.html)

### Bambuy - 2026-06-06

**Publicación sin confirmar de una base de datos de clientes de Bambuy**

Un medio especializado recogió la publicación gratuita de una base de datos atribuida a Bambuy con datos de contacto y NIF o DNI de clientes. La tienda no lo ha confirmado.

- **Resumen breve:** Posibles DNI, dirección y teléfono
- **Datos:** Sin confirmar. Según el autor de la publicación: nombre y apellidos, empresa, dirección postal, teléfonos fijo y móvil, NIF o DNI, país y región y fechas de alta de la cuenta.
- **Hechos:** Escudo Digital publicó el 6 de junio de 2026 que alguien había difundido gratis en un foro una base de datos SQL que atribuye a la tienda online Bambuy. El autor usa el alias «Bambi». Bambuy, tienda española de electrónica, no lo ha confirmado y no se conoce el número de clientes.
- **Respuesta:** No consta respuesta pública de Bambuy. El medio le pidió su versión y no había publicado respuesta.
- **Consejo:** Si has comprado en Bambuy, desconfía de llamadas y mensajes que citen tu dirección o tus pedidos, y no facilites datos ni pagos desde enlaces recibidos.
- **Riesgo:** Alto (provisional). **Revisar:** 2026-12-26.
- **Datos expuestos:** sin rellenar,  no hay confirmación. **Incidente:** sin día exacto. **Detección:** sin día exacto.
- **Entidad propuesta:** `bambuy` · Comercio.
- **Valoración:** Sin confirmar.
- **Control editorial:** Reivindicación recogida por un medio, sin confirmación de la tienda ni verificación independiente. No se ha consultado el foro ni la base de datos.
- **Fuentes:** [Escudo Digital: filtrados los datos de clientes de una tienda online de tecnología](https://www.escudodigital.com/ciberseguridad/tienda-online-tecnologia-brecha-datos.html)

### Foro del Guardia Civil - 2026-02-25

**Supuesta extracción de la base de usuarios de forodelguardiacivil.com**

Un medio especializado recogió la afirmación de un actor de haber extraído la tabla de usuarios de un foro no oficial sobre la Guardia Civil, con correos y hashes de contraseña. No hay confirmación.

- **Resumen breve:** Posibles correos y hashes de contraseña
- **Datos:** Sin confirmar. Según la muestra que describe el medio: nombre de usuario, correo electrónico, fecha de registro, rango en el foro, datos de actividad y contraseña en hash con sal, probablemente MD5.
- **Hechos:** Escudo Digital publicó el 25 de febrero de 2026 que alguien afirmaba haber extraído más de 233.000 registros de usuarios de forodelguardiacivil.com. El autor, con el alias «Intel Shadow», lo anunció el día anterior en un foro de filtraciones. Es un foro independiente sobre oposiciones y vida profesional, sin relación oficial con la Guardia Civil. Sus responsables no lo han confirmado.
- **Respuesta:** No consta respuesta pública de los responsables del foro.
- **Consejo:** Si tienes cuenta en el foro, cambia la contraseña y todas las que reutilizaste, y desconfía de correos que mencionen tu usuario o tu oposición.
- **Riesgo:** Alto (provisional). **Revisar:** 2026-12-26.
- **Datos expuestos:** sin rellenar,  no hay confirmación. **Incidente:** sin día exacto. **Detección:** sin día exacto.
- **Entidad propuesta:** `forodelguardiacivil` · Servicios.
- **Valoración:** Sin confirmar.
- **Control editorial:** No confundir con la entidad `guardiacivil` del registro: es un foro privado, y el nombre de la ficha debe dejarlo claro. El titular del medio escribe «foroguardiacivil.com» y el texto «forodelguardiacivil.com»; se usa el segundo. Reivindicación sin confirmación del foro ni verificación independiente. Los 233.000 registros son cuentas históricas, no personas.
- **Fuentes:** [Escudo Digital: un ataque al foro podría haber filtrado datos de 233.000 usuarios](https://www.escudodigital.com/ciberseguridad/foro-guardia-civil-datos-filtrados.html)

### Wegow - 2025-09-10

**Supuesta filtración de datos de compradores de entradas de Wegow**

Una web especializada recogió la publicación de una base de datos atribuida a Wegow con nombres, correos, DNI y detalles de entradas de 45.600 usuarios. La empresa no lo ha confirmado.

- **Resumen breve:** Posibles DNI y datos de entradas
- **Datos:** Sin confirmar. Según la publicación: nombre y apellidos, correo electrónico, DNI, referencia y fecha de compra, detalles de la entrada (precio, código QR, asiento y código de acceso), ciudad y región y método de pago.
- **Hechos:** Daily Dark Web publicó el 10 de septiembre de 2025 que un actor había difundido en un foro una base de datos que atribuye a Wegow, con datos de 45.600 usuarios. Wegow es una plataforma española de entradas de conciertos. La publicación situaba el incidente en ese mismo mes. Wegow no lo ha confirmado.
- **Respuesta:** No consta respuesta pública de Wegow.
- **Consejo:** Si compraste entradas en Wegow, desconfía de mensajes sobre reembolsos, cambios de fecha o pagos pendientes y comprueba cualquier aviso en la web oficial.
- **Riesgo:** Alto (provisional). **Revisar:** 2026-12-26.
- **Datos expuestos:** sin rellenar,  no hay confirmación. **Incidente:** sin día exacto. **Detección:** sin día exacto.
- **Entidad propuesta:** `wegow` · Ocio.
- **Valoración:** Sin confirmar.
- **Control editorial:** Es el caso con menos respaldo: una sola web especializada que recoge una publicación en un foro, sin prensa generalista ni comunicado. «Método de pago» no equivale a datos de tarjeta: no subir a riesgo muy alto sin constancia. No se ha consultado el foro.
- **Fuentes:** [Daily Dark Web: supuesta filtración de datos de 45.600 usuarios de Wegow (inglés)](https://dailydarkweb.net/spanish-concert-platform-wegow-allegedly-breached-data-of-45600-users-leaked-online/)

### ONU Turismo - 2016-02-25

**Volcado de la base de datos de un foro de la Organización Mundial del Turismo**

Un grupo publicó más de 1.300 registros de un foro web de la Organización Mundial del Turismo, con correos y hashes MD5. La propia fuente indica que la base era antigua y contenía mucho spam.

- **Resumen breve:** Usuario, correo y hash de contraseña
- **Datos:** Nombre de usuario, correo electrónico y contraseña en hash MD5 de más de 1.300 registros de un foro.
- **Hechos:** IBTimes UK publicó el 25 de febrero de 2016 que el grupo TeamPoison había alterado un foro web de la Organización Mundial del Turismo y volcado su base de datos. Es la agencia de la ONU con sede en Madrid que hoy se llama ONU Turismo. El medio vio el volcado y señaló que la base parecía antigua y llena de altas de spam. El acceso se atribuyó a una inyección SQL.
- **Respuesta:** No se ha localizado respuesta pública de la organización.
- **Consejo:** Si te registraste en los foros de la OMT antes de 2016, cambia esa contraseña en cualquier servicio donde la reutilizaras.
- **Riesgo:** Alto. **Revisar:** No requiere etiqueta de alcance por confirmar.
- **Datos expuestos:** contrasena, contacto. **Incidente:** sin día exacto. **Detección:** sin día exacto.
- **Entidad propuesta:** `onuturismo` · Turismo.
- **Valoración:** Caso límite.
- **Control editorial:** Se recomienda valorar su descarte: es un organismo internacional y no una administración española, el foro era antiguo, buena parte de los registros eran altas de spam según la propia fuente y no consta ninguna persona afectada en España. Una sola fuente periodística. No lleva etiqueta de sector público.
- **Fuentes:** [IBTimes UK: la web de turismo de la ONU, atacada por TeamPoison (inglés)](https://www.ibtimes.co.uk/un-tourism-website-breached-defaced-by-teampoison-hacking-collective-1545903)
