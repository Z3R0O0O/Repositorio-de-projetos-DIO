# Auditoria de Senhas com Kali Linux e Medusa

## 1. Introdução

Este projeto tem como objetivo apresentar os conceitos e as técnicas utilizadas em auditorias de segurança relacionadas à autenticação de usuários, com foco em ataques de força bruta (*Brute Force*) e *Password Spraying*.

A documentação aborda a utilização do Kali Linux em conjunto com a ferramenta Medusa, considerando ambientes propositalmente vulneráveis, como Metasploitable 2 e DVWA (Damn Vulnerable Web Application).

O estudo contempla diferentes cenários de autenticação, incluindo serviços FTP, formulários web e SMB, demonstrando como credenciais fracas podem representar riscos à segurança de sistemas e redes.

**Observação:** Este projeto foi desenvolvido como documentação técnica e estudo conceitual. O laboratório não foi executado localmente, portanto, os comandos apresentados são exemplos de referência e não representam testes realizados ou resultados obtidos. Não foram geradas capturas de tela.

---

## 2. Objetivos

Os principais objetivos deste estudo são:

- Compreender o funcionamento dos ataques de força bruta e Password Spraying.
- Conhecer a ferramenta Medusa e suas principais funcionalidades.
- Identificar riscos relacionados ao uso de senhas fracas.
- Compreender como ataques podem explorar serviços FTP, SMB e aplicações web.
- Conhecer técnicas de enumeração de usuários.
- Identificar medidas de prevenção e mitigação contra ataques de autenticação.
- Desenvolver conhecimentos relacionados à auditoria de segurança e testes de penetração.

---

## 3. Ferramentas e tecnologias

As ferramentas e tecnologias consideradas neste estudo são:

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Distribuição Linux voltada para segurança da informação e testes de penetração. |
| Medusa | Ferramenta modular para auditoria de autenticação e identificação de credenciais fracas. |
| VirtualBox | Software de virtualização para criação de máquinas virtuais. |
| Metasploitable 2 | Máquina virtual propositalmente vulnerável para estudos de segurança. |
| DVWA | Aplicação web vulnerável utilizada para aprendizado e testes de segurança. |

### 3.1. Kali Linux

O Kali Linux é uma distribuição baseada em Debian que reúne diversas ferramentas utilizadas em auditorias de segurança, análise de vulnerabilidades e testes de penetração.
Neste projeto, ele seria utilizado como máquina de origem para os testes de autenticação, disponibilizando a ferramenta Medusa e outros recursos de análise.

### 3.2. Medusa

O Medusa é uma ferramenta de auditoria de senhas que permite testar combinações de usuários e senhas em diferentes serviços de autenticação.
Seu funcionamento é baseado em módulos, permitindo trabalhar com diferentes protocolos e serviços, como FTP, SMB e formulários HTTP.
Algumas opções importantes:

| Parâmetro | Descrição |
|---|---|
| `-h` | Define o endereço do alvo. |
| `-u` | Define um único usuário. |
| `-U` | Define um arquivo contendo usuários. |
| `-p` | Define uma única senha. |
| `-P` | Define um arquivo contendo senhas. |
| `-M` | Seleciona o módulo utilizado. |
| `-t` | Define a quantidade de tarefas paralelas. |
| `-n` | Define uma porta específica. |
| `-v` | Controla o nível de detalhamento da saída. |
| `-O` | Define um arquivo para registrar os resultados. |

---

## 4. Conceitos de ataques de autenticação

### 4.1. Brute Force

O ataque de força bruta consiste em realizar diversas tentativas de autenticação utilizando diferentes combinações de senhas até encontrar uma credencial válida.

Normalmente, são utilizadas listas de senhas conhecidas, chamadas de *wordlists*, para automatizar o processo.

Esse tipo de ataque pode explorar:
- Senhas simples ou previsíveis.
- Credenciais padrão que não foram alteradas.
- Ausência de limitação de tentativas.
- Sistemas sem mecanismos adequados de proteção de autenticação.

