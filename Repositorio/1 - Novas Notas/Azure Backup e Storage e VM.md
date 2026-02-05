---
tags:
  - azure
  - exames
  - storage
  - backup
  - virtualmachine
Data: 2025-05-05 11:03
links: https://www.youtube.com/watch?v=vkHZjrUd-qM&t=15407s
---
###### Status: #developed

----
# Conteúdo

## Backup Azure. Vídeo 04:14m
- Recovery Service Vault (o processo de backup e cria um snapshot da vm que é armazenado no backup e snapshot em um cofre por região).
	- Necessário criar um Recovery Service Vault para cada região antes de fazer o backup.
	- O recurso de Recovery Service Vault não gera custo por si só, cobrança é realizada quando começamos a  Protege instâncias e Armazena dados de backup.
	- Necessário escolher a redundância adequada, (LRS - Local Redundância, ZRS - Zona Redundância , GRS - Geo Redundância e RA-GRS)
	- ![[Pasted image 20250506075249.png]]
- <span style="background:#9254de">Business Continuity Center</span> <span style="background:#d4b106">(Antigo Backup center) </span>centralizador dos recovery service Vault em uma console unica.
- Tipos de backups (Enhacend e Standard)
- ![[Pasted image 20250506075803.png]]
### Processo de Backup
- Todo processo de backup gera um <span style="background:#9254de">Recovery Point</span>, com as propriedades 
	- Crash Consistent (erros no Backup). 
	- Application Consistent (Realiza todo o backup da vm ate o que esta em execução em memória, consequência de tamanho do backup maior).
	- File-System Consistent (integridade dos arquivos da vm ).
	
- Jobs de Backup (Trabalhos agendados de backup pela politica de backup).

## Storage Azure. Vídeo 04:14m
- Storage accounts (conta de armazenamento de disco na azure), nome único na azure em todo cloud pública, possui dois tipos (Tier) Standard e Premium.
- Standard - custo reduzindo performance reduzida, Custo de armazenamento e custo de transferência possui 4 tipos Containers Blods, File Shares, Queues e Tables.
- Premium - custo maior e performance maior, possui somente o custo de armazenamento e dois tipos Containers Blods e File Shares (não possui replicação Geográfica).
- Necessário escolher a redundância adequada, (LRS - Local Redundância, ZRS - Zona Redundância , GRS - Geo Redundância e RA-GRS)
### Tipos de Redundância 
- LRS - Local Redundância (três copias no mesmo data center local).
- ZRS - Zona Redundância (três copias em data center deferentes na mesma região).
- GRS - Geo Redundância (três copias no mesmo data center local na mesma região e três copias em data center de outra região). Replica em outra região possível deixar uma copia de leitura (Read Access).
- GZRS - Geo Zone Redundant Storage (três copias em data center deferentes na mesma região e na segunda região três copias no mesmo data center). Replica em outra região possível deixar uma copia de leitura (Read Access).
- ![[Pasted image 20250506083522.png]]
### Network Storage
- Public Acces Network (Public endpoint), sai pelo rede da microsoft para qualquer rede publica.
- Public Acces Network virtual netrworks and IP addresses (Service Endpoint), sai pelo rede da microsoft para redes configuradas.
- Disable Public access private access (Necessário configurar Private Endpoint) apenas rede local.
	- Private endpoint cria zona de DNS privada para cada serviço.
	- ![[Pasted image 20250509095459.png]]

### Tipos de Containers \ Arquivos
- Blobs - arquivos de um containers
- Tipos de armazenamentos:
	- Conteiner Blob (Local de armazenamento dos arquivos blobs).
	- Azure Files Shares (SMB arquivos de share folders).
	- Tables ( Banco de dados no **NoSQL chave-atributo** altamente escalável, econômico e baseado em nuvem).
	- Queues (Serviço de mensageria, mensagens em uma fila de forma assíncrona)
	-  Cota de storage Premium custo pelo total da cota configurada.
### Tipos de arquivos (Change Tier)

- Existe 4 tipos de Tier (Hot, Cool, Cold e Archive) quanto maior o tier mais caro o custo de armazenamento maior a velocidade de transferencia e menor o custo de transferência, quanto menor o tier menor o custo de armazenamento e maior o custo de transferência.
- Hot - tipo quente maior o custo performance e menor custo de transferência 
- Cool
- Cold
- Archive
![[Pasted image 20250507113842.png]]

### Estrutura do criada do container blod

- Estrutura do link gerado do arquivo (blob)
![[Pasted image 20250507152724.png]]

### Container Blob
#### Tipos de liberação de acesso Storage account
- No caso de liberar acesso anônimo no container blod (Allow Blob anonymous access) o acesso deve ser liberado por arquivo individualmente.
- Tipos de liberacao de acesso
- Private (liberado somente para acesso interno dentro da estrutura)
- Blod (liberar acesso de leitura para arquivo a arquivo individualmente)
- Container (liberar acesso no nível do container todos os arquivos)
- ![[Pasted image 20250507153300.png]] 
##### Chave de acesso Storage account 
- Cria duas chaves (Access Keys e Shared access singature)
- Chave de aceso (Access Keys) - gera dois keys, menos seguro.
- Assinatura de acesso compartilhado (Shared access singature SAS) - possível liberar apenas um serviço, container especifico ou arquivo específico com permissões de leitura\alteração\deleção\criação\listar\atualizar
- Possível criar permissão por período de tempo.
- Possível liberar por ip address
- Criação de string token sempre inicia com (sv=)
- ![[Pasted image 20250507161418.png]]
-![[Pasted image 20250507160419.png]]
- Para verificar a chave de SAS quando possui redundância Geo ir em Endpoints 
- ![[Pasted image 20250507161656.png]]
- Eu posso mudar o formato de replicação no storage account 
- ![[Pasted image 20250507162223.png]]
- ![[Pasted image 20250507162138.png]]


### Azure Files
- Azure Files Share é um storage de compartilhamento de rede smb 
- Existe 3 tipos de Tier (Transation optimized,Hot, Cool)
- Azue files possui a opção de habilitar backup na configuração (backup e snapshot).
- ![[Pasted image 20250508094732.png]]
- O Custo da Cota de storage standard é mensurado pelo uso de arquivos não sobre a cota configurada.
- <span style="background:#9254de">Compartilhamento de arquivo via SMB porta 445 (pergunta de prova)</span>
- 

## Virtual Machine. [01:33:30](https://www.youtube.com/watch?v=IO2CQwEmYnY&t=5610s) 
[(39) AZ-104 - Azure Administrator - Tudo que você precisa saber para ser aprovado - YouTube](https://www.youtube.com/watch?v=IO2CQwEmYnY&t=9s)

## AppServices - WebApp [02:10:17](https://www.youtube.com/watch?v=IO2CQwEmYnY&t=7817s)
- Aplicações web no formato PAAS.
- App Service Plans - poder computacional onde armazenamos e rodar os aplicativos.
- Tipos:
	- Free
	- Shared
	- Basic
	- Standard
	- Premium
- Staging slots