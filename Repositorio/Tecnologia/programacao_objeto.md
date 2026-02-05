[Python Tutorial](https://www.w3schools.com/python/)
[9. Classes — Python 3.13.1 documentation](https://docs.python.org/3/tutorial/classes.html)

O bom desenvolvimento de código é essencial na Engenharia de Dados para a construção de sistemas robustos, eficientes, e que consigam trabalhar com fluxos otimizados e grandes volumes de dados. Para facilitar o desenvolvimento do produto em equipe, é importante seguir também boas práticas de Engenharia de Software, e nesse contexto, surge o uso de paradigmas de programação diferentes, como a **Programação Orientada a Objetos** (POO).

Nesse artigo, vamos conhecer um pouco mais sobre a Programação Orientada a Objetos através de exemplos de código em Python explorando as características desse conceito.

## O que é Programação Orientada a Objetos (POO)?

A Programação Orientada a Objetos (POO), também conhecida no inglês como _Object Oriented Programming (OOP)_, é um **paradigma de programação**, uma maneira de organizar código que propõe a ideia de pôr em conjunto as seções do código com dados e comportamentos relacionados, de maneira **encapsulada**. É também uma abordagem poderosa para estruturar softwares para análises e interpretação de grandes volumes de dados.

Como o nome do paradigma sugere, esse formato se baseia na criação de **objetos**, que são os representantes de um modelo (ou ideia) que chamamos de **classe**. Uma classe, por sua vez, é uma estrutura que possui atributos (características) e métodos (funções) associados a ela.

![Na imagem, uma seção com título “Classe: Produto”, localizado no canto superior. Dentro dessa seção, há uma ilustração de uma caixa verde, que tem ao seu lado os escritos “Nome”, “Preço” e “Quantidade”. Abaixo dessa ilustração, há mais três subseções nomeadas de “OBJETO”. Da esquerda para a direta, a primeira subseção tem uma ilustração de uma caixa de leite azul, com os conteúdos: Leite, R$ 7.99 e 10;  a segunda subseção tem uma ilustração de uma maçã vermelha, com os conteúdos: Maçã, R$0.99 e 15; e a terceira subseção tem uma ilustração de uma garrafa de água azul, com os conteúdos: Água, R$1.99 e 20.](https://www.alura.com.br/artigos/assets/python-poo-engenharia-dados/img01_overview_classes.jpg)

Para exemplificar, podemos pensar na definição de uma classe para representar um **Produto** em um estoque. E vamos considerar que esse produto tem atributos de _nome_, _preço_ e _quantidade_. O código abaixo mostra a criação dessa classe no Python.

```
class Produto:

  def __init__(self, nome, preco, quantidade):
    self.nome = nome
    self.preco = preco
    self.quantidade = quantidade
```

![Na imagem, uma seção nomeada “Classe: Produto”. Dentro dessa seção, há uma ilustração de uma caixa verde fechada com fita. À direita da caixa, há três campos de texto, são eles: “Nome”, “Preço” e “Quantidade”.](https://www.alura.com.br/artigos/assets/python-poo-engenharia-dados/img02_classe_produto.jpg)

A partir desse momento, já temos um modelo do que é um produto. E pode-se criar as instâncias desse modelo, que chamamos de objetos. Por exemplo, criamos um objeto nomeado `p1` que possui os atributos: nome “Água”, preço “0.99”, e quantidade “20”.

```
# Criação de uma instância da classe Produto, chamada produto1.
p1 = Produto("Água", 1.99, 20)
```

![Na imagem, uma seção nomeada “Objeto”. Dentro dessa seção, há uma ilustração de uma garrafa de água azul. A direita da garrafa de água, há três campos de texto, são eles: “Água”, “R$1.99” e “20”.](https://www.alura.com.br/artigos/assets/python-poo-engenharia-dados/img03_objeto_agua.jpg)

E pronto, criamos um objeto da nossa classe Produto. Para conseguirmos observar uma resposta clara sobre seus atributos e/ou comportamentos, precisamos criar um **método** para realizar ações com essa classe.

### Criação de métodos

Uma classe é dotada de **métodos**, que são funções para **manipular** atributos da classe e representar todos os seus comportamentos. Por exemplo, poderíamos fazer um método chamado `mostrar_info` para mostrar os valores de nome, preço e quantidade.

```
class Produto:

  def __init__(self, nome, preco, quantidade):
    self.nome = nome
    self.preco = preco
    self.quantidade = quantidade

  def mostrar_info(self):
    print(f"Nome: {self.nome}")
    print(f"Preço: R${self.preco}")
    print(f"Quantidade: {self.quantidade}")
```

E agora, podemos instanciar novamente um objeto novo, e chamar esse método da classe.

```
p1 = Produto("Água", 1.99, 20)
p1.mostrar_info()
```

Feito isso, teremos a saída do código com as informações do nosso produto:

```
Nome: Água
Preço: R$1.99
Quantidade: 20
```

Para um segundo produto, também teremos o mesmo funcionamento:

```
p2 = Produto("Refrigerante", 4.99, 25)
p2.mostrar_info()
```

```
Nome: Refrigerante
Preço: R$4.99
Quantidade: 25
```

![Na imagem, uma seção nomeada “Objeto”. Dentro dessa seção, há uma ilustração de uma lata de refrigerante. A direita da lata de refrigerante, há três campos de texto, são eles: “Refrigerante”, “R$4.99” e “25”.](https://www.alura.com.br/artigos/assets/python-poo-engenharia-dados/img04_objeto_refrigerante.jpg)

O trabalho com métodos também permite criar comportamentos e regras utilizando os atributos da classe. Por exemplo, podemos criar um método `mostrar_valor_total_estoque()`, que calcula a multiplicação do valor da quantidade e o valor do preço unitário dos produtos disponíveis em estoque.

```
class Produto:

  def __init__(self, nome, preco, quantidade):
    self.nome = nome
    self.preco = preco
    self.quantidade = quantidade

  def mostrar_info(self):
    print(f"Nome: {self.nome}")
    print(f"Preço: R${self.preco}")
    print(f"Quantidade: {self.quantidade}")

  def mostrar_valor_total_estoque(self):
    valor_total = self.preco * self.quantidade
    print(f"O valor total de estoque deste produto é R${round(valor_total, 2)}")

p2 = Produto("Refrigerante", 4.99, 25)
p2.mostrar_info()
p2.mostrar_valor_total_estoque()
```

```
Nome: Refrigerante
Preço: R$4.99
Quantidade: 25
O valor total de estoque deste produto é R$124.75
```

E pronto, temos dois métodos para mostrar informações gerais sobre um produto, e também mostrar o valor total que será obtido com a venda desses itens.

[![Banner da Escola de Data Science: Matricula-se na escola de Data Science. Junte-se a uma comunidade de mais de 500 mil estudantes. Na Alura você tem acesso a todos os cursos em uma única assinatura; tem novos lançamentos a cada semana; desafios práticos. Clique e saiba mais!](https://www.alura.com.br/artigos/assets/alura-matricula-maior-escola-tecnologia-brasil-mais-500-mil-estudantes/matricula-escola-data-science-alura-saiba-mais-versao-mobile.png)](https://www.alura.com.br/escola-data-science?utm_source=blog&utm_medium=banner&utm_campaign=banners-default-blog)

## Pilares da Programação Orientada a Objetos

![Figura com título “Os quatro pilares de POO”. No centro da imagem, temos quatro pilares de cores preto e verde, cada pilar com um nome. O primeiro chama-se “Abstração”, o segundo “Encapsulamento”, o terceiro “Herança” e o quatro “Polimofirsmo”.](https://www.alura.com.br/artigos/assets/python-poo-engenharia-dados/img05_quatro_pilares.jpg)

São quatro os pilares da programação orientada a objetos:

- Abstração
- Encapsulamento
- Herança
- Polimorfismo

Vamos conhecer cada um desses princípios?

### Abstração

Essa característica nos permite representar modelos e estruturas complexas de forma simplificada e fácil de entender, por meio do uso de classes e métodos, que vão representar comportamentos e estados de um objeto. Por exemplo, uma classe chamada _Animal_ pode ser construída como um modelo que tem informações como “nome” e “tamanho”, e comportamentos como “comer” e “dormir”. Essa classe pode representar vários animais diferentes, de forma **abstraída**, sem especificar diretamente o animal, mas conseguindo representá-los.

Outro exemplo abstraído seria um modelo de Machine Learning para regressão, como uma Regressão Linear ou Logística. Essas duas técnicas possuem métodos em comum, um de treino (`fit`) e outro para predição (`predict`), que podemos generalizar e construir uma classe `Regressor`. Essa classe, por sua vez, pode depois servir de base para construção de outras classes derivadas.

### Encapsulamento

Representa a capacidade de construir seções do código de maneira a organizar funções e métodos semelhantes em um mesmo objeto, ocultando informações internas que não deveriam ser acessadas por outros métodos e/ou objetos. O Python providencia mecanismos para isolar e restringir acesso de atributos em métodos fora de uma classe. A maneira mais comum é por meio de uma técnica chamada [name mangling](https://docs.python.org/3/tutorial/classes.html#private-variables).

### Herança

Representa a capacidade de criar novas classes a partir de outras classes existentes, com a função de estender funcionalidades, e possibilita reutilizar código. A herança permite que classes **compartilhem comportamentos** e atributos comuns, ao mesmo tempo que permitem que as classes filhas derivadas possuam novas funcionalidades específicas. Por meio da herança, também é possível definir uma ordem de hierarquia entre os objetos.

Retomando ao exemplo da classe `Produto`, nós poderíamos criar uma classe derivada chamada `ProdutoPerecivel`. Essa classe derivada tem todas as informações da classe pai e possui um atributo adicional chamado `data_validade` para representar o vencimento do produto.

![Figura com uma seção principal, ligada a outras duas seções por meio de fios. A seção principal, localizada no centro superior, tem o título “CLASSE: PRODUTO PERECÍVEL”, e dentro dessa seção há uma ilustração de uma caixa verde fechada com uma fita, ao lado direito da ilustração, há quatro campos de texto, são eles: “Nome”, “Preço”, “Quantidade” e “Data de validade”. A segunda seção está localizada no canto inferior esquerdo e é nomeada “OBJETO”. O conteúdo dessa seção é uma ilustração de uma caixa de leite azul, e ao lado direto, há quatro campos de texto com os valores: “Leite”,” R$7.99”, “10” e “10/05/2023”. E a terceira seção, localizada no canto inferior direito, nomeada “OBJETO”, dentro dessa seção há uma ilustração de uma maçã vermelha, e ao lado direito, quatro campos de texto com os valores: “Maçã”,” R$0.99”, “15” e “28/06/2025”.](https://www.alura.com.br/artigos/assets/python-poo-engenharia-dados/img6_classes_derivadas.jpg)

A classe `ProdutoPerecivel` pode ser construída da seguinte forma:

```
class ProdutoPerecivel(Produto):

  # Adição de um novo atributo "data_validade"
  def __init__(self, nome, preco, quantidade, data_validade):
    super().__init__(nome, preco, quantidade)
    self.data_validade = data_validade

  # Novo comportamento de mostrar a validade do Produto.
  def mostrar_validade(self):
    print(f"O produto vence no dia {self.data_validade}")
```

Ao criar um novo objeto da classe `ProdutoPerecivel`, podemos utilizar tanto os métodos da classe pai (Produto), quanto também o método novo `mostrar_validade`.

```
p3 = ProdutoPerecivel('Leite', 7.99, 10, '10/05/2023')
p3.mostrar_info()
p3.mostrar_valor_total_estoque()
p3.mostrar_validade() # Método novo
```

```
Nome: Leite
Preço: R$7.99
Quantidade: 10
O valor total de estoque deste produto é R$79.9
O produto vence no dia 10/05/2023
```

### Polimorfismo

Representa a capacidade de um objeto ser utilizado com comportamentos de maneiras diferentes, a depender do contexto em que é inserido. Essa característica é trabalhada por meio da **sobrecarga de métodos**, uma técnica em que implementações diferentes são fornecidas por meio de diferentes tipos de parâmetros ou por meio de herança, onde, por exemplo, as classes filhas podem ter comportamentos diferentes das classes pai (super classes).

No caso das classes `Produto` e `ProdutoPerecivel`, o método `mostrar_info()` pode ter um comportamento diferente na classe derivada `ProdutoPerecivel`, onde podemos adicionar um aviso informando que o produto é perecível.

```
class ProdutoPerecivel(Produto):

  def __init__(self, nome, preco, quantidade, data_validade):
    super().__init__(nome, preco, quantidade)
    self.data_validade = data_validade

  def mostrar_validade(self):
    print(f"O produto vence no dia {self.data_validade}")

  def mostrar_info(self):
    super().mostrar_info()
    print("="*30)
    print(f"Esse produto é perecível!")
    print("="*30)

p4 = ProdutoPerecivel('Maçã', 0.99, 15, '28/06/2025')
p4.mostrar_info()
p4.mostrar_valor_total_estoque()
p4.mostrar_validade() # Método sobrecarregado
```

```
Nome: Maçã
Preço: R$0.99
Quantidade: 15
==============================
Esse produto é perecível!
==============================
O valor total de estoque deste produto é R$14.85
O produto vence no dia '28/06/2025'
```

A característica de uma classe derivada compartilhar o mesmo nome de uma classe pai facilita a aplicação e uso do mesmo método em laços de repetição e outras situações quando precisa-se usar objetos distintos de várias classes derivadas. No exemplo abaixo, utilizamos um laço de repetição para aplicar o mesmo método `mostrar_info()` em uma lista com um carrinho de compras dos objetos criados.

```
carrinho_produtos = [
    Produto("Água", 1.99, 20),
    Produto("Refrigerante", 4.99, 25),
    ProdutoPerecivel('Leite', 7.99, 10, '10/05/2023'),
    ProdutoPerecivel('Maçã', 0.99, 15, '28/06/2025')
]

for i in carrinho_produtos:
  i.mostrar_info()
  print("-=" * 30)
```

```
Nome: Água
Preço: R$1.99
Quantidade: 20
-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
Nome: Refrigerante
Preço: R$4.99
Quantidade: 25
-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
Nome: Leite
Preço: R$7.99
Quantidade: 10
==============================
Esse produto é perecível!
==============================
-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
Nome: Maçã
Preço: R$0.99
Quantidade: 15
==============================
Esse produto é perecível!
==============================
-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
```

## Benefícios de utilizar POO em Engenharia de Dados

Profissionais que trabalham com programação e dados, principalmente em papéis de [Engenharia de Dados](https://www.alura.com.br/artigos/engenharia-dados), precisam estar alinhados com práticas de Engenharia de Software. É necessário, além do conhecimento específico nas ferramentas e estruturas de dados, ter a habilidade de construir um **código reutilizável e de fácil manutenção**, facilitando o trabalho colaborativo em grandes equipes.

Para ajudar a sanar essas necessidades, o paradigma POO possui vários benefícios que atendem a esses requisitos. Dentre eles, podemos listar os principais:

1. **Reutilização de código**: Por meio da herança e composição, podemos criar novas classes com base em outras já existentes. Economizando tempo e esforço, sem reescrita de código do zero. Processos como limpeza e tratamento de dados, pipelines de ETL, conexões com bancos e fontes de dados podem ser feitos através do uso de classes, o que pode reduzir o tamanho do código e melhorar a legibilidade.
2. **Modularidade**: Ao utilizar o encapsulamento, podemos construir partes do código dedicadas a funções específicas, criando também métodos que ocultam detalhes de implementação e expõem apenas a interface pública de um objeto.
3. **Abstração**: É possível representar objetos complexos de forma mais simples e fácil de entender, tornando o código mais legível e compreensível para outros devs. Pode-se trabalhar desde modelos matemáticos e processos de fluxo de trabalho até a estrutura de dados específicas de cada projeto.
4. **Flexibilidade**: O código permite adaptação à mudanças e adição de novos recursos mais facilmente, de acordo com a necessidade de cada negócio. Em cenários de Big Data, a escalabilidade é um dos fatores principais para garantir que uma aplicação e projeto continue apresentando bom desempenho.
5. **Segurança**: A interação entre os objetos pode ser limitada quanto a dados internos de um objeto, promovendo um meio mais seguro de interação e prevenindo o acesso não-autorizado.
6. **Maior produtividade**: A reutilização de código e modularidade tornam o código uma prática produtiva para a equipe, pois facilita a criação, o teste e a manutenção de código, reduzindo a quantidade de trabalho manual.

## Conclusão

E aí, curtiu? Aqui na Alura nós temos vários conteúdos voltados à Engenharia de Dados. Convidamos você a conhecer a [Formação Iniciando em Engenharia de Dados](https://www.alura.com.br/formacao-iniciando-engenharia-dados), uma trilha de estudos com conteúdos de Linux, Python, ferramentas de Big Data, pipelines e como trabalhar dados em nuvem.

Se você já deu seus primeiros passos em Ciência de Dados, também te convidamos a conhecer o [Challenge de Data Science 2° Edição](https://www.alura.com.br/challenges/data-science-2), um desafio pensado para ser trabalhado em 4 semanas, no qual você vai utilizar a ferramenta PySpark para contribuir no processo de análise de dados dos imóveis. Lembrando que somente estudantes da Alura têm acesso ao Challenge.

O Jupyter Notebook com os códigos utilizados nesse artigo pode ser encontrado através deste link:

- [Artigo - Python: utilizando POO para Engenharia de Dados.ipynb](https://caelum-online-public.s3.amazonaws.com/artigo-python-poo-engenharia-dados/projeto.zip)

Mergulhe em tecnologia! 🤿🌊