### 4.2. Password Spraying

O Password Spraying é uma técnica semelhante à força bruta, porém apresenta uma abordagem diferente.
Em vez de testar diversas senhas contra um único usuário, o atacante utiliza uma ou poucas senhas comuns contra vários usuários.
Essa abordagem procura explorar senhas fracas compartilhadas entre diferentes contas e pode dificultar a identificação do ataque quando os mecanismos de monitoramento são insuficientes.

### 4.3. Enumeração de usuários

A enumeração de usuários consiste em identificar contas existentes em determinado sistema ou serviço.
Essa informação pode ser utilizada para compreender a estrutura de autenticação e identificar possíveis alvos para auditorias de senhas.
A exposição desnecessária de informações sobre contas de usuários aumenta a superfície de ataque de uma organização.

---

## 5. Planejamento do ambiente de laboratório

O ambiente proposto considera duas máquinas virtuais configuradas no VirtualBox:

**Máquina 1 — Kali Linux**
- Sistema utilizado para executar as ferramentas de auditoria.
- Instalação e utilização do Medusa.
- Criação de wordlists de teste.

**Máquina 2 — Metasploitable 2**
- Sistema propositalmente vulnerável.
- Disponibilização de serviços para os cenários de auditoria.
- Utilização de serviços FTP e SMB.

O DVWA seria utilizado como aplicação web vulnerável para estudar os mecanismos de autenticação.

### 5.1. Configuração de rede

A configuração proposta utiliza uma rede Host-Only no VirtualBox.

Esse tipo de rede permite a comunicação entre as máquinas virtuais e o computador hospedeiro, sem disponibilizar automaticamente o ambiente para a rede externa.
A utilização de uma rede isolada é importante para evitar que os testes afetem sistemas ou serviços de terceiros.

### 5.2. Endereçamento de exemplo

Para fins de documentação, considere os seguintes endereços fictícios:

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

Os endereços acima são apenas exemplos e não representam uma configuração efetivamente realizada.

---

## 6. Cenário 1 — Ataque de força bruta em FTP

### 6.1. Objetivo

Compreender como um serviço FTP pode ser vulnerável a tentativas automatizadas de autenticação quando utiliza senhas fracas ou não possui mecanismos adequados de proteção.
O FTP (File Transfer Protocol) é um protocolo utilizado para transferência de arquivos entre sistemas.

### 6.2. Wordlist de exemplo

Uma lista simples de senhas poderia conter:

```text
123456
password
admin
12345678
msfadmin
```

### 6.3. Comando de referência

Em um ambiente autorizado, o comando de referência para utilização do Medusa com o módulo FTP seria:

```bash
medusa -h 192.168.56.102 \
-u msfadmin \
-P senhas.txt \
-M ftp \
-t 2
```

### 6.4. Explicação do comando

- `-h`: endereço IP do sistema de destino.
- `-u`: usuário utilizado nas tentativas.
- `-P`: arquivo contendo as senhas.
- `-M ftp`: seleciona o módulo de autenticação FTP.
- `-t 2`: define duas tarefas paralelas.

### 6.5. Análise do cenário

O objetivo desse cenário é compreender como senhas previsíveis podem facilitar o comprometimento de serviços de transferência de arquivos.
Caso uma credencial válida seja identificada em uma auditoria autorizada, o acesso deve ser validado de maneira controlada, verificando as permissões disponíveis e o nível de exposição dos arquivos.

**Resultado:** Cenário documentado conceitualmente, sem execução prática ou identificação de credenciais válidas.

---

## 7. Cenário 2 — Tentativas automatizadas em formulário web (DVWA)

### 7.1. Objetivo

Compreender como formulários de autenticação web podem ser explorados por tentativas automatizadas de login.
O DVWA é uma aplicação desenvolvida propositalmente com vulnerabilidades, sendo bastante utilizada para estudos de segurança de aplicações web.
Um dos seus recursos é o módulo Brute Force, que permite estudar problemas relacionados à proteção de autenticação.

