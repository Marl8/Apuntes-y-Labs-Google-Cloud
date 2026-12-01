# Implementa canalizaciones de CI/CD en Google Cloud

## Situación del desafío

Comenzaste a trabajar como ingeniero de la nube en Jooli Inc. La nueva gerencia decidió modernizar la empresa y cree que lo mejor es reemplazar por completo sus sistemas heredados por infraestructura administrada, y canalizaciones automatizadas de integración y entrega. Te asignaron la tarea de encontrar y probar las mejores herramientas y servicios para lograrlo.

Al final del día, la gerencia desea ver una prueba de concepto que pueda abordar todo lo siguiente:

- Imágenes de contenedor almacenadas en un registro seguro y confiable.
- Análisis automático de imágenes de contenedor con informes detallados sobre vulnerabilidades de seguridad.
- Una aplicación web de prueba que se ejecute en una infraestructura administrada.
- Una canalización de CI/CD definida como código para eliminar errores manuales.
- Es una forma confiable, fácil y rápida de implementar código y ascenderlo a un entorno similar al de producción o revertirlo si es necesario.

Se espera que ayudes a administrar la infraestructura de nube y las herramientas de implementación en Jooli. Entre tus tareas frecuentes se encuentra el aprovisionamiento de recursos para los proyectos y la implementación de nuevos productos y servicios para garantizar que Jooli Inc. se modernice de manera eficaz y siga las prácticas recomendadas.

Se espera que tengas las habilidades y el conocimiento necesarios para realizar estas tareas, por lo que no se te proporcionarán guías paso a paso.

Estas son algunas pautas de Jooli Inc. que debes seguir:

- Crea todos los recursos en la región <filled in at lab start>, a menos que se indique lo contrario.
- Usa la VPC predeterminada del proyecto.
- Asigna tamaños de recursos rentables. Ten cuidado porque los proyectos se supervisan y el uso excesivo de recursos dará como resultado la finalización del proyecto que los contiene, es decir, posiblemente el tuyo. Esta es la orientación que el equipo de supervisión está dispuesto a compartir. A menos que se indique lo contrario, utiliza los tipos de máquina predeterminados.

## Tarea 1: Trabajo previo: Configura el entorno, habilita las APIs y crea clústeres

1. Variables de entorno

````bash
export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
export REGION=<REGION>
export ZONE=${REGION}-a
gcloud config set compute/region $REGION
gcloud config set compute/zone $ZONE
````
2. Habilitar APIs y verificar permisos IAM de la cuenta de servicio predeterminada de Compute Engine (``roles/clouddeploy.jobRunner`` y ``roles/container.developer``):

````bash
gcloud services enable \
  container.googleapis.com \
  clouddeploy.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com

gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com AND (bindings.role:roles/clouddeploy.jobRunner OR bindings.role:roles/container.developer)" \
  --format="table(bindings.role)"
````
3. Bucket de Cloud Build y repositorio Docker en Artifact Registry:

````bash
gcloud storage buckets create gs://${PROJECT_ID}_cloudbuild \
  --project=$PROJECT_ID \
  --location=$REGION
````
4. Clústeres GKE de una sola zona y un nodo

````bash
gcloud container clusters create cd-staging \
  --zone=$ZONE \
  --node-locations=$ZONE \
  --num-nodes=1 \
  --async

gcloud container clusters create cd-production \
  --zone=$ZONE \
  --node-locations=$ZONE \
  --num-nodes=1 \
  --async
````

## Tarea 2: Compila las imágenes y súbelas al repositorio

1. Clonar y posicionarse en el directorio base:

````bash
cd ~/
git clone https://github.com/GoogleCloudPlatform/cloud-deploy-tutorials.git
cd cloud-deploy-tutorials
git checkout c3cae80 --quiet
cd tutorials/base
````
2. Generar ``web/skaffold.yaml`` y compilar con Skaffold usando la ruta completa del repositorio


````bash
envsubst < clouddeploy-config/skaffold.yaml.template > web/skaffold.yaml
cat web/skaffold.yaml

cd web
skaffold build --interactive=false \
  --default-repo ${REGION}-docker.pkg.dev/${PROJECT_ID}/cicd-challenge \
  --file-output artifacts.json
cd ..
````

## Tarea 3: Crea la canalización de entrega

1. Preparar y aplicar la canalización ``web-app``:

````bash
cp clouddeploy-config/delivery-pipeline.yaml.template clouddeploy-config/delivery-pipeline.yaml
sed -i "s/targetId: staging/targetId: cd-staging/" clouddeploy-config/delivery-pipeline.yaml
sed -i "s/targetId: prod/targetId: cd-production/" clouddeploy-config/delivery-pipeline.yaml
sed -i "/targetId: test/d" clouddeploy-config/delivery-pipeline.yaml

