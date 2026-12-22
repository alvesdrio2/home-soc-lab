# Fase 2: Monitorização com Wazuh

Nesta fase liguei os alvos ao SIEM. Alterei as credenciais por defeito do Wazuh, instalei agentes no Ubuntu Server e no Windows 11, instalei o Sysmon no Windows e confirmei que os eventos reais chegam ao dashboard.

## Objetivo

- Eliminar as credenciais por defeito do Wazuh
- Instalar agentes Wazuh nos dois alvos monitorizáveis (Ubuntu e Windows)
- Enriquecer os logs do Windows com o Sysmon
- Validar o circuito completo: ação no alvo, log, agente, Wazuh, alerta

O Metasploitable não leva agente: é um sistema antigo e sem acesso à internet. Na Fase 3 será atacado a partir do Kali e a deteção será feita através dos outros sistemas e do tráfego.

## Fluxo de dados

```mermaid
flowchart LR
    subgraph ALVOS["Alvos monitorizados"]
        U["Ubuntu Server<br/>192.168.56.30<br/>agente: ubuntu-srv01"]
        W["Windows 11<br/>192.168.56.20<br/>agente: w11-target"]
        S["Sysmon v15.31<br/>SwiftOnSecurity"]
    end

    subgraph SIEM["Wazuh Server 192.168.56.10"]
        M["Manager<br/>(1514 eventos / 1515 registo)"]
        I["Indexer"]
        D["Dashboard (HTTPS)"]
    end

    K["Kali Linux<br/>192.168.56.40"]

    S -- "Eventos Sysmon" --> W
    U -- "logs (journald)" --> M
    W -- "logs (EventChannel)" --> M
    M --> I --> D
    K -. "SSH falhado / ataques" .-> U
    K -- "consulta do dashboard" --> D
```

## Parte A: Credenciais por defeito

A OVA do Wazuh traz dois conjuntos de credenciais conhecidas:

| Conta | Para que serve | Como foi alterada |
|---|---|---|
| `wazuh-user` | Utilizador do sistema (consola da VM) | `passwd` |
| `admin` | Login no dashboard (utilizador do indexer) | `wazuh-passwords-tool.sh` |

O `admin` é um utilizador reservado do indexer: o dashboard recusa alterá-lo ("Resource 'admin' is reserved"), por isso a alteração faz-se na linha de comandos do servidor:

```bash
curl -so wazuh-passwords-tool.sh https://packages.wazuh.com/4.14/wazuh-passwords-tool.sh
sudo bash wazuh-passwords-tool.sh -u admin -p '<nova-password>'
```

As passwords novas ficam num gestor de passwords e nunca no repositório. Verifiquei que o login com as credenciais antigas deixou de funcionar e que o novo funciona.

![Dashboard depois de alterar as credenciais](../screenshots/fase2/18-wazuh-login-novo.png)

## Parte B: Agente no Ubuntu Server

O comando de instalação foi gerado pelo assistente do dashboard (**Endpoints → Deploy new agent**, DEB amd64), apontado ao servidor `192.168.56.10`, com o nome `ubuntu-srv01`. Depois:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

![Agente do Ubuntu ativo](../screenshots/fase2/19-agente-ubuntu-ativo.png)

### Teste: tentativas de login SSH a partir do Kali

Do Kali fiz tentativas de login com um utilizador inexistente e com o utilizador real e password errada, seguidas de um login com sucesso:

```bash
ssh Falso-User@192.168.56.30
ssh adminubuntu@192.168.56.30
```

O Wazuh gerou alertas para toda a sequência:

| Regra | Descrição | Nível |
|---|---|---|
| 5710 | sshd: Attempt to login using a non-existent user | 5 |
| 5760 | sshd: authentication failed | 5 |
| 5503 | PAM: User login failed | 5 |
| 5557 | unix_chkpwd: Password check failed | 5 |
| 5715 | sshd: authentication success | 3 |
| 5501 | PAM: Login session opened | 3 |

![Alertas SSH no dashboard](../screenshots/fase2/20-alerta-ssh-falhado.png)

O detalhe de um dos alertas mostra o caminho completo da informação: origem do ataque (`data.srcip` = `192.168.56.40`, o Kali), máquina atacada (`agent.name` = `ubuntu-srv01`), utilizador tentado (`data.srcuser`) e a linha original do `sshd` em `full_log`.

![Detalhe do evento SSH](../screenshots/fase2/21-detalhe-evento-ssh.png)

## Parte C: Agente no Windows 11

Mesmo processo, com o pacote Windows do assistente: servidor `192.168.56.10` e nome `w11-target`. O agente passou a **active** com o IP `192.168.56.20`, o sistema operativo reconhecido (Windows 11 Enterprise Evaluation) e a versão `v4.14.11`, igual à do servidor.

