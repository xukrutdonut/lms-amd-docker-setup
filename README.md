# Configuración y Solución de Nodo Aislado AMD en Docker para LM Studio (LMLink)

Este repositorio documenta el proceso completo de diagnóstico, configuración, corrección de errores, persistencia, aislamiento de hardware y filtrado de modelos mediante benchmarks para desplegar un nodo aislado de **LM Studio** utilizando exclusivamente aceleración GPU AMD Vulkan (8 GB VRAM) dentro de un contenedor Docker en Linux.

---

## 📋 Información del Sistema y Arquitectura

- **SO Host:** Linux (Ubuntu 24.04 LTS / Linux Mint)
- **GPUs instaladas:**
  - **AMD Radeon RX 480/580 (Ellesmere):** GPU Dedicada con 8 GB VRAM (`1002:67df`)
  - **Intel Arc (Arrow Lake-P):** GPU Integrada (`8086:7d51`)
- **Contenedor:** `lms-amd-node-isolated` (Imagen: `lms-node-amd:latest`)
- **Límite Estricto de Memoria en Contenedor:** **8 GB RAM / Swap** (`--memory=8g`)
- **Servicios:** LM Studio Daemon, HTTP Server (puerto `1234` host `1235`), LM Link (`Khazad-dum_AMD`)

---

## 📊 Resultados del Benchmark de Rendimiento (8 GB VRAM Aislada)

Tras limitar estrictamente el contenedor a 8 GB para evitar el consumo de la memoria RAM principal del host, se evaluó la velocidad de generación (**tok/s**). Los modelos que superaron la capacidad VRAM de 8 GB sufrieron `SIGKILL` por OOM y fueron **eliminados del contenedor**.

| Modelo | Tamaño | Velocidad (`tok/s`) | Estado en Contenedor | Identificador |
| :--- | :--- | :--- | :--- | :--- |
| **Qwen2.5 3B Instruct** | 1.9 GB | **14.72 tok/s** | ✅ Conservado | `...-AMD-14.7toks.gguf` |
| **Hermes 3 Llama 3.2 3B** | 2.0 GB | **13.90 tok/s** | ✅ Conservado | `...-AMD-13.9toks.gguf` |
| **Gemma 4 E4B Instruct** | 5.0 GB | **9.39 tok/s** | ✅ Conservado | `...-AMD-9.4toks.gguf` |
| **Qwen2.5 Coder 7B Instruct** | 4.6 GB | **6.15 tok/s** | ✅ Conservado | `...-AMD-6.1toks.gguf` |
| **Llama 3.1 8B Instruct** | 4.9 GB | *Excede 8 GB* | ❌ Eliminado | N/A |
| **Ministral 8B Instruct** | 4.6 GB | *Excede 8 GB* | ❌ Eliminado | N/A |

---

## 💾 Separación de Volúmenes y Renombrado

1. **Volumen de Modelos AMD (`lms_amd_models`):**
   - Montado dinámicamente en `/root/.lmstudio/models`.
   - Se eliminaron los modelos > 8 GB y los modelos conservados incorporan la velocidad medida:
     - `Qwen2.5-3B-Instruct-Q4_K_M-AMD-14.7toks.gguf`
     - `Hermes-3-Llama-3.2-3B.Q4_K_M-AMD-13.9toks.gguf`
     - `gemma-4-E4B-it-Q4_K_M-AMD-9.4toks.gguf`
     - `Qwen2.5-Coder-7B-Instruct-Q4_K_M-AMD-6.1toks.gguf`

2. **Modelos Locales Host (`/home/arkantu/modelos_ssd_amd`):**
   - Todos los archivos `.gguf` locales del host incorporan la etiqueta **`-ARC.gguf`**.

---

## 🛠️ Comandos de Despliegue Persistente (Aislado a 8 GB)

```bash
# 1. Crear los volúmenes persistentes dedicados
docker volume create lms_amd_profile_clean
docker volume create lms_amd_models

# 2. Arrancar el contenedor restringido a 8 GB de RAM
docker run -d \
  --name lms-amd-node-isolated \
  --restart unless-stopped \
  --memory=8g \
  --memory-swap=8g \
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
