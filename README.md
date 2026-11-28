# Testes de Brute Force com Kali Linux e Medusa

## 1. Introdução

Projeto prático de auditoria de segurança utilizando Kali Linux e Medusa para simular ataques de Brute Force e Password Spraying em diferentes serviços. O objetivo é compreender o funcionamento dessas técnicas, analisar suas características e identificar medidas de prevenção contra tentativas de acesso não autorizado.

As principais ferramentas utilizadas foram:

- **Oracle VirtualBox:** software de virtualização multiplataforma utilizado para criar máquinas virtuais e configurar um ambiente isolado para a realização dos testes.
- **Kali Linux:** distribuição Linux voltada para testes de segurança da informação, que disponibiliza diversas ferramentas para análise de vulnerabilidades e auditorias de segurança.
- **Medusa:** ferramenta de linha de comando utilizada para automatizar testes de autenticação em serviços de rede, permitindo realizar múltiplas tentativas de login em paralelo.

## 2. Teste de Brute Force em Serviço FTP

Para este teste, foi utilizado o sistema operacional Metasploitable 2, que possui vulnerabilidades intencionalmente implementadas para fins educacionais e de treinamento em segurança da informação. Tanto o Kali Linux quanto o Metasploitable 2 foram executados em máquinas virtuais utilizando o Oracle VirtualBox.

O objetivo do experimento é simular um cenário em que um servidor FTP, especialmente um que utilize versões antigas ou configurações inseguras, esteja vulnerável a tentativas de acesso não autorizado. Para isso, serão verificadas as portas disponíveis, identificados os serviços em execução e realizadas tentativas de autenticação utilizando a ferramenta Medusa.

### 2.1 Conexão com o serviço FTP

O primeiro passo consiste em verificar a conectividade entre as duas máquinas virtuais. Para isso, foi utilizado o seguinte comando: ``ping -c 3 192.168.56.102``. 

O parâmetro -c 3 determina que sejam enviados três pacotes ICMP ao endereço IP informado. O teste foi bem-sucedido, indicando que a máquina de destino está acessível pela rede.

Em seguida, foi realizada a enumeração de serviços, processo que permite identificar quais serviços estão disponíveis no sistema e suas respectivas versões. Para isso, foi utilizada a ferramenta Nmap, com o seguinte comando: ``nmap -sV -p 21,22,80,445,139 192.168.56.102``.

Foram selecionadas as portas 21, 22, 80, 445 e 139. O resultado da análise indicou que todas as portas verificadas estavam abertas, além de apresentar as versões dos serviços identificados. Com essas informações, foi possível identificar a disponibilidade do serviço FTP, associado à porta 21, e prosseguir com a tentativa de autenticação. O último passo consiste em estabelecer uma conexão com o servidor utilizando o comando ftp, seguido do endereço IP da máquina de destino. Entretanto, como as credenciais de acesso ainda eram desconhecidas, foi necessário utilizar a ferramenta Medusa para realizar um ataque de Brute Force.

### 2.2 Execução do Ataque de Brute Force 

Para executar o ataque, foram criados dois arquivos de texto contendo listas de possíveis credenciais: ``users.txt``, com os nomes de usuários, e ``pass.txt``, com as possíveis senhas. Para a criação desses arquivos, foi utilizado o comando ``echo -e``.

Com as listas preparadas, foi possível iniciar o processo de tentativa de autenticação por meio da Medusa: ``medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6``.

Os parâmetros utilizados possuem as seguintes funções:
- ``-h``: informa o endereço IP do host de destino.
- ``-U``: indica o arquivo contendo a lista de usuários.
- ``-P``: indica o arquivo contendo a lista de senhas.
- ``-M``: especifica o módulo do serviço que será testado, neste caso, FTP.
- ``-t 6``: define a utilização de seis threads simultâneas para executar as tentativas de autenticação.

A ferramenta realizou tentativas de autenticação utilizando as combinações de usuários e senhas presentes nos arquivos fornecidos. Ao final do processo, foi identificada uma combinação válida de credenciais: ``usuário msfadmin e senha msfadmin``.

Para validar o resultado, foi realizada uma nova tentativa de conexão utilizando o comando ftp, seguida do endereço IP do servidor. Dessa vez, o login foi bem-sucedido, confirmando que as credenciais identificadas permitiam o acesso ao serviço.

## 3 Teste de Brute Force em Formulário Web

