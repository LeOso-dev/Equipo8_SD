# Práctica 5 — Virtualización en el Cómputo en la Nube

* **Institución:** Instituto Politécnico Nacional — Escuela Superior de Cómputo (ESCOM)
* **Carrera:** Ingeniería en Sistemas Computacionales (Plan 2020)
* **Academia:** Sistemas Distribuidos
* **Unidad de Aprendizaje:** Sistemas Distribuidos
* **Práctica:** Práctica No. 5 — Virtualización en el Cómputo en la Nube
* **Grupo:** 7CV1 — Semestre 27/1
* **Profesor:** MBA. Rodrigo Ojeda Santillán
* **Equipo:** 8
* **Integrantes del equipo:**
  * Israel Márquez Cárdenas (2022300395)
  * Esaul Tellez de la Cruz (2023630692)
  * Salvador Sandoval Garibay (2022630151)
* **Fecha de elaboración:** Noviembre de 2026

---

## 1. Introducción y Objetivos

### Introducción
La virtualización constituye el pilar fundacional del cómputo en la nube moderno. Todos los modelos de servicio —desde IaaS hasta PaaS, CaaS y Serverless (FaaS)— dependen de la capacidad de abstraer recursos físicos de cómputo, almacenamiento y red para presentarlos como entornos lógicos aislados, programables y elásticos. En años recientes, el ecosistema ha experimentado una transformación profunda impulsada por la reestructuración comercial de VMware tras su adquisición por Broadcom, la consolidación de contenedores con Docker/Podman y Kubernetes en producción, y el surgimiento de abstracciones de bajo overhead como las microVMs (AWS Firecracker), WebAssembly (Wasm/WASI) en el servidor y el cómputo confidencial (*Confidential Computing*) respaldado por hardware.

En este reporte se documenta paso a paso la implementación práctica de contenedores, construcción de imágenes optimizadas *multi-stage*, despliegue de arquitecturas multi-contenedor con Docker Compose, orquestación con Kubernetes local mediante Kind (incluyendo escalado horizontal, tolerancia a fallas mediante *self-healing* y actualizaciones graduales *rolling updates* con *rollback*), así como el análisis comparativo de tecnologías emergentes y el ensayo prospectivo integrador.

### Objetivo General
Comprender y aplicar las tecnologías de virtualización que sustentan el cómputo en la nube moderno, desde hipervisores hasta contenedores y orquestación con Kubernetes.

### Objetivos Específicos
* Diferenciar los tipos de hipervisores (Tipo 1 y Tipo 2) y comprender su papel en la infraestructura cloud.
* Crear y administrar máquinas virtuales utilizando un hipervisor Tipo 2 (VirtualBox / VMware Workstation Pro / UTM).
* Comprender la arquitectura de contenedores, crear imágenes Docker/Podman y desplegar aplicaciones containerizadas.
* Desplegar y gestionar un clúster Kubernetes local con Kind, orquestando contenedores mediante *Deployments* y *Services*.
* Analizar críticamente las tendencias emergentes: microVMs, WebAssembly, virtualización de GPU y *confidential computing*.
* Comparar el impacto del caso Broadcom-VMware en el mercado y evaluar alternativas *open-source*.

### Estructura de archivos de la práctica (`practicas/P05/`)

| Ruta | Descripción |
| :--- | :--- |
| [`actividad2/web/Dockerfile`](actividad2/web/Dockerfile) | Dockerfile para imagen personalizada con `nginx:alpine` |
| [`actividad2/web/index.html`](actividad2/web/index.html) | Página HTML estática personalizada del Equipo 8 |
| [`actividad2/multistage/main.go`](actividad2/multistage/main.go) | Aplicación en Go para comparación de compilación en contenedor |
| [`actividad2/multistage/Dockerfile.single`](actividad2/multistage/Dockerfile.single) | Dockerfile de una sola etapa (*single-stage*) |
| [`actividad2/multistage/Dockerfile`](actividad2/multistage/Dockerfile) | Dockerfile de dos etapas (*multi-stage*) optimizado |
| [`actividad2/compose/docker-compose.yml`](actividad2/compose/docker-compose.yml) | Orquestación multi-contenedor (Flask + PostgreSQL 16) |
| [`actividad2/compose/app/Dockerfile`](actividad2/compose/app/Dockerfile) | Dockerfile de la aplicación web en Python Flask |
| [`actividad2/compose/app/app.py`](actividad2/compose/app/app.py) | Código fuente de la aplicación Flask conectada a PostgreSQL |
| [`actividad2/compose/app/requirements.txt`](actividad2/compose/app/requirements.txt) | Dependencias de Python (`Flask`, `psycopg[binary]`) |
| [`actividad3/kind-config.yaml`](actividad3/kind-config.yaml) | Configuración del clúster Kubernetes local en Kind con mapeo NodePort |
| [`actividad3/deployment.yaml`](actividad3/deployment.yaml) | Manifiesto YAML del `Deployment` de Kubernetes (`mi-app`) |
| [`actividad3/service.yaml`](actividad3/service.yaml) | Manifiesto YAML del `Service` tipo `NodePort` (`30080`) |
| [`evidencias/actividad1/`](evidencias/actividad1/) | Capturas paso a paso de VirtualBox 7.2 y Ubuntu Server 24.04 LTS (Actividad 1) |
| [`evidencias/`](evidencias/) | Capturas de pantalla de navegador, recortes de terminal y bitácoras de salida (Actividades 2 y 3) |

---

## 2. Actividad 1. Creación y administración de máquinas virtuales (20 puntos)

### Objetivo
Crear, configurar y administrar una máquina virtual con un hipervisor Tipo 2, comprendiendo los conceptos de asignación de recursos y aislamiento.

### Desarrollo paso a paso

#### Paso 1 y 2. Instalación del hipervisor, creación de la VM e instalación de Ubuntu Server 24.04 LTS
1. Se instaló **Oracle VirtualBox 7.2.22 (ARM64 nativo)** sobre macOS (Apple M2 Pro, arquitectura `arm64` con virtualización asistida por hardware habilitada) y se descargó la imagen oficial **Ubuntu Server 24.04.5 LTS (`ubuntu-24.04.5-live-server-arm64.iso`)**.
2. Se creó la máquina virtual **`Ubuntu`** asignando los recursos solicitados:
   * **Procesador:** `2 vCPUs` (arquitectura ARM 64-bit).
   * **Memoria RAM:** `2048 MB` (2 GB).
   * **Almacenamiento:** Disco virtual `Ubuntu.vdi` de `20.00 GB` (asignación dinámica) en controlador `VirtioSCSI`.
   * **Red:** Adaptador 1 (`Intel PRO/1000 MT Desktop`) en modo **NAT**.

**Figura 1.1. Resumen de configuración de la VM `Ubuntu` en Oracle VirtualBox 7.2 Manager:**

![Figura 1.1. Creación y configuración de la VM Ubuntu en VirtualBox](evidencias/actividad1/01-creacion-vm.png)

3. Se completó la instalación del sistema operativo huésped **Ubuntu Server 24.04.5 LTS** creando el usuario `equipo8` y el host `ubuntu-p05`. Al iniciar sesión se ejecutó `uname -a && free -h && df -h` para comprobar el kernel Linux (`6.8.0-151-generic aarch64`), la memoria asignada (`1.9 GiB` totales) y las particiones del disco virtual:

**Figura 1.2. Verificación del sistema operativo Ubuntu Server 24.04.5 LTS instalado y en ejecución:**

![Figura 1.2. Terminal de Ubuntu Server 24.04.5 LTS instalada](evidencias/actividad1/02-instalacion-ubuntu.png)

---

#### Paso 3. Experimentación con snapshots (instantáneas)
1. **Snapshot 1 (`1-Estado-Inicial`):** Con el sistema recién instalado y limpio, se tomó la primera instantánea desde el menú *Máquina → Tomar instantánea*.
2. **Instalación de paquete y Snapshot 2 (`2-Con-Nginx`):** Dentro de la VM se instaló `nginx` (`sudo apt update && sudo apt install -y nginx`), se verificó su presencia y se tomó una segunda instantánea denominada `2-Con-Nginx`.
3. **Restauración al estado inicial:** Se restauró la máquina virtual a `1-Estado-Inicial` y se volvió a iniciar la VM, comprobando que el entorno regresó al estado limpio previo a la instalación de `nginx` (donde el servicio/paquete deja de estar presente):

**Figura 1.3. Árbol de instantáneas (`1-Estado-Inicial` y `2-Con-Nginx`) en VirtualBox junto con la VM restaurada al estado inicial:**

![Figura 1.3. Snapshots en VirtualBox y restauración al estado inicial](evidencias/actividad1/03-snapshots-restauracion.png)

---

#### Paso 4. Modificación de recursos en caliente vs. con la VM apagada
1. **Con la VM encendida (en caliente):** Al abrir *Settings → System → Motherboard* mientras la máquina virtual está en ejecución, el control deslizante de **Memoria base (`2048 MB`)** y la configuración de procesador aparecen **bloqueados/deshabilitados en gris**, demostrando que la reasignación de RAM y vCPUs requiere apagar la máquina en hipervisores Tipo 2 de escritorio. En cambio, periféricos como montar/desmontar ISOs, dispositivos USB o cambiar el estado del cable/modo de red sí pueden gestionarse en caliente.

**Figura 1.4. Configuración de memoria RAM bloqueada mientras la VM está encendida (en caliente):**

![Figura 1.4. Barra de memoria RAM bloqueada con VM encendida](evidencias/actividad1/04-recursos-vm-encendida.png)

2. **Con la VM apagada (en frío):** Tras apagar el sistema huésped con `sudo poweroff` y volver a abrir *Settings → System → Motherboard*, la barra de **Memoria base** se habilita por completo (permitiendo reasignar la RAM libremente dentro del rango disponible en el host):

**Figura 1.5. Configuración de memoria RAM habilitada tras apagar la VM (en frío):**

![Figura 1.5. Barra de memoria RAM habilitada con VM apagada](evidencias/actividad1/05-recursos-vm-apagada.png)

---

