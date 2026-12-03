
# Projeto Sentinela

## Diário de investigação

###  Objetivo

Investigar tentativas de Autenticação suspeitas em um ambiente de laboratório controlado

### Ferramentas
- Kali Linux 
- Nmap
- Medusa
- Python
- Metasploitable 2

### Etapas da investigação

1. Preparação do ambienet.
2. Reconhecimento dos serviços.
3. Simulação de tentativas de autenticação.
4. Análise dos Registros.
5. Identificação de comportamentos suspeitos.
6. Recomendações de segurança.

### Resultados

A preencher durante a execução. 

## Etapa 1 - Configuração do laboratório

foram configuradas duas maquinas virtuais em uma rede Host- only no virtualBox.

### Endereços IP

- Kali Linux: 192.168.56.101
- Metasploitable 2: 192.168.56.102

### Teste de Conectividade 

Foi uitlizado o comando ping para verificar a comunicação entre as máquinas.

Resultado: comunicação estabelecida com sucesso.

## Etapa 2-  Auditoria controlada de autenticação SSH

###  objetivo: Verificar como o servico SSH registra tentativas de autenticação malsucedidas.

Ambiente:

- Maquinas de origem: Kali Linux (192.168.56.101).
- Máquina alvo: Metasploitable 2 (192.168.56.102).
- Serviço: SSH, porta 22.
- conta de teste: msfadmin
- Ferramente: Medusa 2.3.

### Procedimento: 

Foi criada uma wordlist com duas senhas fictícias e executado um teste controlado utilizando o módulo SSH do Medusa.

O teste foi executado com o seguinte comando: 

medusa -h 192.168.56-102 -u msfadmin -p worlist/senhas-lab.txt -M ssh -t 1 -O logs/medusa-ssh.log

## Resultado:

Foram realizadas duas tentativas de autenticação, ambas malsucedidas.

Evidência no servidor:

O Arquivo /var/log/auth.log, no Metasplitable2,  apresentou os registros:

- Failed password for msfadmin from 192.168.56.101
- Failed password for msfadmin from 192.168.56.101

## Análise Técnica

O servidor registrou o endereço IP de origem, a conta utilizada e as falhas de autenticação. A correlação entre os
resultados do Medusa e os registros do servidor confirmou a execução do teste.

## Recomendação de seurança: 

Utilizar senhas fortes e exclusivas, restringir o acesso SSH a endereços autorizados, monitorar falhas repetidas de 
autenticação e considerar autenticação por chave SSH, implementar mecanismos de bloqueio ou limitação de tentativas, e manter
manter o sistema operacional e o serviço SSH atualizados.

