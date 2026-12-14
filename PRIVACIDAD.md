# Política de privacidad de Modo Examen

**Última actualización:** 14 de diciembre de 2026 · **Versión:** 0.1.1

Modo Examen es una extensión de Chrome y una aplicación de escritorio para que el profesorado supervise, dentro de su propia aula, pruebas de Blackboard que ha preparado en «modo examen». Esta política explica qué datos trata, para qué y dónde van. **El desarrollador no recibe ningún dato de la extensión del alumnado.**

## 1. Quién es quién

- **Desarrollador:** José Manuel Ruiz González. Contacto: **josema.rulez@gmail.com**.
- **Responsable de los datos de la prueba:** el centro educativo y el profesor que organiza el examen. Son quienes deciden usar Modo Examen, activan sus opciones e informan al alumnado. El desarrollador no tiene acceso a esos datos.

## 2. Cómo funciona, en una frase

La extensión del alumno y la aplicación del profesor hablan **solo por la red local del aula** (direcciones privadas, p. ej. 10.x.x.x o 192.168.x.x). No hay ningún servidor intermedio, ni del desarrollador ni de terceros, y la extensión no incluye analítica, publicidad ni rastreadores.

## 3. Qué datos trata la extensión del alumnado

Solo se activa en una pestaña del campus (`campus.ilerna.com` o `campus.ilerna.es`) y solo durante una prueba que el profesor ha marcado como «modo examen». Fuera de ahí no hace nada.

| Dato | Para qué |
|---|---|
| Nombre, usuario de Blackboard, identificadores del curso y de la prueba (los lee de Blackboard con la sesión del propio alumno) | Saber quién es cada alumno en el panel del profesor |
| Incidencias con su hora: salidas de pantalla completa, cambios de ventana o pestaña, texto pegado (**solo su longitud**), texto que aparece de golpe sin pegarse (**solo el número de caracteres**), pestañas o ventanas nuevas, dominio de webs bloqueadas o de IA, extensiones instaladas o reactivadas, segundo monitor, desconexiones | Informe de incidencias para el profesor |
| Capturas de imagen **solo de la pestaña del examen**, en momentos concretos (al pegar texto, al volver tras salir un rato o a petición del profesor) y únicamente si el profesor lo tiene activado | Contrastar una incidencia |
| Comprobaciones de la sala de espera: versión de la extensión, latencia de red, segundo monitor, si se puede usar pantalla completa, nombre de extensiones que no se pueden desactivar, si está permitido el modo incógnito | Que el profesor revise los equipos antes de empezar |
| Texto copiado dentro del examen (solo si el profesor permite «pegar solo lo copiado dentro del examen») | Poder pegarlo después. **Se guarda solo en el equipo del alumno, no se envía al profesor** y se borra al terminar |

**Lo que Modo Examen no hace:** no registra las pulsaciones de teclas ni lo que se escribe; no usa la cámara ni el micrófono; no graba el escritorio ni otras aplicaciones; no mira el historial fuera de la prueba; no envía nada fuera de la red del aula. Al empezar el examen vacía el portapapeles para que no se pueda pegar nada traído de antes.

Antes de empezar, la extensión muestra al alumno un aviso que resume lo anterior.

## 4. Adónde van los datos

- **Equipo del alumno:** estado de la prueba y cola de incidencias, en el almacenamiento local de la extensión. Se borra al terminar el examen.
- **Equipo del profesor:** la aplicación Modo Examen recibe los datos por la red del aula, los muestra en su panel y, al terminar, guarda el informe (PDF y datos) en una carpeta del propio ordenador del profesor, que lo conserva según las normas de su centro.
- La extensión solo acepta conectarse a direcciones privadas del aula; rechaza direcciones públicas de Internet.

## 5. Aplicación del profesor y licencia

La aplicación del profesor se identifica una sola vez con la cuenta de Cuaderno Docente. Para ello contacta con `api.alborcroft.es` y envía: nombre, correo, centro (opcional), un identificador aleatorio de la instalación, un resumen (hash) de un secreto local, la versión y el producto. **Nunca** se envían datos de exámenes, del alumnado ni de Blackboard, y el servidor no recibe ninguna señal durante el examen. Estos datos se usan solo para gestionar la licencia.

Además, la extensión del profesor lee de Blackboard, con la sesión del propio profesor y en su navegador, la nota de la prueba para mostrarla en su aplicación local. No se envía a ningún otro sitio.

## 6. Permisos de la extensión y para qué se usan

- **Acceso a `campus.ilerna.com` o `campus.ilerna.es`:** identificar al usuario, leer la descripción y el título de la prueba y detectar cuándo se envía.
- **tabs, webNavigation:** detectar pestañas y ventanas nuevas o navegación a webs no permitidas.
- **declarativeNetRequest:** bloquear las webs no permitidas durante el examen.
- **management:** desactivar otras extensiones al empezar y detectar si se instalan o reactivan.
- **storage:** guardar el estado de la prueba en el propio equipo.
- **alarms:** mantener viva la conexión con el equipo del profesor.
- **clipboardWrite:** vaciar el portapapeles al empezar y copiar el código de la prueba.

## 7. Uso de los datos

Los datos se usan únicamente para la supervisión de la prueba y para el informe del profesor. No se venden, no se ceden a terceros, no se usan para publicidad ni para decidir solvencia o crédito, y no se transfieren para ningún otro fin. El uso de la información recibida cumple la política de datos de usuario de Chrome Web Store, incluidos sus requisitos de uso limitado.

## 8. Derechos y alumnado menor de edad

El tratamiento de los datos del alumnado corresponde al centro y al profesor, a quienes se deben dirigir las solicitudes de acceso, rectificación, supresión u otras que prevé la normativa de protección de datos. Corresponde al centro informar al alumnado y, si es menor de edad, a sus familias o tutores. Para los datos de la licencia del profesorado se puede escribir al contacto indicado arriba.

## 9. Cambios

Si esta política cambia, se publicará aquí con una nueva fecha de actualización.

## 10. Contacto

José Manuel Ruiz González · **josema.rulez@gmail.com**

---

## Summary in English

Modo Examen lets a teacher supervise Blackboard exams in the classroom. The student extension runs only on `campus.ilerna.com` or `campus.ilerna.es`, only during a teacher-enabled exam, and sends data **only to the teacher's computer over the local network** (private IP addresses). It records exam incidents (fullscreen exits, window/tab switches, length of pasted text, new tabs, blocked websites, extensions), optional screenshots of the exam tab only, and readiness checks. It does **not** log keystrokes, does not use the camera or microphone, does not record the desktop, and has no analytics or ads. Data is never sold or shared with third parties and the developer receives none of it. The teacher's desktop app contacts `api.alborcroft.es` only to check a license (name, email, school, random installation ID, version); no exam or student data is sent.
