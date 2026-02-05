---
tags:
  - azure
  - network
Data: 2025-04-22 17:23
links: https://www.youtube.com/watch?v=vkHZjrUd-qM&t=5170s
---
###### Status: #developed

----
# Conteúdo
![[Pasted image 20250422172439.png]]

## Diferença azure
- Alterar ip fixo somente pelo portal da azure na placa de rede (ip não é renovado pelo DHCP, fica fixo na placa de rede o ip só é renovado quando a placa é removida).
- Na rede do azure os 4 primeiros ips são reservados (0 rede, 1\2\3 reservado azure).
- 
### NSG (Network Security Groups) Vídeo 02:20m
Pode criar regras ate 65000 (65000 portas possível)
#### Regras (Rules)
- Inbound (entrada)
	- 3 regras padrão são criadas (regra 65000 libera para network e vnet), ( 65001 regra de liberação de loadbalancer criado na rede), (65500 regra de denyall bloqueia tudo )
	- A regra sempre vai executar pela menor prioridade 100 para maior
- outbound (saida)

#### Virtual Networks
##### Vnet
##### subnet
##### Peerings Video 02:35m
- Peering comunicação entre duas ou vnets, sentido de destino para origem e origem para destino (configura na vnet-hub para vnet spoke).
![[Pasted image 20250424174949.png]]

##### Azure bastion Video 02:42m
- serviço do azure bastion precisa de uma subnet exclusiva e com nome para ele, azure firewall precisa de uma subnet exclusiva e com nome para ele.
- Tier (tipos), Developer, Basic, Standard, Premium
- Features![[Pasted image 20250424184629.png]]
##### Balanceador de carga (Load balancer e Application Gateway ) Vídeo 02:56m
###### Load balancer - Balancear trafego interno ou externo

- Balancear trafego interno ou externo (<span style="background:#d3f8b6">trabalha ate a camada de rede, não suporta certificado e FQDN</span>)
- Possui dois SKUs Standard e Gateway, Type Public ou Internal
- É criado um frontend Ip (ip vip), backend pool (hosts destinos, por ip ou nic placa de rede).
- Regra de entrada inbound rules
- Proble criar regra de validação de servidor.
- Persistência de sessão (session persistence) tipos:
	- <span style="background:#d3f8b6">Nome</span> (Direciona para qualquer host).
	- <span style="background:#d3f8b6">Client IP</span> (Persistência por IP).
	- <span style="background:#d3f8b6">Client IP and protocol</span> (Persistência por protocolo).
- Floating IP (Uso para SQL, conectar direto para o loadbalance e retorna do host para a origem).
- <span style="background:#d3f8b6">Inbound Nat rule</span> (direciona para host especifico por porta para host).
- <span style="background:#d3f8b6">Outbound rules</span> - Regras de saída
	- <span style="background:#9254de">host vm não sai mais para internet direto passa pelo loadbalancer, necessário incluir as regras de saída.</span>
###### Application Gateway - Balancear trafego interno ou externo. Vídeo 03:33m

- Balancear trafego interno ou externo (trabalha na camada 7 de aplicação suporta certificado e FQDN)
- Camada de proteção WAF (Web Application Firewall = firewall de aplicação )
![[Pasted image 20250425171648.png]]
- http/https listener: verifica as requisições e identifica se é criptografada ou não.
- rule: regra verifica a condição para envio ao backend pool (grupo de vms ou app services)
- Tier (tipos)
![[Pasted image 20250503091441.png]]
- Pode ser multi Path e multi backend pool
- ![[Pasted image 20250503100322.png]]

- Rules routing (Listener)
![[Pasted image 20250503092117.png]]
- Rules routing (Backend targets)
![[Pasted image 20250503092415.png]]
- 
###### DNS. Vídeo 03:56m
- Public DNS
	- DNS
- Private DNS Zone
	- Resolução de nome interna <span style="background:#9254de">(pergunta de prova quando é criado uma Private zone a mesma deve ser registrada em uma região ou mais, virtual network links)</span>
	- Recordsets (registros)
	- Tipos de registros ![[Pasted image 20250503094739.png]]
		- Criado registro padrão SOA (registro de autoridade da zona)
		- ![[Pasted image 20250503094715.png]]

### Nat Gateway (não cai na Az 104)
- Criar configuração de saída de ip para Internet com o mesmo ip (criar IP publico)
### Configurar vm como roteamento na azure
Para habilitar o **IP Forwarding** em uma máquina virtual Linux no Azure via portal, siga estas etapas:

1. **Acesse o Portal do Azure**:
    
    - Faça login no Portal do Azure.
        
2. **Selecione a Máquina Virtual**:
    
    - Navegue até a máquina virtual onde deseja habilitar o IP Forwarding.
        
3. **Configurações de Rede**:
    
    - No painel da máquina virtual, clique em **Rede** no menu lateral.
        
4. **Interface de Rede**:
    
    - Localize a interface de rede associada à VM e clique no nome dela.
        
5. **Configurar IP Forwarding**:
    
    - Na página da interface de rede, clique em **Configurações** e depois em **IP Forwarding**.
        
    - Ative a opção **Habilitar IP Forwarding**.
        
6. **Salvar Alterações**:
    
    - Clique em **Salvar** para aplicar as alterações.
        
7. **Configuração no Sistema Operacional**:
    
    - Dentro da VM Linux, habilite o IP Forwarding no sistema operacional. Execute o comando:
        
        bash
        
        ```
        sudo sysctl -w net.ipv4.ip_forward=1
        ```
        
    - Para tornar a configuração permanente, edite o arquivo `/etc/sysctl.conf` e adicione ou altere a linha:
        
        bash
        
        ```
        net.ipv4.ip_forward = 1
        ```
        

Esses passos devem garantir que o IP Forwarding esteja habilitado tanto no Azure quanto no sistema operacional da VM. Se precisar de mais ajuda, é só avisar! 🚀