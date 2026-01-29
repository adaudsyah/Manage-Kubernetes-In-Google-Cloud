# MANAGE KUBERNETES IN GOOGLE CLOUD  
  
## TASK 1. CREATE A GKE CLUSTER  
  
\# Environment variables.  
export REPO_NAME=demo-repo  
export CLUSTER_NAME=hello-world-3a3c  
export ZONE=us-east4-a  
export NAMESPACE=gmp-mw85  
export INTERVAL=45s  
export SERVICE_NAME=helloweb-service-iqjm  
export PROJECT_ID=qwiklabs-gcp-00-ef90497ac793  
  
\# Set configuration.  
gcloud auth login  
gcloud config set project $PROJECT_ID  
  
\# Enable API.  
gcloud services enable container.googleapis.com  
  
### Create cluster.  
gcloud container clusters create $CLUSTER_NAME \\  
    --zone $ZONE \\  
    --release-channel regular \\  
    --cluster-version 1.30.5 \\  
    --enable-autoscaling \\  
    --num-nodes 3 \\  
    --min-nodes 2 \\  
    --max-nodes 6  
  
\# Verify cluster.  
gcloud container clusters describe $CLUSTER_NAME \\  
--zone $ZONE  
  
#TASK 2. ENABLE MANAGED PROMETHEUS ON THE GKE CLUSTER  
  
\# Configure Prometheus.  
gcloud container clusters update $CLUSTER_NAME \\  
    --zone $ZONE \\  
    --enable-managed-prometheus  
  
\# Create namespace.  
kubectl create namespace $NAMESPACE  
  
\# Deploy app.  
gsutil cp gs://spls/gsp510/prometheus-app.yaml .  
  
### Update prometheus-app.yaml:  
  
containers:  
- image: nilebox/prometheus-example-app:latest  
  name: prometheus-test  
  ports:  
  - containerPort: 8080  
    name: metrics  
  
\# Deploy the application.  
kubectl apply -f prometheus-app.yaml \\  
--namespace=$NAMESPACE  
  
\# Verify deployment.  
kubectl get pods \\  
--namespace=$NAMESPACE  
  
\# Download yaml file.  
gsutil cp gs://spls/gsp510/pod-monitoring.yaml .  
  
#Update pod-monitoring.yaml:  
  
metadata:  
  name: prometheus-test  
  labels:  
    app.kubernetes.io/name: prometheus-test  
spec:  
  selector:  
    matchLabels:  
      app: prometheus-test  
  endpoints:  
  - port: metrics  
    interval: 30s  
  
\# Apply the pod resource.  
kubectl apply -f pod-monitoring.yaml \\  
--namespace=$NAMESPACE  
  
\# Verify pod monitoring.  
kubectl get podmonitoring \\  
--namespace=$NAMESPACE  
  
## TASK 3. DEPLOY AN APPLICATION ONTO THE GKE CLUSTER  
  
\# Download manifest.  
gsutil cp -r gs://spls/gsp510/hello-app/ .  
  
\# Deploy application.  
cd hello-app/manifests  
kubectl apply -f helloweb-deployment.yaml \\  
--namespace=$NAMESPACE  
  
\# Verify deployment.  
kubectl get deployments \\  
--namespace=$NAMESPACE  
  
\# Review error.  
kubectl describe deployment helloweb \\  
--namespace=$NAMESPACE  
  
\# Enable logging for GKE cluster.  
gcloud services enable logging.googleapis.com  
  
\# Apply manifest.  
kubectl apply -f helloweb-deployment.yaml \\  
--namespace=$NAMESPACE  
  
\# Check application status.  
kubectl get services \\  
--namespace=$NAMESPACE  
  
## TASK 5. UPDATE AND RE-DEPLOY APP  
  
### Update the Deployment Manifest  
  
image: us-docker.pkg.dev/google-samples/containers/gke/hello-app:1.0  
  
\# Delete the helloweb deployment from the gmp-fdnh namespace.  
kubectl delete deployment helloweb \\  
--namespace=$NAMESPACE  
  
\# Confirm the deployment has been deleted.  
kubectl get deployments \\  
--namespace=$NAMESPACE  
  
### Deploy the Updated Manifest  
  
\# Apply the updated helloweb-deployment.yaml manifest  
kubectl apply -f helloweb-deployment.yaml \\  
--namespace=$NAMESPACE  
  
\# Verify deployment.  
kubectl get deployments \\  
--namespace=$NAMESPACE  
  
\# Check status of the pods.  
kubectl get pods \\  
--namespace=$NAMESPACE  
  
\# Navigate to the hello-app directory.  
cd hello-app  
nano main.go  
fmt.Fprintf(w, "Hello, world!\nVersion: 2.0.0\nHostname: %s", hostname)  
  
\# Authenticate Docker to your Artifact Registry  
gcloud auth configure-docker  
  
\# Build the Docker image.  
docker build -t us-east4-docker.pkg.dev/$PROJECT_ID/sandbox-repo/hello-app:v2 .  
  
\# Push the Image to Artifact Registry, push the image to your repository.  
docker push us-east4-docker.pkg.dev/$PROJECT_ID/sandbox-repo/hello-app:v2  
  
\# Edit the helloweb-deployment.yaml file to use the updated image  
nano helloweb-deployment.yaml  
  
### Update the image field to:  
  
image: us-east4-docker.pkg.dev/$PROJECT_ID/sandbox-repo/hello-app:v2  
  
\# Apply the updated manifest.  
kubectl apply -f helloweb-deployment.yaml \\  
--namespace=$NAMESPACE  
  
\# Create a LoadBalancer service named helloweb-service-sk7t  
kubectl expose deployment helloweb \\  
    --namespace=$NAMESPACE \\  
    --name=$SERVICE_NAME \\  
    --type=LoadBalancer \\  
    --port=8080 \\  
    --target-port=8080  
  
kubectl get service $SERVICE_NAME \\  
--namespace=$NAMESPACE  