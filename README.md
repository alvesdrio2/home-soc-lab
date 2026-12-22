# Home SOC Lab

Laboratório doméstico de cibersegurança com **Wazuh SIEM**, simulação de ataques e mapeamento para o **MITRE ATT&CK**. O projeto documenta, passo a passo, a construção de um mini SOC onde ataco e defendo um ambiente virtual isolado.

## Estado do projeto

| Fase | Descrição | Estado |
|---|---|---|
| 1 | Montagem do laboratório e rede isolada | Concluída |
| 2 | Wazuh: agentes, Sysmon e monitorização | Concluída |
| 3 | Simulação de ataques (Nmap, brute force, Atomic Red Team) | Por fazer |
| 4 | Deteção, análise e relatórios de incidente | Por fazer |
| 5 | Melhorias (automação de resposta, pfSense, integrações) | Por fazer |

## Arquitetura

```mermaid
flowchart LR
    K["Kali Linux<br/>Atacante<br/>192.168.56.40"]
    W["Wazuh Server<br/>SIEM<br/>192.168.56.10"]
    WIN["Windows 11<br/>Alvo<br/>192.168.56.20"]
    U["Ubuntu Server<br/>Alvo<br/>192.168.56.30"]
    M["Metasploitable<br/>Alvo vulnerável<br/>192.168.56.50"]

    K -. ataques .-> WIN
    K -. ataques .-> U
    K -. ataques .-> M
    WIN -. logs .-> W
    U -. logs .-> W
```

Todas as máquinas partilham a rede isolada `192.168.56.0/24`. O diagrama completo, com a rede NAT e o anfitrião, está na documentação da Fase 1.

## Ferramentas

- Oracle VirtualBox
- Wazuh 4.14.11 (SIEM)
- Kali Linux
- Sysmon (configuração SwiftOnSecurity)
- Windows 11 Enterprise (avaliação), Ubuntu Server, Metasploitable

## Documentação

- [Fase 1: Montagem do laboratório](docs/fase1-laboratorio.md)
- [Fase 2: Monitorização com Wazuh](docs/fase2-monitorizacao.md)

## Estrutura do repositório

```
home-soc-lab/
├── README.md
├── docs/            documentação por fase
├── configs/         ficheiros de configuração
└── screenshots/     evidências organizadas por fase
```

## Aviso

Este laboratório contém máquinas deliberadamente vulneráveis e ferramentas de ataque. Tudo corre numa rede virtual isolada, apenas para fins educativos. Não utilizar contra sistemas sem autorização.
