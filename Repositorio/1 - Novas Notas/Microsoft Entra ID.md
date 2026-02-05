---
tags:
  - tecnologia
  - estudo
Data: 2025-03-03 09:44
links:
---
###### Status: #developed

----
# Entendimento

### Entra ID
- ### Grupos Entra ID
	- Possui 2 tipos de grupos Security e Microsoft 365 <span style="background:#d3f8b6">(possuem 3 tipos, assigned, Dynamic User e Dynamic Device).</span>
	- <span style="background:#d3f8b6">Somente os grupos de 365 tem a possibilidade de expiração.</span>
	- Ao atribuir licença a um grupo <span style="background:#d3f8b6">(a licença pode ser atribuída a qualquer dos dois tipos de grupo)</span>
	- <span style="background:#d3f8b6">A licença não e herdada de grupos dentro de grupos</span>
- ### RBAC 
	- RBAC (controle de acesso baseado em função de usuários) permissões em recursos.
	- 3 Tipos de permissões principais 
		- <span style="background:#d3f8b6">Owner (proprietário consegue fazer tudo)</span>
		- <span style="background:#d3f8b6">Contributor (consegue gerenciar, criar, altera, configura e excluir qualquer recurso, não consegue conceder permissões)</span>
		- <span style="background:#d3f8b6">User Access Administrator (conceder permissões)</span>
	- Quais níveis de permissão RBAC (IAM) podem ser aplicados, <span style="background:#d3f8b6">( 4 níveis (scope) = management group, subscription, resource group e resources).</span>
- Entra ID Role são permissões no diretório (incluir licença )
### Tags
- Tags são etiquetas para controle de custo e identificação de recursos
- Perguntas na prova para que usar tags <span style="background:#d3f8b6">(principal uso de bilhetagem custos)</span>, 
- onde podem ser aplicado as tags <span style="background:#d3f8b6">(3 níveis = subscription, resource group e resources)</span> e o comportamento da <span style="background:#d3f8b6">tags não herdam para outros recursos.</span>
### Lock
- Lock bloqueia a alteração ou exclusão de recurso (trava de segurança)
- 2 tipos de lock 
	- <span style="background:#d3f8b6">opção delete (impedir a deleção do recurso)</span>
	- <span style="background:#d3f8b6">opção read-only (impede fazer alterações, não e possível alterar recurso ou reiniciar vm)</span>
	- Lock é herdado para níveis inferiores
	- onde podem ser aplicado as tags <span style="background:#d3f8b6">(3 níveis = subscription, resource group e resources) </span>e o comportamento do <span style="background:#d3f8b6">Lock herdam para outros recursos.</span>
### Policy
- Policy é a ferramenta para fazer configurações que deve ser aplicada\negadas de serem criadas ou verificada (padrão de compliance) em massa.
- Iniciativa é um conjunto de Policys .
	-  Pode ser aplicada em 3 níveis (scope) = management group, subscription, resource group)


### Criar service principal
az ad sp create-for-rbac --name  mac-sup --role Contributor --scopes /subscriptions/
Listar Roles
az role definition list --query "[].roleName"

### Conectar na azure com o serviceprincipal

$SecurePassword = ConvertTo-SecureString "password" -AsPlainText -Force

$Credential = New-Object System.Management.Automation.PSCredential ("appId", $SecurePassword)

Connect-AzAccount -ServicePrincipal -Credential $Credential -TenantId "tenantid"
# Conteúdo

# Definir o Microsoft Entra ID

Concluído100 XP

- 7 minutos

Os alunos devem estar familiarizados com Active Directory Domain Services (AD DS ou chamado tradicionalmente apenas de "Active Directory"). O AD DS é um serviço de diretório que fornece os métodos para armazenar dados de diretório, como contas de usuário e senhas, e disponibiliza esses dados para usuários de rede, administradores e outros dispositivos e serviços. Ele é executado como um serviço no Windows Server, chamado de controlador de domínio.

O Microsoft Entra ID faz parte da oferta de plataforma como serviço (PaaS) e opera como um serviço de diretório gerenciado pela Microsoft na nuvem. Ele não faz parte da infraestrutura básica que os clientes detêm e gerenciam, nem é uma oferta de infraestrutura como serviço. Embora isso indique que você tem menos controle sobre sua implementação, também significa que você não precisa dedicar recursos à sua implantação ou manutenção.

Com o Microsoft Entra ID, você também tem acesso a um conjunto de recursos que não estão disponíveis nativamente no AD DS, como suporte para autenticação multifator, proteção de identidade e redefinição de senha de autoatendimento.

