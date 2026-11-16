---
tags:
  - proxmox
  - Container
  - docker
Data: 2026-08-17 16:21
links:
---
###### Status: #developed

----
# Conteúdo

### 1. O Coração do Homelab (GitOps)

- **Ferramenta:** **Gitea** (Já rodando no seu Docker Swarm)
    
- **Papel:** Armazena todo o código (HCL do Terraform, Playbooks do Ansible, manifestos do Packer e Docker Compose).
    
- **Superpoder:** O Gitea possui um **Terraform State Backend nativo**. Isso significa que o arquivo de estado (`terraform.tfstate`) não fica mais solto na sua VM Bastion, ele fica salvo de forma segura e versionada dentro do Gitea. Se a sua Bastion quebrar, você não perde o estado da infraestrutura.
    

### 2. Criação de Imagens Customizadas (Golden Images)

- **Ferramenta:** **Packer**
    
- **Papel:** Você escreve um código (`.pkr.hcl`) e salva no Gitea. O Packer lê esse código, baixa a ISO do Ubuntu, instala pacotes base (QEMU Agent, curl, etc.) e gera um Template final limpo e padronizado direto no Proxmox.
    

### 3. Inventário de Rede e Topologia (IPAM/DCIM)

- **Ferramenta:** **NetBox**
    
- **Papel:** Substitui planilhas de Excel. Você documenta lá que a VLAN 10 tem a rede `192.168.1.0/24` e reserva os IPs do seu cluster.
    
- **Superpoder:** Integração dinâmica. O Terraform e o Ansible consultam a API do NetBox para saber quais IPs usar e em quais máquinas rodar os comandos, eliminando arquivos `hosts.ini` estáticos.
    

### 4. Provisionamento (IaC)

- **Ferramenta:** **OpenTofu** (ou Terraform)
    
- **Papel:** Lê o código armazenado no Gitea, busca um IP livre no NetBox, pega o template criado pelo Packer e manda a API do Proxmox criar as VMs do cluster Swarm.
    

### 5. Configuração de SO e Containers

- **Ferramenta Core:** **Ansible**
    
- **Interface Gráfica/Orquestração:** **Ansible Semaphore** (Rodando no seu Swarm)
    
- **Papel:** O Semaphore se conecta ao Gitea, baixa os Playbooks do Ansible e os executa. Ele entra nas VMs recém-criadas, instala o Docker, junta os nós ao Swarm e faz o deploy das stacks (`docker-compose.yml`).
    

### 6. Backups Profissionais (Regra 3-2-1)

Para garantir resiliência contra desastres (como falha física do disco ou ransomware), a estratégia é dividida em duas camadas:

- **Camada de Infraestrutura (VMs e LXCs inteiras):** **Proxmox Backup Server (PBS)**. Instalado preferencialmente em um disco separado ou máquina física separada. Ele faz backups incrementais, deduplicados e extremamente rápidos (apenas os blocos que mudaram no disco são salvos).
    
- **Camada de Aplicação (Volumes Docker e Bancos):** **Duplicati** (Já na sua stack). Ele mapeia a sua pasta `/mnt/swarm-storage/` (onde o Gitea salva os repositórios, por exemplo), criptografa os dados e envia para um local externo (Google Drive, S3, ou NAS).
    

### O Fluxo de Trabalho Integrado (Dia a Dia)

Quando você quiser subir um serviço novo no seu laboratório, o fluxo não envolverá mais acessar terminais manualmente. Será assim:

1. Você acessa o **Gitea** pelo navegador.
    
2. Edita o arquivo `stack-apps.yml` adicionando um container novo.
    
3. Faz o _commit_.
    
4. O **Ansible Semaphore** detecta a mudança no Gitea (via Webhook) e roda o playbook automaticamente.
    
5. O novo container sobe no seu Docker Swarm em segundos.