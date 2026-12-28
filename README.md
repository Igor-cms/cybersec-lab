# Laboratório: Enumeração, Brute Force (FTP) e Password Spraying (SMB)

Laboratório prático de segurança ofensiva/defensiva em ambiente virtualizado isolado (`libvirt` / `qemu:///system` em rede Host-Only `192.168.56.0/24`), utilizando **Kali Linux** (`192.168.56.22`) contra **Metasploitable 2** (`192.168.56.17`).

> **Aviso legal:** Todo o escopo foi executado exclusivamente em máquinas virtuais locais e isoladas para fins educacionais. Nenhum sistema de terceiros foi acessado.

---

## Resumo

| | |
|---|---|
| **Alvo** | Metasploitable 2 (`192.168.56.17`) |
| **Ferramentas principais** | Nmap, Medusa, enum4linux |
| **Resultado** | Acesso válido via FTP (`msfadmin:msfadmin`) + Password Spraying bem-sucedido no SMB (`ADMIN$`) |
| **Técnicas MITRE ATT&CK** | T1046, T1087, T1110.001, T1110.003 |

---

## Topologia e Ambiente

- **Host:** CachyOS com `libvirt` e ponte isolada `lab-hostonly` (`192.168.56.0/24`)
- **Atacante:** Kali Linux — `192.168.56.22`
- **Alvo:** Metasploitable 2 — `192.168.56.17`

## 1. Validação de Rede e Conectividade

Após confirmar a interface do alvo e ajustar a rota na rede isolada, o ping confirmou conectividade direta sem perda de pacotes.

![Verificação de rede no Metasploitable 2](images/01-metasploitable-ip-check.png)


*Diagnóstico inicial de rede no Metasploitable 2 (`ipconfig` falhou, `ip a` sem IPv4 na eth0).*

![Ping do Kali para o Metasploitable 2](images/02-kali-ping-alvo.png)
*Validação da rede isolada com `ping -c 3 192.168.56.17` (0% de perda) após o ajuste do `ip route`.*

---

## 2. Cenário 1 — Enumeração e Brute Force em FTP

**Técnica MITRE ATT&CK:** T1046 (Network Service Discovery) · T1110.001 (Password Guessing)

### Enumeração de serviços

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.17
```

![Enumeração com Nmap](images/03-nmap-service-scan.png)
*Principais serviços identificados: `vsftpd 2.3.4` (21/tcp), `OpenSSH` (22/tcp), `Apache` (80/tcp) e `Samba` (139/tcp e 445/tcp).*

![Tentativa inicial de FTP](images/04-ftp-conexao-inicial.png)
*Tentativa inicial de conexão no FTP (`ftp 192.168.56.17`).*

### Brute force com Medusa

```bash
medusa -h 192.168.56.17 -U wordlists/users.txt -P wordlists/pass.txt -M ftp -t 2 -v 6
```

![Brute force FTP com Medusa](images/05-medusa-ftp-brute-force.png)
*Credencial válida encontrada (`msfadmin:msfadmin`) e acesso autenticado confirmado via cliente `ftp`.*

---

## 3. Cenário 2 — Enumeração SMB e Password Spraying

**Técnica MITRE ATT&CK:** T1087 (Account Discovery) · T1110.003 (Password Spraying)

Simulando movimentação lateral após acesso inicial à rede interna.

### Enumeração com enum4linux

```bash
enum4linux -a 192.168.56.17 | tee outputs/enum4_output.txt
```

![Sessão SMB com enum4linux](images/06-enum4linux-smb-sessao.png)
*Identificada sessão nula (`WORKGROUP`) permitindo enumeração sem credenciais.*

![Usuários enumerados via enum4linux](images/07-enum4linux-usuarios.png)
*Listagem de contas/RIDs coletadas (`user`, `msfadmin`, `root`, `ftp`, entre outras).*

### Password Spraying com Medusa

Testando poucas senhas comuns em múltiplos usuários, para reduzir o ruído de bloqueio:

```bash
medusa -h 192.168.56.17 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt -t 2 -T 50
```

![Password Spraying SMB com Medusa](images/08-medusa-smb-password-spray.png)
*Resultado: `msfadmin:msfadmin` autenticado em `ADMIN$`.*

---

## 4. Mitigações (lado defensivo)

- **Desabilitar serviços legados** como `vsftpd 2.3.4`, que possui vulnerabilidades conhecidas e não deve estar exposto.
- **Bloquear sessões nulas no SMB** — é o que permitiu a enumeração de usuários sem nenhuma credencial.
- **Exigir autenticação forte e MFA**, eliminando o risco de credenciais fracas e reaproveitadas (`msfadmin:msfadmin`).
- **Monitoramento de falhas de login** via SIEM e bloqueio automático de IP após tentativas repetidas (Fail2ban ou equivalente).
- **Rate limiting** nos serviços de autenticação expostos, para dificultar ataques de password spraying em alto volume.

## 5. Lições Aprendidas

- Erros de digitação em wordlists (como `nmsfadmin` em vez de `msfadmin`) reduzem a cobertura real do ataque — revisar as listas antes da execução é essencial e evita falsos negativos.
- Ajustar o throttling do Medusa (`-t`, `-T`) é necessário tanto para evitar bloqueios do alvo quanto para simular um ataque mais realista e evasivo.
- A enumeração (nmap + enum4linux) antes do ataque de força bruta reduziu drasticamente o espaço de busca, mostrando como reconhecimento mal configurado no alvo compromete toda a cadeia de segurança.

---

## Apêndice — Inspeção Web (DVWA)

![Inspeção de payload no DVWA](images/09-dvwa-login-devtools.png)
*Captura adicional analisando requisição `POST` em `login.php` via DevTools — fora do escopo principal, utilizada para reforçar o entendimento de como credenciais trafegam em formulários web.*

---

## Estrutura do Repositório

```
lab-metasploitable-enumeration-bruteforce/
├── README.md
├── images/
│   ├── 01-metasploitable-ip-check.png
│   ├── 02-kali-ping-alvo.png
│   ├── 03-nmap-service-scan.png
│   ├── 04-ftp-conexao-inicial.png
│   ├── 05-medusa-ftp-brute-force.png
│   ├── 06-enum4linux-smb-sessao.png
│   ├── 07-enum4linux-usuarios.png
│   ├── 08-medusa-smb-password-spray.png
│   └── 09-dvwa-login-devtools.png
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
├── scripts/
│   ├── run_ftp_audit.sh
│   └── run_smb_spray.sh
└── outputs/
    └── enum4_output.txt
```
