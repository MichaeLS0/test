# Final Flask-MySQL CI/CD Project

This project sets up a simple CI/CD pipeline that builds a Docker image for a Flask app, pushes it to Docker Hub, and deploys it to Kubernetes via GitHub Actions.

## Docker Hub
- **Username:** `mlchaels`
- The workflow tags/pushes `mlchaels/flask-mysql:latest`

## GitHub Secrets to Create
Add these in **Settings → Secrets and variables → Actions → New repository secret**:

- `DOCKER_USERNAME` = `mlchaels`
- `DOCKER_PASSWORD` = your Docker Hub password or an access token
- `KUBECONFIG_B64` = **base64-encoded** kubeconfig (e.g., `cat ~/.kube/config | base64 -w0`)

## How it works
1. On push to `main`, GitHub Actions builds and pushes `mlchaels/flask-mysql:latest`.
2. The deployment manifest image is updated to the latest tag.
3. `kubectl apply` deploys/updates the app on your cluster.
4. `Service` type `LoadBalancer` exposes it on port 80 → 5000.

## Local Run
```bash
pip install -r requirements.txt
python app.py
# open http://localhost:5000
```

## Notes
- If your cluster uses a specific namespace or ingress, adjust the YAMLs.
- Replace the simple Flask route with your MySQL-backed logic when ready.
