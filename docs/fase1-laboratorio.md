# Fase 1: Montagem do laboratório

Documentação da construção de um laboratório isolado de deteção e resposta (mini SOC), com um SIEM (Wazuh), uma máquina atacante (Kali Linux) e três alvos (Windows 11, Ubuntu Server e Metasploitable).

## Repositório

O projeto vive num repositório GitHub público, com pastas separadas para documentação, configurações e evidências.

![Estrutura do repositório](../screenshots/fase1/01-estrutura-repo.png)

## Objetivo

Criar uma base reproduzível onde, nas fases seguintes, vou simular ataques, detetá-los no SIEM e escrever relatórios de incidente mapeados ao MITRE ATT&CK.

Nesta fase o foco foi:

- Montar o ambiente virtual e isolá-lo da rede doméstica
- Atribuir IPs fixos e validar a conectividade entre todas as máquinas
- Verificar a integridade dos ficheiros descarregados (hashes)
- Documentar os problemas encontrados e como foram resolvidos

## Arquitetura

```mermaid
flowchart TB
    NET(("Internet"))
    HOST["Anfitrião Windows<br/>VirtualBox 7.2.4<br/>192.168.56.1"]
    NAT["Rede NAT do VirtualBox<br/>10.0.2.0/24<br/>(só para atualizações)"]

    subgraph LAB["Rede isolada host-only: 192.168.56.0/24 (sem DHCP, IPs fixos)"]
        direction TB
        K["Kali Linux<br/>ATACANTE<br/>192.168.56.40"]
        W["Wazuh Server 4.14.11<br/>SIEM<br/>192.168.56.10"]
        WIN["Windows 11 Enterprise<br/>ALVO<br/>192.168.56.20"]
        U["Ubuntu Server<br/>ALVO<br/>192.168.56.30"]
        M["Metasploitable<br/>ALVO VULNERÁVEL<br/>192.168.56.50"]
    end

    NET --- NAT
    NAT --- K
    NAT --- W
    NAT --- WIN
    NAT --- U
    HOST --- LAB

    K -. "ataques (Fase 3)" .-> WIN
    K -. "ataques (Fase 3)" .-> U
    K -. "ataques (Fase 3)" .-> M
    WIN -. "logs (Fase 2)" .-> W
    U -. "logs (Fase 2)" .-> W
    K -- "acesso ao dashboard (HTTPS)" --> W

    style M fill:#fde2e2,stroke:#c0392b
    style K fill:#fdebd0,stroke:#d68910
    style W fill:#d6eaf8,stroke:#2874a6
```

**Legenda:** as linhas a cheio são ligações já testadas nesta fase. As linhas a tracejado são fluxos que serão implementados nas Fases 2 e 3. O Metasploitable **não tem adaptador NAT** de propósito: é deliberadamente vulnerável e não deve ter acesso à internet.

## Máquinas

| VM | Função | IP (host-only) | RAM | CPU | Redes |
|---|---|---|---|---|---|
| Kali Linux | Atacante | 192.168.56.40 | 2 GB | 2 | NAT + host-only |
| Wazuh Server 4.14.11 (OVA) | SIEM | 192.168.56.10 | 3 GB | 2 | NAT + host-only |
| Windows 11 Enterprise (avaliação 90 dias) | Alvo | 192.168.56.20 | 4 GB | 2 | NAT + host-only |
| Ubuntu Server | Alvo | 192.168.56.30 | 2 GB | 1 | NAT + host-only |
| Metasploitable | Alvo vulnerável | 192.168.56.50 | 1 GB | 1 | só host-only |

## Máquina anfitriã

| Componente | Valor |
|---|---|
| CPU | Intel Core i7-8665U (4 núcleos / 8 threads) |
| RAM | 15,8 GB |
| Disco | SSD NVMe |
| Virtualização | Ativada (VT-x) |
| Hipervisor | Oracle VirtualBox 7.2.4 |

![Hardware do anfitrião](../screenshots/fase1/02-hardware-cpu.png)

Com 15,8 GB de RAM, não é viável ligar as cinco máquinas ao mesmo tempo. Uso combinações por cenário:

- **Ataque ao Windows:** Wazuh (3 GB) + Windows (4 GB) + Kali (2 GB) = 9 GB
- **Ataque ao Linux:** Wazuh (3 GB) + Ubuntu (2 GB) + Kali (2 GB) = 7 GB