#### Paso 5. Exportación de la VM como archivo OVA
1. Con la VM apagada, se utilizó *Archivo → Exportar servicio virtualizado* (*Export Appliance*) para generar el paquete portable **`Ubuntu.ova`** (~2.04 GiB).
2. **¿Qué contiene un archivo OVA y por qué es útil para la portabilidad?**
   * Un archivo `.ova` (*Open Virtualization Archive*) es un empaquetado en formato **TAR** basado en el estándar abierto **OVF (*Open Virtualization Format*)** de la DMTF que reúne en un solo fichero:
     1. **Descriptor `.ovf` (XML):** Especifica los metadatos y la topología de hardware virtual (vCPUs, RAM, controladores de disco y red).
     2. **Imágenes de disco virtual (normalmente `.vmdk` comprimidos):** Contienen el sistema operativo y los datos del disco.
     3. **Manifiesto `.mf`:** Contiene los hashes criptográficos (SHA-256 / SHA-1) para validar la integridad del paquete.
     4. **Certificado opcional `.cert`:** Para firma digital del artefacto.
   * **Portabilidad entre hipervisores:** Al estandarizar la descripción del hardware virtual en XML y usar discos compatibles, permite exportar una VM desde VirtualBox e importarla en VMware Workstation/Fusion, VMware ESXi, Proxmox VE o nubes públicas sin reinstalar ni reconfigurar el sistema desde cero.

**Figura 1.6. Proceso de exportación de la máquina virtual `Ubuntu` al formato portable `Ubuntu.ova`:**

![Figura 1.6. Exportación de la VM como archivo Ubuntu.ova](evidencias/actividad1/06-exportacion-ova.png)

---

### Preguntas de reflexión — Actividad 1

#### a) ¿Qué diferencia observas entre usar NAT y Bridge como modo de red en la VM? ¿En qué escenario usarías cada uno?
* **Modo NAT (*Network Address Translation*):** El hipervisor actúa como un router y servidor DHCP privado entre la VM y la red física. La máquina virtual recibe una IP privada aislada (por ejemplo, `10.0.2.15/24`) y comparte la IP del anfitrión para salir a Internet. Otros equipos de la red local LAN **no pueden iniciar conexiones directas hacia la VM**, salvo mediante reglas explícitas de reenvío de puertos (*Port Forwarding*).
  * *Escenario de uso:* Desarrollo local, pruebas aisladas donde la VM solo necesita salida a Internet para instalar paquetes, o redes Wi-Fi públicas/universitarias que restringen múltiples direcciones MAC.
* **Modo Bridge (*Adaptador Puente*):** Conecta la interfaz virtual de la VM directamente al switch de la red local a través de la tarjeta de red física del host. La VM obtiene su propia dirección IP del router/DHCP de la LAN (por ejemplo, `192.168.1.50/24`) y se comporta como un equipo independiente visible para toda la red.
  * *Escenario de uso:* Cuando la VM aloja un servidor web, base de datos, servidor SSH o microservicio que debe ser accedido directamente desde otros dispositivos físicos de la misma red local.

#### b) ¿Qué ventaja tiene un disco dinámico vs. un disco de tamaño fijo? ¿Cuál tiene mejor rendimiento y por qué?
* **Ventaja del disco dinámico (*Thin Provisioning*):** Aunque el disco virtual se configure con un tope de 20 GB, el archivo `.vdi` en el host solo ocupa el espacio realmente escrito por el sistema operativo (~4 GB tras instalar Ubuntu Server) y crece bajo demanda. Esto ahorra almacenamiento en el disco físico del anfitrión y facilita mantener múltiples VMs y snapshots.
* **¿Cuál tiene mejor rendimiento y por qué?:** El **disco de tamaño fijo (*Thick Provisioning*)** ofrece mejor rendimiento de escritura porque reserva los 20 GB de forma contigua desde el inicio. En un disco dinámico, cada vez que el SO huésped escribe bloques nuevos más allá del tamaño actual, el hipervisor debe expandir el archivo contenedor en el host y actualizar sus tablas de asignación, generando sobrecarga (*overhead*) de I/O y mayor fragmentación.

#### c) ¿Por qué los proveedores de nube no usan VirtualBox o VMware Workstation en producción? ¿Qué hipervisor Tipo 1 usa cada uno (AWS, Azure, Google Cloud)?
* **Por qué no usan hipervisores Tipo 2 en producción:** VirtualBox y VMware Workstation son **hipervisores Tipo 2 (*hosted*)** que corren como aplicaciones sobre un sistema operativo de escritorio. Esa capa adicional introduce latencia, consume recursos de CPU/RAM, reduce la densidad de VMs por servidor y amplía la superficie de ataque (una falla en el SO anfitrión derriba todas las VMs). Los centros de datos cloud requieren **hipervisores Tipo 1 (*bare-metal*)** directamente sobre el hardware, con aislamiento multi-inquilino estricto y descarga de red/almacenamiento en hardware dedicado (DPUs/SmartNICs).
* **Hipervisor Tipo 1 en los principales proveedores cloud:**
  * **AWS:** **AWS Nitro System**, hipervisor Tipo 1 ultraligero basado en **KVM** combinado con tarjetas dedicadas (*Nitro Cards* y *Nitro Security Chip*) que descargan red, almacenamiento y seguridad (históricamente usó **Xen** en generaciones anteriores).
  * **Microsoft Azure:** **Azure Hypervisor**, una versión endurecida y optimizada a hiperescala de **Microsoft Hyper-V** (Tipo 1) complementada con hardware de aceleración (*Azure Boost*).
  * **Google Cloud (GCP):** **KVM (Kernel-based Virtual Machine)** como hipervisor Tipo 1 sobre un host Linux minimalista, complementado con la infraestructura de descarga **Titanium** y un VMM moderno escrito en Rust (**Vanadium**).

---

## 3. Actividad 2. Contenedores: de Dockerfile a despliegue (25 puntos)

### Objetivo
Construir imágenes de contenedores, ejecutar aplicaciones containerizadas y comprender las diferencias arquitectónicas entre Docker y Podman.

> **Nota de configuración del entorno:** Todos los comandos se ejecutaron desde la raíz del repositorio. Para evitar interferencias con otros servicios locales y reforzar la seguridad del equipo, los puertos publicados se asociaron exclusivamente a la interfaz de loopback (`127.0.0.1`) utilizando los puertos `18081`, `18082` y `18083`. La bitácora completa de salidas de terminal se conserva en [`evidencias/actividad2-salida.txt`](evidencias/actividad2-salida.txt).

---

### Parte A — Docker/Podman básico (15 puntos)

#### Paso 1. Verificación de la instalación de Docker
Se verificó la instalación y versión activa tanto del cliente como del motor de contenedores (Docker Engine):

```bash
docker --version
docker version --format 'Cliente {{.Client.Version}}; servidor {{.Server.Version}}'
```

**Salida obtenida:**
```text
Cliente 29.7.2; servidor 29.7.2
```

---

#### Paso 2. Ejecución del primer contenedor (`nginx:alpine`)
Se descargó y ejecutó en segundo plano (`-d`) un contenedor basado en la imagen oficial ligera `nginx:alpine`, nombrándolo `sd-p05-nginx` y mapeando el puerto `80` interno del contenedor al puerto local `18082`:

```bash
docker run -d -p 127.0.0.1:18082:80 --name sd-p05-nginx nginx:alpine
```

Se comprobó su funcionamiento accediendo desde el navegador a `http://localhost:18082`, donde el servidor web respondió con la página de bienvenida predeterminada de Nginx:

**Figura 2.1. Contenedor `sd-p05-nginx` ejecutando la imagen base `nginx:alpine`:**

![Figura 2.1. Página de bienvenida de nginx:alpine](evidencias/nginx-original.jpg)

---

#### Paso 3. Construcción de una imagen personalizada (`sd-p05-web:v1`)
Se creó el directorio [`actividad2/web/`](actividad2/web/) con una página HTML personalizada (`index.html`) y un archivo `Dockerfile` que toma como base `nginx:alpine` y copia el documento HTML dentro del directorio raíz que Nginx sirve por defecto (`/usr/share/nginx/html/index.html`).

**Archivo [`actividad2/web/index.html`](actividad2/web/index.html):**
```html
<!doctype html>
<html lang="es"><head><meta charset="utf-8"><title>Práctica 5 - Sistemas Distribuidos</title></head>
<body><h1>Virtualización y contenedores</h1><p>Servidor nginx ejecutado en un contenedor.</p><p>Equipo 8 - Sistemas Distribuidos</p></body></html>
```

**Archivo [`actividad2/web/Dockerfile`](actividad2/web/Dockerfile):**
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

A continuación, se construyó la imagen etiquetada como `sd-p05-web:v1` y se levantó un contenedor denominado `sd-p05-web-estatica` expuesto en el puerto local `18083`:

```bash
docker build -t sd-p05-web:v1 practicas/P05/actividad2/web
docker run -d -p 127.0.0.1:18083:80 --name sd-p05-web-estatica sd-p05-web:v1
```

Al abrir `http://localhost:18083` en el navegador, se verificó que el contenedor sirve correctamente la página personalizada del Equipo 8:

**Figura 2.2. Página HTML personalizada servida desde la imagen construida `sd-p05-web:v1`:**

![Figura 2.2. Página personalizada en contenedor Nginx](evidencias/nginx-personalizado.jpg)

---

#### Paso 4. Construcción en múltiples etapas (*Multi-stage build*) vs. una sola etapa
Para demostrar el impacto de las construcciones *multi-stage* en el tamaño y la seguridad de las imágenes, se programó una aplicación en Go ([`actividad2/multistage/main.go`](actividad2/multistage/main.go)) y se empaquetó de dos formas distintas:

**Código fuente [`actividad2/multistage/main.go`](actividad2/multistage/main.go):**
```go
package main

import "fmt"

func main() { fmt.Println("Hola desde un contenedor - Equipo 8") }
```

1. **Imagen de una sola etapa ([`actividad2/multistage/Dockerfile.single`](actividad2/multistage/Dockerfile.single)):** Compila el código y ejecuta el binario dentro de la misma imagen `golang:1.24-alpine`, conservando innecesariamente todo el compilador de Go, las herramientas de construcción y el código fuente en la imagen final:
   ```dockerfile
   FROM golang:1.24-alpine
   WORKDIR /app
   COPY main.go .
   RUN CGO_ENABLED=0 go build -o /app/hola main.go
   CMD ["/app/hola"]
   ```

2. **Imagen de dos etapas ([`actividad2/multistage/Dockerfile`](actividad2/multistage/Dockerfile)):** Utiliza una primera etapa (`AS build`) con `golang:1.24-alpine` para compilar un binario estático sin símbolos de depuración (`CGO_ENABLED=0`, `-ldflags="-s -w"`), y en la segunda etapa parte de una imagen limpia `alpine:3.21` a la que copia exclusivamente el ejecutable `/hola`:
   ```dockerfile
   FROM golang:1.24-alpine AS build
   WORKDIR /src
   COPY main.go .
   RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /hola main.go

   FROM alpine:3.21
   COPY --from=build /hola /hola
   CMD ["/hola"]
   ```

