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

Para executar o ataque, foram criados dois arquivos de texto contendo listas de possíveis credenciais: users.txt, com os nomes de usuários, e pass.txt, com as possíveis senhas. Para a criação desses arquivos, foi utilizado o comando ``echo -e``.

Com as listas preparadas, foi possível iniciar o processo de tentativa de autenticação por meio da Medusa: ``medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6``.

Os parâmetros utilizados possuem as seguintes funções:
- ``-h``: informa o endereço IP do host de destino.
- ``-U``: indica o arquivo contendo a lista de usuários.
- ``-P``: indica o arquivo contendo a lista de senhas.
- ``-M``: especifica o módulo do serviço que será testado, neste caso, FTP.
- ``-t 6``: define a utilização de seis threads simultâneas para executar as tentativas de autenticação.

A ferramenta realizou tentativas de autenticação utilizando as combinações de usuários e senhas presentes nos arquivos fornecidos. Ao final do processo, foi identificada uma combinação válida de credenciais: ``usuário msfadmin e senha msfadmin``.

Para validar o resultado, foi realizada uma nova tentativa de conexão utilizando o comando ftp, seguida do endereço IP do servidor. Dessa vez, o login foi bem-sucedido, confirmando que as credenciais identificadas permitiam o acesso ao serviço.

### 2.3 Análise dos Resultados

O teste demonstrou como a utilização de credenciais fracas ou previsíveis pode comprometer a segurança de um serviço FTP. Por meio da ferramenta Medusa, foi possível identificar uma combinação válida de usuário e senha a partir das listas de palavras utilizadas, permitindo posteriormente o acesso ao servidor.

A utilização de seis threads simultâneas possibilitou a execução paralela das tentativas de autenticação, automatizando o processo de verificação das credenciais.

O resultado evidencia a importância de adotar senhas fortes, evitando combinações simples, padrões previsíveis e credenciais padrão de sistemas. Além disso, demonstra como serviços expostos a tentativas repetidas de autenticação podem representar riscos quando não possuem mecanismos adequados de proteção.

## 3 Teste de Brute Force em Formulário Web