## Rede

- **Rede host-only** `192.168.56.0/24`, com o servidor DHCP desativado e IPs fixos em todas as máquinas.
- **Adaptador NAT** apenas nas VMs que precisam de internet para atualizações.
- **Metasploitable sem NAT**, por ser propositadamente vulnerável.
![Rede host-only no VirtualBox](../screenshots/fase1/03-rede-hostonly.png)

- O ICMP no Windows está permitido apenas para a sub-rede do laboratório:

```cmd
netsh advfirewall firewall add rule name="Lab ICMP" protocol=icmpv4:8,any dir=in action=allow remoteip=192.168.56.0/24
```

## Verificação de integridade dos downloads

Antes de importar ou instalar, verifiquei os hashes dos ficheiros descarregados.

**Wazuh OVA (SHA512):** o hash calculado coincidiu com o ficheiro `.sha512` publicado pelo projeto.

```powershell
Get-FileHash ".\wazuh-4.14.11.ova" -Algorithm SHA512
```

![Hash da OVA do Wazuh](../screenshots/fase1/06-hash-wazuh-ova.png)

**ISO do Windows 11 Enterprise (SHA256):** o hash calculado foi comparado com o valor publicado pela Microsoft.

```powershell
Get-FileHash ".\ficheiro.iso" -Algorithm SHA256
```

![Hash da ISO do Windows](../screenshots/fase1/10-hash-windows-iso.png)

## Configuração por máquina

### Kali Linux (192.168.56.40)

IP fixo na interface host-only com NetworkManager, sem gateway (a internet continua pelo NAT):

```bash
sudo nmcli con mod lan-fixo ipv4.method manual ipv4.addresses 192.168.56.40/24
sudo nmcli con mod lan-fixo ipv4.gateway ""
sudo nmcli con mod lan-fixo ipv4.never-default yes
sudo nmcli con up lan-fixo
```

Foi criado um snapshot `Clean-Lab-Network` com a rede já configurada.

![Adaptadores de rede do Kali](../screenshots/fase1/04-kali-rede.png)

![Kali com IP fixo e ping ao anfitrião](../screenshots/fase1/05-kali-ip-ping.png)

### Wazuh Server (192.168.56.10)

A OVA é baseada em Amazon Linux e usa `systemd-networkd`. A interface host-only (`eth0`) ficou com IP estático e a interface NAT (`eth1`) com DHCP:

`/etc/systemd/network/20-eth0.network`

```ini
[Match]
Name=eth0

[Network]
Address=192.168.56.10/24
```

`/etc/systemd/network/21-eth1.network`

```ini
[Match]
Name=eth1

[Network]
DHCP=ipv4
```

```bash
sudo systemctl restart systemd-networkd
```

![Rede do Wazuh](../screenshots/fase1/07-wazuh-rede.png)

Conectividade nos dois sentidos entre o Kali e o Wazuh:

![Ping Kali ↔ Wazuh](../screenshots/fase1/08-conectividade-kali-wazuh.png)

O dashboard do Wazuh é acessível a partir do Kali em `https://192.168.56.10` (certificado autoassinado):

![Dashboard do Wazuh a partir do Kali](../screenshots/fase1/09-wazuh-dashboard-kali.png)

### Windows 11 Enterprise (192.168.56.20)

Instalado de raiz a partir da ISO de avaliação, com conta local (`labadmin`) e sem associação a domínio. IP fixo no adaptador host-only, sem gateway.

![Rede da VM Windows](../screenshots/fase1/11-w11-rede.png)
![Windows com IP fixo e pings](../screenshots/fase1/12-w11-ip-ping.png)

### Ubuntu Server (192.168.56.30)

