# Laboratorio hands-on: Sentinel en OpenShift AI

Entrená y publicá el clasificador de intenciones de **Telco S.A.** sobre un **Red Hat OpenShift AI** recién instalado. El laboratorio usa este repositorio tal como está: notebooks, pipeline de Elyra y manifiestos de MinIO.

Está escrito para alguien que entra por primera vez al dashboard. No hace falta conocer Kubernetes. Sí hace falta seguir el orden: varios nombres no se pueden cambiar después de crearlos, y el workbench tiene que crearse **después** del pipeline server.

Los procedimientos siguen la documentación de [Red Hat OpenShift AI Self-Managed 3.5](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/index). El dashboard está en inglés. En versiones 2.x el menú **Projects** se llamaba **Data Science projects**. Si un botón no coincide, usá el texto de la guía de tu versión: la idea del paso es la misma.

**Duración estimada:** 3 a 4 horas. El fine-tuning de BETO es la parte larga (descarga del modelo y 3 épocas).

**Resultado:** un modelo ONNX en MinIO y un endpoint de inferencia llamado `sentinel` en el proyecto `sentinel-telco`.

---

## Qué vas a construir

![Arquitectura del laboratorio: MinIO en telco-ai, workbench en sentinel-telco, pipeline de cuatro etapas y model serving](lab/images/lab-arquitectura.jpg)

*Diagrama de referencia. No es una captura del producto.*

| Pieza | Dónde vive | Para qué |
| :--- | :--- | :--- |
| MinIO | Proyecto `telco-ai` | Guardar el dataset y los modelos |
| Workbench JupyterLab | Proyecto `sentinel-telco` | Correr los notebooks |
| Pipeline server + Elyra | Proyecto `sentinel-telco` | Automatizar las cuatro etapas |
| Model serving (KServe) | Proyecto `sentinel-telco` | Publicar el modelo como API |

El código ya apunta a esos nombres. Si los cambiás, los notebooks no van a encontrar el storage ni el `InferenceService`.

Las cuatro categorías del modelo:

| ID | Intención | Ejemplo |
| :--- | :--- | :--- |
| 0 | Falla técnica | “No tengo internet en Lanús hace 2 días” |
| 1 | Churn (baja) | “Me quiero pasar a otra compañía” |
| 2 | Feedback positivo | “Excelente la atención en el local” |
| 3 | Administrativo | “Aumentaron la factura y nadie me avisó” |

---

## Objetivos

Al terminar vas a poder:

1. Entrar al dashboard de OpenShift AI y reconocer Projects, Connections, Pipelines, Workbenches y Deployments.
2. Instalar MinIO de laboratorio y crear los buckets que usa el repo.
3. Clonar el repositorio dentro de un workbench.
4. Entrenar BETO, convertirlo a ONNX y subirlo a MinIO, primero a mano y después con el pipeline.
5. Desplegar el modelo y comprobar que el servidor responde.

---

## Antes de empezar

Pedile a quien administra el clúster que confirme esta lista. Sin estos puntos el laboratorio se traba a mitad de camino.