gcloud config set deploy/region $REGION
gcloud beta deploy apply --file=clouddeploy-config/delivery-pipeline.yaml
gcloud beta deploy delivery-pipelines describe web-app
````

2. Verificar que ambos clústeres estén RUNNING, configurar contextos y crear el namespace:

````bash
export ZONE=$(gcloud config get-value compute/zone)
# If empty, infer it from the existing clusters:
if [ -z "$ZONE" ]; then
  export ZONE=$(gcloud container clusters list --format="value(location)" | head -n 1)
fi
gcloud container clusters list --format="table(name,location,status)"
````
3. Fetch credentials, rename contexts, and apply the namespace

````bash
CONTEXTS=(cd-staging cd-production)
for CONTEXT in ${CONTEXTS[@]}
do
  gcloud container clusters get-credentials ${CONTEXT} --zone ${ZONE}
  kubectl config rename-context gke_${PROJECT_ID}_${ZONE}_${CONTEXT} ${CONTEXT}
  kubectl --context ${CONTEXT} apply -f kubernetes-config/web-app-namespace.yaml
done
````
4. Generar y aplicar los archivos de destino (``target-cd-staging.yaml`` y ``target-cd-production.yaml``):

````bash
envsubst < clouddeploy-config/target-staging.yaml.template > clouddeploy-config/target-cd-staging.yaml
envsubst < clouddeploy-config/target-prod.yaml.template > clouddeploy-config/target-cd-production.yaml

sed -i "s/staging/cd-staging/" clouddeploy-config/target-cd-staging.yaml
sed -i "s/prod/cd-production/" clouddeploy-config/target-cd-production.yaml

gcloud beta deploy apply --file=clouddeploy-config/target-cd-staging.yaml
gcloud beta deploy apply --file=clouddeploy-config/target-cd-production.yaml
gcloud beta deploy targets list
````
## Tarea 4: Crea una versión

1. Desde ``~/cloud-deploy-tutorials/tutorials/base``:

````bash
gcloud beta deploy releases create web-app-001 \
  --delivery-pipeline=web-app \
  --region=$REGION \
  --source=web/ \
  --build-artifacts=web/artifacts.json

gcloud beta deploy rollouts list \
  --delivery-pipeline=web-app \
  --release=web-app-001
````

## Tarea 5: Asciende tu aplicación a producción

1. Promover desde ``cd-staging`` a ``cd-production``:

````bash
gcloud beta deploy releases promote \
  --delivery-pipeline=web-app \
  --release=web-app-001 \
  --region=$REGION \
  --to-target=cd-production
````
2. Aprobar el rollout en cd-production (si el destino de producción tiene aprobación habilitada, el rollout quedará en estado pendiente de aprobación hasta que se apruebe):


````bash
gcloud beta deploy rollouts list \
  --delivery-pipeline=web-app \
  --release=web-app-001 \
  --to-target=cd-production

gcloud beta deploy rollouts approve <ROLLOUT_ID> \
  --delivery-pipeline=web-app \
  --release=web-app-001 \
  --region=$REGION
````

***NOTA: (Reemplaza <ROLLOUT_ID> por el nombre del rollout en cd-production obtenido con rollouts list, o apruébalo directamente desde Cloud Deploy > Delivery pipelines > web-app en la consola).***

## Tarea 6: Realiza un cambio en la aplicación y vuelve a implementarla

1. Editar la línea 24 de web/leeroy-app/app.go para que escriba ``"leeroooooy app v2!!\n"``:

````bash
sed -i '24s/.*/\tfmt.Fprintf(w, "leeroooooy app v2!!\\n")/' web/leeroy-app/app.go
sed -n '22,26p' web/leeroy-app/app.go
````
2. Recompilar la imagen, crear ``web-app-002`` y verificar el rollout en ``cd-staging``:

````bash
cd web
skaffold build --interactive=false \
  --default-repo ${REGION}-docker.pkg.dev/${PROJECT_ID}/cicd-challenge \
  --file-output artifacts.json
cd ..

gcloud beta deploy releases create web-app-002 \
  --delivery-pipeline=web-app \
  --region=$REGION \
  --source=web/ \
  --build-artifacts=web/artifacts.json

gcloud beta deploy rollouts list \
  --delivery-pipeline=web-app \
  --release=web-app-002
````

## Tarea 7: Revierte el cambio

1. Roll back ``cd-staging`` to ``web-app-001``

````bash
gcloud beta deploy targets rollback cd-staging \
  --delivery-pipeline=web-app \
  --region=$REGION
````
2.Verificar el rollback en ``cd-staging``

````bash
gcloud beta deploy rollouts list \
  --delivery-pipeline=web-app \
  --release=web-app-001 \
  --region=$REGION \
  --filter="targetId:cd-staging" \
  --format="table(name.basename(),release.basename(),targetId,state,createTime)"

kubectl --context cd-staging get pods -n web-app
````