**Comandos de construcción, comparación de tamaño y ejecución:**
```bash
docker build -t sd-p05-hola:single -f practicas/P05/actividad2/multistage/Dockerfile.single practicas/P05/actividad2/multistage
docker build -t sd-p05-hola:multi practicas/P05/actividad2/multistage
docker images sd-p05-hola
docker run --rm sd-p05-hola:single
docker run --rm sd-p05-hola:multi
```

**Tabla comparativa de tamaños obtenidos:**

| Imagen | Tipo de construcción | Imagen base final | Uso en disco (*Disk Usage*) | Tamaño de contenido (*Content Size*) | Salida al ejecutar |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `sd-p05-hola:single` | 1 etapa (*Single-stage*) | `golang:1.24-alpine` | **433 MB** | 88.2 MB | `Hola desde un contenedor - Equipo 8` |
| `sd-p05-hola:multi` | 2 etapas (*Multi-stage*) | `alpine:3.21` | **14.8 MB** | 4.59 MB | `Hola desde un contenedor - Equipo 8` |
| **Reducción lograda** | — | — | **−418.2 MB (−96.58 %)** | **−83.61 MB (−94.80 %)** | Idéntica funcionalidad |

**Figura 2.3. Comparación de tamaño con `docker images` y ejecución de ambas imágenes en terminal:**

![Figura 2.3. Comparación de imágenes single-stage vs multi-stage](evidencias/recortes/docker-imagenes.png)

---

#### Paso 5. Inspección, monitoreo de recursos y limpieza
Se utilizaron los comandos de diagnóstico `docker inspect`, `docker logs` y `docker stats` para examinar el estado interno, las bitácoras de acceso HTTP y el consumo en tiempo real del contenedor `sd-p05-web-estatica`:

```bash
docker inspect sd-p05-web-estatica --format 'Nombre: {{.Name}} | Estado: {{.State.Status}} | Imagen: {{.Config.Image}}'
docker logs --tail 5 sd-p05-web-estatica
docker stats --no-stream sd-p05-web-estatica
```

* **`docker inspect`:** Confirmó que el contenedor `/sd-p05-web-estatica` se encontraba en estado `running` ejecutando la imagen `sd-p05-web:v1`.
* **`docker logs`:** Mostró el arranque de los *worker processes* de Nginx y las peticiones `GET / HTTP/1.1` con código `200 OK` realizadas tanto desde `curl` como desde el navegador web.
* **`docker stats --no-stream`:** Reportó un consumo mínimo de recursos: **`0.00%` de CPU**, **`8.73 MiB` de memoria RAM** (0.11 % del límite disponible) y `11` procesos (PIDs).

**Figura 2.4. Inspección de metadatos, logs de peticiones, consumo de recursos y servicios activos:**

![Figura 2.4. Inspección, logs y stats en Docker](evidencias/recortes/docker-inspeccion-compose.png)

Para limpiar los contenedores creados en la práctica (o bien limpiar todo el entorno con `docker system prune -a` en máquinas dedicadas exclusivamente al laboratorio):

```bash
# Limpieza selectiva de los contenedores de la práctica:
docker rm -f sd-p05-nginx sd-p05-web-estatica

# Comando general para eliminar todos los contenedores detenidos, redes e imágenes sin usar:
docker system prune -a
```

---

### Parte B — Aplicación multi-contenedor con Docker Compose (10 puntos)

#### Paso 1. Definición de servicios en `docker-compose.yml`
Se diseñó una arquitectura de dos contenedores interconectados en [`actividad2/compose/docker-compose.yml`](actividad2/compose/docker-compose.yml):
1. **`db` (Base de datos PostgreSQL 16):** Basado en `postgres:16-alpine`, inicializa la base de datos `practica`, persiste los archivos en el volumen nombrado `datos` (`/var/lib/postgresql/data`) e incorpora un `healthcheck` con `pg_isready` cada 3 segundos para notificar cuándo el motor está listo para aceptar conexiones SQL.
2. **`web` (Aplicación Python Flask):** Construye la imagen a partir de `./app`, publica el puerto `5000` en `127.0.0.1:18081`, recibe la cadena de conexión mediante la variable de entorno `DATABASE_URL` apuntando al nombre DNS del servicio `db` (`postgresql://practica:practica@db:5432/practica`) y espera a que la base de datos reporte estado saludable (`condition: service_healthy`) antes de iniciar.

**Archivo [`actividad2/compose/docker-compose.yml`](actividad2/compose/docker-compose.yml):**
```yaml
services:
  web:
    build: ./app
    ports:
      - "127.0.0.1:18081:5000"
    environment:
      DATABASE_URL: postgresql://practica:practica@db:5432/practica
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: practica
      POSTGRES_PASSWORD: practica
      POSTGRES_DB: practica
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U practica -d practica"]
      interval: 3s
      timeout: 3s
      retries: 20
    volumes:
      - datos:/var/lib/postgresql/data
volumes:
  datos:
```

---

#### Paso 2. Implementación de la aplicación web Flask y su `Dockerfile`
En el subdirectorio [`actividad2/compose/app/`](actividad2/compose/app/) se definieron las dependencias, el `Dockerfile` y la lógica de conexión a PostgreSQL:

**Archivo [`actividad2/compose/app/requirements.txt`](actividad2/compose/app/requirements.txt):**
```text
Flask==3.1.0
psycopg[binary]==3.2.3
```

**Archivo [`actividad2/compose/app/Dockerfile`](actividad2/compose/app/Dockerfile):**
```dockerfile
FROM python:3.12-alpine
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
ENV FLASK_APP=app.py
CMD ["flask", "run", "--host=0.0.0.0", "--port=5000"]
```

**Archivo [`actividad2/compose/app/app.py`](actividad2/compose/app/app.py):**
```python
import os
import psycopg
from flask import Flask

app = Flask(__name__)

@app.get("/")
def index():
    with psycopg.connect(os.environ["DATABASE_URL"]) as conn:
        with conn.cursor() as cur:
            cur.execute("CREATE TABLE IF NOT EXISTS visitas (id serial PRIMARY KEY, fecha timestamptz DEFAULT now())")
            cur.execute("INSERT INTO visitas DEFAULT VALUES")
            cur.execute("SELECT count(*) FROM visitas")
            count = cur.fetchone()[0]
    return f"<h1>Equipo 8 - Sistemas Distribuidos</h1><p>Visitas registradas en PostgreSQL: {count}</p>"
```

---

#### Paso 3 y 4. Despliegue con `docker compose up -d` y verificación de comunicación
Se levantaron ambos servicios construyendo la imagen de la aplicación web:

```bash
docker compose -p sd-p05 -f practicas/P05/actividad2/compose/docker-compose.yml up -d --build
docker compose -p sd-p05 -f practicas/P05/actividad2/compose/docker-compose.yml ps
```

Como se observa en la parte inferior de la **Figura 2.4**, ambos contenedores (`sd-p05-db-1` y `sd-p05-web-1`) quedaron en ejecución (`Up (healthy)` y `Up`), comunicándose a través de la red interna del proyecto sin necesidad de exponer el puerto `5432` de PostgreSQL al sistema anfitrión. Al realizar peticiones sucesivas a `http://localhost:18081`, la aplicación Flask insertó cada visita en PostgreSQL y devolvió el conteo acumulado en tiempo real:

**Figura 2.5. Aplicación web Flask conectada a PostgreSQL mediante Docker Compose mostrando las visitas registradas:**

![Figura 2.5. Aplicación Flask + PostgreSQL en Docker Compose](evidencias/compose.jpg)

---

### Preguntas de reflexión — Actividad 2

#### a) ¿Qué ventaja de seguridad tiene Podman sobre Docker al ejecutar contenedores en modo rootless? Explica qué significa que Docker requiere un daemon con privilegios root.
* **Qué significa que Docker utiliza un daemon con privilegios `root`:** En su arquitectura clásica, el comando `docker` (CLI) no ejecuta contenedores directamente, sino que envía peticiones a través de un socket UNIX (`/var/run/docker.sock`) a un proceso en segundo plano persistente llamado `dockerd` (el daemon de Docker), el cual suele ejecutarse con privilegios de superusuario (`root`) en el sistema anfitrión. Esto implica que cualquier usuario con acceso al socket de Docker posee, en la práctica, privilegios equivalentes a `root` sobre el host, y si un atacante logra explotar una vulnerabilidad de escape del contenedor o del daemon, puede comprometer el sistema operativo anfitrión con permisos de administrador. (Cabe señalar que versiones modernas de Docker Engine también incorporan un modo *rootless* opcional, y en macOS/Windows el motor corre dentro de una VM Linux ligera).
* **Ventaja de seguridad de Podman (*daemonless* y *rootless* por defecto):** Podman prescinde de un daemon centralizado; utiliza una arquitectura *fork/exec* donde cada contenedor se lanza como un proceso hijo directo del usuario que ejecuta el comando. Al operar en modo **rootless** por defecto, Podman utiliza los *user namespaces* del kernel de Linux para mapear el UID `0` (`root`) dentro del contenedor hacia un UID no privilegiado (por ejemplo, `100000`) en el sistema anfitrión. De este modo, incluso si un proceso malicioso lograra escapar del contenedor, en el sistema anfitrión solo tendría los permisos limitados de un usuario ordinario sin privilegios administrativos ni acceso a archivos de otros usuarios o del sistema.

#### b) ¿Por qué una imagen multi-stage es más segura y eficiente que una imagen de una sola etapa? ¿Qué son las imágenes "distroless" y por qué las recomienda Google?
* **Eficiencia y seguridad de las imágenes *multi-stage*:**
  1. **Eficiencia:** Separan el entorno de compilación (*build-time*) del entorno de ejecución (*runtime*). Como se demostró en la Parte A (Paso 4), eliminar el compilador de Go, cabeceras C, gestores de paquetes y código fuente redujo el peso de la imagen de **433 MB a 14.8 MB** (una reducción del 96.58 %), acelerando la descarga (*pull*) en nodos de Kubernetes, reduciendo costos de almacenamiento en registros de contenedores (ECR, ACR, Artifact Registry) y disminuyendo el tiempo de arranque.
  2. **Seguridad:** Al no incluir compiladores (`gcc`, `go`), herramientas de red (`curl`, `wget`, `nc`) ni utilidades de desarrollo en la imagen de producción, se reduce drásticamente la **superficie de ataque**: hay menos paquetes susceptibles a vulnerabilidades (CVEs) y un atacante que logre ejecución remota de código en la aplicación no dispondrá de herramientas preinstaladas dentro del contenedor para compilar exploits o descargar malware adicional (*living off the land*).
