# 📖 Informe Detallado: Despliegue de Inferencia Local y Automatización de Backups en Red Segmentada

Este documento detalla los pasos técnicos realizados para proteger la documentación de estudio mediante un sistema de copias de seguridad automatizadas y desplegar un **servicio de inferencia local (Ollama)** dentro de la subred `192.168.45.0/24` (definida en el **Proyecto 02**), comunicando dos equipos con distinto sistema operativo y apoyándose en el servidor **Proxmox VE** (**Proyecto 03**).


## 💻 1. Escenario y Equipos Utilizados

Para esta práctica utilicé tres nodos dentro de mi red doméstica segmentada:

* **Equipo Cliente y Automatización (Linux):** Steam Machine con **SteamOS / Arch Linux** (`192.168.45.10`, usuario `usuario`). Aloja la bóveda de apuntes en **Obsidian** (_Smart Composer_) y ejecuta el script y temporizador de copia de seguridad.
* **Servidor de Respaldo:** Servidor **Proxmox VE** (`pve01`, IP `192.168.45.30`), receptor de las copias de seguridad remotas en el directorio `/mnt/hdd_datos/backups_obsidian`.
* **Servidor de Cómputo (Windows):** Portátil MSI Pulse 15 con **Windows 11** y gráfica dedicada NVIDIA RTX (`192.168.45.40`). Actúa como servidor de modelos bajo demanda.


## 🛠️ 2. Fases de Implementación

### Fase 1: Aseguramiento de Continuidad y Script de Backup Híbrido Automático

Antes de conectar servicios externos sobre mi carpeta de apuntes, aseguré la información mediante un sistema de respaldo automatizado programado de forma nativa en Linux (`~/.config/systemd/user/`).

1. **Autenticación por clave SSH sin contraseña:** Generé un par de claves `ed25519` en la Steam Machine (`.10`) y copié la clave pública al servidor Proxmox (`.30`) para permitir transferencias automáticas seguras sin intervención manual:
```bash
ssh-keygen -t ed25519
ssh-copy-id root@192.168.45.30
```

2. **Script de backup con verificación de disponibilidad (`~/scripts/backup_obsidian.sh`):**
    - **Empaquetado temporal:** Comprime la bóveda (`/home/usuario/Documentos/Boveda_IT`) en `/tmp/backups_obsidian` con marca de tiempo.
    - **Comprobación nativa de puerto (`TCP 22`):** Utiliza para verificar si el servidor Proxmox está encendido sin depender de herramientas externas.
    - **Transferencia y gestión de retención:** Si Proxmox responde, envía el archivo por `scp` usando la clave SSH y borra el temporal; si está apagado o falla la red, retiene la copia en `/tmp` y registra el estado en `/home/usuario/scripts/backup.log`.
``` bash
#!/bin/bash

# Variables de configuración
ORIGEN="/home/usuario/Documentos/Boveda_IT"
TEMP_DIR="/tmp/backups_obsidian"
FECHA=$(date +"%Y-%m-%d_%H-%M")
ARCHIVO="backup_it_${FECHA}.tar.gz"
DESTINO_IP="192.168.45.30"
DESTINO_RUTA="/mnt/hdd_datos/backups_obsidian"
SSH_KEY="/home/usuario/.ssh/id_ed25519"
LOG="/home/usuario/scripts/backup.log"

# Crear directorio temporal y comprimir la bóveda
mkdir -p "$TEMP_DIR"
tar -czf "${TEMP_DIR}/${ARCHIVO}" -C "$(dirname "$ORIGEN")" "$(basename "$ORIGEN")"

# Comprobar si Proxmox está encendido verificando el puerto SSH (22)
if timeout 2 bash -c "</dev/tcp/${DESTINO_IP}/22" >/dev/null 2>&1; then
	# Si responde, enviar el archivo y borrar la copia temporal
	if scp -i "$SSH_KEY" "${TEMP_DIR}/${ARCHIVO}" "root@${DESTINO_IP}:${DESTINO_RUTA}/"; then
		rm -f "${TEMP_DIR}/${ARCHIVO}"
		echo "[$(date)] Backup enviado con éxito a Proxmox: ${ARCHIVO}" >> "$LOG"
	else
		echo "[$(date)] Error al transferir por SCP. Backup retenido en ${TEMP_DIR}/${ARCHIVO}" >> "$LOG"
	fi
else
	# Si Proxmox está apagado, conservar el archivo en /tmp
	echo "[$(date)] Proxmox (.30) apagado. Backup retenido en ${TEMP_DIR}/${ARCHIVO}" >> "$LOG"
fi
```

3. **Automatización con `systemd` (User Timer):**
    * Configuré una unidad `.service` y un `.timer` de usuario en `~/.config/systemd/user/` programado para ejecutarse diariamente a las **20:00** y lo habilité en el sistema:    
```bash
chmod +x /home/usuario/scripts/backup_obsidian.sh
systemctl --user daemon-reload
systemctl --user enable --now backup-obsidian.timer
```

### Fase 2: Preparación del Servidor Ollama en Windows (`192.168.45.40`)

Una vez asegurados los datos, instalé el motor de inferencia en el portátil MSI para aprovechar su GPU dedicada NVIDIA RTX:

