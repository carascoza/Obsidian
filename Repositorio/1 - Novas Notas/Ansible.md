---
tags: 
Criado em: <% tp.file.creation_date("YYYY-MM-DD HH:mm") %>
Humor: <% tp.system.prompt("Como está o seu humor hoje?") %>
---
###### Status: #developed

----
# Conceito Geral



----
# Conclusão



____
# Referências
---
## <font color="#00b050">Área de Captura</font>

Fleeting (ideia rápida)
1. 
Permanente (ideia rmaduras)
 2. 
Literatura (informações de 3s)
 3. 

---

# O que tenho que fazer hoje?

- [ ] (Comece com o que seria fácil resolver)
	- [ ] Agradeça 


---

# O que eu poderia ter feito diferente:

2025-02-25 08:02

Source: [Ansible.Windows — Ansible Community Documentation](https://docs.ansible.com/ansible/latest/collections/ansible/windows/index.html#plugins-in-ansible-windows) | [(704) Seus primeiros passos com Ansible | Ansible ad hoc - YouTube](https://www.youtube.com/watch?v=LG6O2IL8UIg)

## Conceitos do Ansible

O que é Ansible


Esses conceitos são comuns a todos os usos do Ansible. Você deve entendê-los antes de usar o Ansible ou ler a documentação.

- [**Control node**](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#control-node)
- [**Managed nodes](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#managed-nodes)
- [Inventory](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#inventory)
- [Playbooks](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#playbooks)
	- [Plays](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#plays)
		- [Roles](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#roles)
		- [Tasks](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#tasks)
		- [Handlers](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#handlers)
- [Modules](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#modules)
- [Plugins](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#plugins)
- [Collections](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#collections)

**[Control node (Nó de controle)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id1) [Á](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#control-node "Link to this heading")**

A máquina a partir da qual você executa as ferramentas da CLI do Ansible ( , , e outras). Você pode usar qualquer computador que atenda aos requisitos de software como um **nó de** **controle** - laptops, desktops compartilhados e servidores podem executar o Ansible. Você também pode executar o Ansible em contêineres conhecidos como [Ambientes de Execução](https://docs.ansible.com/ansible/latest/getting_started_ee/index.html#getting-started-ee-index).ansible-playbookansibleansible-vault

Vários **nós de** **controle** são possíveis, mas o próprio Ansible não coordena entre eles, consulte para esses recursos.AAP

**[Managed nodes (Nó gerenciados)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id2)**

Também chamados de 'hosts', esses são os dispositivos de destino (servidores, dispositivos de rede ou qualquer computador) que você pretende gerenciar com o Ansible.

O Ansible normalmente não é instalado em **nós**gerenciados, a menos que você esteja usando o , mas isso é raro e não é a configuração recomendada.ansible-pull

**[Inventory (Inventário)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id3)**

Uma lista de nós gerenciados fornecidos por uma ou mais 'fontes **de**inventário'. Seu inventário pode especificar informações específicas para cada **nó**, como endereço IP. Também é usado para atribuir grupos, que permitem a seleção **de nós** no Play e a atribuição de variáveis em massa.

Para saber mais sobre inventário, consulte [a seção Trabalhando com Inventário](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html#intro-inventory). Às vezes, um arquivo de origem de inventário também é chamado de 'arquivo host'.

**[Playbooks](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id4)**

Eles contêm Plays (que são a unidade básica de execução do Ansible). Este é um 'conceito de execução' e como descrevemos os arquivos nos quais operamos.ansible-playbook

Os manuais são escritos em YAML e são fáceis de ler, escrever, compartilhar e entender. Para saber mais sobre playbooks, consulte [Ansible playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html#about-playbooks).

**[Plays (Execucao)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id5)**

O contexto principal para a execução do Ansible, este objeto de playbook mapeia os **nós**gerenciados (hosts) para tarefas. O Play contém variáveis, funções e listas ordenadas de tarefas e pode ser executado repetidamente. Basicamente, consiste em um loop implícito sobre os hosts e tarefas mapeados e define como iterar sobre eles.

**[Roles (Papéis)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id6)**

Uma distribuição limitada de conteúdo reutilizável do Ansible (tarefas, manipuladores, variáveis, plug-ins, modelos e arquivos) para uso dentro de um Play.

Para usar qualquer recurso de Função, a própria Função deve ser importada para a Reprodução.

**[Tasks (Tarefas)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id7)**

A definição de uma 'ação' a ser aplicada ao host gerenciado. Você pode executar uma única tarefa uma vez com um comando ad hoc usando or (ambos criam um Play virtual).ansibleansible-console

**[Handlers (Manipuladores)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id8)**

Uma forma especial de uma tarefa, que só é executada quando notificada por uma tarefa anterior que resultou em um status 'alterado'.

**[Modules (Módulos)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id9)**

O código ou binários que o Ansible copia e executa em cada **nó** gerenciado (quando necessário) para realizar a ação definida em cada tarefa.

Cada módulo tem um uso específico, desde a administração de usuários em um tipo específico de banco de dados até o gerenciamento de interfaces VLAN em um tipo específico de dispositivo de rede.

Você pode invocar um único módulo com uma tarefa ou invocar vários módulos diferentes em um guia estratégico. Os módulos do Ansible são agrupados em coleções. Para ter uma ideia de quantas coleções o Ansible inclui, consulte o [Índice de coleções](https://docs.ansible.com/ansible/latest/collections/index.html#list-of-collections).

**[Plugins](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id10)**

Partes de código que expandem os principais recursos do Ansible. Os plug-ins podem **controlar** como você se conecta a um **nó gerenciado** (plug-ins de conexão), manipular dados (plugins de filtro) e até **controlar** o que é exibido no console (plugins de retorno de chamada).

Consulte [Trabalhando com plug-ins](https://docs.ansible.com/ansible/latest/plugins/plugins.html#working-with-plugins) para obter detalhes.

**[Collections (Coleções)](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html#id11)**

Um formato no qual o conteúdo do Ansible é distribuído que pode conter playbooks, funções, módulos e plug-ins. Você pode instalar e usar coleções por meio [do Ansible Galaxy](https://galaxy.ansible.com/).

Para saber mais sobre coleções, consulte [Usar coleções do Ansible](https://docs.ansible.com/ansible/latest/collections_guide/index.html#collections).

Os recursos de coleção podem ser usados de forma independente e discreta uns dos outros.