### 7.2. Funcionamento

Em uma avaliação desse tipo, é necessário compreender inicialmente a estrutura do formulário, identificando:

- Endereço da página de autenticação.
- Método de envio utilizado (GET ou POST).
- Campos de usuário e senha.
- Mensagens apresentadas em caso de falha.
- Mecanismos de proteção existentes.

Essas informações são importantes porque ferramentas de auditoria precisam compreender como a aplicação processa as tentativas de autenticação.

### 7.3. Comando de referência

O Medusa possui o módulo `web-form`, destinado a testes automatizados em formulários HTTP.

Um exemplo ilustrativo de configuração seria:

```bash
medusa -h 192.168.56.102 \
-u admin \
-P senhas.txt \
-M web-form \
-m FORM:/dvwa/login.php \
-m FORM-DATA:"post?username=&password=&Login=Login" \
-m DENY-SIGNAL:"Login failed" \
-t 2
```

**Importante:** Esse comando representa uma referência de configuração. O endpoint, os parâmetros do formulário, a mensagem de falha e os requisitos de sessão devem ser identificados na aplicação utilizada. O login inicial do DVWA e o módulo Brute Force também são etapas distintas, e a configuração de segurança da aplicação influencia o comportamento dos testes.

### 7.4. Análise do cenário

A análise desse cenário permite compreender que aplicações web podem apresentar vulnerabilidades quando não implementam mecanismos adequados de proteção contra tentativas repetidas de autenticação.

Entre os principais riscos estão:
- Ausência de limitação de tentativas.
- Falta de mecanismos de bloqueio progressivo.
- Senhas fracas.
- Ausência de autenticação multifator.
- Mensagens de erro que facilitam a identificação de contas existentes.

**Resultado:** Cenário estudado conceitualmente, sem envio de requisições ou validação prática de autenticação.

---

## 8. Cenário 3 — Password Spraying em SMB

### 8.1. Objetivo

Compreender como a técnica de Password Spraying pode ser utilizada contra serviços SMB, explorando a possibilidade de existência de senhas fracas em diferentes contas.
O SMB (Server Message Block) é um protocolo utilizado principalmente para compartilhamento de arquivos, impressoras e outros recursos em redes.

### 8.2. Wordlist de exemplo

Uma lista fictícia de usuários poderia conter:

```text
admin
msfadmin
user
administrator
```

Para demonstrar conceitualmente o Password Spraying, seria utilizada uma única senha de teste contra diferentes contas.

### 8.3. Comando de referência

O Medusa possui o módulo `smbnt`, utilizado para autenticação em serviços SMB/NTLM.
Exemplo de comando:

```bash
medusa -h 192.168.56.102 \
-U usuarios.txt \
-p senha_de_teste \
-M smbnt \
-t 1
```

### 8.4. Explicação do comando

- `-h`: define o endereço do sistema de destino.
- `-U`: informa o arquivo contendo os usuários.
- `-p`: define uma única senha para as tentativas.
- `-M smbnt`: seleciona o módulo de autenticação SMB.
- `-t 1`: utiliza uma tarefa paralela.

A utilização de uma única senha contra diversas contas caracteriza a lógica do Password Spraying.

### 8.5. Análise do cenário

Esse tipo de abordagem demonstra como organizações podem estar vulneráveis quando diferentes usuários utilizam senhas comuns ou previsíveis.
A enumeração de usuários também representa um risco, pois permite que informações sobre contas existentes sejam utilizadas em tentativas posteriores de autenticação.

**Resultado:** Cenário documentado conceitualmente, sem enumeração efetiva de usuários ou execução de tentativas de autenticação.

---

## 9. Wordlists e sua importância

