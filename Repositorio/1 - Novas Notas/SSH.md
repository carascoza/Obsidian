
2025-02-25 17:44

Source: [https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux)>

## Aprender o que é Aprender como configurar SSH linux acesso seguro


Vídeo de configuração 
[🤩🤩 Configuração do OpenSSH Server no Ubuntu Server 22.04.x LTS Projeto Bora para Prática 🤩🤩](https://www.youtube.com/watch?v=-cforvm_oV0)

Gerando uma nova chave SSH e adicionando-a ao agente SSH

Depois de verificar a existência de chaves SSH, é possível gerar uma nova chave SSH para autenticação e adicioná-la ao ssh-agent.

Platform navigation

- [Mac](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=mac)
- [Windows](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=windows)
- [Linux](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux)

Neste artigo

- [Sobre frases secretas da chave SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#about-ssh-key-passphrases)
- [Gerar uma nova chave SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#generating-a-new-ssh-key)
- [Adicionar sua chave SSH ao ssh-agent](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#adding-your-ssh-key-to-the-ssh-agent)
- [Gerar uma nova chave SSH para uma chave de segurança de hardware](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#generating-a-new-ssh-key-for-a-hardware-security-key)

[Sobre frases secretas da chave SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#about-ssh-key-passphrases)

Você pode acessar e gravar dados nos repositórios em GitHub usando o protocolo SSH (Secure Shell Protocol). Ao se conectar por meio do SSH, você se autentica usando um arquivo de chave privada no computador local. Para saber mais, confira [Sobre o SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/about-ssh).

Ao gerar uma chave SSH, você pode adicionar uma frase secreta para proteger ainda mais a chave. Sempre que você usar a chave, deverá inserir a frase secreta. Se sua chave tiver uma frase secreta e você não quiser inserir a frase secreta sempre que usar a chave, poderá adicionar sua chave ao agente SSH. O agente SSH gerencia suas chaves SSH e lembra sua frase secreta.

Se você ainda não tem uma chave SSH, você deve gerar uma nova chave SSH para usar para a autenticação. Se você não tem certeza se já tem uma chave SSH, você pode verificar se há chaves existentes. Para saber mais, confira [Verificar se há chaves SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys).

Se você deseja usar uma chave de segurança de hardware para efetuar a autenticação no GitHub, deverá gerar uma nova chave SSH para a sua chave de segurança de hardware. Você deve conectar a sua chave de segurança de hardware ao seu computador ao efetuar à sua autenticação com o par de chaves. Para obter mais informações, confira as [notas sobre a versão do OpenSSH 8.2](https://www.openssh.com/txt/release-8.2).

[Gerar uma nova chave SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#generating-a-new-ssh-key)

Você pode gerar uma nova chave SSH no computador local. Depois de gerar a chave, você pode adicionar a chave pública à sua conta em GitHub.com para habilitar a autenticação para operações do Git no SSH.

Note

O GitHub aprimorou a segurança removendo tipos de chaves mais antigos e não seguros em 15 de março de 2022.

Desde essa data, não há mais suporte para as chaves DSA (ssh-dss). Não é possível adicionar novas chaves DSA à sua conta pessoal em GitHub.

As chaves RSA (ssh-rsa) com um valid_after antes de 2 de novembro de 2021 podem continuar usando qualquer algoritmo de assinatura. As chaves RSA geradas após essa data precisam usar um algoritmo de assinatura SHA-2. Talvez alguns clientes mais antigos precisem ser atualizados para usar as assinaturas SHA-2.

1. Abra Terminal.
2. Cole o texto abaixo, substituindo o email usado no exemplo pelo seu endereço de email do GitHub.  
    ssh-keygen -t ed25519 -C "your_email@example.com"  
      
    Note  
    Se estiver usando um sistema herdado que não dá suporte ao algoritmo Ed25519, use:  
    ssh-keygen -t rsa -b 4096 -C "your_email@example.com"  
      
    Isto cria uma nova chave SSH, usando o nome de e-mail fornecido como uma etiqueta.  
    > Generating public/private ALGORITHM key pair.  
      
    Quando for solicitado a inserir um arquivo para salvar a chave, pressione Enter para aceitar o local padrão do arquivo. Observe que, se você criou chaves SSH anteriormente, ssh-keygen pode pedir que você reescreva outra chave. Nesse caso, recomendamos criar uma chave SSH personalizada. Para fazer isso, digite o local do arquivo padrão e substitua id_ALGORITHM pelo nome da chave personalizada.> Enter a file in which to save the key (/home/YOU/.ssh/id_ALGORITHM):[Press enter]
3. No prompt, digite uma frase secreta segura. Para saber mais, confira [Trabalhar com frase secreta da chave SSH](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/working-with-ssh-key-passphrases).  
    > Enter passphrase (empty for no passphrase): [Type a passphrase]  
    > Enter same passphrase again: [Type passphrase again]

[Adicionar sua chave SSH ao ssh-agent](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#adding-your-ssh-key-to-the-ssh-agent)

Antes de adicionar uma nova chave SSH ao agente para gerenciar suas chaves, você deve verificar as chaves SSH existentes e gerado uma nova chave SSH.

1. Inicie o ssh-agent em segundo plano.  
    $ eval "$(ssh-agent -s)"  
    > Agent pid 59566  
      
    Dependendo do seu ambiente, talvez seja necessário usar um comando diferente. Por exemplo, talvez seja necessário usar o acesso raiz executando sudo -s -H antes de iniciar o ssh-agent ou usar exec ssh-agent bash ou exec ssh-agent zsh para executar o ssh-agent.
2. Adicione sua chave SSH privada ao ssh-agent.  
    Se você criou sua chave com um nome diferente ou está adicionando uma chave existente que tenha outro nome, substitua id_ed25519 no comando pelo nome do arquivo de chave privada.ssh-add ~/.ssh/id_ed25519
3. Adicione a chave pública SSH à sua conta em GitHub. Para saber mais, confira [Adicionar uma nova chave SSH à sua conta do GitHub](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

[Gerar uma nova chave SSH para uma chave de segurança de hardware](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#generating-a-new-ssh-key-for-a-hardware-security-key)

Se você estiver usando macOS ou Linux, Talvez você precise atualizar seu cliente SSH ou instalar um novo cliente SSH antes de gerar uma nova chave SSH. Para saber mais, confira [Erro: Tipo de chave desconhecido](https://docs.github.com/pt/authentication/troubleshooting-ssh/error-unknown-key-type).

1. Insira sua chave de segurança de hardware no seu computador.
2. Abra Terminal.
3. Cole o texto abaixo, substituindo o endereço de email usado no exemplo pelo endereço de email associado à sua conta do GitHub.  
    ssh-keygen -t ed25519-sk -C "your_email@example.com"  
      
    Note  
    Se ocorrer uma falha no comando e você receber o erro invalid format ou feature not supported,, você poderá estar usando uma chave de segurança de hardware que não dá suporte ao algoritmo Ed25519. Insira o comando a seguir.  
    ssh-keygen -t ecdsa-sk -C "your_email@example.com"
4. Quando solicitado, toque no botão da sua chave de segurança de hardware.
5. Quando for solicitado a "Insira um arquivo para salvar a chave", pressione Enter para aceitar o local padrão do arquivo.  
    > Enter a file in which to save the key (/home/YOU/.ssh/id_ed25519_sk):[Press enter]
6. Quando precisar digitar uma frase secreta, pressione ENTER.  
    > Enter passphrase (empty for no passphrase): [Type a passphrase]  
    > Enter same passphrase again: [Type passphrase again]
7. Adicione a chave pública SSH à sua conta em GitHub. Para saber mais, confira [Adicionar uma nova chave SSH à sua conta do GitHub](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

# Como configurar o SSH sem senhas

---

O SSH é usado para fazer login remotamente em servidores para executar os comandos e programas. Você pode fazer login em sistemas remotos por meio de autenticação de senha e autenticação de chave pública. Se você usa SSH regularmente para se conectar a servidores remotos, o método de autenticação de chave pública é melhor para você. Este método é um método de login seguro e sem senha.

**Neste artigo, explicaremos como configurar o SSH sem senhas em um sistema operacional Linux.** Estaremos usando o aplicativo Terminal de linha de comando para essa finalidade. Para abrir o Terminal de linha de comando, use o atalho de teclado .

Explicamos o procedimento mencionado neste artigo no sistema Ubuntu 20.04. Mais ou menos o mesmo procedimento pode ser seguido no Debian e nas versões anteriores do Ubuntu.

Siga as etapas abaixo para configurar o SSH sem senhas em seu sistema Linux.

### Gerar um novo par de chaves SSH na máquina local

A primeira etapa será gerar uma nova chave SSH em seu sistema local. Para fazer isso, emita o seguinte comando no Terminal:

$ ssh-keygen -t rsa

Pressione Enter para aceitar todos os campos como padrão.

[![](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/1-3.png)](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/1-3.png)

O comando acima criará o par de chaves, ou seja, a chave pública e a chave privada. A chave privada é mantida no sistema, enquanto a chave pública é compartilhada. Essas chaves são armazenadas na pasta .ssh.

Você pode visualizar o par de chaves gerado inserindo o seguinte comando:

$ ls –l .ssh

[![](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/2-4.png)](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/2-4.png)

### Copiar chave pública para a máquina remota

Nesta próxima etapa, copie a chave pública para o sistema remoto que você deseja acessar de seu sistema local sem senhas. Usaremos o comando ssh-copy-id que está disponível por padrão na maioria das distribuições Linux. Este comando copiará a chave pública id_rsa.pub para o arquivo .ssh/authorized_keys no sistema remoto.

A sintaxe para ssh-copy-id é a seguinte:

$ ssh-copy-id remote_user@remote_IP

No nosso exemplo, o comando seria:

$ ssh-copy-id tin@192.168.72.136

[![](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/3-4.png)](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/3-4.png)

No sistema remoto, você pode verificar a transferência da chave pública visualizando o arquivo author_keys.

$ cat .ssh/authorized_keys

Defina a permissão no arquivo authorised_keys no sistema remoto como 600. Use o seguinte comando para fazer isso:

$ chmod 600 .ssh/authorized_keys

Defina a permissão no diretório .ssh no sistema remoto para 700. Use o seguinte comando para fazer isso:

$ chmod 700 .ssh

### Adicionar chave privada ao agente de autenticação SSH no servidor local

Em nossa máquina local, adicionaremos a chave privada ao agente de autenticação SSH. Isso nos permitirá fazer login no servidor remoto sem precisar digitar uma senha todas as vezes.

Aqui está o comando para fazer isso:

$ ssh-add

[![](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/4-3.png)](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/4-3.png)

### Faça login no servidor remoto usando chaves SSH

Depois de executar as etapas acima, tente fazer login no seu servidor remoto. Desta vez, você poderá fazer login em seu servidor remoto sem inserir uma senha.

[![](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/5-4.png)](https://pt.linux-console.net/common-images/setup_ssh_without_passwords/5-4.png)

[Como configurar o SSH sem senhas](https://pt.linux-console.net/?p=16849)