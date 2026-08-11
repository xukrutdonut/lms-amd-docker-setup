# Configuración y Solución de Nodo Aislado AMD en Docker para LM Studio (LMLink)

Este repositorio documenta el proceso completo de diagnóstico, configuración, corrección de errores, persistencia y separación de volúmenes de modelos para desplegar un nodo aislado de **LM Studio** utilizando aceleración GPU AMD Vulkan dentro de un contenedor Docker en Linux.

---

## 📋 Información del Sistema y Arquitectura

- **SO Host:** Linux (Ubuntu 24.04 LTS / Linux Mint)
- **GPUs instaladas:**
  - **AMD Radeon RX 480/580 (Ellesmere):** GPU Dedicada con 8 GB VRAM (`1002:67df`)
  - **Intel Arc (Arrow Lake-P):** GPU Integrada (`8086:7d51`)
- **Contenedor:** `lms-amd-node-isolated` (Imagen: `lms-node-amd:latest`)
- **Servicios:** LM Studio Daemon, HTTP Server (puerto `1234` host `1235`), LM Link (`Khazad-dum_AMD`)

---

## 💾 Separación de Modelos por Dispositivo

Para garantizar que el nodo AMD y la instancia local/Intel gestionen sus propios conjuntos de modelos independientes sin interferencias ni conflictos en el directorio compartido:

1. **Volumen de Modelos AMD (`lms_amd_models`):**
   - Montado dinámicamente en `/root/.lmstudio/models`.
   - Todos los archivos `.gguf` del contenedor han sido renombrados sufijando `-AMD.gguf` (ej: `Qwen2.5-3B-Instruct-Q4_K_M-AMD.gguf`).
   - Nombre visible en el selector de LM Link: **`... AMD`**.

2. **Modelos Locales Host (`/home/arkantu/modelos_ssd_amd`):**
   - Todos los archivos `.gguf` locales del host han sido renombrados sufijando `-ARC.gguf` (ej: `Qwen2.5-3B-Instruct-Q4_K_M-ARC.gguf`).
   - Nombre visible en la app LM Studio local: **`... ARC`**.

---

## 🚀 Problemas Identificados y Soluciones Aplicadas

### 1. Error de inicio del contenedor (Exit Code 255)
- **Causa:** El contenedor estaba mapeado estáticamente a dispositivos DRM específicos (`/dev/dri/renderD129`) que cambiaron de enumeración tras reiniciar el sistema host.
- **Solución:** Mapeo dinámico de todo el subsistema de dispositivos DRM mediante `--device /dev/dri:/dev/dri` y uso de la política de reinicio `--restart unless-stopped`.

### 2. Dispositivo no detectado en LM Link (`Khazad-dum_AMD`)
- **Causa:** El contenedor compartía el mismo volumen de datos y credenciales de usuario (`.lmstudio`) que la aplicación de escritorio en el host. LM Link lo trataba como el mismo dispositivo y no aparecía de forma independiente.
- **Solución:**
  1. Se creó un volumen limpio para el perfil del contenedor (`lms_amd_profile_clean`).
  2. Se ejecutó la autenticación independiente con token/código Web Pairing (`lms login`).
  3. Se renombró el nodo a `Khazad-dum_AMD` (`lms link set-device-name Khazad-dum_AMD`).

### 3. Error de librerías nativas al cargar modelos (`libgomp1`)
- **Causa:** Al intentar cargar modelos GGUF (`llama-server`) en el motor Vulkan dentro del contenedor, el proceso fallaba con `exitCode=127` por falta de la librería del sistema `libgomp.so.1`.
- **Solución:** Se instaló `libgomp1` mediante `apt-get install -y libgomp1` y se re-empaquetó en la imagen Docker `lms-node-amd:latest`.

### 4. Aislamiento GPU: Exclusión de Intel Arc e integración de AMD (8 GB VRAM)
- **Causa:** Al estar activa la integrada Intel Arc (`/dev/dri/renderD128`) y desactivado el dispositivo PCI AMD (`enable=0`), el contenedor solo detectaba la gráfica integrada Intel con RAM compartida del sistema.
- **Solución:**
  1. Activar el dispositivo PCI AMD e inicializar el driver `amdgpu`:
     ```bash
     sudo echo 1 > /sys/bus/pci/devices/0000:2e:00.0/enable
     sudo echo "0000:2e:00.0" > /sys/bus/pci/drivers/amdgpu/bind
     ```
  2. Forzar el driver Vulkan `radeon_icd.json` en el contenedor para utilizar únicamente la gráfica dedicada AMD de 8 GB VRAM:
     ```bash
     export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.json
     export MESA_VK_DEVICE_SELECT=1002:67df
     ```

---

## 🛠️ Comandos de Despliegue Persistente

```bash
# 1. Crear los volúmenes persistentes dedicados
docker volume create lms_amd_profile_clean
docker volume create lms_amd_models

# 2. Arrancar el contenedor aislado de AMD
docker run -d \
  --name lms-amd-node-isolated \
  --restart unless-stopped \
  --ipc host \
  --security-opt label=disable \
  -e MESA_VK_DEVICE_SELECT=1002:67df \
  -e VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.json \
  -e DRI_PRIME=1 \
  -v lms_amd_profile_clean:/root/.lmstudio \
  -v lms_amd_models:/root/.lmstudio/models \
  -p 1235:1234 \
  -p 41344:41344 \
  --device /dev/dri:/dev/dri \
  lms-node-amd:latest
```

---

## 📜 Script de Entrypoint (`/root/lms-amd-entrypoint.sh`)

```bash
#!/bin/bash
export MESA_VK_DEVICE_SELECT=1002:67df
export MESA_VK_DEVICE_SELECT_FORCE=1
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.json
export DRI_PRIME=1
export PATH=/root/.lmstudio/bin:$PATH

echo "[lms-amd-entrypoint] Iniciando nodo AMD..."

until [ -f /root/.lmstudio/bin/lms ]; do
    echo "[lms-amd-entrypoint] Esperando CLI lms..."
    sleep 2
done

# Iniciar daemon y servidor HTTP
/root/.lmstudio/bin/lms bootstrap -y &
sleep 5

/root/.lmstudio/bin/lms server start || true
sleep 2

# Habilitar LM Link
/root/.lmstudio/bin/lms link enable || true
sleep 3

echo "[lms-amd-entrypoint] Estado LMLink:"
/root/.lmstudio/bin/lms link status

tail -f /dev/null
```