1. **Instalación y descarga de modelos:** Tras instalar **Ollama** en Windows 11, descargué tres modelos ligeros para probar generación de texto, sintaxis de código e indexación vectorial:    
```powershell
ollama pull qwen2.5:7b
ollama pull qwen2.5-coder:7b
ollama pull bge-m3
```
    
2. **Exposición en la red local:** Por defecto, Ollama solo escucha en `127.0.0.1` (localhost). Para que la Steam Machine pudiera conectarse, configuré la variable de entorno en Windows:
    * **Variable:** `OLLAMA_HOST`
    * **Valor:** `0.0.0.0` (escucha en el puerto `TCP 11434`).
3. **Configuración bajo demanda:** Para que el servicio no consuma RAM ni VRAM cuando no lo utilizo, deshabilité **Ollama** desde el _Administrador de tareas -> Aplicaciones de arranque_, arrancándolo solo manualmente para pruebas.


### Fase 3: Aislamiento con Firewall en Ambos Equipos

Al configurar `OLLAMA_HOST=0.0.0.0`, el servicio queda accesible desde toda la red local. Para aplicar el principio de mínimo privilegio, restringí las conexiones en ambos extremos:

1. **Regla de entrada en Windows Defender Firewall (`.40`):**
    * Creé una regla entrante personalizada llamada **`"Aislamiento IA Local"`** para el puerto **`TCP 11434`**.
    * En la pestaña _Ámbito_, limité las direcciones IP remotas permitidas exclusivamente a **`192.168.45.10`** (Steam Machine), bloqueando cualquier otro equipo de la red.
    * Verifiqué que el perfil de red de Windows estuviera marcado como **Red Privada**.
2. **Regla de salida en `iptables` en SteamOS (`.10`):**
    
    * Autorización explícita del tráfico saliente hacia el servidor de inferencia (`192.168.45.40:11434`) y hacia el servidor Proxmox (`192.168.45.30:22`):
```bash
sudo iptables -A OUTPUT -p tcp -d 192.168.45.40 --dport 11434 -j ACCEPT
sudo iptables -A OUTPUT -p tcp -d 192.168.45.30 --dport 22 -j ACCEPT
```   


### Fase 4: Conexión desde el Cliente Obsidian (`192.168.45.10`)
1. **Verificación de conectividad API:** Comprobé desde la terminal de Linux que la API respondía correctamente y devolvía el listado de modelos instalados:
```bash
curl http://192.168.45.40:11434/api/tags
```
2. **Integración en Obsidian:** Instalé el plugin **Smart Composer** y configuré un proveedor personalizado de tipo _Ollama_ apuntando a `http://192.168.45.40:11434`.
3. **Indexación local (RAG):** Seleccioné `bge-m3` como modelo de _embeddings_ y construí el índice vectorial de mi bóveda de estudio, permitiendo realizar consultas sobre mis propios apuntes sin enviar datos fuera de la red local.


## 🔧 3. Troubleshooting: Incidencias Resueltas en el Laboratorio

| Síntoma / Error                                                 | Causa Detectada                                                                                        | Solución Aplicada                                                                                                  |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| **El backup fallaba cuando el servidor Proxmox estaba apagado** | El comando `scp` intentaba conectar directamente y fallaba si el host `.30` no estaba encendido.       | Añadir comprobación previa con , reteniendo el archivo en `/tmp/backups_obsidian` y registrándolo en `backup.log`. |
| **`Connection refused` al lanzar `curl` desde Linux**           | Ollama venía configurado por defecto para escuchar únicamente en `127.0.0.1` en Windows.               | Configurar la variable de entorno `OLLAMA_HOST=0.0.0.0` y reiniciar Ollama.                                        |
| **Timeout / Sin respuesta tras activar el firewall**            | Windows había clasificado la conexión de red como _Red Pública_, bloqueando las reglas de red privada. | Cambiar el perfil de red de Windows a **Red Privada** y revisar el ámbito de la regla `"Aislamiento IA Local"`.    |


## ✅ 4. Verificación y Procedimiento de Reversión (Rollback)

### Comandos de comprobación rápida

* **Consultar el historial de backups y temporizador en Linux:**
```bash
cat /home/usuario/scripts/backup.log
systemctl --user list-timers backup-obsidian.timer
```

* **Comprobar estado del servicio Ollama desde Linux:**
```bash
curl -s http://192.168.45.40:11434/api/tags | grep -o '"name":"[^"]*"'
```   

### Limpieza y reversión (Rollback)

Si en algún momento quiero deshacer esta configuración:

1. **En SteamOS (`.10`):**
```bash
systemctl --user disable --now backup-obsidian.timer
rm -f ~/.config/systemd/user/backup-obsidian.{service,timer} /home/usuario/scripts/backup_obsidian.sh
systemctl --user daemon-reload
```

2. **En Windows 11 (`.40`):**
    * Eliminar la regla `"Aislamiento IA Local"` en _Firewall de Windows Defender con seguridad avanzada_.
    * Borrar la variable de entorno `OLLAMA_HOST` y desinstalar Ollama si ya no se requiere.
---
[↩️ Volver al Caso de Estudio](./README.md) | [🏠 Volver al Portafolio Principal](../../README.md)
    