Para este teste, foi utilizada a aplicação DVWA (Damn Vulnerable Web Application), que simula uma aplicação Web com vulnerabilidades intencionalmente implementadas para fins educacionais. O acesso ao formulário se deu pelo seguinte link: ``http://192.168.56.102/dvwa/login.php``.

O objetivo deste experimento é compreender o funcionamento do formulário de login, identificar os parâmetros utilizados na comunicação entre navegador e servidor e realizar uma simulação de Brute Force utilizando a ferramenta Medusa.

### 3.1 Acesso e identificação do formulário

Inicialmente, o formulário apresenta uma estrutura convencional de autenticação, contendo um campo para inserção do nome de usuário, outro para a senha e um botão para envio das informações.

O primeiro passo consiste em abrir as ferramentas de desenvolvedor do navegador e acessar a aba Network, responsável por monitorar as requisições e respostas trocadas entre o navegador e o servidor.

Após realizar uma tentativa de login com credenciais aleatórias, foi possível identificar os parâmetros enviados pelo formulário: nome de usuário, senha e botão de confirmação. Essas informações são importantes para configurar a requisição que será utilizada pela Medusa.

Outra informação relevante foi a mensagem de retorno apresentada pelo sistema quando uma tentativa de autenticação não é bem-sucedida: Login failed. Esse texto será utilizado como indicador de falha, permitindo que a ferramenta diferencie as tentativas malsucedidas daquelas que não apresentam a mensagem identificada.

### 3.2 Automação das tentativas de autenticação

Assim como no teste anterior, foram utilizados os comandos ``echo -e`` para criar dois arquivos de texto: ``users.txt``, contendo possíveis nomes de usuários, e ``pass.txt``, contendo possíveis senhas.

Com as listas preparadas e os parâmetros do formulário identificados, foi configurado o comando da Medusa:
``medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
-m PAGE: '/dvwa/login.php' \
-m FORM: 'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6``

Os parâmetros utilizados possuem as seguintes funções:
- ``-h`` informa o endereço IP do host de destino.
- ``-U users.txt -P pass.txt`` indicam a lista de usuários e senhas que o Medusa irá utilizar.
- ``-M`` especifica o módulo HTTP da Medusa.
- ``-m PAGE:`` informa o caminho da página de autenticação.
- ``-m FORM:`` define os campos enviados na requisição, utilizando os marcadores ``^USER^`` e ``^PASS^`` para representar os valores substituídos pelas listas de credenciais.
- ``-m 'FAIL=Login failed'`` define a mensagem utilizada para identificar uma tentativa de autenticação malsucedida.
- ``-t 6`` determina a utilização de seis threads simultâneas.

Durante a execução, a Medusa automatizou as tentativas de autenticação utilizando as combinações presentes nas listas fornecidas. Ao final do teste, foram identificadas algumas combinações válidas de usuário e senha. Entre elas, destacou-se a combinação ``admin e password``.

## 4 Teste de Password Spraying em Serviço SMB

SMB (Server Message Block) é um protocolo de comunicação utilizado principalmente para compartilhar arquivos, impressoras e outros recursos em uma rede. É amplamente utilizado em ambientes Windows e também pode ser implementado em sistemas Linux por meio do Samba.

Quando um serviço SMB está exposto ou apresenta configurações inadequadas, pode representar um risco à segurança da rede, especialmente quando permite acesso a recursos compartilhados por meio de credenciais fracas.

Para este experimento, o Metasploitable 2 será reutilizado, pois já possui o serviço Samba configurado e disponível no ambiente de testes dos experimentos anteriores.

O cenário apresentado considera um servidor SMB ativo ao qual o atacante já conseguiu acesso inicial por meio de phishing. A partir desse acesso, o objetivo é identificar os usuários disponíveis no sistema e testar senhas previsíveis em diferentes contas.

Diferentemente dos testes anteriores, que utilizaram Brute Force, neste experimento será aplicada a técnica de Password Spraying, que consiste em testar uma quantidade limitada de senhas em diversas contas, reduzindo a frequência de tentativas direcionadas a cada usuário.

### 4.1 Enumeração de usuários

Antes de iniciar o Password Spraying, é necessário identificar as contas disponíveis no servidor. Essa etapa permite direcionar os testes aos usuários identificados durante a enumeração.

Para isso, foi utilizada a ferramenta Enum4linux, por meio do seguinte comando: ``enum4linux -a 192.168.56.102  | tee enum4_output.txt``.