![Agente do Windows ativo](../screenshots/fase2/22-agente-windows-ativo.png)

Nota: o `ubuntu-srv01` aparece como *disconnected* nesta captura porque estava desligado para poupar RAM.

## Parte D: Sysmon

O Sysmon regista eventos que o Windows normalmente não guarda, como a criação de processos com a linha de comandos completa e o processo pai. Usei o Sysmon v15.31 com a configuração da SwiftOnSecurity (`sysmon-config`).

```cmd
cd C:\Sysmon
Sysmon64.exe -accepteula -i sysmonconfig-export.xml
sc query sysmon64
```

![Sysmon instalado](../screenshots/fase2/23-sysmon-instalado.png)

### Envio dos logs do Sysmon ao Wazuh

Acrescentei este bloco ao `ossec.conf` do agente (`C:\Program Files (x86)\ossec-agent\ossec.conf`), antes do `</ossec_config>` final, e reiniciei o serviço do agente:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

### Teste

No Windows executei comandos de reconhecimento e uma autenticação falhada de propósito:

```cmd
whoami /all
ping 8.8.8.8
net user
net use \\127.0.0.1\c$ /user:falso passwordErrada
```

O dashboard registou centenas de eventos do `w11-target`, incluindo:

| Regra | Descrição | Origem |
|---|---|---|
| 92031 | Discovery activity executed | `whoami /all`, `net user` |
| 92037 | A net.exe connection to a remote resource was started by cmd.exe | `net use` |
| 60122 | Logon Failure - Unknown user or bad password | `net use` com credenciais falsas |

![Eventos do w11-target](../screenshots/fase2/24-eventos-sysmon-wazuh.png)

O detalhe de um evento de criação de processo (Sysmon, Event ID 1) mostra tudo o que um analista precisa: o comando (`net user`), o executável (`C:\Windows\System32\net.exe`), o processo pai (`cmd.exe`), o utilizador, o nível de integridade (`High`), a hora e os hashes do ficheiro.

![Detalhe do evento Sysmon](../screenshots/fase2/25-detalhe-sysmon.png)

Alguns alertas de nível mais alto (por exemplo, 92217 *Executable dropped in Windows root folder* e 92058 *Application Compatibility Database launched*) apareceram durante a instalação e os testes. Ficam por analisar na Fase 4, como exercício de distinguir atividade administrativa legítima de atividade suspeita.

## Problemas encontrados e soluções

| Problema | Causa | Solução |
|---|---|---|
| Agente do Ubuntu instalado e ativo, mas sem aparecer no dashboard ("No agents") | O comando de instalação tinha `WAZUH_MANAGER='192.168.56.20'` (o IP do Windows) em vez de `192.168.56.10` | Correção do `<address>` no `ossec.conf` e reinício do agente |
| Agente do Windows registado mas em estado *pending*, com IP `any` | Agente registado no servidor, mas sem ter comunicado ainda | Reinício do serviço do agente (`net stop wazuh` / `net start wazuh`) |
| Dashboard com "No API available to connect" depois de ligar a VM | O `wazuh-manager` falhou por timeout no arranque, com a VM a competir por RAM e CPU com as restantes | Reinício do serviço `wazuh-manager` e espera pelo arranque completo |

## Lições aprendidas

- O estado *pending* de um agente não significa que a instalação falhou: significa que está registado mas ainda não comunicou. O primeiro sítio a verificar é o serviço do agente.
- Um agente instalado e "a correr" pode estar a falar com o servidor errado. O registo do agente (`ossec.log`) e o campo `<address>` do `ossec.conf` mostram para onde está a ligar.
- Com 15,8 GB de RAM no anfitrião, o Wazuh a 3 GB tem pouca folga. Liga-se primeiro e deixa-se arrancar alguns minutos antes de ligar as outras VMs.
- O Sysmon aumenta muito o volume de eventos. Convém confirmar que o servidor aguenta antes de ligar tudo.
- Alterar credenciais por defeito é o primeiro passo de qualquer implementação, mesmo num laboratório isolado.

## Estado do laboratório

| VM | Agente Wazuh | Observações |
|---|---|---|
| Ubuntu Server (192.168.56.30) | Sim (`ubuntu-srv01`) | Logs de autenticação via journald |
| Windows 11 (192.168.56.20) | Sim (`w11-target`) | Com Sysmon |
| Metasploitable (192.168.56.50) | Não | Sistema antigo, sem internet |
| Kali (192.168.56.40) | Não | Máquina atacante |

## Próximos passos: Fase 3

- Simular ataques a partir do Kali: reconhecimento com Nmap, força bruta de SSH, exploração do Metasploitable
- Testar técnicas MITRE ATT&CK com o Atomic Red Team no Windows
- Observar no Wazuh o que é detetado e o que passa despercebido