- OpenShift AI está instalado y tu usuario puede entrar. Guía de instalación: [Installation and deployment of OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/installing-and-deploying-openshift-ai_install).
- Tu usuario puede crear proyectos. Si **Create project** no aparece, te falta permiso.
- El clúster sale a internet. El workbench descarga paquetes de PyPI y el modelo [dccuchile/bert-base-spanish-wwm-cased](https://huggingface.co/dccuchile/bert-base-spanish-wwm-cased). MinIO se baja de `quay.io/minio/minio`.
- Tenés la CLI `oc` instalada y alguien te pasó el comando de login. Guía: [Getting started with the OpenShift CLI](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html).
- Un administrador habilitó el **model serving platform** (KServe) y al menos un runtime que sirva ONNX: **MLServer** u **OpenVINO Model Server**. Documentación de administración: [Configuring your model-serving platform](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/configuring_your_model-serving_platform/index). En el dashboard eso se revisa en **Settings → Cluster settings → General settings** (plataforma) y **Settings → Model resources and operations → Serving runtimes** (runtimes en **Enabled**).
- GPU: el pipeline, tal como está en el repo, pide **1 GPU** en el nodo de entrenamiento. En un clúster solo con CPU el laboratorio igual se puede hacer: más abajo se pone esa GPU en 0. Si hay GPU NVIDIA y querés usarla, el administrador tiene que haber seguido [la integración de GPUs de OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_accelerators/enabling-nvidia-gpus_accelerators).

MinIO comunitario **no viene con OpenShift AI y Red Hat no le da soporte**. Sirve para este laboratorio. No lo uses como almacenamiento de producción. La guía de origen de los manifiestos es [Deploy Minio in your project](https://ai-on-openshift.io/tools-and-applications/minio/minio/#deploy-minio-in-your-project).

### Palabras que vas a ver todo el tiempo

| Palabra en el dashboard | Qué es, en criollo |
| :--- | :--- |
| Project | Una carpeta del clúster. Ahí viven el workbench, los pipelines y el modelo. El *resource name* es el nombre interno y **no se puede cambiar después**. |
| Workbench | Un escritorio JupyterLab que corre dentro del clúster, no en tu notebook. |
| Connection | Los datos de acceso a MinIO (endpoint, usuario, clave, bucket), guardados una sola vez. |
| Pipeline server | El motor que ejecuta el flujo automático. Hay que crearlo **antes** que el workbench. |
| Deployment | El modelo publicado como un servicio HTTP. |
| Route | Una URL para entrar desde el navegador. |

---

## Recorrido

![Ocho pasos: entrar, crear proyectos, instalar MinIO, crear buckets, pipeline server, workbench, entrenar y desplegar](lab/images/lab-recorrido.jpg)

*Seguí los números. El pipeline server va antes que el workbench.*

![Esquema de las zonas del dashboard: Projects, Connections, Pipelines, Workbenches y Deployments](lab/images/lab-dashboard.jpg)

*Esquema didáctico. En el producto los botones están en inglés: **Create project**, **Add connection**, **Configure pipeline server**, **Create workbench**, **Deploy model**. Cada uno está en su pestaña, no todos juntos.*

---

## Módulo 1. Entrar al dashboard

Documentación: [Logging in to OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/logging-in_get-started) y [Access the dashboard](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/accessing-the-dashboard_install).

1. Abrí la URL que te pasó el administrador. Desde OpenShift AI 3.4 tiene la forma `https://rh-ai.apps.<dominio-del-cluster>`.
2. Si no la tenés: entrá a la consola web de OpenShift, hacé clic en el lanzador de aplicaciones (la cuadrícula de nueve puntos, arriba a la derecha) y elegí **Red Hat OpenShift AI**. Con el botón derecho podés copiar la URL.
3. Pulsá **Log in with OpenShift**, elegí el proveedor de identidad (el de tu empresa, `kubeadmin` solo si estás en un lab de prueba) y entrá.
4. Tenés que ver la página **Home**.
5. Arriba a la derecha, el ícono de ayuda **?** → **About**. Anotá la versión. Este laboratorio está alineado con la documentación 3.5.

**Listo cuando:** ves **Home** y, en el menú izquierdo, **Projects**.

---

## Módulo 2. Crear los dos proyectos

Documentación: [Creating a project](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/creating-a-project_get-started).

Hacé esto dos veces. El *resource name* tiene que quedar **exactamente** como está escrito.

### 2.1 Proyecto del almacenamiento: `telco-ai`

1. **Projects → Create project**.
2. **Name:** `Telco AI`. Es solo el nombre visible.
3. **Edit resource name** y escribí `telco-ai`.
4. **Description:** `MinIO del laboratorio Sentinel`.
5. **Create**.

El resource name solo acepta minúsculas, números y guiones, empieza con una letra, termina con letra o número, y tiene como máximo 30 caracteres. `telco-ai` cumple eso.

### 2.2 Proyecto del modelo: `sentinel-telco`

1. **Create project** otra vez.
2. **Name:** `Sentinel Telco`.
3. **Edit resource name:** `sentinel-telco`.
4. **Description:** `Workbench, pipeline y serving de Sentinel`.
5. **Create**.

**Listo cuando:** en **Projects** aparecen los dos. Si el resource name quedó distinto, no lo podés corregir: borra el proyecto y crealo de nuevo antes de seguir.

---

## Módulo 3. Instalar MinIO

MinIO se instala en `telco-ai` con los manifiestos de la carpeta [`minio/`](minio/). El detalle corto también está en el [README](README.md).

### 3.1 Entrar al clúster con `oc`

En una terminal de tu máquina, no dentro del workbench (todavía no existe):

```bash
oc login --server=<api-del-cluster> -u <tu-usuario>
oc whoami
oc project telco-ai
```

`oc whoami` tiene que imprimir tu usuario. Si `oc` no existe, instala la CLI con la [guía de OpenShift](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html).

Otra forma, sin terminal: en la consola de OpenShift, vista **Administrator**, proyecto `telco-ai`, botón **+** (**Import YAML**) y pegá cada archivo de `minio/`.

### 3.2 Aplicar los manifiestos

Parado en la raíz de este repositorio:

```bash
oc apply -n telco-ai -f minio/
oc get pods,svc,route,pvc -n telco-ai
```

Qué se crea:

| Archivo | Recurso |
| :--- | :--- |
| `minio/pvc.yaml` | Disco de 20Gi, `minio-pvc` |
| `minio/secret.yaml` | Usuario `minio`, contraseña `minio123` |
| `minio/deployment.yaml` | Servidor MinIO, API 9000 y consola 9090 |
| `minio/service.yaml` | Service interno `minio-service` |
| `minio/routes.yaml` | URLs `minio-api` y `minio-ui` |

El pod `minio` tiene que llegar a `Running`. La primera vez puede tardar unos minutos mientras baja la imagen.

Si queda en `Pending`, el clúster no pudo entregar el disco de 20Gi. Un administrador tiene que mirar el StorageClass. Si queda en `ImagePullBackOff`, el clúster no llega a `quay.io`.

Anotá la URL de la consola:

```bash
oc get route minio-ui -n telco-ai -o jsonpath='{.spec.host}{"\n"}'
oc get route minio-api -n telco-ai -o jsonpath='{.spec.host}{"\n"}'
```

- `minio-ui`: la abrís en el navegador.
- `minio-api`: la van a usar las conexiones del dashboard si el endpoint interno no sirve.

### 3.3 Crear los buckets

1. Abrí `https://<host-de-minio-ui>`.
2. Usuario `minio`, contraseña `minio123`.
3. **Create Bucket** y creá estos tres, uno por uno, con los nombres tal cual:

| Bucket | Quién lo usa |
| :--- | :--- |
| `training-data` | El CSV `telco_dataset.csv` |
| `modelos-prod` | Cada versión del modelo (`v1/`, `v2/`, …) |
| `pipelines` | Artefactos del pipeline server |

El notebook de ingesta también puede crear `training-data` si no existe. `modelos-prod` y `pipelines` tienen que existir antes de desplegar y de configurar el pipeline.

**Listo cuando:** el pod está `Running`, entrás a la consola y ves los tres buckets vacíos.

Para borrar MinIO y **todos los datos** más adelante: `oc delete -n telco-ai -f minio/`.

---

## Módulo 4. Conectar OpenShift AI con MinIO

Documentación: [Adding a connection](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_on_projects/using-connections_projects) y [Object storage endpoints](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_data_in_an_s3-compatible_object_store/overview-of-object-storage-endpoints_s3).

La conexión del modelo se crea en **`sentinel-telco`**, no en `telco-ai`. El modelo se sirve en un proyecto y lee el disco del otro. Dentro del clúster eso funciona con el Service:

```text
http://minio-service.telco-ai.svc.cluster.local:9000
```

1. **Projects → sentinel-telco → Connections → Add connection**.
2. Tipo: **S3 compatible object storage**.
3. **Connection name:** `MinIO modelos prod`. Es el nombre visible.
4. **Edit resource name** y dejalo en `minio-modelos-prod`. El notebook `deploy-model.ipynb` busca exactamente ese nombre. No se puede cambiar después.
5. Completá:

| Campo | Valor |
| :--- | :--- |
| Access key | `minio` |
| Secret key | `minio123` |
| Endpoint | `http://minio-service.telco-ai.svc.cluster.local:9000` |
| Region | `us-east-1` |
| Bucket | `modelos-prod` |

6. **Create**.

Si el formulario rechaza una URL `http://`, usá la route en su lugar: `https://<host-de-minio-api>`. No agregues el nombre del bucket al final de la URL. El bucket va en el campo **Bucket**.

Estas claves son las del laboratorio. Están repetidas a propósito en los notebooks para que un clúster nuevo funcione sin editar código. No las uses fuera de este lab.

**Listo cuando:** en la pestaña **Connections** de `sentinel-telco` aparece la conexión y el resource name es `minio-modelos-prod`.

---

## Módulo 5. Configurar el pipeline server

Documentación: [Managing AI pipelines](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/managing-ai-pipelines_ai-pipelines).

Hacelo **antes** de crear el workbench. Si invertís el orden, JupyterLab no recibe solo la configuración de Elyra y hay que cargarla a mano. Lo dice la guía [Work with pipelines in JupyterLab](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/working-with-pipelines-in-jupyterlab_ai-pipelines).

1. **Projects → sentinel-telco → Pipelines**.
2. **Configure pipeline server**.
3. Object storage:

| Campo | Valor |
| :--- | :--- |
| Access key | `minio` |
| Secret key | `minio123` |
| Endpoint | `http://minio-service.telco-ai.svc.cluster.local:9000` |
| Region | `us-east-1` |
| Bucket | `pipelines` |

4. **Advanced settings → Database:** dejá **Default database on the cluster**. Red Hat lo marca solo para desarrollo y pruebas. Para este laboratorio alcanza. En producción se usa una base MySQL o MariaDB externa.
5. Confirmá. El servidor tarda varios minutos. No crees el workbench mientras dice que se está iniciando.

Si las credenciales quedan mal, OpenShift AI **no deja editarlas**. Hay que borrar el pipeline server y configurarlo de nuevo. Por eso el bucket `pipelines` tiene que existir antes de este paso.

**Listo cuando:** la pestaña **Pipelines** muestra el servidor en estado listo y ya no ofrece **Configure pipeline server** como acción pendiente.

---

## Módulo 6. Crear el workbench y clonar el repo

Documentación: [Creating a workbench and selecting an IDE](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/creating-a-workbench-select-ide_get-started) y [Using project workbenches](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_on_projects/using-project-workbenches_projects).

No uses el mosaico **Start basic workbench** de la página de inicio. Ese workbench queda fuera del proyecto y no hereda el pipeline.

1. **Projects → sentinel-telco → Workbenches → Create workbench**.
2. **Name:** `sentinel-wb`.
3. **Image:** una imagen **JupyterLab** que incluya Elyra. Sirven **Standard Data Science** o **PyTorch**. No uses **Minimal Python**, **code-server** ni **RStudio**: ahí no está el editor de pipelines. La lista oficial de imágenes con Elyra está en [Work with pipelines in JupyterLab](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/working-with-pipelines-in-jupyterlab_ai-pipelines).
4. **Hardware profile:** uno con al menos 8 GiB de memoria. BETO no entra cómodo en un perfil de 2 GiB. Si solo hay perfiles chicos, pedile al administrador uno más grande antes de entrenar.
5. **Cluster storage:** 20 GiB. Ahí quedan el código, el modelo descargado y los paquetes de `pip`.
6. En **Connections**, **Attach existing connections** y elegí la conexión de `modelos-prod`. Así el workbench recibe las variables de entorno del storage. Los notebooks de este repo igual traen el endpoint por defecto, así que el laboratorio funciona aunque este paso se pase por alto.
7. **Create workbench**. Esperá a que el estado sea **Running** y abrilo con **Open**.

La primera apertura puede tardar varios minutos.

### 6.1 Clonar el repositorio

En JupyterLab: **File → New → Terminal**.

```bash
cd /opt/app-root/src
git clone https://github.com/abelluque/training-demo.git
cd training-demo
ls
```

Tenés que ver `data-generator.ipynb`, `trainer.ipynb`, `convert-model.ipynb`, `upload-s3.ipynb`, `deploy-model.ipynb`, la carpeta `pipeline/` y la carpeta `minio/`.

En el navegador de archivos de JupyterLab, entrá a `training-demo`. Si la lista no se actualiza, el ícono de refresco.

**Listo cuando:** el workbench está **Running** y ves los notebooks del repo.

---

## Módulo 7. Camino A: correr los notebooks a mano

Hacé este camino primero. Ves cada etapa y no depende de la GPU del pipeline.

Abrí los notebooks de la **raíz** del repo, no los de `pipeline/`. Los de `pipeline/` cambian el directorio a `/opt/app-root/src` porque Elyra los ejecuta en un pod vacío. Si los corrés a mano, no van a encontrar los archivos.

En cada notebook de este módulo, antes de correr el resto, ejecutá esta celda. Jupyter a veces arranca en el home y no en la carpeta del repo.

```python
import os
os.chdir("/opt/app-root/src/training-demo")
print(os.getcwd())
```

Para correr una celda: seleccionála y **Shift+Enter**. Para correr todo: menú **Run → Run All Cells**. La primera vez va a pedir elegir el kernel. Elegí **Python 3**.

### 7.1 Generar el dataset

Archivo: `data-generator.ipynb`.

Corré la celda de código. Tiene que imprimir:

```text
Dataset 'telco_dataset.csv' generado con éxito.
```

En el navegador de archivos aparece `telco_dataset.csv` dentro de `training-demo`. Son frases de ejemplo ya etiquetadas. En un sistema real este archivo saldría de un data lake. Acá se inventa para poder entrenar sin datos de clientes.

### 7.2 Entrenar BETO

Archivo: `trainer.ipynb`.

1. Corré la celda que hace `pip install`. Instala `pyarrow`, `datasets` y `transformers`.
2. Corré la celda de entrenamiento.

Qué hace, en orden:

- Lee `telco_dataset.csv`.
- Reserva el 20 % para evaluación.
- Descarga `dccuchile/bert-base-spanish-wwm-cased` desde Hugging Face.
- Ajusta el modelo 3 épocas, con lotes de 4.
- Si el workbench tiene GPU, usa precisión mixta. Si no, entrena en CPU igual.
- Guarda el resultado en `modelo_telco_pytorch/`.

Al final tiene que verse el texto `Iniciando el Fine-tuning para Telco S.A.` y, cuando termina, la carpeta `modelo_telco_pytorch` con `config.json` y los archivos del tokenizer.

La celda siguiente arma la matriz de confusión. El título tiene que decir **Telco S.A.** Si `pip` de `seaborn` falla por red, el modelo igual ya quedó guardado. La matriz es solo la verificación visual.

**Si falla con “el archivo no existe”:** la celda `os.chdir` no se corrió, o el dataset se generó en otro directorio. Volvé a 7.1 desde esa carpeta.

**Si falla descargando el modelo:** el workbench no llega a Hugging Face. Es un tema de red del clúster, no del notebook.

### 7.3 Convertir a ONNX

Archivo: `convert-model.ipynb`.

Corré las celdas de instalación y de exportación. Tarda porque instala `optimum` y exporta el grafo.

Salida esperada: la carpeta `modelo_telco_onnx` y, dentro, `model.onnx` junto con el tokenizer. El mensaje de éxito nombra `./modelo_telco_onnx`.

### 7.4 Subir la primera versión a MinIO

Archivo: `upload-s3.ipynb`.

El notebook se conecta solo a `http://minio-service.telco-ai.svc.cluster.local:9000`, lista `modelos-prod` y sube todo `modelo_telco_onnx` a una carpeta nueva. En un bucket vacío esa carpeta es `v1`.

Tiene que imprimir algo como:

```text
✨ ¡Listo! Modelo Telco S.A. v1 desplegado en MinIO.
```

Volvé a la consola de MinIO, bucket `modelos-prod`, y confirmá que existe `v1/model.onnx`.

**Listo cuando:** ves `v1/model.onnx` en MinIO. Anotá el número de versión. Lo vas a cargar en el módulo 9.

---

## Módulo 8. Camino B: el pipeline de Elyra

Cuando el camino A ya funcionó, este módulo repite el flujo sin ir celda por celda. Podés saltearlo si solo querías publicar el modelo: con el `v1` del módulo 7 ya alcanza para el módulo 9.

![Cuatro nodos del pipeline: generate-data, training, convert-onnx y upload-s3](lab/images/lab-pipeline.jpg)

Documentación: [Run a pipeline in JupyterLab](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/working-with-pipelines-in-jupyterlab_ai-pipelines) y la introducción [Working with AI pipelines](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/pr01).

El archivo es `pipeline/sentinel.pipeline`. Los notebooks que encadena están al lado:

| Orden | Notebook | Qué deja |
| :--- | :--- | :--- |
| 1 | `pipeline/generate-data.ipynb` | `telco_dataset.csv` en el bucket `training-data` |
| 2 | `pipeline/training.ipynb` | `modelo_pytorch.tar.gz` |
| 3 | `pipeline/convert-onnx.ipynb` | `modelo_onnx.tar.gz` |
| 4 | `pipeline/upload-s3.ipynb` | `vN/` en `modelos-prod` y el archivo `deployed_version.txt` |

Esos notebooks leen `S3_ENDPOINT`, `S3_ACCESS_KEY` y `S3_SECRET_KEY`. Si no están definidas, usan el Service de `telco-ai` y las claves `minio` / `minio123`. No hace falta cargar variables para este laboratorio.

### 8.1 Abrir el pipeline

1. En el navegador de JupyterLab, abrí `training-demo/pipeline/sentinel.pipeline`.
2. Se abre el **Pipeline Editor**, con cuatro cajas unidas de arriba hacia abajo.
3. En la barra izquierda, el ícono **Runtimes**. Tiene que haber una configuración creada sola, porque el pipeline server existía antes que el workbench. Si la lista está vacía, el workbench se creó demasiado pronto: seguí el apartado de problemas, al final.

### 8.2 Quitar la GPU si el clúster no tiene

El nodo `training.ipynb` está guardado con 1 GPU y una toleration `nvidia.com/gpu`. En un clúster sin GPU ese pod queda `Pending` para siempre.

1. Hacé doble clic en el nodo `training.ipynb` (o clic derecho → propiedades del nodo).
2. Poné el número de GPUs en **0**.
3. Borrá la toleration cuya clave es `nvidia.com/gpu`.
4. Guardá el pipeline (**File → Save Pipeline** o Ctrl+S).

Si el clúster sí tiene una GPU ya habilitada en OpenShift AI, dejá el 1.

### 8.3 Ejecutar

1. En el editor, **Run Pipeline**.
2. El nombre se completa solo (`sentinel`).
3. En **Runtime Configuration** elegí la runtime del proyecto.
4. **OK**.

El seguimiento no queda en Jupyter. Volvé al dashboard: **Projects → sentinel-telco → Pipelines** (o **Experiments**, según la versión) y abrí la corrida. Cada nodo pasa de pendiente a running y después a succeeded.

La primera corrida es lenta: cada nodo instala paquetes y el de entrenamiento vuelve a bajar BETO.

Al terminar, MinIO tiene una versión nueva en `modelos-prod` (`v2` si el camino A ya había creado `v1`). En el bucket `pipelines` aparecen los artefactos de la corrida. Eso es normal.

**No corras estos cuatro notebooks con Run All dentro del workbench.** Están escritos para que Elyra les pase el `.tar.gz` de un nodo al siguiente.

---

## Módulo 9. Publicar el modelo

Documentación para seguir en paralelo, con capturas oficiales del producto:

- [Deploying models](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploying_models/deploying_models)
- [Storing models](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploying_models/deploying-models_rhoai-user)
- Tutorial de Red Hat, el mismo asistente con un modelo ONNX: [Deploying and testing a model](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/openshift_ai_tutorial_-_fraud_detection_example/t-fdt-deploying-and-testing-a-model)

El tutorial de fraude usa OpenVINO y por eso el archivo tiene que estar en una subcarpeta numérica (`.../1/model.onnx`). Este repositorio sube `model.onnx` **directo** en `v1/`. Esa forma la consume **MLServer**. Elegí el runtime según cómo quedó el archivo.

### 9.1 Elegir el runtime

Mirá el bucket `modelos-prod` en la consola de MinIO.

**Opción recomendada para este repo (MLServer).** El archivo está en `v1/model.onnx`. En el asistente vas a elegir el runtime **MLServer**, framework `onnx-1`, y el path `v1`. El administrador tiene que haber dejado ese runtime en **Enabled**.

**Opción OpenVINO.** Solo si preferís el runtime que el tutorial de Red Hat selecciona solo. Antes de desplegar, en MinIO copiá el archivo a una subcarpeta `1`:

- origen: `modelos-prod/v1/model.onnx`
- destino: `modelos-prod/v1/1/model.onnx`

En el asistente el path sigue siendo `v1` (la carpeta de la versión, no la carpeta `1`). OpenVINO agrega ese `1` por su cuenta. El detalle del layout está en el [tutorial de fraude](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/openshift_ai_tutorial_-_fraud_detection_example/t-fdt-deploying-and-testing-a-model).

### 9.2 Desplegar

1. **Projects → sentinel-telco → Deployments → Deploy model**.
2. **Model location:** la conexión que ya existe. Tiene que ser la de resource name `minio-modelos-prod`.
3. **Path:** `v1`, o el `vN` que haya quedado como última versión. Sin barra final.
4. **Model type:** **Predictive model**.
5. **Next**.
6. **Model deployment name:** `sentinel`. El notebook de actualización busca ese nombre. Si la pantalla separa display name y resource name, el resource name también tiene que ser `sentinel`.
7. **Hardware profile:** el más chico de CPU alcanza para este modelo.
8. **Model framework:** `onnx - 1` (o el equivalente ONNX de la lista).
9. **Serving runtime:** **MLServer** si el archivo está en `v1/model.onnx`. **OpenVINO Model Server** solo si creaste `v1/1/model.onnx`.
10. **Next** en advanced. Dejá la autenticación por token **apagada** en este laboratorio, para poder probar con `curl`. Si más adelante la prendés, el dashboard te muestra el token y sin él vas a recibir `401`.
11. Revisá y **Deploy**.

El deployment pasa por `Pending` y tiene que llegar a un estado disponible (punto verde o **Started** / **Loaded**, según la versión). La primera vez baja la imagen del runtime.

### 9.3 Probar que responde

En **Deployments**, copiá el **Inference endpoint**. Si solo ves un enlace **Internal endpoint details**, abrilo y copiá el `restUrl`.

Desde una terminal del workbench, reemplazando la URL:

```bash
curl -sk "https://<endpoint-que-copiaste>/v2/models/sentinel"
```

Si el endpoint ya incluye el path del modelo, no lo dupliques: probá primero la URL tal cual y después la variante `/v2/models/sentinel`.

Una respuesta JSON con el nombre del modelo significa que el servidor cargó el archivo. Un `404` en la raíz de la URL, sin el path `/v2/models/...`, también es habitual: la raíz no es la API. Un `401` significa que la autenticación quedó prendida.

Clasificar una frase exige tokenizarla con el mismo tokenizer de BETO y mandar `input_ids` y `attention_mask`. Eso ya no es “ver si el servidor está vivo”; es una llamada de inferencia. El patrón de prueba con `curl` está en el [paso Test the model API del tutorial de fraude](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/openshift_ai_tutorial_-_fraud_detection_example/t-fdt-deploying-and-testing-a-model). Los nombres de los tensores de este modelo son los de un BERT de clasificación, no los del modelo de fraude de ese tutorial.

**Listo cuando:** el deployment `sentinel` figura disponible y `curl` a `/v2/models/sentinel` devuelve JSON.

---

## Módulo 10. Publicar una versión nueva

`deploy-model.ipynb` no crea el servicio. Lo actualiza. Por eso el módulo 9 va primero.

El notebook:

1. Lista `modelos-prod` y se queda con la versión más alta (`v2`, `v3`, …).
2. Hace un patch del `InferenceService` `sentinel` en el namespace `sentinel-telco`.
3. Le pone `storage.path` en esa versión y `storage.key` en `minio-modelos-prod`.

Abrilo en el workbench, corré la celda `os.chdir` del módulo 7 y después **Run All**.

Salida esperada:

```text
📦 Detectada versión más reciente en S3: v2
🔄 Aplicando patch al InferenceService 'sentinel' en el namespace 'sentinel-telco'...
🚀 ¡Éxito! El servidor de Sentinel ahora apunta a la ruta: v2/
```

El número tiene que ser el que viste en MinIO.

### Si aparece un 403

El workbench no tiene permiso para modificar el `InferenceService`. Hay que dárselo con un usuario administrador de OpenShift. Primero averiguá el nombre de la cuenta de servicio del pod:

```bash
oc get pods -n sentinel-telco -o custom-columns=POD:.metadata.name,SA:.spec.serviceAccountName
```

La cuenta del workbench es la del pod de Jupyter, no la de MinIO ni la del modelo. Después, como administrador:

```bash
oc adm policy add-role-to-user edit \
  system:serviceaccount:sentinel-telco:<nombre-de-la-cuenta> \
  -n sentinel-telco
```

Volvé a correr el notebook. Este permiso deja que el workbench edite recursos de ese proyecto. En un clúster compartido, el administrador puede preferir hacer el cambio de versión desde **Deployments** en el dashboard y no dar el rol `edit`.

---

## Cuando algo no sale

| Qué ves | Qué está pasando | Qué hacer |
| :--- | :--- | :--- |
| No aparece **Create project** | Tu usuario no puede crear proyectos | Pedí el permiso. Guía: [Creating a project](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/creating-a-project_get-started). |
| El pod `minio` queda `Pending` | No hay disco de 20Gi | Un administrador revisa el StorageClass. Podés bajar el tamaño en `minio/pvc.yaml` si el clúster solo ofrece discos chicos, y volver a aplicar. |
| `ImagePullBackOff` en MinIO | No llega a `quay.io` | El clúster necesita salida a internet o un mirror de esa imagen. |
| Workbench en `Starting` mucho rato | Está bajando la imagen o no hay recursos | En la consola de OpenShift, proyecto `sentinel-telco`, mirá los eventos del pod. |
| `FileNotFoundError: telco_dataset.csv` | El kernel no está en la carpeta del repo | Corré la celda `os.chdir("/opt/app-root/src/training-demo")` y repetí el notebook desde el principio. |
| Error al bajar BETO o al hacer `pip install` | Sin salida a Hugging Face o PyPI | Tema de red. No se arregla cambiando el notebook. |
| El nodo `training` del pipeline queda `Pending` | Sigue pidiendo 1 GPU | Módulo 8.2: GPU en 0 y sin toleration `nvidia.com/gpu`. |
| Elyra no tiene runtime | El workbench se creó antes que el pipeline server | Borrá el workbench y crealo de nuevo, o cargá la runtime a mano como dice [Create a runtime configuration](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/working-with-pipelines-in-jupyterlab_ai-pipelines). |
| El pipeline server no arranca y no deja corregir las claves | Las conexiones del pipeline server no se editan | Borralo y crealo de nuevo con el bucket `pipelines` ya creado. |
| El modelo queda en error y el log dice que no encuentra `model.onnx` | El runtime no coincide con la carpeta | MLServer espera `vN/model.onnx`. OpenVINO espera `vN/1/model.onnx`. Módulo 9.1. |
| `deploy-model.ipynb` imprime 403 | Falta el rol `edit` | Módulo 10. |
| `curl` devuelve 401 | El deployment tiene token | Apagá la autenticación para el lab, o mandá el token que muestra el dashboard. |

---

## Cierre

Marcá cada ítem.

- [ ] Entré al dashboard y vi la versión en **? → About**.
- [ ] Existen los proyectos `telco-ai` y `sentinel-telco`, con esos resource names.
- [ ] El pod `minio` está `Running` y entré a `minio-ui`.
- [ ] Existen los buckets `training-data`, `modelos-prod` y `pipelines`.
- [ ] En `sentinel-telco` la conexión tiene resource name `minio-modelos-prod`.
- [ ] El pipeline server está listo y el workbench se creó **después**.
- [ ] Cloné `training-demo` en `/opt/app-root/src/training-demo`.
- [ ] `data-generator.ipynb` generó `telco_dataset.csv`.
- [ ] `trainer.ipynb` dejó la carpeta `modelo_telco_pytorch`.
- [ ] `convert-model.ipynb` dejó `modelo_telco_onnx/model.onnx`.
- [ ] `upload-s3.ipynb` creó `v1/` (o la versión que corresponda) en `modelos-prod`.
- [ ] El deployment `sentinel` está disponible y `/v2/models/sentinel` responde JSON.
- [ ] Opcional: el pipeline `sentinel.pipeline` terminó en verde y hay una versión nueva en MinIO.

---

## Documentación oficial usada en este laboratorio

Red Hat OpenShift AI Self-Managed 3.5:

- [Getting started](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/index)
- [Logging in](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/logging-in_get-started)
- [Access the dashboard](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/accessing-the-dashboard_install)
- [Installing OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/installing-and-deploying-openshift-ai_install)
- [Creating a project](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/creating-a-project_get-started)
- [Creating a workbench](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/getting_started_with_red_hat_openshift_ai_self-managed/creating-a-workbench-select-ide_get-started)
- [Using project workbenches](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_on_projects/using-project-workbenches_projects)
- [Connections](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_on_projects/using-connections_projects)
- [Object storage endpoints](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_data_in_an_s3-compatible_object_store/overview-of-object-storage-endpoints_s3)
- [Managing AI pipelines](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/managing-ai-pipelines_ai-pipelines)
- [Pipelines in JupyterLab (Elyra)](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/working-with-pipelines-in-jupyterlab_ai-pipelines)
- [Configuring the model-serving platform](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/configuring_your_model-serving_platform/index)
- [Deploying models](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploying_models/deploying_models)
- [Tutorial: desplegar y probar un modelo ONNX](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/openshift_ai_tutorial_-_fraud_detection_example/t-fdt-deploying-and-testing-a-model)
- [Enable NVIDIA GPUs](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_accelerators/enabling-nvidia-gpus_accelerators)

OpenShift Container Platform:

- [OpenShift CLI (`oc`)](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html)

MinIO en este laboratorio no es un componente de Red Hat. Los manifiestos salen de [AI on OpenShift: Deploy Minio in your project](https://ai-on-openshift.io/tools-and-applications/minio/minio/#deploy-minio-in-your-project).