Os parâmetros utilizados possuem as seguintes funções:
- ``-a`` executa um conjunto abrangente de técnicas de enumeração, incluindo identificação de usuários, grupos, compartilhamentos e outras informações do sistema.
- ``192.168.56.102`` indica o endereço IP do servidor de destino.
- ``|`` direciona a saída do comando para outro programa.
- ``tee enum4_output.txt`` exibe os resultados no terminal e também os armazena no arquivo enum4_output.txt.

Após a execução, o arquivo de texto pode ser consultado para identificar os usuários encontrados durante o processo de enumeração. Essas informações serão utilizadas na preparação das listas para o próximo teste.

### 4.2 Execução do Password Spraying

Assim como nos experimentos anteriores, foi utilizado o comando ``echo -e`` para criar dois arquivos de texto: ``smb_users.txt``, contendo os usuários identificados na etapa de enumeração, e ``senhas_spray.txt``, contendo as possíveis senhas utilizadas no teste.

O comando utilizado na Medusa foi: ``medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T50``

Os parâmetros utilizados possuem as seguintes funções:
- ``-h`` informa o endereço IP do servidor de destino.
- ``-U`` indica o arquivo contendo a lista de usuários.
- ``-P`` indica o arquivo contendo as possíveis senhas.
- ``-M`` seleciona o módulo utilizado para testar autenticações via SMB/NT.
- ``-t`` define duas tentativas de autenticação simultâneas.
- ``-T`` define até 50 hosts sendo testados simultaneamente.

Após a execução do comando, foi identificada uma combinação válida de usuário e senha: ``msfadmin e msfadmin``.

O resultado também apresentou a mensagem ``[SUCCESS (ADMIN$ - Access Allowed)]``, indicando que o acesso ao compartilhamento administrativo ADMIN$ foi permitido para as credenciais identificadas.

Para validar o resultado, foi utilizado o seguinte comando: ``smbclient -L //192.168.56.102 -U msfadmin``. O comando solicita a autenticação do usuário msfadmin e lista os compartilhamentos disponibilizados pelo servidor. Após informar a senha msfadmin, foi possível obter a listagem dos compartilhamentos, confirmando que as credenciais permitiam autenticação no serviço SMB.

## 5 Medidas de Prevenção e Mitigação

Algumas medidas que podem ser adotadas para prevenir e mitigar ataques de Brute Force e Password Spraying incluem:

- **Autenticação multifator (MFA)**: adiciona uma camada extra de segurança ao processo de autenticação. Dessa forma, mesmo que um atacante obtenha a senha de um usuário, ainda precisará superar outro mecanismo de verificação para conseguir acesso à conta.
  
- **Políticas de senhas fortes**: incentivar o uso de senhas longas, exclusivas e difíceis de adivinhar. Também é importante alterar as credenciais sempre que houver suspeita de comprometimento ou vazamento.
  
- **Limitação de tentativas de autenticação**: implementar mecanismos de bloqueio temporário ou limitação de tentativas após várias falhas consecutivas de login, dificultando a realização de ataques automatizados.
  
- **Monitoramento de logs**: acompanhar os registros de autenticação para identificar atividades suspeitas, como várias tentativas de login malsucedidas ou acessos incomuns. Algoritmos de inteligência artificial, tanto supervisionados quanto não supervisionados, também podem auxiliar na identificação de padrões anormais.

- **Auditorias regulares de segurança**: realizar testes periódicos para identificar vulnerabilidades, verificar configurações e avaliar a eficácia dos mecanismos de proteção existentes.

## 6 Conclusão

Os experimentos demonstraram que nem sempre é necessário utilizar malwares ou técnicas de ataque complexas para comprometer a segurança de um sistema. Em alguns casos, a utilização de senhas fracas ou previsíveis já pode ser suficiente para obter acesso não autorizado a serviços e contas de usuários.

Por meio dos testes realizados em serviços FTP, formulários web e SMB, foi possível compreender o funcionamento dos ataques de Brute Force e Password Spraying, além de observar como credenciais inadequadas podem representar riscos à segurança da informação.

Dessa forma, torna-se essencial realizar auditorias de segurança regularmente, manter os sistemas atualizados e adotar mecanismos de proteção, como autenticação multifator e políticas de senhas fortes. Além disso, a conscientização dos usuários sobre o uso e a proteção de suas credenciais é fundamental para reduzir os riscos de acesso não autorizado.
