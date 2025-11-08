# 🩸 Blood Banking System — Kubernetes + Ansible Deployment

This repository automates the deployment of a fullstack Blood Banking System using:
- **Kubernetes** for orchestration
- **Ansible** for automation
- **Docker** for containerization

## 🚀 Steps to Deploy

1. Clone the repo  
   ```bash
   git clone https://github.com/your-username/blood-bank-k8s-ansible.git
   cd blood-bank-k8s-ansible
   ```

2. Configure your DockerHub username in the Ansible roles.

3. Run the playbook:
   ```bash
   ansible-playbook -i ansible/inventory ansible/playbook.yml
   ```

4. Verify Kubernetes deployments:
   ```bash
   kubectl get pods,svc
   ```

Frontend will be available via **LoadBalancer IP** or **Ingress URL**.