As wordlists são arquivos que armazenam possíveis senhas ou nomes de usuários utilizados durante auditorias de autenticação.
Elas podem ser criadas manualmente ou obtidas a partir de coleções públicas, como as disponibilizadas no Kali Linux.
Neste estudo, foram apresentados exemplos simples de listas para demonstrar como essas informações são organizadas.
É importante destacar que a utilização de wordlists maiores aumenta a quantidade de combinações testadas, podendo também elevar o tempo de execução e a quantidade de tentativas de autenticação.
Em auditorias profissionais, as listas devem ser utilizadas de maneira controlada, respeitando os limites definidos para o ambiente avaliado.

---

## 10. Medidas de prevenção e mitigação

A realização de auditorias de autenticação também permite identificar medidas que ajudam a reduzir os riscos associados a ataques de força bruta e Password Spraying.

### 10.1. Política de senhas fortes

Implementar políticas que incentivem a utilização de senhas longas, exclusivas e difíceis de adivinhar.
Evitar senhas previsíveis, sequências numéricas e credenciais padrão.

### 10.2. Autenticação multifator (MFA)

Implementar autenticação multifator para adicionar uma camada extra de segurança ao processo de login.
Mesmo que uma senha seja comprometida, o acesso poderá depender de uma segunda forma de autenticação.

### 10.3. Limitação de tentativas

Implementar mecanismos de rate limiting para controlar a quantidade de tentativas de autenticação em determinado período.
Essa medida dificulta a execução de ataques automatizados.

### 10.4. Bloqueio progressivo

Aplicar mecanismos de bloqueio temporário ou aumento progressivo do intervalo entre tentativas após sucessivas falhas.
É importante que essa proteção seja implementada considerando também o risco de ataques de negação de serviço contra contas de usuários.

### 10.5. Monitoramento e registros

Monitorar tentativas de autenticação malsucedidas e registrar atividades suspeitas.

A análise dos logs permite identificar comportamentos como:
- Muitas tentativas de login em uma mesma conta.
- Tentativas distribuídas entre diferentes usuários.
- Acessos originados de endereços IP incomuns.
- Padrões de autenticação fora do comportamento habitual.

### 10.6. Desabilitação de serviços desnecessários

Desabilitar serviços que não são utilizados e restringir o acesso aos serviços essenciais por meio de regras de firewall.
No caso do FTP, também é importante avaliar a substituição do protocolo tradicional por alternativas seguras, como SFTP ou FTPS, conforme a necessidade do ambiente.

### 10.7. Princípio do menor privilégio

Garantir que cada usuário tenha apenas as permissões necessárias para desempenhar suas atividades.
Essa prática reduz os possíveis impactos de um comprometimento de credenciais.

---

## 11. Considerações finais

O estudo dos ataques de força bruta e Password Spraying permite compreender como falhas aparentemente simples no processo de autenticação podem representar riscos significativos para a segurança de sistemas e organizações.

A utilização do Kali Linux e da ferramenta Medusa demonstra como ferramentas de auditoria podem auxiliar na identificação de fragilidades em diferentes serviços, incluindo FTP, aplicações web e SMB.

Também foi possível compreender a importância das wordlists, da enumeração de usuários e das diferenças entre os métodos de ataque analisados.

Além da identificação de vulnerabilidades, é fundamental compreender as medidas de proteção necessárias para reduzir os riscos, como políticas de senhas fortes, autenticação multifator, limitação de tentativas e monitoramento de eventos.

Concluo que o conhecimento dessas técnicas é importante para a formação em Defesa Cibernética, pois permite compreender tanto as estratégias utilizadas em ataques quanto as medidas necessárias para proteger ambientes computacionais.

**Este material representa um estudo documental e conceitual. Os cenários apresentados não foram executados em laboratório local e, portanto, não possuem resultados experimentais ou evidências de execução.**

---

**Área de estudo:** Defesa Cibernética

**Projeto:** Auditoria de Senhas com Kali Linux e Medusa

**Plataforma:** DIO
