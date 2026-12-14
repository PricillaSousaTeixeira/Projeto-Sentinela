### PROJETO SENTINELA - AUDITORIA DE SEGURANÇA SSH

## 1. SOBRE O PROJETO


O projeto Sentinela é um labolatório prático de cibersegurança desenvolvido com Kali Linux e Metasplitable 2.

O objetivo é idenfiticar serviços expostos, realizar uma auditoria controlada de autenticação SSH e analisar os
registros gerados pelo servidor durante tentativas malsucedidas de acesso.

## 2. Objetos 

- identificar portas e serviços disponíveis em uma máquina de laboratório.
- investigar o serviço SSH.
- utilizar o Medusa para realizar testes controlados de autenticação.
- analizar registros de falhas de autenticação.
- identificar riscos e propor medidas de segurança

## 3. Ambiente Utilizado

### Componente                 Descrição

Sistema de Origem               Kali Linux
Sistema de Destino              Metasploitable 2
Virtualização                   Oracle VirtualBox
Reconhecimento                  Nmap
Auditoria SSH                   Medusa 2.3
Serviço Analisado               SSH - porta 22


## Endereçamento do Laboratório

- Kali Linux: 192.168.56.101
- Metasploitable 2: 192.168.56.102

As máquinas foram configuradas em uma rede Host-only, isolada da rede externa.

## 4. Metodologia

### 4.1 Reconhecimento

Foi realizado um reconheciemnto de serviços com o Nmap:

nmap -sV 192.168.56.102

O resultado identificou 23 portas tcp abartas, incluindo o serviço SSH na porta 22.

### 4.2 Analise do SSH

Foi realizada uma verificação especifica da porta 22:
nmap -p 22 -sV 192.168.56.102

O serviço identificado foi OpenSSH 4.7p1.

### 4.3 Auditoria controlada com Medusa

Foi crianda uma wordlist contendo duas senhas ficticias para simular tentativas malsucedidas de autenticação.

Comando utilizado

medusa -h 192.168.56.102 -u msfadmin -p wordlist/senhas-lab.txt - M ssh -t 1 -O logs/medusa-ssh.log

Foram realizadas duas tentativas, sem autenticação bem-sucedida.

### 4.4 Analise dos registros

No Metasploitable 2, foi consultado o arquivo:

sudo grep sshd /var/log/auth.log

Foram identicadas duas mensagens Failed password associadas à conta msfadmin e ao endereço de origem 192.168.56.101

## 5. Resultados

A auditoria permitiu:

- Identificar serviços expostos na máquina de laboratório por meio do Nmap.
- Confirmar que o serviço SSH estava acessível pela porta 22.
- Realizar duas tentativas controladas de autenticação malsucedidas utilizando o Medusa.
- Correlacionar os resultados do Medusa com os registros de autenticação do servidor (`/var/log/auth.log`).
- Confirmar que não houve autenticação bem-sucedida durante os testes.

**Conclusão:** O laboratório demonstrou como identificar serviços expostos, realizar uma auditoria controlada de autenticação SSH e analisar registros de falhas para identificar possíveis atividades suspeitas.

## 6. Recomendações de Segurança

Com base nos resultados da auditoria, recomenda-se:

- Utilizar senhas fortes, exclusivas e difíceis de adivinhar.
- Priorizar a autenticação SSH por meio de chaves criptográficas.
- Restringir o acesso SSH a endereços IP autorizados.
- Monitorar regularmente os registros de falhas de autenticação.
- Implementar mecanismos de proteção contra tentativas repetidas de acesso, como ferramentas de bloqueio temporário.
- Manter o sistema operacional e os serviços atualizados com as correções de segurança disponíveis.
- Desabilitar serviços e portas que não sejam necessários para o funcionamento do ambiente.

## 7. Estrutura do projeto


.
├── evidencias
│   └── ssh-falhas-autenticacao.txt
├── logs
│   ├── medusa-ssh.log
│   ├── nmap-inicial.txt
│   └── nmap-ssh.txt
├── relatorio
│   └── diario-de-investigacao.md
└── wordlists
    └── senhas-lab.txt

└── README.md

## 8. Escopo e Limitações

Todas as atividades foram realizadas exclusivamente em máquinas virtuais próprias, em uma rede isolada de laboratório, utilizando Kali Linux e Metasploitable 2.

Este projeto tem finalidade educacional e demonstra procedimentos básicos de reconhecimento de serviços, auditoria controlada de autenticação SSH e análise de registros de segurança.

A auditoria foi concentrada no serviço SSH, utilizando Nmap para identificação do serviço e Medusa para realizar duas tentativas controladas de autenticação malsucedidas.

Não houve autenticação bem-sucedida durante os testes. Nenhum sistema externo ou de terceiros foi utilizado como alvo.

Os resultados estão limitados ao ambiente de laboratório e não representam uma avaliação completa de segurança de um sistema em produção.

## 9. Evidências do Projeto

As capturas de tela abaixo documentam as principais etapas da auditoria de segurança SSH realizada no laboratório.

### 9.1 Reconhecimento de rede com Nmap

![Reconhecimento Nmap](images/01-nmap-reconhecimento.png)

### 9.2 Auditoria SSH com Medusa

![Auditoria SSH com Medusa](images/02-medusa-auditoria-ssh.png)

### 9.3 Registros de falhas de autenticação SSH

![Logs de falhas SSH](images/03-logs-falhas-ssh.png)

### 9.4 Repositório do Projeto Sentinela

![Repositório GitHub](images/04-github-repositorio.png)
