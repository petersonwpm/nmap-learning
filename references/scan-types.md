# Tipos de Varredura com Nmap

## Objetivo

Apresentar os principais tipos de varredura disponíveis no Nmap, explicando suas características, diferenças e situações em que podem ser utilizados.

## Descoberta de hosts

Antes de investigar portas e serviços, pode ser necessário identificar quais hosts estão ativos em determinado segmento de rede.

O Nmap oferece mecanismos de descoberta de hosts, conhecidos como *Host Discovery* ou *Ping Scan*.

Exemplo:

```bash
nmap -sn 192.168.1.0/24
```

O parâmetro `-sn` solicita a descoberta de hosts sem realizar a varredura de portas.

É importante lembrar que um host pode estar ativo e não responder aos mecanismos de descoberta utilizados. Firewalls e outras regras de rede podem interferir nos resultados.

## Varredura TCP SYN

A varredura TCP SYN é uma das técnicas mais utilizadas pelo Nmap.

Exemplo:

```bash
sudo nmap -sS 192.168.1.10
```

O parâmetro `-sS` solicita uma varredura TCP SYN.

Nesse método, o Nmap envia uma solicitação de conexão TCP SYN e analisa a resposta recebida para determinar o estado da porta.

De maneira simplificada:

- SYN/ACK: indica uma porta aberta.
- RST: indica uma porta fechada.
- Ausência de resposta ou determinadas mensagens ICMP: podem indicar filtragem.

Essa técnica normalmente não completa o estabelecimento da conexão TCP.

**Quando utilizar:** quando se deseja identificar portas TCP abertas utilizando a técnica SYN.

## Varredura TCP Connect

A varredura TCP Connect utiliza o mecanismo de conexão TCP do próprio sistema operacional.

Exemplo:

```bash
nmap -sT 192.168.1.10
```

O parâmetro `-sT` solicita uma varredura TCP Connect.

Diferentemente da varredura SYN, essa técnica completa o estabelecimento da conexão TCP quando a porta está aberta.

**Quando utilizar:** quando não é possível utilizar a técnica SYN, como em situações sem privilégios suficientes para enviar pacotes diretamente pela interface de rede.

## Varredura UDP

O protocolo UDP também pode ser utilizado por diversos serviços de rede, como DNS e outros protocolos.

Exemplo:

```bash
sudo nmap -sU 192.168.1.10
```

O parâmetro `-sU` solicita uma varredura UDP.

A interpretação dos resultados UDP possui particularidades:

- Uma resposta UDP pode indicar uma porta aberta.
- Uma mensagem ICMP de porta inacessível pode indicar uma porta fechada.
- A ausência de resposta pode resultar na classificação `open|filtered`.

A ausência de resposta não significa necessariamente que o serviço esteja indisponível.

**Quando utilizar:** quando a investigação precisa identificar serviços que utilizam UDP.

## Detecção de serviços e versões

Depois de identificar portas abertas, pode ser interessante investigar quais serviços estão associados a elas e quais versões parecem estar em execução.

Exemplo:

```bash
nmap -sV 192.168.1.10
```

O parâmetro `-sV` habilita a detecção de serviços e versões.

O Nmap utiliza sondagens para tentar identificar o serviço que responde em cada porta.

As informações retornadas podem ajudar a direcionar uma investigação, mas a identificação de uma versão não comprova a existência de uma vulnerabilidade.

## Varredura de portas específicas

Por padrão, o Nmap realiza uma seleção de portas comuns. É possível especificar quais portas devem ser verificadas.

Exemplo:

```bash
nmap -p 21,22,80,443 192.168.1.10
```

O parâmetro `-p` define as portas que serão verificadas.

Também é possível especificar intervalos:

```bash
nmap -p 1-1024 192.168.1.10
```

Nesse exemplo, o Nmap verifica as portas de 1 até 1024.

Para solicitar a verificação de todas as portas TCP:

```bash
nmap -p- 192.168.1.10
```

Uma varredura de todas as portas pode levar mais tempo, dependendo das condições da rede e do comportamento do alvo.

## Escolhendo uma varredura

A escolha depende do objetivo da investigação e das condições do ambiente.

| Objetivo | Opção |
|---|---|
| Identificar hosts ativos | `-sn` |
| Identificar portas TCP com SYN | `-sS` |
| Identificar portas TCP com conexão completa | `-sT` |
| Investigar portas UDP | `-sU` |
| Identificar serviços e versões | `-sV` |
| Especificar portas | `-p` |

Essas opções podem ser combinadas quando fizer sentido para a investigação.

Por exemplo:

```bash
sudo nmap -sS -sV -p 22,80,443 192.168.1.10
```

O comando combina uma varredura TCP SYN, detecção de serviços e versões e a seleção de três portas.

Não existe uma varredura universalmente melhor. A escolha deve considerar o que se deseja descobrir, as permissões disponíveis e as restrições do ambiente.

## Referências

- [Nmap Reference Guide — Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Nmap Reference Guide — Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [Nmap Reference Guide — Host Discovery](https://nmap.org/book/man-host-discovery.html)
