# Creating Helm Repositories for Payments and Shipping Services

## Scenario

As a DevOps engineer at an e-commerce company, you manage two services: Payments and Shipping. To streamline deployment and management, we will create a Helm repository containing Helm charts for both services. We will use a dummy BusyBox image for both services to simulate their functionality.

---

### Prerequisites

* Helm installed on your system.
* A running Kubernetes cluster.
* GitHub account for hosting the Helm repo.
* kubectl configured to interact with the cluster.

---

## Step 1: Create the Helm Charts

1. **Create the directory structure:**

   ```bash
   mkdir -p CartCloud-repo/{Billing,Delivery}
   cd CartCloud
   ```

2. **Generate Helm charts for both services:**

   ```bash
   helm create Billing
   helm create Delivery
   ```

---

## Step 2: Customize the Helm Charts

### BusyBox Deployment Template:

Here is the complete deployment template file for the BusyBox service:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-{{ .Chart.Name }}
  labels:
    app: {{ .Chart.Name }}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
  template:
    metadata:
      labels:
        app: {{ .Chart.Name }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
          command: ['sh', '-c', 'echo {{ .Values.appMessage }}; sleep 3600']
          imagePullPolicy: {{ .Values.image.pullPolicy }}
```

### Payments Chart:

1. Update the `values.yaml` file in the payments chart:

   ```yaml
   image:
     repository: busybox
     tag: latest
     pullPolicy: IfNotPresent
   appMessage: "Billing Delivery"
   ```

2. Update the deployment template (`templates/deployment.yaml`):

   ```yaml
   spec:
     containers:
       - name: payments
         image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
         command: ['sh', '-c', 'echo {{ .Values.appMessage }}; sleep 3600']
   ```

### Shipping Chart:

1. Update the `values.yaml` file in the shipping chart:

   ```yaml
   image:
     repository: busybox
     tag: latest
     pullPolicy: IfNotPresent
   appMessage: "Billing Delivery"
   ```

2. Update the deployment template (`templates/deployment.yaml`):

   ```yaml
   spec:
     containers:
       - name: shipping
         image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
         command: ['sh', '-c', 'echo {{ .Values.appMessage }}; sleep 3600']
   ```

---

## Step 3: Package the Charts

1. Package the payments chart:

   ```bash
   helm package Delivery
   ```

2. Package the shipping chart:

   ```bash
   helm package Billing
   ```

3. Create an index file:

   ```bash
   helm repo index .
   ```

---

## Step 4: Host the Helm Repo on GitHub

1. **Create a new GitHub repository:**

   * Name: `CartCloud`

2. **Initialize a Git repo:**

   ```bash
   git init
   git remote add origin https://github.com/username/CartCloud.git
   ```

3. **Push the Helm charts to GitHub:**

   ```bash
   git add .
   git commit -m "Add Billing and Delivery charts"
   git push -u origin main
   ```

4. **Configure GitHub Pages:**

   * Go to the repo settings.
   * Enable GitHub Pages from the `main` branch.

---

## Step 5: Using the Helm Repo

1. **Add the Helm repo:**

   ```bash
   helm repo add myrepo https://username.github.io/CartCloud
   helm repo update
   ```

2. **Search for charts:**

   ```bash
   helm search repo myrepo
   ```

3. **Install a service (e.g., Billing):**

   ```bash
   helm install Billing-Delivery myrepo/
   ```

---
