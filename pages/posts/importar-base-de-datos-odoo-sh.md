---
title: ▷ Cómo importar una base de datos en Odoo.sh - Por el navegador o por SSH con rsync
date: 2026/12/23
description: ▷ Guía paso a paso para importar una copia de seguridad en Odoo.sh desde la pestaña Backups - por el navegador (menos de 2 GB) o por SSH con rsync (más de 2 GB), cómo añadir tu clave SSH al perfil y cómo conectarte a la base de datos importada.
tag: odoo, odoo-sh, odoosh, backups, base-de-datos, ssh, rsync
author: Marlon Falcon Hernandez
---
import Image from 'next/image'

# ▷ Cómo importar una base de datos en Odoo.sh

Tarde o temprano toca **subir una base de datos a Odoo.sh**: llevas a la nube un Odoo que tenías en tu propio servidor, restauras una copia de seguridad antigua o quieres probar en una rama de *staging* los datos reales de un cliente. Odoo.sh lo resuelve desde la pestaña **Backups** de cada rama, y te ofrece **dos caminos** según el tamaño del fichero:

- **Por el navegador**, para copias de **menos de 2 GB**.
- **Por SSH con `rsync`**, para copias de **más de 2 GB**.

En este artículo te explico los dos, cómo **añadir tu clave SSH al perfil** de Odoo.sh y cómo **entrar en la base de datos** una vez importada.

## Antes de empezar

- **Ten el fichero en formato `.zip`**. Es el formato que generan el gestor de bases de datos de Odoo (`/web/database/manager`) y el propio Odoo.sh al descargar una copia: incluye el volcado SQL y el *filestore* (los adjuntos).
- **Usa la misma versión de Odoo**. La rama de destino debe tener la versión de la base de datos que vas a importar. Si vienes de una versión anterior, primero tienes que migrarla (te lo cuento en [Migrar una base de datos de Odoo](/posts/migrar-base-de-datos-odoo)).
- **Haz una copia de lo que ya hay**. La importación **sustituye** la base de datos de la rama. Si es producción, pulsa antes **Create Backup**.
- **Revisa los módulos**. Si la base de datos usa módulos personalizados, súbelos antes al repositorio de la rama. Si no, la importación terminará con errores.

## Paso 1: abrir la pestaña Backups e importar

En el panel de tu proyecto, selecciona la rama donde quieres la base de datos (en el ejemplo, la rama de producción **main**), abre la pestaña **BACKUPS** y pulsa el botón **Import Database**, arriba a la derecha.

<Image
  src="/images/posts/importar-bd-odoo-sh/odoo-sh-importar-1.png"
  alt="Pestaña Backups de la rama main en Odoo.sh con el botón Import Database señalado"
  width={1850}
  height={755}
  className="next-image"
/>

Se abre la ventana **Upload your Database** con las dos opciones:

1. **Through your browser** (más fácil para volcados de menos de 2 GB).
2. **Through SSH** (para volcados de más de 2 GB).

## Opción A: importar por el navegador (menos de 2 GB)

Es la opción más rápida si el fichero es pequeño:

1. Marca **Through your browser**.
2. Pulsa **Browse…** y elige tu fichero `.zip` en el campo **Dump file (.zip)**.
3. Pulsa **Import**.

Asegúrate de tener **una conexión a Internet estable**: si la subida se corta a mitad, tendrás que empezar de nuevo. No cierres la pestaña hasta que termine.

<Image
  src="/images/posts/importar-bd-odoo-sh/odoo-sh-importar-2.png"
  alt="Ventana Upload your Database de Odoo.sh con la opción Through your browser y el botón Browse"
  width={1018}
  height={567}
  className="next-image"
/>

## Opción B: importar por SSH (más de 2 GB)

Cuando la copia pasa de 2 GB, el navegador no es fiable. En ese caso, el fichero se sube por SSH con `rsync` al contenedor de la rama, y después se lanza la importación desde la misma ventana. Para eso, Odoo.sh tiene que reconocer tu ordenador: necesitas **una clave SSH en tu perfil**.

### 1. Genera una clave SSH en tu ordenador

Abre una terminal y ejecuta este comando, cambiando el correo por el tuyo (el correo es solo una etiqueta para reconocer la clave):

```bash
ssh-keygen -t ed25519 -C "tu_correo@ejemplo.com"
```

Cuando te pregunte dónde guardar la clave (*Enter a file in which to save the key*), pulsa **Enter** para aceptar la ruta por defecto. Se crearán dos ficheros en `~/.ssh/`:

- `id_ed25519`: la clave **privada**. No la compartas nunca.
- `id_ed25519.pub`: la clave **pública**. Es la que se sube a Odoo.sh.

Para ver la clave pública y copiarla:

```bash
cat ~/.ssh/id_ed25519.pub
```

Si ya tienes una clave, no hace falta crear otra. En Windows puedes hacer lo mismo desde PowerShell (lo explico en [SSH en Windows](/posts/windows-ssh)).

### 2. Añade la clave pública a tu perfil de Odoo.sh

En Odoo.sh, abre tu perfil (**Change My Profile**) y busca la sección **SSH Keys**. Pega la clave pública en **Add a key manually** y pulsa **Add**. Odoo.sh solo admite claves **ssh-rsa** y **ssh-ed25519**. Si tus claves ya están en GitHub, también puedes traerlas con **Import from Github**.

<Image
  src="/images/posts/importar-bd-odoo-sh/odoo-sh-importar-3.png"
  alt="Ventana Change My Profile de Odoo.sh con la sección SSH Keys y el campo Add a key manually"
  width={1137}
  height={941}
  className="next-image"
/>

### 3. Sube el fichero con rsync

Vuelve a **Backups › Import Database** y marca **Through SSH**. La ventana te muestra el comando exacto para tu rama, con el identificador del *build* y el dominio ya rellenos. Tiene esta forma:

```bash
rsync -P --inplace <fichero_dump.zip> <build_id>@<dominio>:/home/odoo/odoosh_import_dump.zip
```

- `-P` muestra el progreso y permite **reanudar** la subida si se corta.
- `--inplace` escribe directamente sobre el fichero de destino, sin crear una copia temporal (importante cuando el espacio es justo).

Copia el comando desde la ventana, sustituye `<zip_dump_file>` por la ruta de tu fichero y ejecútalo en tu terminal. Si el *build* no tiene espacio suficiente, puedes ampliarlo en los **Settings** del proyecto.

<Image
  src="/images/posts/importar-bd-odoo-sh/odoo-sh-importar-4.png"
  alt="Ventana Upload your Database de Odoo.sh con la opción Through SSH y el comando rsync"
  width={964}
  height={443}
  className="next-image"
/>

### 4. Lanza la importación

**Cuando `rsync` haya terminado**, pulsa **Import**. Odoo.sh tomará el fichero `/home/odoo/odoosh_import_dump.zip` y restaurará la base de datos en la rama.

## Paso 2: conectarte a la base de datos importada

Al terminar, en la pestaña **HISTORY** de la rama aparece una entrada **DATABASE IMPORT** con el nombre del fichero. Si el *build* sale bien (**Test: Success**), pulsa **CONNECT** para entrar en tu Odoo con los datos importados.

<Image
  src="/images/posts/importar-bd-odoo-sh/odoo-sh-importar-5.png"
  alt="Pestaña History de Odoo.sh con la entrada Database Import y el botón Connect"
  width={1609}
  height={201}
  className="next-image"
/>

Si la importación falla, revisa la pestaña **LOGS** de la rama. Los errores más habituales son una versión de Odoo distinta o un módulo que falta en el repositorio. Para revisar el servidor desde la terminal, te pueden servir los [comandos para trabajar con Odoo.sh](/posts/odoosh-comandos).

## ¿Navegador o SSH?

| | Por el navegador | Por SSH (`rsync`) |
|---|---|---|
| Tamaño del fichero | Menos de 2 GB | Más de 2 GB |
| Preparación | Ninguna | Clave SSH en el perfil |
| Si se corta la conexión | Vuelves a empezar | `rsync -P` reanuda la subida |
| Último paso | Botón **Import** | Botón **Import** al terminar `rsync` |

## Preguntas frecuentes

**¿Puedo importar en una rama de staging o desarrollo?**
Sí. La pestaña **Backups** está en cada rama. Es la mejor forma de probar una base de datos antes de llevarla a producción.

**¿Se borra la base de datos que ya había en la rama?**
Sí, la importación la sustituye. Por eso conviene pulsar **Create Backup** antes de importar en producción.

**¿Por qué me pide una clave SSH si ya tengo acceso a Odoo.sh?**
Porque `rsync` se conecta directamente al contenedor de la rama por SSH, y ese acceso solo se permite con las claves públicas que tienes en tu perfil.

**¿Qué hago si la copia está en otro formato, como un `.dump` o un `.sql`?**
Odoo.sh espera un `.zip` con el volcado y el *filestore*, como el que genera el gestor de bases de datos de Odoo. Si solo tienes el volcado de PostgreSQL, restáuralo primero en un Odoo local y descárgalo desde el gestor como `.zip`.

¿Necesitas llevar tu Odoo a Odoo.sh o migrar tu base de datos de versión? [Contáctame](/contacto) y lo vemos juntos.

*Capturas de pantalla: [Cybrosys](https://www.cybrosys.com/blog/how-to-import-database-in-odoo-sh).*