Configuração com Netplan (`/etc/netplan/00-installer-config.yaml`):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.30/24
```

![Rede da VM Ubuntu](../screenshots/fase1/13-ubuntu-rede.png)
![Ubuntu com IP fixo e ping](../screenshots/fase1/14-ubuntu-ip-ping.png)

### Metasploitable (192.168.56.50)

Apenas com adaptador host-only. IP fixo em `/etc/network/interfaces`:

```
auto eth0
iface eth0 inet static
address 192.168.56.50
netmask 255.255.255.0
```

![Rede da VM Metasploitable](../screenshots/fase1/15-meta-rede.png)
![Metasploitable com IP fixo e ping](../screenshots/fase1/16-meta-ip-ping.png)

Primeiro scan de serviços a partir do Kali:

```bash
nmap -sV 192.168.56.50
```

![Scan Nmap ao Metasploitable](../screenshots/fase1/17-nmap-metasploitable.png)

## Problemas encontrados e soluções

| Problema | Causa | Solução |
|---|---|---|
| `VERR_INTNET_FLT_IF_NOT_FOUND` ao ligar o Kali | Adaptador host-only do VirtualBox com driver/rede em mau estado no anfitrião | Recriação da rede host-only e reassociação ao adaptador da VM |
| Repair do VirtualBox falhou (`.msi` não encontrado) | O instalador original estava numa pasta temporária já apagada | Reinstalação do VirtualBox, mantendo as VMs existentes |
| Kali com IP `192.168.0.100` na host-only | Configuração antiga (`lan-fixo`) de outro laboratório | Reescrita da ligação com `nmcli` para `192.168.56.40/24` |
| `nmcli` inexistente no Wazuh | A OVA usa `systemd-networkd` e não NetworkManager | Configuração por ficheiros `.network` |
| Wazuh com a `eth0` sem IPv4 | O ficheiro original tinha `DHCP=ipv4` e a host-only não tem DHCP | IP estático no `20-eth0.network` |
| `eth1` (NAT) do Wazuh em DOWN após reboot | Nenhum ficheiro configurava a interface | Criação do `21-eth1.network` com DHCP |
| Falhas ao reiniciar o serviço de rede | Nome do serviço escrito sem o `d` final (`systemd-networkd`) e nomes de ficheiros trocados | Verificação com `ls` e autocompletar com Tab |
| UAC a pedir conta de domínio inexistente no Windows | VM reaproveitada de outro projeto, ligada a um domínio | Instalação limpa do Windows 11 com conta local |
| Ubuntu sem rede do laboratório | Netplan com IP e gateway de outra rede (`192.168.20.0/24`) | Reescrita do Netplan para DHCP no NAT e IP fixo na host-only |
| Teclado em US nas VMs (`/` dava `&`) | Layout por defeito | `dpkg-reconfigure` / `localectl set-keymap pt` |
| Comandos Git a falhar com "not a git repository" | Comandos executados fora da pasta do repositório | Navegar para a pasta correta (com aspas, por causa dos espaços) |

## Segurança do laboratório

- A rede `192.168.56.0/24` é isolada da rede doméstica.
- O Metasploitable não tem acesso à internet.
- A regra de ICMP no Windows está limitada à sub-rede do laboratório (em vez de aberta a todas as redes).
- Os hashes dos ficheiros descarregados foram verificados.
- As credenciais por defeito do Wazuh e do Metasploitable só existem em ambiente isolado. As do Wazuh serão alteradas na Fase 2.
- O repositório não contém passwords, tokens nem dados pessoais.

## Snapshots

Cada VM tem um snapshot `Clean-Lab-Network`, com a rede já configurada e antes de qualquer teste. Permite repetir os ataques a partir de um estado limpo.

## Lições aprendidas

- Reaproveitar VMs de outros projetos traz configurações escondidas (domínios, IPs, rotas). Para um portefólio reprodutível, uma instalação limpa compensa.
- Cada distribuição configura a rede de forma diferente (NetworkManager, `systemd-networkd`, Netplan, `/etc/network/interfaces`). Identificar primeiro qual está em uso poupa tempo.
- Confirmar interfaces pelo endereço MAC é mais fiável do que pelo nome (`eth0`, `enp0s3`).
- Os erros mais frequentes foram de escrita (nomes de serviços e ficheiros). Autocompletar com Tab evita-os.
- Fazer commits pequenos e frequentes cria um histórico que mostra o progresso real.

## O que faria diferente

- Criar os snapshots logo após a instalação de cada VM, antes de qualquer configuração.
- Automatizar a configuração de rede com scripts, para facilitar a reprodução do laboratório.

## Próximos passos: Fase 2

- Alterar as credenciais por defeito do Wazuh
- Instalar os agentes do Wazuh no Windows e no Ubuntu
- Instalar o Sysmon no Windows para logs mais ricos
- Confirmar que os agentes aparecem no dashboard
