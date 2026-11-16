Aqui está a versão aprimorada da documentação para o Obsidian, incluindo explicações contextuais concisas ("Por que fazemos isso?") no início de cada etapa e comando, tornando o guia altamente didático e fácil de consultar no futuro.

Markdown
---
title: "Guia Completo: Proxmox VE + Cloud-Init + Terraform + Ansible + Docker Swarm"
date: 2026-08-14
tags:
  - proxmox
  - terraform
  - ansible
  - docker-swarm
  - devops
  - iac
  - homelab
---

# 🚀 Automação de Infraestrutura: Proxmox, Terraform, Ansible e Docker Swarm

> **Conceito:** Este laboratório implementa uma esteira completa de **Infraestrutura como Código (IaC)** e **Gerenciamento de Configuração**, provisionando virtualização no Proxmox via Terraform e orquestrando um cluster Docker Swarm de 3 nós com Ansible a partir de uma VM Bastion centralizadora.

---

## 📋 Arquitetura e Mapa de Endereçamento

| Hostname | VM ID | Papel / Função | IP Estático | vCPU | RAM | Detalhes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `bastion-mgmt` | **100** | Bastion / Control Node | `192.168.1.20/24` | 2 | 2048 MB | Executa Terraform e Ansible |
| `swarm-manager-01` | **110** | Swarm Manager (Leader) | `192.168.1.30/24` | 2 | 2048 MB | Gerencia o cluster e o Ingress |
| `swarm-worker-01` | **111** | Swarm Worker | `192.168.1.31/24` | 2 | 2048 MB | Executa containers de workload |
| `swarm-worker-02` | **112** | Swarm Worker | `192.168.1.32/24` | 2 | 2048 MB | Executa containers de workload |

---

## 🛠️ Fase 1: Pós-Instalação e Datastore no Proxmox Host

> **Objetivo:** Preparar o host físico/aninhado Proxmox desativando repositórios corporativos com assinatura e configurando um segundo disco físico (`/dev/sdb`) para armazenar imagens de disco de VMs, ISOs e Cloud-Init.

