# Desafio de projeto de Brute Force
Este projeto tem como propósito simular ataques de força bruta com Medusa em ambiente controlado e propor mitigações.\
*Todos os testes foram feitos em laboratório local(VMs isoladas).*

## Ambiente e Topologia
Neste projeto foram usadas ferramentas como VirtualBox com Metasploitable2 e Kali Linux para emular a máquina atacante e a máquina vítima; DVWA para simular ataque à formulário web, enum4linux para enumerar usuários e Medusa sendo a ferramenta principal para os ataques Brute Force.

## Wordlists
As Wordlists foram criadas através de comandos, levando em consideração usuarios e senhas mais usados; pode-se encontrá-las na pasta [wordlists](./wordlists/)

# Execução dos Ataques
# 1 FTP Medusa
Para a preparação do ataque, foi feita uma verificação de ping para o ip da máquina vítima.
![ping](./images/preparacao/ping.png)\
Após a verificação bem-sucedida, foram criadas as wordlists "users.txt" e "pass.txt".\
![users](./images/preparacao/wordlist-users.png)\
![pass](./images/preparacao/wordlist-senhas.png)\
Após isso, a Medusa foi utilizada para fazer o ataque de Brute Force, com o comando:
```
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```
![medusa1](./images/01-ftp-medusa/medusa.png)\
Após encontrar credenciais válidas, foi feita uma verificação de autenticação das credenciais pelo próprio serviço ftp.\
![autennticacao1](./images/01-ftp-medusa/autenticacao.png)

# 2 DVWA Brute Force
Neste ataque as wordlists [users.txt](./wordlists/users.txt) e [pass.txt](./worldists/pass.txt) foram reutilizadas.
Para começar, foi feito um estudo do formulário da página __dvwa__. Foi feita uma análise de campos a serem preenchidos, e de respostas à credenciais erradas.
Após a análise, a Medusa foi novamente utilizada para fazer verificações de credenciais até encontrar uma combinação que funcionasse.
![medusa2](./images/02-dvwa-brute-force/medusa2.png)\
Após encontrar a credencial correta, foi feita uma verificação de autenticação.
![autenticação2](./images/02-dvwa-brute-force/autenticacao.png)\
![acesso](./images/02-dvwa-brute-force/acesso.png)

# 3 SMB spraying
Como preparação para o ataque, foi usado o __enum4linux__, para enumerar possíveis usuarios
![enum4linux](./images/03-smb-spraying/enumeracao-users.png)\
Após a enumeração foram criadas as wordlists [smb_users.txt](./wordlists/smb_users.txt) e [senhas_spray.txt](./wordlists/senhas_spray.txt)
![smb_users](./images/03-smb-spraying/wordlist-users-spray.png)\
![senhas_spray](./images/03-smb-spraying/wordlist-senhas-spray.png)\
Após isso, a Medusa foi utilizada para fazer um ataque de Spraying que consiste em testa senhas comum para múltiplos usuários.
foi utilizado o comando
```
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
![medusa3](./images/03-smb-spraying/medusa.png)\
Após encontrar a credencial correta, foi feita uma autenticação.
![autenticacao3](./images/03-smb-spraying/autenticacao.png)\

# Mitigações
## 1 FTP medusa
1. Senhas fortes: Utilizar senhas longas, complexas e difíceis de adivinhar.
2. Bloqueio de tentativas: limitar o número de tentativas de login e bloquear temporariamente IPs suspeitos.
3. Desativar FTP se não for necessário.
4. Firewall: permitir conexões FTP somente de IPs autorizados.

## 2 DVWA Brute Force
1. Limite de tentativas: restringir a quantidade de tentativas de login.
2. Bloqueio temporário: bloquear contas ou IPs após várias tentativas incorretas.
3. CAPTCHA: utilizar mecanismos para dificultar tentativas automatizadas.
4. Senhas fortes.

## SMB Spraying
1. Senhas fortes.
2. MFA: implementas autenticação multifator sempre que possível.
3. Monitoramento de logs: identificas tentativas de autenticação contra várias contas.
4. Desabilitar contas inativas: remover ou bloquear contas que não são mais utilizadas.



