# Simulação de Testes de Autenticação e Enumeração com Kali Linux e Medusa

Projeto prático de cibersegurança em ambiente controlado de laboratório, utilizando **Kali Linux** como máquina de testes e **Metasploitable** (`192.168.56.101`) como alvo vulnerável, com foco em reconhecimento, enumeração SMB, *password spraying* e validação de acesso.

> **Aviso:** Todo este trabalho foi executado exclusivamente num ambiente local e isolado de laboratório para fins educacionais e de auditoria autorizada.

## Ambiente e Topologia

* **Máquina de ataque/auditoria:** Kali Linux (VirtualBox)
* **Máquina alvo:** Metasploitable (`192.168.56.101`)
* **Ferramentas utilizadas:** `nmap`, `enum4linux`, `less`, `medusa`, `smbclient` e navegador web (DVWA)

## Etapas Realizadas

### 1. Reconhecimento e Enumeração
* Identificação de serviços ativos no alvo (como FTP, SSH, SMB e HTTP) e validação de acesso FTP (`msfadmin:msfadmin`) e aplicação web **DVWA** (`admin:password`).
* Enumeração SMB/NetBIOS completa com armazenamento da saída em ficheiro:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
less enum4_output.txt
```

### 2. Preparação de Wordlists
Criação de listas direcionadas para reduzir ruído e focar em utilizadores e palavras-passe comuns no contexto do laboratório:
* `smb_users.txt` (ex.: `user`, `msfadmin`, `service`)
* `senhas_spray.txt` (ex.: `password`, `123456`, `welcome123`, `msfadmin`)

### 3. Password Spraying em SMB com Medusa
Execução de *password spraying* contra o módulo `smbnt` da máquina alvo:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

* **Resultado obtido:** validação da credencial **`msfadmin:msfadmin`** no serviço SMB (`[SUCCESS (ADMIN) - Access allowed]`).

### 4. Enumeração de Partilhas com `smbclient`
Com a credencial validada, listagem das partilhas SMB disponíveis em `192.168.56.101`:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

Partilhas identificadas no servidor Samba: `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`.

## Principais Riscos e Mitigações

* **Credenciais fracas ou padrão:** substituir palavras-passe padrão/simples (como `msfadmin` ou `123456`) por senhas fortes e únicas, além de exigir autenticação multifator (MFA) sempre que possível.
* **Exposição excessiva de serviços e partilhas:** restringir o acesso SMB/rede apenas às máquinas necessárias, revisar permissões de partilhas (como `tmp`, `opt` e diretórios de utilizador) e desativar serviços legados ou desnecessários.
* **Proteção contra força bruta e *password spraying*:** aplicar políticas de bloqueio/limitação de tentativas (*rate limiting*), monitorização de logs de autenticação e alertas para falhas repetidas.
* **Segmentação de rede:** manter sistemas vulneráveis ou de teste estritamente isolados da rede corporativa ou da Internet.

## Evidências e Ficheiros do Repositório

## Evidências e Ficheiros do Repositório

* `README.md`: documentação do laboratório, comandos executados, resultados obtidos e recomendações de segurança.
* Wordlists, saídas de enumeração e capturas de tela foram mantidas localmente e não versionadas no repositório para evitar a exposição de credenciais e detalhes do ambiente de teste.
