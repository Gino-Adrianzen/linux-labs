# RHEL 10 desde cero

**Guía práctica de instalación y acceso remoto por SSH**
Gino Adrianzen
Laboratorio 01 · Instalación y acceso remoto.

> Práctica realizada el 28 de diciembre de 2026: RHEL 10.2 instalado en una VM de VirtualBox sobre Windows, con una conexión SSH exitosa desde una MacBook. Las comprobaciones adicionales de esta guía son recomendaciones para reproducir el laboratorio; no representan resultados que se hayan medido en la grabación.

## 1. Objetivo y arquitectura

Preparar un servidor Linux que sirva de base para los siguientes laboratorios y para la certificación RHCSA (EX200).

```text
MacBook (Terminal / cliente SSH)
              │
       Red local de confianza
              │
Windows (VirtualBox)
 └── VM RHEL 10 · perfil Server · servicio SSH (TCP 22)
```

Al terminar podrás instalar un servidor, identificar su dirección IP, activar SSH y administrarlo desde otro equipo.

## 2. Requisitos

- VirtualBox instalado en un equipo Windows x86_64 con virtualización habilitada.
- ISO oficial de RHEL 10 para x86_64: [descarga de Red Hat](https://developers.redhat.com/products/rhel/download).
- Recursos sugeridos para el laboratorio: 2 vCPU, 4 GiB de memoria y disco virtual dinámico de 40 GiB. Ajustar a la máquina anfitriona.
- Una cuenta de Red Hat y acceso a una suscripción apropiada para instalar actualizaciones y paquetes desde sus repositorios.
- Otro equipo conectado a una red local de confianza; macOS incluye el cliente SSH en Terminal.

**Tip:** crea una VM y un disco nuevos. No reutilices ni formatees el disco de un servidor anterior. Descarga siempre la ISO de una fuente oficial.

## 3. Instalar RHEL 10 desde cero

### Crear la máquina virtual

1. En VirtualBox, selecciona **New** y define el nombre de la VM (por ejemplo, `server1-lab`).
2. Selecciona la ISO y el tipo Linux / Red Hat (64-bit). Omite la instalación desatendida si deseas practicar el instalador manual.
3. Asigna CPU, RAM y un disco virtual nuevo.
4. Puedes usar NAT durante la instalación. Para conectar desde otro equipo de la red local, cambia después a **Bridged Adapter** (adaptador puente), como hicimos en el laboratorio.

### Configurar el instalador

1. Arranca la VM y elige **Install Red Hat Enterprise Linux**.
2. Selecciona idioma, teclado, zona horaria y red. Configura un nombre para el servidor.
3. En **Software Selection**, selecciona **Server**, el perfil sin escritorio gráfico utilizado en este laboratorio.
4. En **Installation Destination**, selecciona solamente el disco virtual nuevo; para esta primera práctica, usa particionado automático.
5. En **User Creation**, crea un usuario local con privilegios administrativos. Utiliza una contraseña fuerte y exclusiva; guárdala en un gestor de contraseñas. No habilites el acceso remoto de root por contraseña.
6. Si registras el sistema mediante **Connect to Red Hat**, utiliza tu cuenta de Red Hat y una suscripción válida. Esa cuenta es distinta del usuario local del servidor.
7. Revisa el resumen, inicia la instalación y espera a que finalice.
8. Reinicia. Si vuelve a aparecer el instalador, retira la ISO de la unidad óptica virtual y verifica el orden de arranque. Inicia sesión con el usuario local.

**Tip RHCSA:** practica también una instalación sin entorno gráfico y acostúmbrate a administrar Linux desde la línea de comandos.

## 4. Comprobaciones iniciales recomendadas (en RHEL)

| Comando | Qué comprueba |
| --- | --- |
| `cat /etc/redhat-release` | Versión de RHEL instalada. |
| `hostnamectl` | Nombre del sistema y detalles del SO. |
| `whoami` | Usuario de la sesión actual. |
| `id` | UID, grupos y pertenencia a wheel si es administrador. |
| `sudo -v` | Valida que el usuario pueda usar sudo. |
| `lsblk` | Discos, particiones y volúmenes visibles. |
| `free -h` | Memoria disponible. |
| `systemctl --failed` | Unidades systemd con fallos. |

Si la suscripción y los repositorios están disponibles, comprueba el estado y actualiza:

```bash
sudo subscription-manager identity
sudo dnf repolist
sudo dnf upgrade --refresh
```

Revisa las transacciones antes de confirmar. No publiques identificadores de registro ni credenciales.

## 5. Configuración y conexión por SSH

### Comando 1 · Activar SSH (desde RHEL)

```bash
sudo systemctl enable --now sshd
```

`enable` configura el inicio automático del servicio y `--now` lo inicia inmediatamente. En este laboratorio se comprobó que el servicio estaba activo.

Para verificarlo tú mismo:

```bash
systemctl is-active sshd
systemctl is-enabled sshd
sudo systemctl status sshd --no-pager
```

Resultado esperado: `active` y `enabled`. Si el servicio no existe, comprueba `rpm -q openssh-server` e instálalo con `sudo dnf install openssh-server` si falta y tienes repositorios operativos.

### Comando 2 · Identificar la dirección del servidor (desde RHEL)

```bash
ip addr
```

Busca la dirección IPv4 (`inet`) de la interfaz de red activa, no la de loopback (`127.0.0.1`). Una variante más compacta:

```bash
ip -br addr
ip route
```

**Tip de virtualización:** NAT suele permitir conexiones del invitado hacia fuera, pero no una conexión entrante directa desde otra computadora de la red. El adaptador puente permite que la VM tenga su propia dirección en la red local. En VirtualBox, elige la interfaz física activa de Windows y marca cable conectado. Si necesitas apagar la VM para cambiar esta opción, hazlo correctamente. Tras arrancar, ejecuta nuevamente `ip addr` para descubrir la nueva dirección.

Usa adaptador puente solo en una red local confiable. No abras el puerto SSH en el router hacia Internet.

### Comando 3 · Conectarse desde la MacBook

Abre Terminal en macOS (Spotlight → Terminal). No necesitas instalar PuTTY.

```bash
ssh usuario@IP_DEL_SERVIDOR
```

Sustituye `usuario` por el usuario local creado durante la instalación y `IP_DEL_SERVIDOR` por su dirección real. El puerto habitual es TCP 22.

En la primera conexión, verifica la huella del servidor antes de aceptar. Para una clave Ed25519, desde la consola local de RHEL puedes consultar:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Compara la huella con la que muestra macOS (y usa el archivo de clave pública correspondiente si aparece otro tipo de clave). Introduce la contraseña del usuario Linux cuando se solicite; no se muestra al escribirla.

Una vez conectado, los cuatro comandos esenciales que aparecen en la grabación comprueban el usuario, el nombre del servidor, la versión de Linux y el tiempo de actividad:

```bash
whoami
hostname
cat /etc/redhat-release
uptime
```

`exit` termina la sesión remota. **Resultado del laboratorio:** la grabación confirmó RHEL 10.2 (Coughlan) mediante `cat /etc/redhat-release`; los cuatro comandos se ejecutaron realmente. Además, se estableció una sesión SSH real desde la MacBook; la dirección del servidor se ocultó en el reel.

## 6. Diagnóstico: si no conecta

| Síntoma | Qué revisar |
| --- | --- |
| Tiempo de espera / No route to host | IP actual, red local, adaptador puente y cortafuegos. |
| Connection refused | Estado de `sshd` y puerto de escucha. |
| Permission denied | Usuario local, método de autenticación y credenciales. |
| Host key changed | Verifica la huella desde la consola del servidor antes de modificar la entrada conocida. Una reinstalación puede generar claves nuevas. |

Diagnóstico adicional en RHEL:

```bash
systemctl status sshd --no-pager
sudo ss -lntp
sudo journalctl -u sshd -n 30 --no-pager
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

Si firewalld está activo y SSH está bloqueado, permite el servicio SSH únicamente en la zona de confianza correspondiente, sustituyendo `ZONA_LAN` por la zona verificada:

```bash
sudo firewall-cmd --permanent --zone=ZONA_LAN --add-service=ssh
sudo firewall-cmd --reload
```

No desactives firewalld ni SELinux para resolver una conexión. Utiliza una cuenta normal con sudo; para un entorno permanente, configura autenticación por clave SSH y restringe los orígenes autorizados.

## 7. Checklist de validación

- [x] VM nueva con RHEL 10 instalada.
- [x] Usuario local creado e inicio de sesión realizado.
- [x] Servicio SSH iniciado y activo.
- [x] Dirección IP del servidor identificada en la red local.
- [x] Conexión SSH desde macOS establecida.
- [x] Versión real confirmada en terminal: RHEL 10.2 (Coughlan).
- [ ] Confirmar recursos asignados y estado de los repositorios.
- [ ] Verificar persistencia de SSH tras un reinicio controlado.
- [ ] Crear snapshot base desde VirtualBox tras apagar correctamente la VM.
- [x] [Guía pública de instalación y SSH](https://www.italgoritmo.com/tutoriales/linux/rhel-10/) disponible.
- [x] [Reel publicado en Instagram](https://www.instagram.com/p/DhhIKLFIZgA/).

## 8. Material y referencias

- [Guía oficial de instalación RHEL 10](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/interactively_installing_rhel_from_installation_media/index).
- [OpenSSH en RHEL 10](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/securing_networks/using-secure-communications-between-two-systems-with-openssh).
- [Objetivos oficiales RHCSA (EX200)](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam).

[Ver el reel del laboratorio en Instagram](https://www.instagram.com/p/DhhIKLFIZgA/).

**Próximo laboratorio:** monitoreo de servidores Linux (en preparación).

---

*Laboratorio educativo independiente. No es una guía oficial de Red Hat ni material de examen real.*
