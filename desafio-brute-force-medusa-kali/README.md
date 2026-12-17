# Simulação de Ataques de Força Bruta com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio de Cibersegurança da DIO, simulando ataques de força bruta e *password spraying* em ambiente controlado, além de documentar recomendações de mitigação.

> **Aviso Ético:** Todos os testes foram executados exclusivamente em laboratório próprio e controlado para fins educacionais.

## Ambiente do Laboratório
- **Virtualizador:** Oracle VirtualBox
- **Atacante:** Kali Linux (Medusa v2.3)
- **Alvo vulnerável:** Metasploitable 2 (`192.168.15.11`)
- **Rede:** Executado em rede doméstica privada via modo *Bridge* *(recomendação para laboratórios permanentes ou redes compartilhadas: utilizar rede interna `Host-only`)*.

## 1. Conectividade e Reconhecimento
Teste de conexão com o alvo (`ping -c 3 192.168.15.11`, com 0% de perda de pacotes) e identificação de portas/serviços abertos com Nmap:
- `nmap -sV -p 21,22,80,445,139 192.168.15.11`
  - **21/tcp:** `vsftpd 2.3.4` (FTP)
  - **22/tcp:** `OpenSSH 4.7p1` (SSH)
  - **80/tcp:** `Apache 2.2.8` (HTTP / DVWA)
  - **139 e 445/tcp:** `Samba 3.X - 4.X` (SMB)

![Nmap](images/02-nmap.png)

## 2. Wordlists Utilizadas
Arquivos disponíveis na pasta [`wordlists/`](wordlists/):
- `user.txt` — lista de usuários para FTP e DVWA (`user`, `msfadmin`, `admin`, `root`)
- `pass.txt` — lista de senhas para FTP e DVWA (`123456`, `password`, `qwerty`, `msfadmin`)
- `smb_users.txt` — usuários enumerados no serviço SMB (`user`, `msfadmin`, `service`)
- `senhas_spray.txt` — lista enxuta de senhas comuns para *password spraying* (`password`, `123456`, `Welcome123`, `msfadmin`)

## 3. Cenário 1: Força Bruta em FTP
Durante a preparação, foi registrado um erro de digitação ao informar `users.txt` em vez de `user.txt`, corrigido na execução seguinte:

![Erro users.txt](images/erro-users-txt.png)

- **Comando:** `medusa -h 192.168.15.11 -U wordlists/user.txt -P wordlists/pass.txt -M ftp -t 6`
- **Resultado:** credencial válida encontrada (`msfadmin:msfadmin`)
- **Validação:** login realizado com `ftp 192.168.15.11` (`230 Login successful.`)

![Medusa FTP](images/03-medusa-ftp.png)
![Validação FTP](images/04-validacao-ftp.png)

## 4. Cenário 2: Automação em Formulário Web (DVWA)
- **Mapeamento:** requisição `POST` para `/dvwa/login.php` inspecionada via DevTools (campos `username`, `password` e `Login`).
- **Validação:** acesso autenticado em `http://192.168.15.11/dvwa/index.php` (`You have logged in as 'admin'`).

![DevTools DVWA](images/05-dvwa-devtools.png)
![DVWA Logado](images/07-dvwa-logado.png)

## 5. Cenário 3: Enumeração e Password Spraying em SMB
- **Enumeração:** executada com `enum4linux` nas portas `139/445`, identificando usuários ativos (`user`, `msfadmin`, `root`, `service`, `tomcat55`, `mysql`, etc.), SIDs e grupos de domínio.
- **Password Spraying:** executado com Medusa utilizando o módulo `smbnt` sobre os arquivos `smb_users.txt` e `senhas_spray.txt`.
- **Validação:** listagem de compartilhamentos autenticada com `smbclient -L //192.168.15.11 -U msfadmin` (`tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`).

## 6. Recomendações de Mitigação
- **FTP:** substituir FTP sem criptografia por **SFTP** ou **FTPS**, remover credenciais padrão e exigir senhas fortes.
- **Aplicações Web / DVWA:** aplicar limite de tentativas (*rate limiting*), bloqueio temporário de conta (*lockout*), **CAPTCHA** em telas de login e autenticação multifator (**MFA**).
- **SMB:** desabilitar listagem anônima de usuários, restringir as portas `139` e `445` à rede interna por firewall, manter o serviço atualizado e adotar senhas robustas + MFA quando aplicável.