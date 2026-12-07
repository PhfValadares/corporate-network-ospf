# Infraestrutura de Rede Corporativa com OSPF

## Visão geral do projeto

Este projeto consiste na implementação de uma infraestrutura de rede corporativa utilizando o Cisco Packet Tracer, com três roteadores Cisco 2911 interligados por meio de uma topologia triangular e configurados com o protocolo de roteamento dinâmico OSPF (*Open Shortest Path First*).

A infraestrutura contempla endereçamento IPv4, segmentação de redes, enlaces ponto a ponto e diferentes segmentos de rede, incluindo redes destinadas ao Help Desk, servidores e equipe de TI, além de uma infraestrutura sem fio.

Também foram configurados serviços de rede como DHCP, DNS, WEB e FTP.

O protocolo OSPF foi utilizado para permitir a descoberta dinâmica de vizinhos, a troca de informações de roteamento e a atualização das tabelas de roteamento entre os roteadores.

## Topologia da rede

A rede utiliza três roteadores Cisco 2911 organizados em uma topologia triangular, com enlaces ponto a ponto e redes locais distribuídas entre os equipamentos.

A imagem da topologia está disponível no diretório `evidências/`.

## Tecnologias e conceitos utilizados

- Cisco Packet Tracer
- Roteadores Cisco 2911
- Protocolo de roteamento dinâmico OSPF
- Endereçamento IPv4 e subnetting
- Máscaras de sub-rede e endereços de rede
- Enlaces ponto a ponto
- Redes LAN e WLAN
- Serviços DHCP, DNS, WEB e FTP
- Configuração e validação de roteadores Cisco IOS

## Validação do OSPF

A validação do protocolo de roteamento foi realizada por meio dos seguintes comandos do Cisco IOS:

- `show ip ospf neighbor`
- `show ip route`

Os resultados registrados demonstram que os três roteadores estabeleceram adjacências OSPF no estado `FULL`, identificando seus respectivos vizinhos.

As tabelas de roteamento também apresentam rotas aprendidas dinamicamente por meio do OSPF, demonstrando a troca de informações de roteamento entre os equipamentos.

Os resultados individuais de cada roteador estão documentados no diretório `resultados/`.

## Estrutura do repositório 


```text
rede-corporativa-ospf/
│
├── configuracoes/
│   ├── README.md
│   ├── RT_1.txt
│   ├── RT_2.txt
│   └── RT_3.txt
│
├── evidências/
│   ├── README.md
│   └── topologia.png
│
├── resultados/
│   ├── README.md
│   ├── RT_1.txt
│   ├── RT_2.txt
│   └── RT_3.txt
│
├── .gitignore
├── README.md
└── rede-corporativa-ospf.pkt
```

## Como visualizar o projeto

1. Baixe o arquivo `rede-corporativa-ospf.pkt` disponível neste repositório.
2. Abra o Cisco Packet Tracer.
3. Acesse o arquivo baixado.
4. Explore a topologia, os dispositivos e as configurações da infraestrutura de rede.

## Contexto acadêmico

Projeto acadêmico desenvolvido como atividade prática de estudo de redes de computadores, com foco na configuração de roteadores, endereçamento IPv4, roteamento dinâmico e documentação de uma infraestrutura corporativa.

**Observação:** A implementação foi desenvolvida com base em uma referência externa utilizada como guia de estudo. Os devidos créditos à fonte original devem ser incluídos quando identificáveis.