Você pode utilizar o Microsoft Entra ID para fornecer acesso mais seguro a recursos baseados em nuvem para organizações e indivíduos:

- Configurar o acesso a aplicativos
- Configurar o SSO (logon único) para aplicativos SaaS baseados em nuvem
- Gerenciar usuários e grupos
- Provisionar usuários
- Habilitar federação entre organizações
- Fornecer uma solução de gerenciamento de identidades
- Identificar atividade de credenciais irregular
- Configurar autenticação multifator
- Ampliação das implementações existentes do Active Directory no local para o Microsoft Entra ID
- Configurar o Proxy de Aplicativo para aplicativos locais e de nuvem
- Configurar o Acesso Condicional para usuários e dispositivos

![Diagrama que mostra o Microsoft Entra Connect Stack.](https://learn.microsoft.com/pt-br/training/wwl-azure/understand-azure-active-directory/media/azure-active-directory-connect-stack-f1aae359.png)

O Microsoft Entra constitui um serviço separado do Azure. Seu formulário mais elementar, que qualquer nova assinatura do Azure inclui automaticamente, não incorre em nenhum custo extra e é chamado de camada Gratuita. Se assinar qualquer um dos serviços corporativos do Microsoft Online (por exemplo, Microsoft 365 ou Microsoft Intune), você obterá automaticamente o Microsoft Entra ID com acesso a todos os recursos gratuitos.

 Observação

Por padrão, quando você cria uma nova assinatura do Azure usando uma conta a Microsoft, a assinatura inclui automaticamente um novo locatário do Microsoft Entra chamado Diretório Padrão.

Alguns dos recursos de gerenciamento de identidade mais avançados exigem versões pagas de Microsoft Entra ID, oferecidas na forma de camadas Básica e Premium. Alguns desses recursos também são incluídos automaticamente em instâncias do Microsoft Entra geradas como parte das assinaturas do Microsoft 365. As diferenças entre as versões do Microsoft Entra são discutidas posteriormente neste módulo.

Implementar o Microsoft Entra ID não é o mesmo que implantar máquinas virtuais no Azure, adicionar o AD DS e depois implantar alguns controladores de domínio para uma nova floresta e domínio. O Microsoft Entra ID é um serviço diferente, muito mais focado em fornecer serviços de gerenciamento de identidade para aplicativos baseados na Web, ao contrário do AD DS, que é mais focado em aplicativos locais.

### Locatários do Microsoft Entra

Ao contrário do AD DS, o Microsoft Entra ID é multilocatário por design e é implementado especificamente para garantir o isolamento entre suas instâncias de diretório individuais. É o maior diretório multilocatário do mundo, hospedando mais de um milhão de instâncias de serviços de diretório, com bilhões de solicitações de autenticação por semana. O termo locatário nesse contexto normalmente representa uma empresa ou organização que se inscreveu em uma assinatura de um serviço baseado em nuvem da Microsoft, como o Microsoft 365, o Microsoft Intune ou o Azure, cada um dos quais usa o Microsoft Entra ID. Entretanto, de um ponto de vista técnico, o termo locatário representa uma instância individual do Microsoft Entra. Em uma assinatura do Azure, você pode criar vários locatários do Microsoft Entra. Ter vários locatários do Microsoft Entra pode ser conveniente se você desejar testar a funcionalidade do Microsoft Entra em um locatário sem afetar os outros.

Em um determinado momento, uma assinatura do Azure deve ser associada a um e somente um locatário do Microsoft Entra. Essa associação permite que você conceda permissões aos recursos na assinatura do Azure (via RBAC) para usuários, grupos e aplicativos existentes nesse locatário específico do Microsoft Entra.

 Observação

Você pode associar o mesmo locatário do Microsoft Entra a várias assinaturas do Azure. Isso permite que você utilize os mesmos usuários, grupos e aplicativos para gerenciar os recursos em várias assinaturas do Azure.

Cada locatário do Microsoft Entra recebe o nome de domínio DNS (Sistema de Nomes de Domínio) padrão que consiste em um prefixo exclusivo. O prefixo é derivado do nome da conta da Microsoft usado para criar uma assinatura do Azure ou fornecido explicitamente na criação de um locatário do Microsoft Entra. Ele é seguido pelo sufixo **onmicrosoft.com**. É possível e comum adicionar pelo menos um nome de domínio personalizado ao mesmo locatário do Microsoft Entra. Esse nome utiliza o namespace de domínio do DNS que a empresa ou organização correspondente detém. O locatário do Microsoft Entra serve como o marco de delimitação de segurança e um contêiner para objetos do Microsoft Entra, como usuários, grupos e aplicativos. Um único locatário do Microsoft Entra pode dar suporte a várias assinaturas do Azure.

### Esquema do Microsoft Entra

O esquema do Microsoft Entra contém menos tipos de objeto do que o do AD DS. Sobretudo, ele não inclui uma definição da classe de computador, embora inclua a classe de dispositivo. O processo de ingresso de dispositivos no Microsoft Entra difere consideravelmente do processo de ingresso de computadores no AD DS. O esquema do Microsoft Entra também é facilmente extensível e suas extensões são totalmente reversíveis.

A falta de suporte para a associação de domínio de computador tradicional significa que você não pode usar o Microsoft Entra ID para gerenciar computadores ou configurações de usuário utilizando técnicas de gerenciamento tradicionais, como GPOs (Objetos Política de Grupo). Em vez disso, o Microsoft Entra ID e seus serviços definem um conceito de gerenciamento moderno. A principal força do Microsoft Entra ID está no fornecimento de serviços de diretório, no armazenamento e na publicação de dados de usuário, dispositivo e aplicativo e no tratamento da autenticação e autorização dos usuários, dispositivos e aplicativos. A eficácia e a eficiência desses recursos são aparentes com base em implantações existentes de serviços de nuvem, como o Microsoft 365, que dependem de Microsoft Entra ID como seu provedor de identidade e dão suporte a milhões de usuários.

O Microsoft Entra ID não inclui a classe UO (unidade organizacional), o que significa que você não pode organizar os objetos em uma hierarquia de contêineres personalizados, que é usada com frequência em implantações do AD DS local. Entretanto, essa não é uma desvantagem significativa, pois as UOs do AD DS são usadas principalmente para definição de escopo e delegação da Política de Grupo. Você pode fazer ajustes equivalentes organizando os objetos de acordo com a associação ao grupo.

Objetos das classes Application e servicePrincipal representam aplicativos no Microsoft Entra ID. Um objeto na classe Application contém uma definição de aplicativo e um objeto na classe servicePrincipal constitui sua instância no locatário do Microsoft Entra atual. A separação desses dois conjuntos de características permite definir um aplicativo em um locatário e usá-lo em vários locatários criando um objeto de entidade de serviço para esse aplicativo em cada locatário. O Microsoft Entra ID cria o objeto da entidade de serviço quando você registra o aplicativo correspondente nesse locatário do Microsoft Entra.

---

## # Comparar o Microsoft Entra ID e o Active Directory Domain Services

Concluído100 XP

- 2 minutos

Você poderia exibir o Microsoft Entra ID simplesmente como o equivalente baseado em nuvem do AD DS. No entanto, embora o Microsoft Entra ID e o AD DS compartilhem algumas características comuns, há várias diferenças significativas entre eles.

### Características do Azure AD

O AD DS é a implantação tradicional do Active Directory baseado em Windows Server em um servidor físico ou virtual. Embora o AD DS geralmente seja considerado basicamente um serviço de diretório, ele é apenas um componente do pacote de tecnologias do Windows Active Directory, que também inclui o AD CS (Serviços de Certificados do Active Directory), o AD LDS (Active Directory Lightweight Directory Services), o AD FS (Serviços de Federação do Active Directory) e o AD RMS (Active Directory Rights Management Services).

Ao comparar o AD DS com o Microsoft Entra ID, é importante observar as seguintes características do AD DS:

- O AD DS é um serviço de diretório verdadeiro, com uma estrutura hierárquica baseada em X.500.
- O AD DS usa o DNS (Sistema de Nomes de Domínio) para localizar recursos como controladores de domínio.
- Você pode consultar e gerenciar o AD DS usando chamadas LDAP (Lightweight Directory Access Protocol).
- O AD DS usa principalmente o protocolo Kerberos para autenticação.
- O AD DS usa UOs e GPOs para gerenciamento.
- O AD DS inclui objetos de computador, representando computadores que ingressam em um domínio do Active Directory.
- O AD DS usa relações de confiança entre domínios para gerenciamento delegado.

Você pode implantar o AD DS em uma máquina virtual do Azure para habilitar a escalabilidade e a disponibilidade de um AD DS local. No entanto, a implantação do AD DS em uma máquina virtual do Azure não faz uso do Microsoft Entra ID.

 Observação

A implantação do AD DS em uma máquina virtual do Azure requer um ou mais discos de dados extras do Azure porque você não deve usar a unidade C para armazenamento do AD DS. Esses discos são necessários para armazenar o banco de dados, os logs e a pasta sysvol do AD DS. A configuração Preferência do Cache de Host para esses discos deve ser definida como Nenhum.

### Características do Microsoft Entra ID

Embora o Microsoft Entra ID tenha muitas semelhanças com o AD DS, também existem muitas diferenças. É importante perceber que o uso do Microsoft Entra é diferente de implantar um controlador de domínio do Active Directory em uma máquina virtual do Azure e adicioná-lo ao seu domínio local.

Ao comparar o Microsoft Entra ID com o AD DS, é importante observar as seguintes características do Microsoft Entra:

- O Microsoft Entra ID é principalmente uma solução de identidade e foi projetado para aplicativos baseados na Internet, utilizando comunicações HTTP (porta 80) e HTTPS (porta 443).
- O Microsoft Entra ID é um serviço de diretório multilocatário.
- Os usuários e grupos do Microsoft Entra são criados em uma estrutura simples e não há UOs ou GPOs.
- Você não pode consultar o Microsoft Entra ID usando LDAP. Em vez disso, o Microsoft Entra ID usa a API REST por HTTP e HTTPS.
- O Microsoft Entra ID não usa a autenticação do Kerberos. Em vez disso, ele usa os protocolos HTTP e HTTPS, como SAML, especificação Web Services Federation e OpenID Connect para autenticação e OAuth para autorização.
- O Microsoft Entra ID inclui serviços de federação, e muitos serviços de terceiros, como o Facebook, são federados e têm relação de confiança com o Microsoft Entra ID.
# Examinar o Microsoft Entra ID como um serviço de diretório para aplicativos de nuvem

Concluído100 XP

- 2 minutos

Ao implantar serviços de nuvem como o Microsoft 365 ou Intune, você também precisa ter serviços de diretório na nuvem para fornecer autenticação e autorização para esses serviços. Por isso, cada serviço de nuvem que precisa de autenticação criará seu próprio locatário do Microsoft Entra. Quando uma única organização usa mais de um serviço de nuvem, é muito mais conveniente para esses serviços de nuvem usar um único diretório de nuvem em vez de ter diretórios separados para cada serviço.

Agora é possível ter um serviço de identidade que abrange todos os serviços baseados em nuvem da Microsoft, como Microsoft 365, Azure, Microsoft Dynamics 365 e Intune. O Microsoft Entra ID fornece aos desenvolvedores autenticação e autorização centralizadas para aplicativos no Azure usando outros provedores de identidade ou AD DS local. O Microsoft Entra ID pode fornecer aos usuários uma experiência de SSO ao usar aplicativos como Facebook, serviços do Google, Yahoo ou serviços em nuvem da Microsoft.

O processo de implementação do suporte ao Microsoft Entra ID para aplicativos personalizados é bastante complexo e além do escopo deste curso. No entanto, o portal do Azure e o Microsoft Visual Studio 2013 e posteriores tornam o processo de configuração desse suporte mais simples.

Em particular, você pode habilitar a autenticação do Microsoft Entra para o recurso Aplicativos Web do Serviço de Aplicativo do Azure diretamente na folha Autenticação/Autorização no portal do Azure. Ao designar o locatário do Microsoft Entra, você pode garantir que somente usuários com contas nesse diretório possam acessar o site. É possível aplicar configurações de autenticação diferentes a slots de implantação individuais.

Para obter mais informações, confira [Configurar seu aplicativo do Serviço de Aplicativo para usar o logon do Microsoft Entra](https://learn.microsoft.com/pt-br/azure/app-service/configure-authentication-provider-aad).

# Comparar os planos P1 e P2 do Microsoft Entra ID

Concluído100 XP

- 4 minutos

A camada P1 ou P2 do Microsoft Entra fornece funcionalidade extra em comparação com as edições Gratuito e Office 365. No entanto, as versões premium exigem custo adicional por provisionamento de usuário. O Microsoft Entra ID P1 ou P2 vem em duas versões P1 e P2. Você pode adquiri-lo como uma licença extra ou como parte do Microsoft Enterprise Mobility + Security, que também inclui a licença para Proteção de Informações do Azure e Intune.

A Microsoft fornece um período de avaliação gratuito que pode ser usado para experimentar a funcionalidade completa da edição Microsoft Entra ID P2. Os seguintes recursos estão disponíveis na edição P1 do Microsoft Entra ID:

- **Gerenciamento de grupos de autoatendimento**. Ele simplifica a administração de grupos em que os usuários recebem os direitos de criar e gerenciar os grupos. Os usuários finais podem criar solicitações para ingressar em outros grupos e os proprietários do grupo podem aprovar solicitações e manter as associações de seus grupos.
- **Alertas e relatórios de segurança avançados**. Você pode monitorar e proteger o acesso a seus aplicativos de nuvem exibindo registros detalhados que mostrem anomalias mais avançadas e relatórios de padrão de acesso inconsistente. Relatórios avançados são baseados em aprendizado de máquina e podem ajudar você a obter novas estratégias para melhorar a segurança do acesso e responder a potenciais ameaças.
- **Autenticação multifator**. A MFA (autenticação multifator) completa funciona com aplicativos locais (usando rede virtual privada [VPN], RADIUS e outros), Azure, Microsoft 365, Dynamics 365 e aplicativos de galeria do Microsoft Entra de terceiros. Ela não funciona com aplicativos prontos para uso fora do navegador, como o Microsoft Outlook. A autenticação multifator completa é abordada com mais detalhes nas unidades a seguir nesta lição.
- **Licenciamento do Microsoft Identity Manager (MIM)**. O MIM integra-se ao Microsoft Entra ID P1 ou P2 para fornecer soluções de identidade híbrida. O MIM pode fazer a ponte entre vários repositórios de autenticação locais, como AD DS, LDAP, Oracle e outros aplicativos com Microsoft Entra ID. Isso fornece experiências consistentes para soluções SaaS e aplicativos LOB (linha de negócios) locais.
- **SLA empresarial de 99,9%**. Você tem garantia de pelo menos 99,9% de disponibilidade do serviço Microsoft Entra ID P1 ou P2. O mesmo SLA se aplica ao Microsoft Entra Basic.
- **Redefinição de senha com write-back**. A redefinição de senha de autoatendimento segue a política de senha local do Active Directory.
- **Recurso Cloud App Discovery do Microsoft Entra ID**. Esse recurso descobre os aplicativos baseados em nuvem usados com mais frequência.
- **Acesso Condicional com base no dispositivo, grupo ou local**. Isso permite configurar o acesso condicional para recursos críticos com base em vários critérios.
- **Microsoft Entra Connect Health**. Você pode usar essa ferramenta para obter informações operacionais sobre o Microsoft Entra ID. Ela funciona com alertas, contadores de desempenho, padrões de uso e definições de configuração e apresenta as informações coletadas no portal do Microsoft Entra Connect Health.

Além desses recursos, a licença do Microsoft Entra ID P2 fornece funcionalidades extras:

- **Proteção do Microsoft Entra ID**. Esse recurso fornece funcionalidades aprimoradas para monitorar e proteger contas de usuário. Você pode definir políticas de risco do usuário e políticas de entrada. Além disso, você pode examinar o comportamento dos usuários e sinalizar os usuários quanto a riscos.
- **Microsoft Entra Privileged Identity Management**. Essa funcionalidade permite configurar níveis de segurança adicionais para usuários privilegiados, como administradores. Com Privileged Identity Management, você define administradores permanentes e temporários. Você também define um fluxo de trabalho de política que é ativado sempre que alguém deseja usar privilégios administrativos para executar alguma tarefa.

 Observação

Os planos mudam com frequência. Verifique o site da Microsoft para ver os planos e os recursos atuais.

# Examinar o Microsoft Entra Domain Services

Concluído100 XP

- 4 minutos

Na maioria das organizações atualmente, os aplicativos LOB ((linha de negócios) são implantados em computadores e dispositivos que são membros do domínio. Essas organizações usam credenciais baseadas no AD DS para autenticação. A Política de Grupo as gerencia. Quando você considera mover esses aplicativos para serem executados no Azure, um dos principais problemas é como fornecer serviços de autenticação para esses aplicativos. Para atender a essa necessidade, você pode optar por implementar uma VPN (rede virtual privada) site a site entre sua infraestrutura local e a IaaS do Azure ou implantar controladores de domínio de réplica do AD DS local como VMs (máquinas virtuais) no Azure. Essas abordagens podem envolver mais custos e esforço administrativo. Além disso, a diferença entre essas duas abordagens é que, com a primeira opção, o tráfego de autenticação cruzará a VPN, enquanto na segunda opção, o tráfego de replicação cruzará a VPN e o tráfego de autenticação permanecerá na nuvem.

A Microsoft fornece o Microsoft Entra ID Domain Services como alternativa a essas abordagens. Esse serviço, que é executado como parte da camada P1 ou P2 do Microsoft Entra ID, fornece serviços de domínio, como gerenciamento de Política de Grupo, ingresso no domínio e autenticação Kerberos para seu locatário do Microsoft Entra. Esses serviços são totalmente compatíveis com o AD DS implantado localmente, portanto, você pode usá-los sem implantar e gerenciar controladores de domínio adicionais na nuvem.

![Diagrama que mostra a Visão Geral do Microsoft Entra Domain Services.](https://learn.microsoft.com/pt-br/training/wwl-azure/understand-azure-active-directory/media/azure-active-directory-virtual-network-340081c4.png)

Como o Microsoft Entra ID pode se integrar ao AD DS local, quando você implementa o Microsoft Entra Connect, os usuários podem utilizar credenciais organizacionais no AD DS local e no Microsoft Entra Domain Services. Mesmo que você não tenha o AD DS implantado localmente, poderá optar por usar o Microsoft Entra Domain Services como um serviço somente em nuvem. Isso permite que você tenha uma funcionalidade semelhante ao AD DS implantada localmente sem precisar implantar nenhum controlador de domínio local ou na nuvem. Por exemplo, uma organização pode optar por criar um locatário do Microsoft Entra e habilitar o Microsoft Entra Domain Services e, em seguida, implantar uma rede virtual entre seus recursos locais e o locatário do Microsoft Entra. Você pode habilitar o Microsoft Entra Domain Services para essa rede virtual para que todos os usuários e serviços locais possam usar os serviços de domínio do Microsoft Entra ID.

O Microsoft Entra Domain Services fornece vários benefícios para as organizações, como:

- Os administradores não precisam gerenciar, atualizar e monitorar controladores de domínio.
- Os administradores não precisam implantar e gerenciar a replicação do Active Directory.
- Não é necessário ter administradores de domínio ou grupos de administradores de empresa para domínios que o Microsoft Entra ID gerencia.

Se optar por implementar Microsoft Entra Domain Services, você precisará estar ciente das limitações atuais do serviço. Estão incluídos:

- Há suporte apenas para o objeto do Active Directory do computador de base.
- É possível estender o esquema para o domínio do Microsoft Entra Domain Services.
- A estrutura da UO (unidade organizacional) é simples e não há suporte para UOs aninhadas no momento.
- Há um GPO (objeto Política de Grupo) interno e ele existe para contas de computador e usuário.
- Não é possível direcionar UOs com GPOs internos. Além disso, você não pode usar filtros de Instrumentação de Gerenciamento do Windows, nem filtragem de grupo de segurança.

Usando o Microsoft Entra Domain Services, você pode migrar livremente aplicativos que usam LDAP, NTLM ou os protocolos Kerberos de sua infraestrutura local para a nuvem. Você também pode usar aplicativos como o Microsoft SQL Server ou o Microsoft SharePoint Server em VMs ou implantá-los no IaaS do Azure, sem a necessidade de controladores de domínio na nuvem ou uma VPN para a infraestrutura local.

Você pode habilitar o Microsoft Entra Domain Services usando o portal do Azure. Esse serviço cobra por hora com base no tamanho do diretório.

# Resumo

Concluído100 XP

- 1 minuto

O Active Directory fornece o serviço principal de gerenciamento de identidades. O AD DS é a solução local tradicional, enquanto o Microsoft Entra ID é a solução baseada em nuvem. O Microsoft Entra ID é frequentemente adotado a princípio para facilitar a autenticação para aplicativos baseados em nuvem, mas é capaz de fornecer serviços de autenticação para toda a infraestrutura. Embora elas forneçam soluções semelhantes, cada uma oferece funcionalidades diferentes e geralmente são usadas juntas para fornecer a melhor solução da categoria. O Microsoft Entra ID é oferecido como um serviço gratuito, com níveis pagos para recursos adicionais, dependendo das necessidades da organização.

### Saiba mais

- [O que é o Microsoft Entra ID?](https://learn.microsoft.com/pt-br/azure/active-directory/fundamentals/active-directory-whatis)
- [Comparar o Active Directory com o Microsoft Entra ID](https://learn.microsoft.com/pt-br/azure/active-directory/fundamentals/active-directory-compare-azure-ad-to-ad)