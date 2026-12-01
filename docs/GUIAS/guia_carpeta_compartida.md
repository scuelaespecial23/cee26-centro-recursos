# Guía de acceso y uso de la carpeta compartida

Última actualización: 2026-12-01

Para docentes, secretaría, directivos, MAE, TAE y demás personal autorizado de la Escuela de Educación Especial 23.

## ¿Para qué sirve?

La carpeta compartida permite consultar y guardar documentos institucionales, materiales pedagógicos y registros seleccionados de actividades en el servidor de la escuela.

## Antes de empezar

- Conectate a la red de la institución y pedí al referente TIC tu usuario, contraseña y los permisos que necesitás.
- El usuario suele ser nombre y apellido en minúsculas, separados por guion bajo, por ejemplo `guillermo_neculqueo`. Confirmá tu usuario: puede ser distinto del de Ubuntu o Windows.
- El servidor es `srv-ee23` y el recurso habitual es `compartido`. Si el nombre no funciona, la IP local documentada es `192.168.0.102`; confirmala con TIC si cambió.
- No compartas la contraseña ni la incluyas en capturas o consultas. Si necesitás asistencia, contactá al referente TIC por mensaje privado o a `guillermoneculqueo@gmail.com`.
- Para instalar programas o configurar el montaje permanente necesitás permisos de administración de Ubuntu. Si la computadora es compartida, pedí asistencia a TIC: el montaje descrito usa una sola cuenta del servidor para todo el equipo y no separa los accesos de cada usuario local.

## Acceso rápido desde Ubuntu

1. Abrí **Archivos** y entrá en **Otras ubicaciones**.
2. En la dirección del servidor escribí `smb://srv-ee23/compartido` y seleccioná **Conectar**.
3. Si no encuentra el servidor, probá `smb://192.168.0.102/compartido`.
4. Ingresá el usuario, contraseña y dominio indicados por TIC.

Esta opción permite acceder desde el administrador de archivos. Si necesitás que la carpeta funcione como una ruta local para tus aplicaciones, seguí el procedimiento de montaje automático.

## Ubuntu: montaje automático como carpeta local

El siguiente procedimiento se configura una vez por computadora. La carpeta se conectará al acceder a ella, siempre que la red y el servidor estén disponibles. Usá el recurso `compartido` salvo que TIC indique otro.

### 1. Instalar el soporte

Abrí una terminal:

```bash
sudo apt update
sudo apt install cifs-utils
```

La contraseña que pide `sudo` es la de tu usuario de Ubuntu; no se ven caracteres al escribirla.

### 2. Guardar y proteger las credenciales

Si `/root/.smbcredentials` ya existe, consultá a TIC antes de editarlo: podría usarse para otra conexión.

```bash
sudo nano /root/.smbcredentials
```

Escribí tus datos reales. Confirmá el dominio con TIC; `srv-ee23` es un ejemplo que puede corresponder a una cuenta local del servidor:

```ini
username=tu_nombre_apellido
password=tu_contraseña
domain=srv-ee23
```

Guardá con **Ctrl+O**, **Enter** y salí con **Ctrl+X**. Protegé el archivo:

```bash
sudo chown root:root /root/.smbcredentials
sudo chmod 600 /root/.smbcredentials
```

El archivo guarda la contraseña en texto legible para root. No lo compartas ni muestres su contenido. Si cambia la contraseña, actualizala también en este archivo con ayuda de TIC.

### 3. Crear la carpeta y probar

```bash
sudo mkdir -p /mnt/compartido-srv23
```

```bash
sudo mount -t cifs //srv-ee23/compartido /mnt/compartido-srv23 \
  -o credentials=/root/.smbcredentials,uid=$(id -u),gid=$(id -g),iocharset=utf8
```

```bash
ls -la /mnt/compartido-srv23
```

Si el nombre del servidor no se resuelve, probá `//192.168.0.102/compartido` en su lugar. Si el montaje falla, no sigas: consultá a TIC con el mensaje de error, sin enviar credenciales.

### 4. Configurar el montaje automático

Anotá los números que devuelven estos comandos, ejecutados con el usuario de Ubuntu que trabajará con la carpeta:

```bash
id -u
id -g
```

Abrí la configuración:

```bash
sudo nano /etc/fstab
```

Agregá al final **una sola línea**, sin modificar las demás. Reemplazá `TU_UID` y `TU_GID` por los números anotados:

```fstab
//srv-ee23/compartido /mnt/compartido-srv23 cifs credentials=/root/.smbcredentials,uid=TU_UID,gid=TU_GID,iocharset=utf8,_netdev,nofail,x-systemd.automount 0 0
```

Si utilizaste la IP o un recurso distinto en la prueba, usá esa misma dirección en la línea. Guardá con **Ctrl+O**, **Enter** y salí con **Ctrl+X**.

`x-systemd.automount` conecta al acceder, `_netdev` indica que depende de la red y `nofail` evita que la ausencia del servidor impida el inicio. Los valores UID y GID no cambian los permisos que otorga el servidor.

### 5. Activar y comprobar

Desmontá la conexión de prueba, recargá la configuración y activá el automontaje:

```bash
sudo umount /mnt/compartido-srv23
sudo systemctl daemon-reload
sudo systemctl start 'mnt-compartido\x2dsrv23.automount'
```

El nombre de la unidad corresponde específicamente a `/mnt/compartido-srv23`. Abrí la carpeta para activar la conexión:

```bash
ls /mnt/compartido-srv23
findmnt /mnt/compartido-srv23
```

Después de reiniciar, abrí la carpeta nuevamente para comprobarlo. En **Archivos**, podés agregar `/mnt/compartido-srv23` a **Marcadores** para tenerla a mano. La conexión requiere que el servidor esté disponible; no es una copia sin conexión.

## Windows

1. Abrí el **Explorador de archivos** y escribí `\\srv-ee23\compartido` en la barra de direcciones.
2. Si no encuentra el servidor, probá `\\192.168.0.102\compartido`.
3. Ingresá tu usuario y contraseña cuando los solicite. Si pide dominio, consultá a TIC.

Para tenerla como unidad, en el Explorador buscá **Este equipo → Conectar a unidad de red**, elegí una letra libre e ingresá la ruta. Marcá **Conectar de nuevo al iniciar sesión** y, si corresponde, **Conectar con otras credenciales**. Los nombres de las opciones pueden variar según la versión de Windows.

Windows ya incluye soporte SMB. Si toma una contraseña anterior o da un error de credenciales, consultá a TIC antes de borrar credenciales o conexiones existentes.

## Carpetas y uso responsable

Según tu perfil y permisos, podés encontrar `00-publico`, `01-docentes`, `02-secretaria`, `03-direccion`, `04-equipo-tecnico` y `99-archivo`. La última está reservada a personal autorizado. Ver una carpeta no implica permiso para acceder o modificar su contenido; consultá a TIC si necesitás otro acceso.

- Guardá materiales institucionales pertinentes y respetá la organización indicada para tu área. En `01-docentes`, cada docente puede organizar su material en una carpeta con su nombre, si tiene permiso.
- Usá `00-publico` para recursos de interés común, como modelos, planillas y materiales didácticos.
- No borres ni modifiques archivos ajenos sin acuerdo. Evitá duplicados, archivos personales y copias masivas del celular.
- Seleccioná las fotos y videos que realmente tengan valor institucional; evitá material repetido o borroso y respetá las normas de privacidad y autorizaciones.
- Una carpeta con tu nombre no es necesariamente privada: consultá a TIC por sus permisos. El acceso remoto no está habilitado de forma general; solicitá autorización y configuración asistida si lo necesitás.

## Ayuda y referencias

- [Video Windows actualizado](https://youtu.be/l5bieCmHfjA)
- [Video Linux / Ubuntu](https://youtu.be/YHuS4O7o2Io)
- [Video Windows sobre acceso SMB](https://youtu.be/_uidaaKAnvQ)
- [Documentación técnica del servidor](../INFRAESTRUCTURA/servidor_archivos_eee23.md)
- [Política de uso de carpeta compartida — borrador](../NORMATIVA/politica_uso_carpeta_compartida_borrador.md)