* **¿Qué son las imágenes *Distroless* y por qué las recomienda Google?:** Las imágenes *Distroless* (mantenidas por GoogleContainerTools) llevan esta filosofía al extremo: son imágenes base que contienen **únicamente la aplicación y sus dependencias de tiempo de ejecución estrictamente necesarias** (como `glibc`, certificados CA y `tzdata`, o el runtime de Java/Python), **eliminando por completo el sistema operativo de espacio de usuario**: no incluyen una shell (`/bin/sh` ni `/bin/bash`), no incluyen gestor de paquetes (`apt`, `apk`, `yum`) ni utilidades básicas (`ls`, `cat`, `chmod`). Google las recomienda para producción porque impiden ataques basados en ejecución de comandos de shell, minimizan el ruido en los escáneres de vulnerabilidades de seguridad y garantizan la inmutabilidad del contenedor.

#### c) ¿Cómo se comunican dos contenedores dentro de la misma red de Docker Compose? ¿Qué rol juega el DNS interno de Docker?
* **Comunicación en la red de Docker Compose:** Cuando se ejecuta `docker compose up`, Docker crea automáticamente una red virtual privada de tipo *bridge* dedicada exclusivamente al proyecto (por ejemplo, `sd-p05_default`) y conecta a ella las interfaces virtuales (`veth`) de todos los servicios declarados en el archivo `docker-compose.yml` (`web` y `db`). Dentro de esta subred virtual, los contenedores pueden comunicarse directamente entre sí a nivel IP y puerto (como el puerto `5432/tcp` de PostgreSQL) sin necesidad de exponer ni publicar dichos puertos hacia el sistema anfitrión mediante la directiva `ports`.
* **Rol del servidor DNS interno de Docker:** Docker incorpora un servidor DNS embebido (accesible internamente por cada contenedor en la dirección `127.0.0.11`) que registra automáticamente el nombre de cada servicio definido en `docker-compose.yml` (`web`, `db`) y lo asocia dinámicamente con la dirección IP privada actual del contenedor correspondiente. Gracias a esto, la aplicación Flask puede conectarse usando la URL `postgresql://practica:practica@db:5432/practica`: el DNS interno de Docker resuelve el nombre `db` a la IP interna del contenedor de PostgreSQL sin que el desarrollador tenga que conocer ni fijar direcciones IP estáticas.

---

## 4. Actividad 3. Orquestación con Kubernetes (25 puntos)

### Objetivo
Desplegar y gestionar una aplicación en un clúster Kubernetes local, comprendiendo los conceptos de *Pods*, *Deployments*, *Services* y escalado.

> **Nota de configuración:** Para practicar sin alterar el contexto global de Kubernetes del equipo, el clúster local de **Kind (Kubernetes in Docker)** se creó utilizando un archivo `KUBECONFIG` dedicado (`/tmp/sd-p05-kubeconfig`). Las salidas completas de terminal se encuentran en [`evidencias/actividad3-salida.txt`](evidencias/actividad3-salida.txt) y [`evidencias/recuperacion.txt`](evidencias/recuperacion.txt).

---

### Desarrollo paso a paso

#### Paso 1. Instalación y creación del clúster Kubernetes local con Kind
Se definió el archivo [`actividad3/kind-config.yaml`](actividad3/kind-config.yaml) para aprovisionar un nodo `control-plane` con un mapeo de puertos (`extraPortMappings`) que redirige el puerto `30080` del nodo de Kubernetes hacia el puerto `18080` en `127.0.0.1` del equipo anfitrión, permitiendo probar servicios de tipo `NodePort` desde el navegador local:

**Archivo [`actividad3/kind-config.yaml`](actividad3/kind-config.yaml):**
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 18080
        listenAddress: "127.0.0.1"
        protocol: TCP
```

**Comandos para crear el clúster y verificar el estado del nodo:**
```bash
kind create cluster --name sd-p05 --config practicas/P05/actividad3/kind-config.yaml --kubeconfig /tmp/sd-p05-kubeconfig --wait 180s
export KUBECONFIG=/tmp/sd-p05-kubeconfig
kubectl get nodes -o wide
```

**Salida obtenida:**
```text
NAME                   STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE                       KERNEL-VERSION            CONTAINER-RUNTIME
sd-p05-control-plane   Ready    control-plane   55s   v1.37.0   172.22.0.2    <none>        Debian GNU/Linux 13 (trixie)   7.0.12-linuxkit (arm64)   containerd://2.3.4
```

---

#### Paso 2. Despliegue de la primera aplicación mediante un `Deployment` (2 réplicas)
Se creó el manifiesto [`actividad3/deployment.yaml`](actividad3/deployment.yaml) para desplegar la aplicación `mi-app` con **2 réplicas** iniciales usando la imagen `nginx:1.25-alpine` en el puerto `80`, incluyendo una sonda de disponibilidad (`readinessProbe`) mediante petición HTTP GET a `/`:

**Archivo [`actividad3/deployment.yaml`](actividad3/deployment.yaml):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mi-app
  template:
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.25-alpine
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 1
            periodSeconds: 2
```

---

#### Paso 3. Exposición de la aplicación con un `Service` (`NodePort`)
Para exponer los pods del Deployment fuera del clúster, se definió el manifiesto [`actividad3/service.yaml`](actividad3/service.yaml) de tipo `NodePort`, seleccionando todos los pods con la etiqueta `app: mi-app` y enrutando el puerto `30080` del nodo hacia el puerto `80` de los contenedores:

**Archivo [`actividad3/service.yaml`](actividad3/service.yaml):**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mi-app
spec:
  type: NodePort
  selector:
    app: mi-app
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

**Comandos de aplicación y verificación de `Nodes`, `Pods` y `Service`:**
```bash
kubectl apply -f practicas/P05/actividad3/deployment.yaml -f practicas/P05/actividad3/service.yaml
kubectl rollout status deployment/mi-app --timeout=120s
kubectl get nodes
kubectl get pods,service -o wide
```

**Figura 3.1. Verificación del nodo `sd-p05-control-plane`, las 2 réplicas iniciales del Deployment `mi-app` y el Service `NodePort` (`80:30080/TCP`):**

![Figura 3.1. Deployment con 2 réplicas y Service NodePort](evidencias/recortes/kubernetes-2-replicas.png)

Al abrir `http://localhost:18080` en el navegador, el tráfico ingresó por el `NodePort` `30080` del nodo Kind y fue balanceado por el Service `mi-app` hacia los pods de Nginx:

**Figura 3.2. Aplicación Nginx accedida desde el navegador a través del Service `NodePort` de Kubernetes:**

![Figura 3.2. Nginx expuesto mediante Service NodePort en Kubernetes](evidencias/kubernetes.jpg)

---

#### Paso 4. Escalado horizontal del `Deployment` (5 réplicas y reducción a 1 réplica)
Se escaló dinámicamente el Deployment `mi-app` de 2 a **5 réplicas** utilizando `kubectl scale`:

```bash
kubectl scale deployment/mi-app --replicas=5
kubectl rollout status deployment/mi-app --timeout=120s
kubectl get pods -o wide
```

Kubernetes programó 3 pods adicionales en el nodo `sd-p05-control-plane`, asignando a cada uno su propia dirección IP dentro de la subred del clúster (`10.244.0.12` a `10.244.0.16`) y dejándolos todos en estado `Running` (`1/1 Ready`):

**Figura 3.3. Escalado horizontal del Deployment `mi-app` a 5 réplicas activas:**

![Figura 3.3. Deployment escalado a 5 réplicas](evidencias/recortes/kubernetes-5-replicas.png)

Posteriormente, se redujo la capacidad del Deployment a **1 sola réplica** y se observó cómo Kubernetes envió señales de terminación (`Terminating`) a 4 de los 5 pods hasta conservar únicamente una instancia activa (`mi-app-656bf474d-ldl7v`):

```bash
kubectl scale deployment/mi-app --replicas=1
kubectl rollout status deployment/mi-app --timeout=120s
kubectl get pods -o wide
```

**Figura 3.4. Reducción del Deployment `mi-app` a 1 sola réplica en ejecución:**

![Figura 3.4. Deployment reducido a 1 réplica](evidencias/recortes/kubernetes-1-replica.png)

---

#### Paso 5. Simulación de una falla y recuperación automática (*Self-healing*)
Con el Deployment estable en 1 réplica activa, se simuló la caída abrupta de la instancia eliminando manualmente el pod en ejecución con `kubectl delete pod`:

```bash
POD=$(kubectl get pods -l app=mi-app --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}')
echo "Pod anterior: $POD"
kubectl delete pod "$POD"
kubectl rollout status deployment/mi-app --timeout=120s
kubectl get pods -o wide
```

**Comportamiento observado y tiempo de recuperación:**
* En el instante en que se solicitó la eliminación del pod activo (`mi-app-656bf474d-ldl7v`, y en la corrida cronometrada de [`evidencias/recuperacion.txt`](evidencias/recuperacion.txt) el pod `mi-app-656bf474d-br578`), el controlador `ReplicaSet` detectó que el número de réplicas disponibles cayó de `1` a `0`.
* De forma inmediata y sin intervención humana, Kubernetes programó un nuevo pod de reemplazo (`mi-app-656bf474d-5tf52` con nueva IP `10.244.0.17`).
* **Tiempo de recuperación documentado:** Como ya la imagen `nginx:1.25-alpine` estaba almacenada en la caché de `containerd` del nodo y la sonda `readinessProbe` tenía un `initialDelaySeconds: 1`, el nuevo pod alcanzó el estado `Running` y la condición `1/1 Ready` en aproximadamente **3 a 5 segundos**.

**Figura 3.5. Simulación de falla: eliminación manual del pod activo y recreación automática de un nuevo pod por Kubernetes:**

![Figura 3.5. Recuperación automática de un pod eliminado en Kubernetes](evidencias/recortes/kubernetes-recuperacion.png)

---

#### Paso 6. Actualización gradual (*Rolling Update*) y reversión (*Rollback*)
Se actualizó la versión de la imagen del contenedor `nginx` dentro del Deployment `mi-app`, pasando de `nginx:1.25-alpine` a **`nginx:1.27-alpine`**, y se monitoreó el progreso con `kubectl rollout status`:

```bash
kubectl set image deployment/mi-app nginx=nginx:1.27-alpine
kubectl rollout status deployment/mi-app --timeout=180s
kubectl get deployment mi-app -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
kubectl get pods -o wide
```

Kubernetes creó un nuevo `ReplicaSet` (`mi-app-75476b8ff4`), levantó el pod con la nueva versión (`mi-app-75476b8ff4-q7gx6`), esperó a que superara la sonda de disponibilidad (`readinessProbe`) y solo entonces terminó el pod de la versión anterior, logrando una actualización sin tiempo de inactividad (*zero-downtime deployment*):

**Figura 3.6. Actualización gradual (*Rolling Update*) del Deployment a la imagen `nginx:1.27-alpine`:**

