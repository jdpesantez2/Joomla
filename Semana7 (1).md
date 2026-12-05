# Guía del Panel de Administración de Joomla 5.4.10

En esta guía recorro, parte por parte, la pantalla de inicio (*Home Dashboard*) del administrador de Joomla. Para cada sección explico qué es, para qué sirve y pongo un ejemplo sencillo de uso, tomando como base mi propia instalación (el sitio `Mi_web2`).

---

## 1. Barra superior

![Barra superior de Joomla](imagenes/01-encabezado.png)

Es la franja oscura que siempre está arriba, sin importar en qué sección estés. De izquierda a derecha encontramos:

- **Logo de Joomla y "Home Dashboard":** si te perdiste entre menús, al hacer clic aquí vuelves al inicio del panel.
- **Versión (5.4.10):** el número pequeño que aparece junto al icono indica qué versión de Joomla tengo instalada. Es útil cuando hay que buscar ayuda o comprobar si una extensión es compatible.
- **Take a Tour:** un botón desplegable con recorridos guiados. Sirve para quien está empezando, porque va señalando en pantalla qué hace cada cosa.
- **Post Installation Messages:** la campana con el número **2** avisa que hay mensajes pendientes después de instalar o actualizar (recomendaciones de configuración, por ejemplo).
- **Mi_web2:** abre la parte pública del sitio en otra pestaña, para ver cómo lo ve un visitante.
- **User Menu:** el menú de mi cuenta. Desde aquí puedo editar mi perfil, cambiar la contraseña o cerrar sesión.

> **Ejemplo:** acabo de publicar una página y quiero comprobar que se ve bien. Pulso en `Mi_web2` y el sitio se abre en una pestaña nueva sin perder mi sesión de administrador.

---

## 2. Menú lateral

![Menú lateral de Joomla](imagenes/02-menu-lateral.png)

La columna de la izquierda es el mapa de todo el panel. Las flechas (`>`) indican que esa opción tiene submenús, y el icono de cuadrícula abre un mini panel propio de esa sección.

| Opción | Para qué la uso |
|---|---|
| **Toggle Menu** | Encoger o ampliar la barra para ganar espacio en pantalla. |
| **Home Dashboard** | Volver a la pantalla principal. |
| **Content** | Artículos, categorías, campos personalizados y archivos multimedia. |
| **Menus** | Armar los menús de navegación que verá el visitante. |
| **Components** | Herramientas extra como banners, contactos, etiquetas o búsqueda inteligente. |
| **Users** | Cuentas de usuario, grupos, permisos, privacidad y registro de actividad. |
| **System** | Configuración global, mantenimiento, plantillas, idiomas y extensiones. |
| **Help** | Documentación y recursos de ayuda oficial. |

> **Ejemplo:** para escribir una entrada nueva entro a **Content → Articles**; para añadir un enlace al menú de la web voy a **Menus**.

---

## 3. Avisos importantes al entrar

![Avisos del panel](imagenes/03-avisos.png)

Justo debajo de la barra superior pueden aparecer mensajes de colores. En mi caso hay dos:

1. **Aviso naranja de soporte:** informa que Joomla 5 ya está en *modo solo seguridad* y que el soporte termina el **12 de octubre de 2027**. En otras palabras: todavía funciona y recibe parches de seguridad, pero conviene ir planeando el salto a Joomla 6. Trae el botón *Snooze* para que el aviso deje de molestar a todos los usuarios por un tiempo.
2. **Aviso azul de estadísticas:** Joomla pide permiso para enviar datos anónimos sobre el entorno donde está instalado (versión de PHP, base de datos, etc.) y así mejorar el software. Puedo responder **No** o **Yes, I'll help Joomla!**, y cambiarlo después desde *Plugins → System - Joomla! Statistics*.

> **Ejemplo:** como es un sitio de práctica, no necesito compartir datos, así que pulso **No**. El aviso naranja lo dejo visible como recordatorio de la fecha límite.

---

## 4. Módulo "Site" (accesos rápidos del sitio)

![Módulo Site](imagenes/04-modulo-site.png)

Son atajos grandes a las tareas que más se repiten. Las que muestran un **`+`** permiten crear un elemento nuevo sin pasar por el listado.

- **Users:** ver y administrar los usuarios registrados.
- **Articles:** crear y editar el contenido del sitio.
- **Article Categories:** ordenar los artículos por temas.
- **Media:** subir y organizar imágenes, PDF y otros archivos.
- **Modules:** bloques que se muestran alrededor del contenido (menús, buscador, pie de página…).
- **Plugins:** pequeñas piezas de código que amplían lo que Joomla puede hacer.

> **Ejemplo:** quiero una categoría llamada "Noticias". Pulso el `+` de *Article Categories*, escribo el nombre y guardo; sin buscar en ningún menú.

---

## 5. Módulo "System" (mantenimiento)

![Módulo System](imagenes/05-modulo-system.png)

Reúne las herramientas técnicas del día a día:

