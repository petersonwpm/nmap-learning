# Fundamentos de Varredura de Rede

## Objetivo

Apresentar os conceitos fundamentais de varredura de rede para estudantes iniciantes em cibersegurança, preparando-os para utilizar o Nmap de maneira consciente e interpretar os resultados obtidos.

## O que é uma varredura de rede?

Uma varredura de rede é uma atividade de reconhecimento que permite identificar hosts, portas e serviços acessíveis em uma rede ou em um determinado dispositivo.

Durante uma investigação, essas informações ajudam a compreender quais serviços estão disponíveis e quais pontos podem merecer uma análise mais aprofundada.

O Nmap (Network Mapper) é uma ferramenta utilizada para realizar esse tipo de reconhecimento.

## O que estamos procurando?

Uma varredura pode buscar diferentes informações:

- **Hosts ativos:** dispositivos que respondem aos mecanismos de descoberta utilizados.
- **Portas abertas:** portas nas quais existem serviços aceitando conexões.
- **Portas fechadas:** portas acessíveis, mas sem serviços escutando naquele momento.
- **Portas filtradas:** situações em que mecanismos de filtragem impedem determinar o estado da porta.
- **Serviços:** aplicações ou protocolos associados às portas identificadas.
- **Versões:** informações sobre as versões dos serviços, quando disponíveis.

Essas informações representam evidências para uma investigação, não necessariamente a confirmação de vulnerabilidades.

## O que é uma porta?

Uma porta é um identificador utilizado pelos protocolos de transporte para direcionar a comunicação a um serviço em determinado host.

As portas são numeradas de 0 a 65535 e podem utilizar TCP ou UDP.

Alguns exemplos conhecidos:

| Porta | Serviço frequentemente associado |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |

A associação entre uma porta e um serviço é uma convenção, não uma garantia. Um serviço pode utilizar uma porta diferente da esperada.

## Estados de portas no Nmap

O Nmap classifica as portas de acordo com as respostas observadas durante a varredura.

| Estado | Significado |
|---|---|
| `open` | Existe um serviço aceitando conexões naquela porta. |
| `closed` | A porta está acessível, mas não existe um serviço escutando. |
| `filtered` | O Nmap não consegue determinar se a porta está aberta devido a mecanismos de filtragem. |
| `unfiltered` | A porta está acessível, mas o Nmap não consegue determinar se está aberta ou fechada. |
| `open|filtered` | Não foi possível distinguir entre uma porta aberta e uma filtrada. |
| `closed|filtered` | Não foi possível distinguir entre uma porta fechada e uma filtrada. |

Os estados apresentados dependem do método de varredura utilizado e das respostas recebidas.

## A perspectiva do scanner

Uma varredura apresenta a perspectiva da máquina que está executando o Nmap.

Isso significa que uma porta identificada como aberta está acessível a partir daquele ponto da rede, considerando as condições encontradas durante a varredura.

O resultado não comprova que a mesma porta esteja acessível a partir de outras redes ou da internet.

A topologia da rede, regras de firewall, roteamento e mecanismos de filtragem podem produzir resultados diferentes dependendo da origem da varredura.

Por isso, é importante conhecer a posição do scanner em relação ao alvo.

## Varredura não é sinônimo de vulnerabilidade

Identificar uma porta aberta ou um serviço não significa que exista uma vulnerabilidade.

Uma porta aberta indica que existe um serviço acessível. A identificação do serviço e de sua versão fornece informações adicionais, mas ainda não comprova que ele seja vulnerável.

Uma investigação pode seguir etapas como:

1. Identificar hosts e portas acessíveis.
2. Reconhecer os serviços disponíveis.
3. Investigar versões e configurações relevantes.
4. Avaliar se existem vulnerabilidades aplicáveis.
5. Buscar evidências que confirmem ou descartem a hipótese.

Cada etapa produz informações que ajudam a orientar a próxima.

## Autorização e escopo

Varreduras devem ser realizadas exclusivamente em ambientes próprios ou nos quais exista autorização explícita para os testes.

Antes de iniciar uma atividade, identifique:

- Qual host ou intervalo de rede está autorizado para o teste.
- Qual é o objetivo da investigação.
- Quais tipos de varredura são permitidos.
- Se existem restrições operacionais ou de impacto.

Não presuma que um endereço IP público está disponível para testes apenas por ser acessível.

## Referência

Documentação oficial: [Nmap Reference Guide](https://nmap.org/book/man.html).