### 1.1 Script de Pós-Instalação
Remove o pop-up de aviso de licença empresarial e ativa o repositório oficial da comunidade (`pve-no-subscription`).
```bash
bash -c "$(curl -fsSL [https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh](https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh))"
1.2 Particionamento e Montagem Persistente do Disco (/dev/sdb)
Cria a tabela de partição GPT, formata o disco em ext4 e adiciona o ponto de montagem no arquivo de inicialização /etc/fstab usando o UUID (para evitar que mudanças de ordem nas portas SATA alterem o nome do dispositivo no boot).

Bash
# 1. Instalar utilitário de manipulação de partições
apt update && apt install -y parted

# 2. Criar tabela GPT e partição única ocupando 100% do espaço
parted /dev/sdb --script mklabel gpt
parted /dev/sdb --script mkpart primary ext4 0% 100%
partprobe /dev/sdb

# 3. Formatar o sistema de arquivos
mkfs.ext4 -F /dev/sdb1

# 4. Criar diretório de montagem e fixar no /etc/fstab via UUID
mkdir -p /mnt/pve/datastore_01
UUID=$(blkid -s UUID -o value /dev/sdb1)
echo "UUID=${UUID} /mnt/pve/datastore_01 ext4 defaults 0 2" >> /etc/fstab

# 5. Montar sem necessidade de reiniciar o Proxmox
systemctl daemon-reload
mount -a
df -h /mnt/pve/datastore_01
1.3 Adicionar o Storage no Proxmox VE
Registra o diretório /mnt/pve/datastore_01 no serviço de armazenamento do Proxmox (pvesm) para habilitar criação de discos e templates.

Bash
pvesm add dir datastore_01 \
  --path /mnt/pve/datastore_01 \
  --content iso,vztmpl,images,rootdir,backup
🌐 Fase 2: Configuração de Rede e Pontes Virtuais (Bridges)
Objetivo: Estabelecer a comunicação das máquinas virtuais com a rede física local da casa/empresa através de uma ponte Linux Bridge (vmbr0/vmbr1).

2.1 Criar Bridge vmbr1 (Via Interface Web)
Acesse o Proxmox Web GUI (https://192.168.1.10:8006).

Navegue em pve10 > System > Network > Create > Linux Bridge.

Configure:

Name: vmbr1

Bridge ports: ens36 (segunda interface física de rede)

Autostart: Ativado

(Deixe IP e Gateway vazios para repassar o tráfego em Layer 2 para o roteador físico).

Clique em Apply Configuration.

2.2 Fixar Servidores DNS do Host
Garante que o Proxmox resolva nomes de domínio para baixar pacotes e imagens Cloud.

Arquivo /etc/network/interfaces:

Ini, TOML
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.100.10/24
        gateway 192.168.100.2
        dns-nameservers 1.1.1.1 8.8.8.8
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
Arquivo /etc/resolv.conf:

Plaintext
search local
nameserver 1.1.1.1
nameserver 8.8.8.8
Aplicar e testar resolução:

Bash
ifreload -a
ping -c 3 1.1.1.1
ping -c 3 google.com
📦 Fase 3: Criação Automatizada do Template Cloud-Init (VM 9000)
Objetivo: Criar uma imagem base "Template" do Ubuntu Server. O Cloud-Init permite que novas VMs clonadas a partir deste template recebam IPs estáticos, senhas e chaves SSH automaticamente durante o primeiro boot, sem necessidade de telas interativas de instalação do SO.

Crie o script de automação no terminal do Proxmox (root@pve10):

Bash
nano /root/create_template_9000.sh
Bash
#!/usr/bin/env bash
set -e

# ==============================================================================
# VARIÁVEIS GLOBAIS DO TEMPLATE
# ==============================================================================
VM_ID=9000
VM_NAME="ubuntu-cloudinit-template"
STORAGE="datastore_01"
IMG_NAME="ubuntu-cloudimg-amd64.img"
IMG_URL="[https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img](https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img)"
CI_USER="carascoza"
SSH_KEY_FILE="/root/proxmox-10.pub"
EXTRA_DISK_SIZE="+20G"

echo "=== [1/6] Baixando imagem oficial Cloud-Init (se não existir) ==="
if [ ! -f "$IMG_NAME" ]; then
    wget -q --show-progress "$IMG_URL" -O "$IMG_NAME"
fi

echo "=== [2/6] Removendo template anterior existente ==="
if qm status "$VM_ID" &>/dev/null; then
    qm stop "$VM_ID" &>/dev/null || true
    qm destroy "$VM_ID" --purge
fi

echo "=== [3/6] Criando VM base KVM ==="
qm create "$VM_ID" \
    --name "$VM_NAME" \
    --memory 2048 \
    --cores 2 \
    --cpu kvm64 \
    --net0 virtio,bridge=vmbr0 \
    --serial0 socket \
    --vga serial0 \
    --kvm 0

echo "=== [4/6] Importando imagem e criando disco Cloud-Init ==="
qm importdisk "$VM_ID" "$IMG_NAME" "$STORAGE"
DISK_PATH=$(qm config "$VM_ID" | awk -F': ' '/unused0/ {print $2}')

qm set "$VM_ID" \
    --scsihw virtio-scsi-pci \
    --scsi0 "$DISK_PATH" \
    --ide2 "$STORAGE":cloudinit \
    --boot order=scsi0

echo "=== [5/6] Expandindo tamanho do disco base ==="
DISK_REAL_PATH=$(pvesm path "$DISK_PATH")
qemu-img resize -f raw "$DISK_REAL_PATH" "$EXTRA_DISK_SIZE"
qm rescan --vmid "$VM_ID"

echo "=== [6/6] Injetando Cloud-Init e convertendo em Template ==="
qm set "$VM_ID" --ciuser "$CI_USER"

if [ -f "$SSH_KEY_FILE" ]; then
    qm set "$VM_ID" --sshkey "$SSH_KEY_FILE"
    echo "Chave SSH pública injetada: $SSH_KEY_FILE"
fi

qm cloudinit update "$VM_ID"
qm template "$VM_ID"

echo " Template $VM_ID criado com sucesso!"
Tornar executável e rodar:

Bash
chmod +x /root/create_template_9000.sh
/root/create_template_9000.sh
🛡️ Fase 4: Provisionamento da VM Bastion (bastion-mgmt)
Objetivo: Subir a máquina de gerência central (192.168.1.20) e instalar o Terraform e o Ansible para que ela atue como controladora da infraestrutura.

4.1 Clonar a VM Bastion no Proxmox Host
Bash
qm clone 9000 100 --name bastion-mgmt --full 1
qm set 100 --boot order=scsi0
qm set 100 --kvm 0
qm set 100 --ipconfig0 ip=192.168.1.20/24,gw=192.168.1.1
qm set 100 --nameserver "1.1.1.1 8.8.8.8"
qm cloudinit update 100
qm start 100
4.2 Script de Inicialização da Bastion (setup_bastion.sh)
Conecte-se na Bastion (ssh carascoza@192.168.1.20) e execute a instalação das ferramentas:

Bash
nano ~/setup_bastion.sh
Bash
#!/bin/bash
set -e

echo "=== 1. Atualizando pacotes e utilitários ==="
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl gnupg software-properties-common git unzip wget qemu-guest-agent sshpass
sudo systemctl enable --now qemu-guest-agent

echo "=== 2. Instalando Terraform ==="
wget -O- [https://apt.releases.hashicorp.com/gpg](https://apt.releases.hashicorp.com/gpg) | sudo gpg --dearmor --yes -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] [https://apt.releases.hashicorp.com](https://apt.releases.hashicorp.com) $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform

echo "=== 3. Instalando Ansible e Coleções Docker ==="
sudo apt install -y ansible
ansible-galaxy collection install community.docker

echo "=== 4. Criando estrutura de diretórios do projeto ==="
mkdir -p ~/swarm-lab/ansible

echo "=== Ambiente Bastion Configurado! ==="
terraform version
ansible --version | head -n 1
Bash
chmod +x ~/setup_bastion.sh
~/setup_bastion.sh
4.3 Configuração de Autenticação e Credenciais
API Token no Proxmox Web GUI:

Vá em Datacenter > Permissions > API Tokens > Add.

Usuário: root@pam | Token ID: terraform | Desmarque Privilege Separation.

Guarde o Token Secret gerado.

Ajuste da Chave Privada:

Salve sua chave privada em /home/carascoza/.ssh/proxmox-10 e aplique as permissões mínimas obrigatórias do SSH:

Bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/proxmox-10
🏗️ Fase 5: Provisionamento das VMs via Terraform
Objetivo: Declarar o estado desejado das 3 máquinas virtuais (swarm-manager-01, swarm-worker-01, swarm-worker-02) em código HCL e criá-las de forma simultânea via API do Proxmox.

No Bastion (bastion-mgmt):

Bash
cd ~/swarm-lab
nano main.tf
Terraform
terraform {
  required_providers {
    proxmox = {
      source  = "bpg/proxmox"
      version = "0.74.0"
    }
  }
}

provider "proxmox" {
  endpoint  = "[https://192.168.1.10:8006/](https://192.168.1.10:8006/)"
  api_token = "root@pam!terraform=SEU_TOKEN_API_SECRET"
  insecure  = true
}

# Dicionário de nós a serem provisionados
variable "swarm_nodes" {
  type = map(object({
    id = number
    ip = string
  }))
  default = {
    "swarm-manager-01" = { id = 110, ip = "192.168.1.30/24" }
    "swarm-worker-01"  = { id = 111, ip = "192.168.1.31/24" }
    "swarm-worker-02"  = { id = 112, ip = "192.168.1.32/24" }
  }
}

# Criação das VMs clonando do template 9000
resource "proxmox_virtual_environment_vm" "swarm_nodes" {
  for_each  = var.swarm_nodes
  name      = each.key
  node_name = "pve10"
  vm_id     = each.value.id

  clone {
    vm_id = 9000
    full  = true
  }

  cpu {
    cores = 2
    type  = "kvm64"
  }

  memory {
    dedicated = 2048
  }

  initialization {
    ip_config {
      ipv4 {
        address = each.value.ip
        gateway = "192.168.1.1"
      }
    }
  }
}
Executar o provisionamento:

Bash
terraform init
terraform plan
terraform apply -auto-approve
🐳 Fase 6: Configuração do Cluster Swarm via Ansible
Objetivo: Conectar remotamente em todos os nós criados pelo Terraform, instalar a stack Docker mais recente, inicializar o Swarm no Manager, capturar o token de adesão dinamicamente e unir os dois Workers ao cluster.

6.1 Inventário (hosts.ini)
Define os grupos lógicos de execução e parâmetros globais de conexão SSH:

Bash
cd ~/swarm-lab/ansible
nano hosts.ini
Ini, TOML
[managers]
swarm-manager-01 ansible_host=192.168.1.30

[workers]
swarm-worker-01 ansible_host=192.168.1.31
swarm-worker-02 ansible_host=192.168.1.32

[swarm:children]
managers
workers

[swarm:vars]
ansible_user=carascoza
ansible_ssh_private_key_file=/home/carascoza/.ssh/proxmox-10
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
6.2 Playbook de Instalação e Automação do Swarm (setup_swarm.yml)
Bash
nano setup_swarm.yml
YAML
---
- name: 1. Instalar Docker Engine em todos os nós
  hosts: swarm
  become: true
  tasks:
    - name: Instalar dependências de certificados e download
      apt:
        name:
          - ca-certificates
          - curl
          - gnupg
        state: present
        update_cache: yes

    - name: Executar script oficial de instalação do Docker
      shell: |
        curl -fsSL [https://get.docker.com](https://get.docker.com) -o get-docker.sh
        sh get-docker.sh
      args:
        creates: /usr/bin/docker

    - name: Adicionar o usuário carascoza ao grupo do docker
      user:
        name: carascoza
        groups: docker
        append: yes

- name: 2. Inicializar o Docker Swarm no Nó Manager
  hosts: managers
  become: true
  tasks:
    - name: Executar docker swarm init
      shell: docker swarm init --advertise-addr 192.168.1.30
      register: swarm_init
      failed_when: swarm_init.rc != 0 and 'already part of a swarm' not in swarm_init.stderr

    - name: Capturar o Join Token de Worker
      command: docker swarm join-token -q worker
      register: worker_token
      changed_when: false

- name: 3. Unir os Workers ao Cluster
  hosts: workers
  become: true
  tasks:
    - name: Executar docker swarm join nos nós workers
      shell: "docker swarm join --token {{ hostvars['swarm-manager-01']['worker_token'].stdout }} 192.168.1.30:2377"
      register: swarm_join
      failed_when: swarm_join.rc != 0 and 'already part of a swarm' not in swarm_join.stderr
6.3 Executar o Ansible
Bash
# 1. Testar conectividade (Ping)
ansible all -i hosts.ini -m ping

# 2. Executar a automação completa do cluster
ansible-playbook -i hosts.ini setup_swarm.yml
⚙️ Fase 7: Manutenção e Atualização de Pacotes em Massa
Objetivo: Manter todos os hosts atualizados com uma única playbook idempotent, sem prompts interativos e limpando caches para economizar disco.

Bash
nano update_system.yml
YAML
---
- name: Atualização de Pacotes do Sistema (Rolling Update)
  hosts: all
  become: true
  environment:
    DEBIAN_FRONTEND: noninteractive

  tasks:
    - name: 1. Atualizar cache de repositórios (apt update)
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 0

    - name: 2. Atualizar todos os pacotes instalados (apt upgrade)
      ansible.builtin.apt:
        upgrade: dist
        autoremove: no
        autoclean: no

    - name: 3. Remover pacotes e dependências não utilizadas (apt autoremove)
      ansible.builtin.apt:
        autoremove: yes
        purge: true

    - name: 4. Limpar arquivos temporários baixados (apt autoclean)
      ansible.builtin.apt:
        autoclean: yes
Execução:

Bash
ansible-playbook -i hosts.ini update_system.yml
🧪 Fase 8: Testes de Validação e Operação do Swarm
Objetivo: Validar o status do cluster e testar a malha de roteamento (Routing Mesh / Ingress) distribuindo réplicas de containers web entre o Manager e os Workers.

Conecte no Manager (swarm-manager-01):

Bash
ssh carascoza@192.168.1.30
8.1 Inspecionar os Nós do Cluster
Bash
docker node ls
Deve exibir swarm-manager-01 como Leader e swarm-worker-01/02 como Active.

8.2 Criar um Serviço Web Distribuído (3 Réplicas)
Bash
docker service create --name web-teste --replicas 3 -p 8080:80 nginx:alpine
8.3 Verificar a Distribuição dos Containers
Bash
docker service ps web-teste
8.4 Testar o Ingress Mesh
Faça uma requisição na porta 8080 apontando para o IP de qualquer um dos 3 nós (o Swarm automaticamente redirecionará a requisição internamente para um container ativo):

Bash
curl [http://192.168.1.30:8080](http://192.168.1.30:8080)
curl [http://192.168.1.31:8080](http://192.168.1.31:8080)
curl [http://192.168.1.32:8080](http://192.168.1.32:8080)
8.5 Excluir o Serviço de Teste
Bash
docker service rm web-teste
📚 Links e Referências
Proxmox Community Scripts

Terraform Provider Proxmox (bpg)

Ubuntu Official Cloud Images

Docker Swarm Official Overview