![Figura 3.6. Rolling update a nginx:1.27-alpine](evidencias/recortes/kubernetes-actualizacion.png)

Finalmente, se ejecutó un **rollback** hacia la revisión previa del Deployment mediante `kubectl rollout undo`:

```bash
kubectl rollout undo deployment/mi-app
kubectl rollout status deployment/mi-app --timeout=180s
kubectl get deployment mi-app -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
kubectl get pods -o wide
```

Kubernetes reactivó el `ReplicaSet` anterior (`mi-app-656bf474d`), levantó el pod `mi-app-656bf474d-m5mzs` con la imagen original **`nginx:1.25-alpine`** y retiró el pod de la versión 1.27:

**Figura 3.7. Reversión exitosa (*Rollback*) del Deployment restaurando la imagen original `nginx:1.25-alpine`:**

![Figura 3.7. Rollback del Deployment a nginx:1.25-alpine](evidencias/recortes/kubernetes-rollback.png)

---

### Preguntas de reflexión — Actividad 3

#### a) ¿Qué diferencia hay entre un Pod y un contenedor? ¿Por qué Kubernetes no gestiona contenedores individuales sino Pods?
* **Diferencia entre un contenedor y un Pod:** Un **contenedor** es un proceso aislado a nivel de sistema operativo (mediante *namespaces* y *cgroups*) que empaqueta una única aplicación con su sistema de archivos y dependencias. Un **Pod**, en cambio, es la unidad atómica y mínima de despliegue, programación y direccionamiento en Kubernetes: es una envoltura lógica (*wrapper*) que encapsula **uno o más contenedores** estrechamente acoplados que comparten el mismo espacio de nombres de red (la misma dirección IP del Pod, el mismo `localhost` y el mismo rango de puertos TCP/UDP), el mismo espacio de comunicación IPC y pueden montar volúmenes de almacenamiento compartidos.
* **¿Por qué Kubernetes gestiona Pods en lugar de contenedores individuales?:**
  1. **Soporte nativo para patrones de contenedores auxiliares (*Sidecar*, *Ambassador*, *Adapter* y *Init Containers*):** Muchas arquitecturas distribuidas requieren que un proceso principal (por ejemplo, un servidor web) se ejecute junto con un agente recolector de logs (Fluent Bit), un proxy de malla de servicios (*Service Mesh* como Envoy/Istio) o un sincronizador de secretos sin tener que ensuciar ni modificar la imagen del contenedor principal. Al agruparlos en un Pod, Kubernetes garantiza que siempre se co-ubiquen (*co-schedule*) en el mismo nodo físico y se comuniquen por `localhost` con latencia nula y comparten ciclo de vida.
  2. **Abstracción independiente del motor de contenedores (CRI):** El Pod proporciona a Kubernetes una primitiva de red y almacenamiento uniforme independientemente de si por debajo se ejecuta `containerd`, `CRI-O` o un runtime de microVMs como Kata Containers.

#### b) ¿Qué hace un Deployment que un Pod solo no puede hacer? Menciona al menos 3 funcionalidades.
Un Pod creado de manera aislada (*naked Pod*) es efímero y carece de un controlador de reconciliación: si el nodo en el que corre falla o si alguien ejecuta `kubectl delete pod`, el Pod muere definitivamente y no vuelve a crearse. Un **Deployment** gestiona declarativamente el ciclo de vida de la aplicación mediante `ReplicaSets`, aportando las siguientes funcionalidades que un Pod individual no puede realizar:
1. **Auto-recuperación (*Self-healing*) y mantenimiento del estado deseado:** Monitorea continuamente los pods mediante un bucle de reconciliación; si un pod falla, es eliminado o su nodo cae, el Deployment crea automáticamente un pod nuevo para mantener el número exacto de réplicas declaradas en `spec.replicas`.
2. **Escalado horizontal declarativo y automático:** Permite aumentar o disminuir el número de instancias en segundos (`kubectl scale` o integrándose con un *Horizontal Pod Autoscaler* basado en métricas de CPU/RAM) para absorber picos de tráfico.
3. **Actualizaciones graduales sin tiempo de inactividad (*Rolling Updates*):** Reemplaza progresivamente los pods de una versión antigua por los de una versión nueva controlando los límites de `maxSurge` y `maxUnavailable`, verificando que cada nuevo pod supere su `readinessProbe` antes de destruir los anteriores.
4. **Historial de revisiones y reversión inmediata (*Rollback*):** Conserva el historial de los `ReplicaSets` anteriores, permitiendo revertir una actualización defectuosa en segundos con un solo comando (`kubectl rollout undo`).

#### c) ¿Por qué el plano de control de AKS (Azure) es gratuito mientras que EKS (AWS) cobra $72/mes? ¿Qué alternativa totalmente gratuita ofrece Oracle Cloud para Kubernetes gestionado?
* **Diferencia de modelo comercial entre AKS (Azure) y EKS (AWS):**
  * **Azure Kubernetes Service (AKS):** Microsoft ofrece un nivel **Free Tier** para el plano de control (*control plane*: API Server, `etcd`, `kube-scheduler`, `kube-controller-manager`) con un costo de **$0.00 USD/mes** por la gestión del clúster, cobrando únicamente por los recursos subyacentes que consumen los nodos trabajadores (*worker nodes* VMs, discos, balanceadores y tráfico). Su estrategia comercial busca reducir la barrera de entrada para desarrolladores y atraer el consumo de cómputo en Azure; sin embargo, el nivel Free de AKS **no incluye un SLA respaldado financieramente** para el API Server (para obtener un SLA de 99.9 % o 99.95 % en el plano de control, Azure ofrece los niveles *Standard* y *Premium*, que sí cobran ~$0.10 USD/hora ≈ $73 USD/mes).
  * **Amazon EKS:** AWS no ofrece un nivel gratuito sin SLA para su plano de control; todos los clústeres de EKS operan directamente bajo un esquema de producción Multi-AZ con SLA financiero del 99.95 % y cobran una tarifa fija de **$0.10 USD por hora por clúster** (~**$72.00 a $73.00 USD al mes** en un mes de 720–730 horas en periodo de soporte estándar), adicional al costo de las instancias EC2 o pods en Fargate. Por tanto, la diferencia responde a una decisión de estrategia comercial y de niveles de servicio (inclusión obligatoria vs. opcional de SLA financiero en el plano de control), no a una imposibilidad técnica.
* **Alternativa en Oracle Cloud Infrastructure (OCI):** Oracle ofrece **OKE (Oracle Container Engine for Kubernetes)** en la modalidad **Basic Cluster**, en la cual el plano de control gestionado por Oracle es **100 % gratuito ($0.00 USD/mes)**. Además, a diferencia de otros proveedores cuyos nodos trabajadores siempre generan cargos tras agotar créditos temporales, OCI permite combinar un *OKE Basic Cluster* con las instancias de cómputo **Ampere A1 (ARM)** de su capa **Always Free** (que otorga gratuitamente hasta 4 OCPUs y 24 GB de memoria RAM de forma permanente, sujeto a disponibilidad regional), permitiendo desplegar un clúster Kubernetes gestionado funcional con nodos trabajadores sin costo mensual recurrente.

---

## 5. Actividad 4. Análisis comparativo: VMs vs. Contenedores vs. Tendencias emergentes (15 puntos)

### Objetivo
Desarrollar pensamiento crítico comparando las tecnologías de virtualización actuales y las tendencias que están emergiendo.

---

### 5.1 Tabla 1. Comparativa de tecnologías de virtualización

> **Nota metodológica:** Los tiempos de arranque y tamaños típicos representan rangos operativos reales documentados en la literatura técnica (2024–2026) y varían según el hardware subyacente, el tamaño de la carga y la configuración del runtime. Las tecnologías no son mutuamente excluyentes (por ejemplo, contenedores ejecutándose dentro de VMs en la nube, o módulos Wasm orquestados junto con contenedores en Kubernetes).

| Criterio | VM Tradicional | Contenedor | MicroVM | WebAssembly (Wasm / WASI) | Unikernel |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tiempo de arranque** | Segundos a minutos (15 s – 2 min) | Milisegundos a pocos segundos (50 ms – 2 s) | Decenas a ~125 milisegundos (≤ 125 ms en Firecracker) | Microsegundos a pocos milisegundos (< 1 ms – 5 ms) | Milisegundos a decenas de milisegundos (10 ms – 100 ms) |
| **Tamaño típico** | Gigabytes (1 GB – 20+ GB; incluye SO completo) | Megabytes a centenas de MB (5 MB Alpine/Distroless – 500 MB) | Decenas de MB (kernel minimalista + rootfs; ~5 MiB de overhead de memoria por microVM) | Kilobytes a pocos Megabytes (100 KB – 10 MB por binario `.wasm`, sin contar runtime) | Pocos Megabytes a decenas de MB (1 MB – 30 MB; aplicación + librerías de SO estrictas) |
| **Nivel de aislamiento** | **Muy alto (Hardware):** Kernel propio independiente y virtualización asistida por hardware (VT-x/AMD-V) mediante hipervisor | **Medio (Nivel de SO):** Comparte el kernel del anfitrión; aislamiento de procesos mediante *namespaces*, *cgroups* y `seccomp` | **Muy alto (Hardware + VMM mínimo):** Kernel invitado independiente aislado por KVM/hipervisor con superficie de emulación de dispositivos mínima | **Alto (Sandbox de memoria/capacidades):** Memoria lineal aislada y modelo de seguridad basado en capacidades explícitas (WASI) dentro del runtime | **Alto (cuando corre sobre hipervisor):** Espacio de direcciones único sin separación usuario/kernel, aislado del exterior por un hipervisor Tipo 1/VMM |
| **Ejemplo de producto** | VMware ESXi, Proxmox VE (KVM/QEMU), Microsoft Hyper-V, VirtualBox | Docker, Podman, containerd, CRI-O | AWS Firecracker, Cloud Hypervisor, Kata Containers | Wasmtime, Fermyon Spin 3.0, SpinKube, WasmEdge | Unikraft, Nanos / OPS, MirageOS |
| **Caso de uso ideal** | Sistemas heredados (*legacy*), múltiples sistemas operativos (Windows/Linux), bases de datos críticas y aislamiento multi-tenant tradicional | Microservicios web, APIs REST/gRPC, pipelines CI/CD y aplicaciones cloud-native en Kubernetes | Plataformas Serverless / FaaS multi-inquilino (AWS Lambda, AWS Fargate) y ejecución segura de código no confiable | Cómputo en el borde (*Edge Computing* / CDN workers), plugins seguros, IoT y funciones serverless ultraligeras con escala a cero instantánea | Servicios de red o microservicios ultra-especializados de un solo propósito con requisitos extremos de densidad y arranque |
| **Madurez (1–5)** | **5 / 5** (Estándar consolidado por más de dos décadas) | **5 / 5** (Estándar de facto en desarrollo y despliegue cloud) | **4 / 5** (Maduro en hiperescaladores; adopción creciente en empresas vía Kata/Firecracker) | **3 / 5** (Ecosistema WASI 0.2/0.3 en rápida evolución; adopción temprana fuera del navegador) | **2 / 5** (Nicho especializado e investigación avanzada; depuración y ecosistema limitados) |

