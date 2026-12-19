<div align="center">

# 🌋 Volcano K8s HPC & AI Lab

**Orchestration et ordonnancement des workloads HPC et IA dans Kubernetes avec Volcano**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![K3s](https://img.shields.io/badge/K3s-FFC61C?style=for-the-badge&logo=k3s&logoColor=black)
![Volcano](https://img.shields.io/badge/Volcano-E5522D?style=for-the-badge&logo=cncf&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-21416B?style=for-the-badge&logo=virtualbox&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![MPI](https://img.shields.io/badge/OpenMPI-HPC-4B8BBE?style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## 📌 Contexte

Mini-projet réalisé dans le cadre de la visite industrielle au Data Center de Tunisie Telecom (**Sujet 3**).

Le scheduler par défaut de Kubernetes place les pods **un par un**. Pour un job parallèle (MPI, entraînement distribué), cela provoque des blocages et un gaspillage de ressources : quelques pods démarrent et attendent les autres indéfiniment.

**Volcano** ajoute un ordonnancement orienté *batch* : gang scheduling, files d'attente (queues), priorités et préemption.

## 🎯 Objectifs

- Déployer un cluster Kubernetes léger (K3s) de façon **reproductible** (IaC).
- Installer et configurer **Volcano**.
- Exécuter un workload **HPC** (MPI) et un workload **IA** (PyTorch distribué).
- Démontrer les politiques d'ordonnancement : **gang**, **priorité**, **préemption**.

## 🏗️ Architecture

```text
PC Windows
 └── VirtualBox
      ├── k3s-master   192.168.56.10   (2 Go RAM, 2 CPU)   control-plane
      ├── k3s-worker1  192.168.56.11   (2,5 Go RAM, 2 CPU) worker
      └── k3s-worker2  192.168.56.12   (2,5 Go RAM, 2 CPU) worker
           └── K3s v1.30.5
                └── Volcano 1.10.0 (scheduler, controllers, admission)
                     ├── Workload HPC : MPI
                     └── Workload IA  : PyTorch DDP
```

| Outil | Rôle |
|---|---|
| **Vagrant** | Crée les 3 VMs VirtualBox |
| **Ansible** (WSL) | Prépare les nœuds, installe K3s puis Volcano (via SSH) |
| **K3s** | Distribution Kubernetes légère |
| **Helm** | Installe Volcano |
| **Volcano** | Ordonnanceur batch (gang, priority, preempt) |

## 📁 Structure du dépôt

```text
volcano-k8s-hpc-ai-lab/
├── Vagrantfile                      # Définition des 3 VMs
├── ansible/
│   ├── ansible.cfg                  # Configuration Ansible
│   ├── playbook.yml                 # Playbook unique (lance tous les autres)
│   ├── inventory/
│   │   ├── hosts.yml                # Machines (master, workers)
│   │   └── group_vars/all.yml       # Variables (versions, interface réseau)
│   └── playbooks/
│       ├── 01-prepare.yml           # Préparation des nœuds (paquets, swap)
│       ├── 02-k3s.yml               # Installation du cluster K3s
│       └── 03-volcano.yml           # Installation de Helm et Volcano
├── workloads/
│   ├── hpc-mpi-job.yaml             # Job MPI simple (Hello World)
│   ├── hpc-gang-a.yaml              # Gang scheduling : job A (3 pods)
│   ├── hpc-gang-b.yaml              # Gang scheduling : job B (4 pods)
│   ├── priority-classes.yaml        # PriorityClass high / low
│   ├── hpc-prio-template.yaml       # Modèle : priorité en file d'attente
│   ├── hpc-preempt-template.yaml    # Modèle : préemption
│   ├── ai-pytorch-job.yaml          # Entraînement distribué PyTorch (démo)
│   └── ai-mnist-job.yaml            # Entraînement distribué MNIST (CNN)
└── docs/
    └── screenshots/                 # Captures pour le rapport
```

## ⚙️ Prérequis

- Windows avec **VirtualBox** et **Vagrant** (testé avec Vagrant 2.4.9)
- **WSL2** (Ubuntu) avec **Ansible**
- 8 Go de RAM libres minimum (7 Go pour les VMs)

## 🚀 Déploiement

### 1. Clé SSH (WSL)
```bash
# Crée une clé sans passphrase (lab uniquement)
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
# Copie la clé publique là où Vagrant la lira
cp ~/.ssh/id_ed25519.pub /mnt/c/volcano-lab/lab_key.pub
```

### 2. Création des VMs (PowerShell)
```powershell
# Se place dans le projet
cd C:\volcano-lab
# Crée les 3 VMs
vagrant up
```

### 3. Cluster K3s et Volcano (WSL)
```bash
# Se place dans le dossier Ansible
cd /mnt/c/volcano-lab/ansible
# Teste la connexion SSH aux 3 VMs
ansible all -m ping
# Déploie K3s et Volcano
ansible-playbook playbook.yml
# Recharge le shell (KUBECONFIG ajouté au .bashrc)
source ~/.bashrc
```

> Sur `/mnt/c`, Ansible ignore `ansible.cfg` : ajouter `export ANSIBLE_CONFIG=/mnt/c/volcano-lab/ansible/ansible.cfg` dans `~/.bashrc`.

### 4. Vérification
```bash
# 3 nœuds Ready attendus
kubectl get nodes -o wide
# 3 pods Running attendus (admission, controllers, scheduler)
kubectl get pods -n volcano-system
# La queue "default" doit exister
kubectl get queue
```

## 🧪 Use cases testés

| # | Use case | Ce qui est démontré | Politique Volcano |
|---|---|---|---|
| 1 | **HPC MPI** | Job de 3 pods (1 master + 2 workers), sortie `Hello world` des processus MPI | Gang + plugins `ssh`, `svc` |
| 2 | **Gang scheduling** | Job A (3 pods) occupe le cluster, job B (4 pods) reste **entièrement** en attente puis démarre seul | `gang` |
| 3 | **IA distribuée** | Entraînement PyTorch sur 3 pods, la loss décroît (12,4 → 0,06) | Gang + plugin `pytorch` |
| 4 | **Priorité (file d'attente)** | Job urgent soumis après un job normal : il démarre en premier | `priority` |
| 5 | **Préemption** | Job urgent évince des pods d'un job normal (`Running` → `Terminating`) | `priority` + action `preempt` |

### Lancer les workloads
```bash
# Se place dans le dossier des workloads
cd workloads
# Job MPI simple
kubectl apply -f hpc-mpi-job.yaml
# Suit le statut des jobs Volcano
kubectl get vcjob
# Résultat du calcul MPI
kubectl logs mpi-hello-mpimaster-0
```

### Gang scheduling (A puis B)
```bash
# Job A : 3 pods
kubectl apply -f hpc-gang-a.yaml
# Job B : 4 pods (ne peut pas démarrer en entier)
kubectl apply -f hpc-gang-b.yaml
# A Running, B Pending attendus
kubectl get vcjob
# Aucun pod de B ne doit tourner
kubectl get pods -o wide
```

### Priorité (file d'attente)
```bash
# Crée les PriorityClass high (1000) et low (10)
kubectl apply -f priority-classes.yaml
# Job bloquant (low, 90 s)
sed "s/NAME/blocker/;s/PRIO/low-priority/;s/SLEEP/90/" hpc-prio-template.yaml | kubectl apply -f -
# Job normal soumis en premier
sed "s/NAME/job-low/;s/PRIO/low-priority/;s/SLEEP/20/" hpc-prio-template.yaml | kubectl apply -f -
# Job urgent soumis en second : il doit démarrer avant job-low
sed "s/NAME/job-high/;s/PRIO/high-priority/;s/SLEEP/20/" hpc-prio-template.yaml | kubectl apply -f -
```

### Préemption
```bash
# Active l'action preempt dans le scheduler
kubectl get cm volcano-scheduler-configmap -n volcano-system -o yaml | sed 's/enqueue, allocate, backfill/enqueue, allocate, preempt, backfill/' | kubectl replace -f -
# Redémarre le scheduler pour charger la configuration
kubectl rollout restart deployment volcano-scheduler -n volcano-system
# Job normal : 3 pods, minimum 1, occupe tout le cluster
sed "s/NAME/sim-low/;s/PRIO/low-priority/;s/MIN/1/;s/REPLICAS/3/;s/SLEEP/600/" hpc-preempt-template.yaml | kubectl apply -f -
# Job urgent : 2 pods, évince des pods de sim-low
sed "s/NAME/sim-high/;s/PRIO/high-priority/;s/MIN/2/;s/REPLICAS/2/;s/SLEEP/60/" hpc-preempt-template.yaml | kubectl apply -f -
```

## 📊 Résultats

Captures à placer dans `docs/screenshots/` :

| Capture | Description |
|---|---|
| `01-nodes.png` | 3 nœuds `Ready` |
| `02-volcano-pods.png` | Pods Volcano `Running` et queue `default` |
| `03-mpi-job.png` | Job MPI `Completed` et logs `Hello world` |
| `04-gang.png` | Job A `Running`, job B `Pending` sans aucun pod démarré |
| `05-ai-training.png` | Logs PyTorch : loss décroissante |
| `06-priority.png` | `job-high` démarre avant `job-low` |
| `07-preemption.png` | Pods de `sim-low` en `Terminating`, `sim-high` `Running` |

## ⚠️ Limites

- **CPU uniquement** : VirtualBox ne permet pas le passthrough GPU. L'entraînement utilise le backend `gloo`.
- Cluster de lab : token et clé SSH sans passphrase, **à ne pas reproduire en production**.
- DRF, binpack, backfill et reclaim ne sont pas testés dans ce lab (présentés en théorie).

## 🔭 Perspectives

- Passage au GPU (backend `nccl`, ressource `nvidia.com/gpu`, NVIDIA device plugin).
- Test des politiques DRF, binpack, backfill et du partage équitable entre queues.
- Automatisation des workloads dans un playbook `04-workloads.yml`.
- Supervision du cluster (Prometheus, Grafana).

## 📚 Références

- [Documentation Volcano](https://volcano.sh/en/docs/)
- [Documentation K3s](https://docs.k3s.io/)
- [Exemples Volcano](https://github.com/volcano-sh/volcano/tree/master/example)

## 📄 `.gitignore` conseillé

```text
# Dossier d'état de Vagrant
.vagrant/
# Clé publique générée localement
lab_key.pub
# Kubeconfig local
*.kubeconfig
```