- **Global Checkin:** libera elementos que se quedaron "bloqueados" porque alguien los abrió para editarlos y cerró el navegador sin guardar.
- **Cache:** borra los archivos temporales para que el sitio muestre los cambios más recientes.
- **Global Configuration:** los ajustes generales: nombre del sitio, si está en línea o en mantenimiento, URLs amigables, correo, base de datos y permisos globales.

> **Ejemplo:** cambié el logo pero en la web sigo viendo el anterior. Entro a **Cache**, borro la caché y recargo la página.

---

## 6. Módulo "Notifications" (salud del sistema)

![Módulo Notifications](imagenes/06-notificaciones.png)

Funciona como un semáforo: **verde** significa que todo está bien y **naranja** que hay algo que revisar.

- 🟠 **Automated Updates unavailable:** las actualizaciones automáticas no están disponibles en mi entorno, así que tendría que actualizar de forma manual.
- 🟢 **Joomla is up to date:** el núcleo está en su última versión.
- 🟢 **Extensions are up to date:** las extensiones instaladas están al día.
- 🟢 **Overrides are up to date:** las personalizaciones de plantillas no tienen conflictos con la versión actual.
- 🟢 **No urgent privacy requests:** nadie ha pedido con urgencia ver o borrar sus datos personales.

> **Ejemplo:** si mañana la tarjeta de extensiones se pone naranja, sé que debo entrar a actualizar antes de que aparezca un problema de seguridad.

---

## 7. Módulo "Sample Data" (datos de ejemplo)

![Módulo Sample Data](imagenes/07-sample-data.png)

Permite llenar el sitio con contenido de muestra en un solo clic, ideal para practicar o probar diseños.

- **Blog Sample Data:** instala un blog completo con artículos, etiquetas, campos personalizados y un flujo de trabajo.
- **Multilingual Sample Data:** prepara un sitio en varios idiomas. Antes de usarlo se necesitan al menos **2 idiomas** instalados con sus *Content Languages* y no haber instalado otros datos de ejemplo.
- **Manage:** lleva a la gestión de los datos de ejemplo.

> **Ejemplo:** para ver cómo luce una plantilla con contenido real, pulso **Install** en *Blog Sample Data* y en segundos tengo artículos con los que probar.

---

## 8. Módulo "Logged-in Users" (usuarios conectados)

![Módulo Logged-in Users](imagenes/08-usuarios-conectados.png)

Lista quién tiene la sesión abierta ahora mismo, con tres datos: **nombre**, **ubicación** (*Site* si está en la web pública o *Administration* si está en el panel) y **fecha y hora** del último movimiento.

En mi captura aparece el usuario **Jhoa** conectado dos veces: una en el sitio y otra en la administración. Junto a la sesión del sitio hay un botón rojo **Log out** que cierra esa sesión a la fuerza.

> **Ejemplo:** si veo una sesión que no reconozco, pulso **Log out** para sacarla y después cambio la contraseña de esa cuenta.

---

## 9. Módulo "Latest Actions" (últimas acciones)

![Módulo Latest Actions](imagenes/09-ultimas-acciones.png)

Es un pequeño historial de lo que ha pasado en el sitio, con la acción y cuánto hace que ocurrió. Aquí se ve que el usuario **Johanna_Pesantez** inició sesión en la administración (hace menos de un minuto) y en el sitio (hace 6 minutos).

Sirve para auditar la actividad: quién entró, quién editó algo, quién cambió una configuración.

> **Ejemplo:** si un artículo apareció modificado y nadie sabe por qué, reviso este registro para ver qué usuario lo tocó y cuándo.

---

## 10. Módulos "Recently Added Articles" y "Popular Articles"

![Artículos recientes y populares](imagenes/10-articulos.png)

- **Recently Added Articles:** muestra los últimos artículos creados.
- **Popular Articles:** muestra los más leídos por los visitantes.

Ambos dicen *"No Articles have been created yet"* porque mi sitio todavía no tiene contenido. En cuanto publique el primer artículo, aparecerá en estas listas.

> **Ejemplo:** cuando el sitio tenga varias publicaciones, miro *Popular Articles* para saber qué temas interesan más y escribir sobre ellos.

---

## 11. "Privacy Dashboard" y "Add module to the dashboard"

![Privacy Dashboard y botón para añadir módulos](imagenes/11-privacidad.png)

- **Privacy Dashboard:** resume las solicitudes de información que los usuarios hacen sobre sus datos personales (ver, exportar o eliminar). Ahora mismo indica que no se ha enviado ninguna.
- **Add module to the dashboard:** el botón **`+`** permite agregar más módulos al panel de inicio y personalizarlo a mi gusto.

> **Ejemplo:** si quiero tener a la vista otra información que hoy no aparece, pulso el `+`, elijo el módulo y queda fijado en mi pantalla de inicio.

---

## Conclusión

El *Home Dashboard* de Joomla concentra en una sola pantalla lo necesario para administrar un sitio: accesos rápidos para crear contenido, herramientas de mantenimiento, indicadores de salud del sistema y registros de actividad. Conocer qué hace cada bloque ayuda a trabajar con más rapidez y a detectar a tiempo avisos de seguridad o de actualización.
