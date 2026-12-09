# 📱 Sentinel: Ecosistema de Clasificación de Intenciones (Telco S.A.)

Este documento describe el flujo de trabajo (**Workflow**) integral para el procesamiento de lenguaje natural aplicado a la atención al cliente de **Telco S.A.**. El ecosistema está diseñado bajo principios de **MLOps**, asegurando que el modelo sea reproducible, optimizado y escalable.

El paso a paso para ejecutarlo en un OpenShift AI recién instalado está en [lab.md](lab.md).

---

### 🗄️ Requisito: instalar MinIO en OpenShift

Los notebooks persisten el dataset y los modelos en MinIO. Hay que desplegarlo en el clúster antes de correr el pipeline. Los manifiestos están en [`minio/`](minio/) y reproducen el despliegue de la guía [Deploy Minio in your project](https://ai-on-openshift.io/tools-and-applications/minio/minio/#deploy-minio-in-your-project).

Es la versión comunitaria de MinIO: no viene incluida en Red Hat OpenShift AI, Red Hat no le da soporte, y no debe usarse como almacenamiento de producción.

**Requisitos**

* Acceso a un clúster de OpenShift.
* Permisos de administrador sobre el namespace, o permiso para crear un proyecto.

**1. Crear el proyecto**

Si ya existe el proyecto, se puede omitir este paso. Los notebooks apuntan al Service interno `http://minio-service.telco-ai.svc.cluster.local:9000`, así que el proyecto tiene que llamarse `telco-ai`.

Con Red Hat OpenShift AI instalado, desde el dashboard: **Data Science Projects → Create Project**, y anotá el *resource name* (`telco-ai`). Sin el dashboard:

```bash
oc new-project telco-ai
```

**2. Desplegar MinIO**

En la consola de OpenShift, vista **Administrator** (no Developer), con el proyecto `telco-ai` seleccionado, usá **+ / Import YAML** y aplicá los archivos de `minio/`. Desde la terminal:

```bash
oc apply -n telco-ai -f minio/
```

| Manifiesto | Qué crea |
| :--- | :--- |
| `minio/pvc.yaml` | PVC `minio-pvc` de 20Gi (`ReadWriteOnce`) |
| `minio/secret.yaml` | Secret `minio-secret` con usuario `minio` y contraseña `minio123` |
| `minio/deployment.yaml` | Deployment `minio` (`quay.io/minio/minio:latest`, API en 9000 y consola en 9090) |
| `minio/service.yaml` | Service `minio-service` (puertos `api` 9000 y `ui` 9090) |
| `minio/routes.yaml` | Routes `minio-api` y `minio-ui`, con TLS edge |

El tamaño del disco se cambia en `minio/pvc.yaml`. El usuario y la contraseña se cambian en `minio/secret.yaml`: el usuario tiene que tener al menos 3 caracteres y la contraseña al menos 8. Esos valores tienen que coincidir con los notebooks, que usan `minio` / `minio123`.

Cuando termine, el pod `minio` tiene que estar en **Running** y tienen que existir dos routes:

* `minio-api`: acceso programático, compatible con S3.
* `minio-ui`: consola en el navegador.

**3. Crear los buckets**

Abrí la URL de la route `minio-ui` e ingresá con `minio` / `minio123`. En **Create Bucket** creá los que usa este repositorio:

* `training-data`: dataset `telco_dataset.csv`.
* `modelos-prod`: artefactos del modelo, versionados como `v1/`, `v2/`, etc.

**4. Data connection en OpenShift AI**

En el Data Science Project, **Add data connection** y completá el endpoint, las credenciales y el bucket para que coincidan con esta instancia. Esa conexión se puede usar en workbenches, model serving y la configuración del pipeline server. El notebook de despliegue espera una conexión llamada `minio-modelos-prod` sobre el bucket `modelos-prod`.

Con las URLs de las routes, MinIO puede consumirse desde otro namespace o desde fuera del clúster. Dentro del clúster, los notebooks ya usan `http://minio-service.telco-ai.svc.cluster.local:9000`.

**Desinstalar**

Borra MinIO y el contenido del PVC. Hacé un backup de los buckets antes.

```bash
oc delete -n telco-ai -f minio/
```

---

### 🗺️ Mapa del Flujo de Trabajo

El proceso se divide en cuatro etapas fundamentales que transforman datos crudos en un activo de inteligencia listo para ser consumido por el negocio.



---

### 📦 Etapa 1: Generación y Simulación de Datos
**Archivo:** `00-Generacion-Dataset.ipynb`

* **Finalidad:** Crear un entorno de entrenamiento controlado que simule la realidad operativa de la compañía.
* **Acciones Clave:**
    * Definición de las **4 categorías críticas**: *Falla Técnica, Churn (Baja), Feedback Positivo y Consultas Administrativas*.
    * Generación de un corpus sintético con lenguaje local (jerga argentina y referencias geográficas).
    * Balanceo de clases para asegurar que el modelo aprenda a identificar todas las intenciones por igual.

### 🧠 Etapa 2: Entrenamiento y Validación (Fine-Tuning)
**Archivo:** `01-Entrenamiento-BETO.ipynb`

* **Finalidad:** Especializar el modelo de lenguaje **BETO** (Spanish BERT) en el dominio específico de las telecomunicaciones.
* **Acciones Clave:**
    * **Tokenización:** Conversión del lenguaje humano a tensores numéricos procesables.
    * **Transfer Learning:** Ajuste de pesos del modelo pre-entrenado utilizando el dataset generado.
    * **Evaluación Científica:** Generación de la **Matriz de Confusión** y reportes de *Precision/Recall* para auditar la calidad de la IA.

### ⚡ Etapa 3: Optimización de Arquitectura (ONNX)
**Archivo:** `02-Convertir-a-ONNX.ipynb`

* **Finalidad:** Preparar el modelo para el alto desempeño en producción, reduciendo la latencia y el consumo de recursos.
* **Acciones Clave:**
    * **Exportación de Grafo:** Traducción del modelo de PyTorch a formato **ONNX**.
    * **Eficiencia:** Optimización de la velocidad de respuesta, permitiendo inferencias en milisegundos para integraciones con bots o dashboards en tiempo real.

### ☁️ Etapa 4: Gestión de Persistencia y Model Registry
**Archivo:** `03-Subida-MinIO.ipynb`

* **Finalidad:** Centralizar el modelo y permitir el versionado histórico en el almacenamiento de objetos.
* **Acciones Clave:**
    * **Versionado Dinámico:** Lógica automática que detecta versiones previas en el bucket y asigna una nueva etiqueta (ej: `v1`, `v2`, `v3`).
    * **Almacenamiento en S3 (MinIO):** Persistencia de los artefactos (`model.onnx`, `tokenizer.json`) en una ruta segura y accesible para el servidor de modelos.

---

### 🛠️ Cuadro de Estado del Proyecto

| Fase | Estado | Salida Técnica |
| :--- | :--- | :--- |
| **Ingesta** | ✅ Completado | `telco_dataset.csv` |
| **Entrenamiento** | ✅ Completado | `pytorch_model.bin` |
| **Optimización** | ✅ Completado | `model.onnx` |
| **Persistencia** | ✅ Completado | `vX/` en MinIO |
| **Despliegue** | ⚙️ Manual | Endpoint REST (KServe) |

---

> **💡 Nota Operativa:** > Este ecosistema permite que cualquier actualización en el dataset se traduzca automáticamente en un nuevo modelo optimizado tras ejecutar los notebooks secuencialmente. El despliegue final se realiza de forma manual actualizando el **InferenceService** para que apunte a la ruta de la última versión generada.