---

### 5.2 Tabla 2. Impacto Broadcom-VMware

| Pregunta | Respuesta investigada y fundamentada |
| :--- | :--- |
| **¿Cuánto pagó Broadcom por VMware?** | Broadcom completó oficialmente la adquisición de VMware el **22 de noviembre de 2023** en una transacción en efectivo y acciones valuada inicialmente en aproximadamente **$69,000 millones de dólares ($69 mil millones USD)** al anunciarse el acuerdo en mayo de 2022 (compuesta por ~$61,000 millones en efectivo/acciones y la asunción de ~$8,000 millones de deuda neta de VMware; al cierre definitivo en noviembre de 2023, debido a la apreciación bursátil de las acciones de Broadcom, el valor total de mercado al cierre superó los $80,000 millones USD) ([Broadcom, 2023](https://investors.broadcom.com/news-releases/news-release-details/broadcom-completes-acquisition-vmware)). |
| **¿Qué porcentaje promedio de incremento en precio reportan los clientes?** | En encuestas de la industria y reportes citados por la guía de laboratorio se señala un incremento promedio del **150 %**, con casos extremos reportados entre **300 % y más del 1,000 %** dependiendo del tamaño del parque de servidores. Esto se debió a la eliminación total de las licencias perpetuas (enero de 2024) y al empaquetamiento forzoso (*bundling*) en suscripciones como *VMware Cloud Foundation (VCF)* o *vSphere Foundation*, obligando a clientes que solo usaban hipervisores básicos a pagar por suites completas. En casos judiciales documentados públicamente, como el de la agencia gubernamental neerlandesa *Rijkswaterstaat*, el incremento exigido en su renovación fue del **85 %** ([Network World, 2025](https://www.networkworld.com/article/4015489/dutch-court-forces-broadcom-to-support-vmware-migration-after-85-price-hike-backlash.html)). |
| **¿Qué alternativa open-source ganó 56 de 57 benchmarks contra ESXi?** | **Proxmox Virtual Environment (Proxmox VE)**, plataforma open-source basada en Debian Linux y el hipervisor Tipo 1 **KVM/QEMU**. En el estudio técnico comparativo publicado por **Blockbridge** (*Proxmox vs. VMware ESXi over NVMe/TCP*), Proxmox VE superó a VMware ESXi 8.0 en **56 de las 57 pruebas de rendimiento (benchmarks)** de almacenamiento en red NVMe/TCP, mostrando mayor rendimiento de IOPS y menor latencia gracias a la eficiencia del stack nativo de bloques y red del kernel Linux moderno frente al stack propietario de ESXi ([Blockbridge, 2025](https://kb.blockbridge.com/technote/proxmox-vs-vmware-nvmetcp/)). |
| **¿Qué predicción hizo Gartner sobre la pérdida de carga de trabajo de VMware?** | Gartner proyectó que para el año **2028, aproximadamente el 35 % de las cargas de trabajo (workloads) empresariales actualmente ejecutadas en VMware migrarán hacia plataformas alternativas** (incluyendo hipervisores alternativos como Proxmox VE, Nutanix AHV, Microsoft Hyper-V, Red Hat OpenShift Virtualization / KubeVirt, o migración directa a contenedores y nube pública) como consecuencia directa de la reestructuración de precios y licenciamiento de Broadcom ([Ars Technica, 2025](https://arstechnica.com/information-technology/2025/09/35-percent-of-vmware-workloads-expected-to-migrate-elsewhere-by-2028/)). |
| **¿Qué país/agencia demandó exitosamente a Broadcom por aumentos excesivos?** | En los **Países Bajos (Holanda)**, la agencia gubernamental de obras públicas y gestión del agua **Rijkswaterstaat** (dependiente del Ministerio de Infraestructura y Gestión del Agua neerlandés) demandó a Broadcom en 2025 tras enfrentar un aumento de costo del **85 %** (de €2.0 millones a €3.7 millones de euros) y la negativa de soporte de transición. Un tribunal neerlandés falló a favor de la agencia pública, ordenando legalmente a Broadcom continuar brindando soporte técnico y cooperación durante un periodo de hasta dos años para permitir a Rijkswaterstaat migrar su infraestructura crítica fuera de VMware bajo penas de multas diarias de hasta €250,000 euros ([Network World, 2025](https://www.networkworld.com/article/4015489/dutch-court-forces-broadcom-to-support-vmware-migration-after-85-price-hike-backlash.html)). |
| **Si fueras CTO de una empresa mexicana mediana con 50 VMs en VMware, ¿qué harías? Justifica.** | **Estrategia escalonada híbrida (Proxmox VE + Contenedores, sin renovación ciega):** Para una empresa mediana en México, un parque de **50 VMs** suele correr en un clúster pequeño de 3 a 5 servidores físicos (*hosts*). Pagar el incremento por núcleo (*per-core licensing*, con mínimo de 16 núcleos por CPU física) de los nuevos paquetes de Broadcom desfinanciaría el presupuesto de TI sin aportar valor nuevo al negocio. Mi plan de acción en 4 fases sería:<br>1. **Auditoría e inventario (Mes 1):** Clasificar las 50 VMs según criticidad, sistema operativo (Linux vs. Windows Server), uso de almacenamiento compartido y fecha de vencimiento del contrato actual.<br>2. **Contenerización de aplicaciones propias (Meses 2–3):** Las VMs que solo alojan aplicaciones web, APIs internas o microservicios (~15-20 VMs) se consolidarían en contenedores Docker/Kubernetes sobre Linux, reduciendo de inmediato el número de VMs a mantener.<br>3. **Piloto y migración a Proxmox VE con soporte empresarial (Meses 3–5):** Para las ~30-35 VMs restantes (bases de datos, ERP, controladores de dominio Active Directory o sistemas legacy), implementaría un clúster de **Proxmox VE** con **Proxmox Backup Server (PBS)** contratando la suscripción oficial de soporte Enterprise de Proxmox (que cuesta una fracción mínima frente a VMware y se cobra por socket físico, sin límite abusivo de núcleos). Se validaría la importación de discos VMDK/OVA y pruebas de restauración en cargas no críticas antes de migrar producción.<br>4. **Respaldo en nube mexicana (DRP):** Configuraría respaldos cifrados fuera de sitio (*off-site*) hacia almacenamiento de objetos en la región de Querétaro (`mx-central-1` en AWS S3 o Azure `Mexico Central`) para cumplir con recuperación ante desastres y residencia de datos nacional. |

---

### 5.3 Preguntas de análisis — Actividad 4

#### a) ¿Por qué Kubernetes desplazó casi completamente a Docker Swarm como orquestador? Menciona al menos 3 razones técnicas y 2 razones de ecosistema.

**Razones técnicas:**
1. **Modelo declarativo con reconciliación continua avanzada y abstracciones ricas:** Mientras que Docker Swarm se diseñó como una extensión simple de la CLI de Docker (`docker service`), Kubernetes implementó desde su origen (inspirado en el sistema *Borg* de Google) un plano de control basado en un bucle de reconciliación continua sobre `etcd` con primitivas especializadas para cada patrón distribuido: `Pods` (con soporte multi-contenedor/*sidecars*), `Deployments`, `StatefulSets` (para bases de datos con identidad de red y almacenamiento persistente ordenado), `DaemonSets`, `Jobs` y `CronJobs`.
2. **Extensibilidad mediante CRDs (*Custom Resource Definitions*) y el patrón Operador (*Operators*):** Kubernetes permite extender su propia API sin modificar su código fuente. Mediante *CRDs* y *Controladores personalizados*, la comunidad pudo automatizar operaciones complejas de bases de datos (PostgreSQL, Kafka), certificados TLS (`cert-manager`) y GitOps (`ArgoCD`), algo que la arquitectura cerrada y minimalista de Docker Swarm no podía ofrecer.
3. **Ecosistema avanzado de redes (CNI), almacenamiento (CSI) y autoescalado multidimensional:** Kubernetes estandarizó interfaces abiertas (*Container Network Interface*, *Container Storage Interface* y *Container Runtime Interface*) además de políticas de red granulares (`NetworkPolicies`), sondas avanzadas (`liveness`, `readiness`, `startup`) y autoescalado automático tanto horizontal de pods (HPA/KEDA) como de nodos del clúster (*Cluster Autoscaler* / Karpenter), superando las capacidades básicas de red *overlay* y escalado manual de Swarm.

**Razones de ecosistema:**
1. **Gobernanza neutral bajo la CNCF (Cloud Native Computing Foundation):** En 2015 Google donó Kubernetes a la recién creada CNCF (parte de la Linux Foundation) como proyecto semilla neutral. En contraste, Docker Swarm pertenecía a una sola empresa privada (Docker, Inc., cuyo negocio de orquestación empresarial fue posteriormente vendido a Mirantis en 2019). La neutralidad de la CNCF dio confianza a competidores directos para invertir conjuntamente en Kubernetes sin temor al bloqueo de proveedor (*vendor lock-in*).
2. **Adopción unánime por todos los proveedores de nube pública (*Managed Kubernetes*):** AWS (EKS), Microsoft Azure (AKS), Google Cloud (GKE) y Oracle Cloud (OKE), así como Red Hat (OpenShift) y VMware (Tanzu), adoptaron Kubernetes como su oferta estándar de contenedores gestionados. Incluso la propia Docker, Inc. terminó integrando Kubernetes directamente dentro de Docker Desktop en 2017–2018, consolidando su victoria definitiva en el mercado laboral y de herramientas.

---

#### b) Solomon Hykes (creador de Docker) dijo que si WebAssembly hubiera existido en 2008, no habría necesitado crear Docker. ¿Por qué crees que hizo esta afirmación? ¿Crees que Wasm reemplazará a los contenedores? Argumenta.

* **¿Por qué Solomon Hykes hizo esa afirmación?:** En marzo de 2019, cuando se anunció **WASI (*WebAssembly System Interface*)**, Solomon Hykes publicó en Twitter/X: *"If WASM+WASI existed in 2008, we wouldn't have needed to created Docker"*. La razón de fondo es que el problema original que motivó la creación de Docker era el dilema de **"empaquetar una aplicación una sola vez y ejecutarla de forma aislada y reproducible en cualquier servidor"** (*build once, run anywhere*). Como en 2008–2013 no existía un formato de binario universal, seguro y aislado a nivel de aplicación, Docker tuvo que resolverlo virtualizando a nivel de sistema operativo: empaquetando el árbol completo de directorios y librerías de una distribución Linux dentro de una imagen de contenedor aislada por *namespaces* y *cgroups*. WebAssembly con WASI resuelve ese mismo problema de portabilidad y aislamiento de forma mucho más limpia y ligera: compila el código a un binario `.wasm` de pocos kilobytes/megabytes que es **independiente de la arquitectura del procesador** (`x86_64` o `ARM64`) e **independiente del sistema operativo** (Linux, macOS, Windows), ejecutándose en una *sandbox* segura por defecto donde el módulo no tiene acceso a archivos, red ni variables de entorno a menos que se le otorguen capacidades explícitas.
* **¿Reemplazará WebAssembly a los contenedores?:** **No los reemplazará por completo; coexistirán y se complementarán dentro de los mismos orquestadores.**
  * *Por qué no los reemplazará:* Millones de aplicaciones empresariales existentes (bases de datos como PostgreSQL, Redis, servidores como Nginx, monolitos y ecosistemas complejos en Python/Java/C++ que dependen de llamadas directas al kernel de Linux `POSIX`, hilos del sistema operativo, sockets crudos o drivers de GPU) están diseñadas para ejecutarse sobre un entorno Linux completo. Reescribir o recompilar todo el software existente hacia WASI es inviable e innecesario.
  * *Cómo se complementarán:* En lugar de sustituir a Docker/Kubernetes, Wasm se está integrando como una carga de trabajo más dentro de Kubernetes (a través de proyectos como **SpinKube** y **containerd-shim-spin**). Los contenedores tradicionales seguirán dominando los servicios de larga duración, bases de datos y aplicaciones con dependencias nativas de Linux, mientras que **Wasm dominará los casos donde el arranque en microsegundos y la densidad extrema son críticos**: funciones Serverless con escala a cero real (sin *cold-start* perceptible), cómputo en el borde (*Edge Computing* / CDNs), IoT y sistemas de plugins seguros.

---

#### c) ¿Qué es el confidential computing y por qué es relevante para la nube en la era de la IA generativa? Menciona al menos una tecnología de hardware (TEE) y un servicio cloud que lo ofrezca.

* **¿Qué es el *Confidential Computing*?:** Tradicionalmente, la seguridad en la nube protegía los datos en dos estados: **en reposo** (*data at rest*, mediante cifrado de discos AES-256) y **en tránsito** (*data in transit*, mediante TLS 1.3). Sin embargo, para poder ser procesados por el CPU o la GPU, los datos debían descifrarse y permanecer en texto plano dentro de la memoria RAM (**datos en uso**, *data in use*), quedando teóricamente expuestos ante ataques al hipervisor, administradores maliciosos del proveedor cloud, * memory dumps* o vulnerabilidades de otros inquilinos. El **Confidential Computing (Cómputo Confidencial)** protege los **datos en uso** aislando el código y los datos dentro de un **Entorno de Ejecución Confiable (TEE — *Trusted Execution Environment*)** respaldado por hardware, donde el procesador cifra en tiempo real las páginas de memoria RAM con llaves efímeras generadas dentro del silicio a las que ni siquiera el hipervisor, ni el sistema operativo anfitrión, ni el proveedor de la nube pueden acceder. Además, provee **atestación remota criptográfica**, permitiendo al cliente verificar matemáticamente la integridad del hardware y del código antes de enviarle datos secretos.
* **¿Por qué es relevante en la era de la IA generativa?:**
  1. **Protección de datos sensibles durante la inferencia y el *Fine-Tuning* (RAG):** Empresas financieras, hospitales y gobiernos necesitan procesar expedientes médicos, contratos legales o datos personales (regulados por leyes como la LFPDPPP en México o GDPR) utilizando Modelos de Lenguaje Grande (LLMs) alojados en la nube pública. El cómputo confidencial garantiza criptográficamente que ni el proveedor de la nube ni el proveedor del modelo puedan leer los *prompts*, los vectores de *embeddings* ni las respuestas generadas en memoria.
  2. **Protección de la propiedad intelectual de los pesos del modelo (*Model Weights*):** Entrenar o ajustar un modelo de IA cuesta millones de dólares. Cuando una organización despliega su modelo propietario en infraestructura cloud o en nodos de terceros, los TEEs (incluyendo **Confidential GPUs**) evitan que los pesos del modelo sean extraídos o robados desde la memoria VRAM/RAM del servidor.
* **Tecnologías de hardware (TEE):**
  * **AMD SEV-SNP** (*Secure Encrypted Virtualization - Secure Nested Paging*) en procesadores AMD EPYC.
  * **Intel TDX** (*Trust Domain Extensions*) y **Intel SGX** (*Software Guard Extensions*) en procesadores Intel Xeon.
  * **NVIDIA Hopper / Blackwell Confidential Computing** (TEEs nativos en GPUs **NVIDIA H100 / B200**).
* **Servicios Cloud que lo ofrecen:**
  * **Microsoft Azure:** **Azure Confidential VMs** (basadas en AMD SEV-SNP e Intel TDX) y *Azure Confidential Computing con GPUs NVIDIA H100* (serie `NCCads H100 v5`).
  * **Amazon Web Services (AWS):** **AWS Nitro Enclaves** y soporte de **AMD SEV-SNP** en instancias EC2 (`M6a`, `C6a`, `R6a`).
  * **Google Cloud Platform (GCP):** **Confidential VMs** y **Confidential GKE Nodes** (basados en AMD SEV / SEV-SNP e Intel TDX).

---

## 6. Actividad 5. Ensayo integrador: el futuro de la virtualización (15 puntos)

### "El futuro de la virtualización: de las máquinas virtuales a los microsegundos"

La historia de la computación moderna puede entenderse como una búsqueda continua por desacoplar el software de las limitaciones físicas del silicio. Lejos de ser una carrera lineal donde cada nueva tecnología elimina por completo a su predecesora, la evolución de la virtualización representa un **patrón de abstracción progresiva**: cada generación ha desplazado la frontera de aislamiento un nivel más cerca de la lógica de negocio, reduciendo el peso de los artefactos desplegados y comprimiendo los tiempos de arranque desde minutos hasta microsegundos.

En los orígenes de esta evolución, durante las décadas de 1960 y 1970, los **mainframes** (como IBM System/370 con CP/CMS) introdujeron el tiempo compartido y la partición lógica para que múltiples usuarios aprovecharan simultáneamente equipos de costo multimillonario. Con la estandarización de la arquitectura x86 a finales de los años noventa y principios de los dos mil, surgieron las **máquinas virtuales (VMs) tradicionales** impulsadas por hipervisores como VMware, Xen y KVM. Esta primera ola del cómputo en la nube (IaaS) abstrajo el hardware físico completo —procesador, memoria, discos y red—, permitiendo ejecutar múltiples sistemas operativos huésped con kernels independientes sobre un mismo servidor físico. No obstante, emular hardware e iniciar un sistema operativo completo por cada aplicación implicaba imágenes de varios gigabytes y arranques medidos en minutos.

Para superar esa rigidez, la década de 2010 consolidó la segunda gran transición: los **contenedores** (popularizados por Docker y orquestados con Kubernetes). En lugar de virtualizar el hardware, los contenedores virtualizan el sistema operativo compartiendo el kernel del anfitrión mediante primitivas de Linux como *namespaces* y *cgroups*. Al empaquetar únicamente el proceso de la aplicación y sus dependencias en imágenes de decenas de megabytes, el tiempo de arranque descendió a milisegundos o pocos segundos, habilitando las arquitecturas de microservicios. Según la encuesta anual de la Cloud Native Computing Foundation publicada en 2026 (con datos del cierre de 2025), el **82 % de las organizaciones que utilizan contenedores ejecutan Kubernetes en producción** (CNCF, 2026). Sin embargo, compartir un único kernel entre múltiples clientes en plataformas públicas de funciones bajo demanda (*Serverless*) planteó un desafío crítico de aislamiento multi-inquilino (*multi-tenancy*).

De esa tensión entre la seguridad del hardware y la ligereza de los contenedores nació el siguiente eslabón: las **microVMs**. Tecnologías como **AWS Firecracker** —que potencia billones de ejecuciones mensuales en AWS Lambda y AWS Fargate— utilizan KVM pero eliminan la emulación de dispositivos heredados innecesarios, logrando arrancar máquinas virtuales reales con su propio kernel aislado en **menos de 125 milisegundos** y con apenas **5 MiB de sobrecarga de memoria** (AWS, 2025). Finalmente, la frontera más reciente lleva la abstracción al nivel del bytecode seguro con **WebAssembly (Wasm)** y la interfaz **WASI 0.2**. Al compilar código a módulos binarios portables de pocos kilobytes ejecutados en una *sandbox* basada en capacidades dentro de motores como Wasmtime o Fermyon Spin, el tiempo de inicialización cae al orden de los **microsegundos**, permitiendo escalar de cero a miles de instancias de forma instantánea.

Esta evolución técnica está profundamente moldeada por fuerzas económicas y de mercado. El caso más disruptivo de la última década ha sido la adquisición de **VMware por parte de Broadcom por aproximadamente $69,000 millones de dólares**, concluida en noviembre de 2023 (Broadcom, 2023). La decisión posterior de eliminar las licencias perpetuas, retirar la edición gratuita tradicional de ESXi y forzar paquetes de suscripción integrales provocó incrementos de costos que en numerosos clientes superaron del 85 % al 150 % o más, llegando incluso a tribunales como en el litigio ganado por la agencia pública neerlandesa *Rijkswaterstaat* para asegurar soporte técnico durante su migración (Network World, 2025). Como consecuencia, Gartner proyectó que el **35 % de las cargas de trabajo de VMware migrarán hacia plataformas alternativas para 2028** (Ars Technica, 2025). Este cambio comercial aceleró la adopción de alternativas *open-source* basadas en KVM, destacando **Proxmox VE**, que superó a ESXi en 56 de 57 pruebas de rendimiento sobre almacenamiento NVMe/TCP (Blockbridge, 2025), así como KubeVirt para gestionar VMs dentro de Kubernetes.

De cara a los próximos cinco años, el panorama estará definido por la especialización según el caso de uso:
1. **Aplicaciones web y microservicios:** Continuarán dominados por **contenedores OCI orquestados con Kubernetes** y plataformas de contenedores *serverless* sobre microVMs, gracias a la madurez de su ecosistema CI/CD, observabilidad y portabilidad.
2. **Inteligencia Artificial y Aprendizaje Automático (AI/ML):** Dominará la combinación de **Kubernetes con virtualización de GPU** (como **NVIDIA MIG**, que particiona una GPU en hasta siete instancias aisladas, o SR-IOV) junto con **Confidential Computing** (mediante entornos TEE de hardware como **AMD SEV-SNP**, **Intel TDX** y GPUs confidenciales) para proteger tanto los pesos de los modelos como la privacidad de los datos en memoria durante la inferencia (Microsoft, 2026).
3. **IoT y Cómputo en el Borde (*Edge Computing*):** **WebAssembly (Wasm)** tendrá su mayor expansión en este segmento. Su peso en kilobytes, independencia de arquitectura (`ARM`/`x86`) y arranque en microsegundos lo hacen ideal para nodos CDN y dispositivos de borde, conviviendo con distribuciones ligeras de Kubernetes como **k3s**.
4. **Aplicaciones heredadas (*Legacy*):** Seguirán ejecutándose en **máquinas virtuales tradicionales**, pero con una migración sostenida desde suites propietarias costosas hacia hipervisores *open-source* basados en **KVM (Proxmox VE)** o hipervisores cloud dedicados como **AWS Nitro** (AWS, 2026).

En el contexto de **México**, estas tendencias globales tienen un impacto directo. La consolidación de regiones de nube pública en **Querétaro** —como AWS México Central (`mx-central-1`), Microsoft Azure (`Mexico Central`), Google Cloud (`northamerica-south1`) y Oracle Cloud (`mx-queretaro-1`)— ofrece a las empresas mexicanas infraestructura local con baja latencia y residencia de datos en territorio nacional (AWS, 2025). Para las organizaciones mexicanas sujetas a normativas de protección de datos (LFPDPPP) y regulación financiera, combinar las regiones en Querétaro con tecnologías abiertas como Proxmox VE, contenedores y Kubernetes permite modernizar su infraestructura sin depender de licencias propietarias prohibitivas.

Para los **ingenieros egresados de la ESCOM del Instituto Politécnico Nacional (IPN)**, este escenario exige dominar los fundamentos de los sistemas distribuidos: aislamiento en el kernel de Linux, redes virtuales, automatización declarativa, seguridad y *FinOps*. Comprender cuándo una carga requiere el aislamiento de una VM o un TEE confidencial, cuándo conviene la densidad de un contenedor multi-etapa en Kubernetes y cuándo aprovechar la velocidad de microsegundos de una microVM o de WebAssembly será la competencia clave para liderar la transformación tecnológica del país.

---

## 7. Conclusiones del equipo

* **Israel Márquez Cárdenas:** La evolución desde las máquinas virtuales tradicionales hacia los contenedores y la orquestación con Kubernetes demuestra cómo el diseño de sistemas distribuidos busca minimizar la sobrecarga de infraestructura sin sacrificar la confiabilidad. Al implementar construcciones *multi-stage* en Docker logramos reducir el tamaño de una imagen de 433 MB a solo 14.8 MB (−96.58 %), comprobando en la práctica que optimizar las capas de construcción impacta directamente en la velocidad de despliegue y en la reducción de la superficie de ataque en entornos de nube.
* **Esaul Tellez de la Cruz:** La experimentación práctica con Docker Compose y con el clúster local de Kubernetes mediante Kind permitió contrastar la orquestación local frente a la orquestación de producción. Observar cómo el controlador de un `Deployment` detecta la eliminación abrupta de un pod y restablece el servicio en ~3 segundos mediante su bucle de reconciliación, o cómo ejecuta un *rolling update* y un *rollback* sin interrumpir el servicio expuesto por el `NodePort`, materializa los conceptos de alta disponibilidad y tolerancia a fallas que estudiamos teóricamente en los SLAs y SLOs del curso.
* **Salvador Sandoval Garibay:** El análisis del mercado actual tras la adquisición de VMware por Broadcom y el estudio de tecnologías emergentes como las microVMs (Firecracker), WebAssembly y el *Confidential Computing* evidencian que las decisiones de arquitectura nunca son puramente técnicas, sino también económicas y de seguridad. Para las empresas en México que hoy cuentan con regiones cloud en Querétaro, contar con ingenieros capaces de evaluar objetivamente alternativas *open-source* como Proxmox VE, Podman o Kubernetes es indispensable para evitar el bloqueo de proveedor (*vendor lock-in*) y mantener costos sostenibles.

---

## 8. Sección obligatoria: «Uso de IA»

* **Herramienta utilizada:** Gemini (Google) / ChatGPT (OpenAI).
* **Finalidad y alcance del apoyo:** Se utilizó como asistente para estructurar el formato del reporte en Markdown siguiendo el estándar de las prácticas anteriores del repositorio, verificar la sintaxis de los manifiestos de Kubernetes y Dockerfiles, y contrastar fuentes periodísticas y técnicas actualizadas (2024–2026) sobre el caso Broadcom-VMware y la encuesta anual de la CNCF. Todas las pruebas de contenedores, compilación de imágenes *multi-stage*, despliegue de Flask con PostgreSQL en Docker Compose, creación del clúster Kind, simulaciones de falla y capturas de pantalla fueron ejecutadas y verificadas directamente en el equipo local por los integrantes del Equipo 8.

---

## 9. Referencias bibliográficas (APA 7.ª ed.)

1. Amazon Web Services. (2025). *Firecracker — Lightweight Virtualization for Serverless Computing*. https://firecracker-microvm.github.io/
2. Amazon Web Services. (2025). *AWS Global Infrastructure: Regions and Availability Zones (AWS Mexico Central `mx-central-1`)*. https://docs.aws.amazon.com/global-infrastructure/latest/regions/doc-history.html
3. Amazon Web Services. (2026). *Amazon EKS Pricing*. https://aws.amazon.com/eks/pricing/
4. Amazon Web Services. (2026). *The Security Design of the AWS Nitro System* [Whitepaper]. https://docs.aws.amazon.com/pdfs/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.pdf
5. Ars Technica. (2025, septiembre). *35 percent of VMware workloads expected to migrate elsewhere by 2028 (Gartner prediction)*. https://arstechnica.com/information-technology/2025/09/35-percent-of-vmware-workloads-expected-to-migrate-elsewhere-by-2028/
6. Blockbridge. (2025). *Proxmox vs. VMware ESXi: An NVMe/TCP Performance Comparison (56 of 57 benchmarks)*. https://kb.blockbridge.com/technote/proxmox-vs-vmware-nvmetcp/
7. Broadcom Inc. (2023, 22 de noviembre). *Broadcom Completes Acquisition of VMware* [Comunicado de prensa]. https://investors.broadcom.com/news-releases/news-release-details/broadcom-completes-acquisition-vmware
8. Cloud Native Computing Foundation [CNCF]. (2026, enero). *CNCF Annual Cloud Native Survey 2025*. https://www.cncf.io/wp-content/uploads/2026/01/CNCF_Annual_Survey_Report_final.pdf
9. Docker Inc. (2025). *Docker Documentation: Multi-stage builds & Rootless mode*. https://docs.docker.com/engine/security/rootless/
10. Fermyon Technologies. (2025). *Spin 3.0 — Serverless WebAssembly & SpinKube Documentation*. https://developer.fermyon.com/spin/v3
11. Instituto Politécnico Nacional [IPN - ESCOM]. (2026). *Práctica 5: Virtualización en el Cómputo en la Nube* [Guía de laboratorio de Sistemas Distribuidos].
12. Kubernetes. (2025). *Kubernetes Documentation: Workloads, Pods, and Deployments (v1.35+)*. https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
13. Microsoft Learn. (2026). *Azure Confidential Virtual Machines Overview (AMD SEV-SNP & Intel TDX)*. https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-overview
14. Microsoft Learn. (2026). *Free and Standard pricing tiers for Azure Kubernetes Service (AKS)*. https://learn.microsoft.com/azure/aks/free-standard-pricing-tiers
15. Network World. (2025). *Dutch court forces Broadcom to support VMware migration after 85% price-hike backlash (Rijkswaterstaat case)*. https://www.networkworld.com/article/4015489/dutch-court-forces-broadcom-to-support-vmware-migration-after-85-price-hike-backlash.html
16. Oracle Cloud Infrastructure. (2025). *OCI Kubernetes Engine (OKE) Basic and Enhanced Clusters & Always Free Resources*. https://www.oracle.com/cloud/free/
17. Podman. (2025). *Podman Documentation — Daemonless and Rootless Containers*. https://podman.io/docs
18. Proxmox Server Solutions. (2025). *Proxmox Virtual Environment (Proxmox VE) Documentation*. https://pve.proxmox.com/wiki/Main_Page

---

## 10. Tabla de contribución del equipo

| Sección / Actividad | Responsable principal | Entregables principales | Aportación |
| :--- | :--- | :--- | :---: |
| **Actividad 1 (Máquinas Virtuales) y Estructuración del Reporte** | Israel Márquez Cárdenas | • Creación y documentación de la VM Ubuntu Server 24.04 LTS en VirtualBox 7.2 (snapshots, recursos en caliente/frío, exportación `.ova` y preguntas de reflexión).<br>• Estructuración e integración general del reporte paso a paso en `practicas/P05/README.md` y consolidación de conclusiones y referencias APA. | 33.3 % |
| **Actividades 2 y 3 (Docker, Compose y Kubernetes)** | Esaul Tellez de la Cruz | • Implementación de Dockerfiles (`web`, `multistage` en Go single vs. multi-stage) y aplicación multi-contenedor Flask + PostgreSQL con Docker Compose.<br>• Despliegue y pruebas en clúster Kubernetes con Kind (`deployment.yaml`, `service.yaml`, escalado, simulación de falla *self-healing* y *rolling update/rollback*).<br>• Capturas de pantalla de terminal y navegador (`evidencias/`) y respuestas de reflexión de Actividades 2 y 3. | 33.4 % |
| **Actividades 4 y 5 (Comparativa, Caso Broadcom y Ensayo)** | Salvador Sandoval Garibay | • Investigación y llenado de la Tabla 1 (VM, Contenedor, MicroVM, Wasm, Unikernel) y Tabla 2 (Impacto Broadcom-VMware, benchmarks de Proxmox VE, litigio en Países Bajos y estrategia de CTO).<br>• Respuestas a las preguntas de análisis de la Actividad 4 (Kubernetes vs. Swarm, Wasm/WASI y *Confidential Computing*).<br>• Redacción del ensayo integrador de la Actividad 5 contextualizado a las regiones de México (Querétaro) y al perfil del ingeniero de ESCOM-IPN. | 33.3 % |
