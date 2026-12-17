# Interpretando Resultados do Nmap

## Objetivo

Auxiliar estudantes iniciantes a interpretar os resultados apresentados pelo Nmap, compreendendo as informações identificadas e suas limitações.

## Estrutura básica da saída

Considere uma saída simplificada:

```text
PORT     STATE SERVICE VERSION
21/tcp   open  ftp     vsftpd 2.3.4
22/tcp   open  ssh     OpenSSH 4.7p1
80/tcp   open  http    Apache httpd 2.2.8
3306/tcp open  mysql   MySQL 5.0.51a
```

Cada coluna apresenta uma informação diferente:

| Campo | Significado |
|---|---|
| PORT | Número da porta e protocolo utilizado. |
| STATE | Estado identificado pelo Nmap. |
| SERVICE | Nome do serviço associado à porta. |
| VERSION | Informação sobre a versão identificada, quando disponível. |

Essas informações ajudam a construir uma visão inicial dos serviços acessíveis no host investigado.

## Interpretando os estados

O campo `STATE` indica como o Nmap classificou a porta durante a varredura.

Os estados mais comuns são:

- `open`: existe um serviço aceitando conexões.
- `closed`: a porta está acessível, mas não existe serviço escutando.
- `filtered`: mecanismos de filtragem impedem determinar o estado da porta.
- `open|filtered`: não foi possível distinguir entre uma porta aberta e uma filtrada.

A interpretação deve considerar o tipo de varredura utilizado e as respostas recebidas.

## Interpretando os serviços

O campo `SERVICE` apresenta o serviço associado à porta.

Por exemplo:

```text
22/tcp open ssh
```

Nesse caso, o Nmap identificou um serviço associado ao protocolo SSH na porta TCP 22.

Entretanto, a porta não determina obrigatoriamente qual serviço está sendo executado. Serviços podem utilizar portas diferentes das convencionais.

Quando necessário, a detecção de versões pode fornecer informações adicionais.

## Interpretando versões

Considere:

```text
80/tcp open http Apache httpd 2.4.49
```

O resultado indica que o Nmap identificou um serviço HTTP e associou sua resposta ao Apache HTTP Server, aparentemente na versão 2.4.49.

Essa informação pode direcionar uma investigação sobre vulnerabilidades conhecidas.

Entretanto, existem algumas limitações:

- A identificação da versão pode não ser precisa.
- Serviços podem ocultar ou modificar informações de identificação.
- Distribuições podem aplicar correções sem alterar a versão principal apresentada.
- A existência de uma vulnerabilidade conhecida não significa que ela seja aplicável à configuração encontrada.

Portanto, uma versão identificada deve ser tratada como evidência inicial, não como confirmação de vulnerabilidade.

## O que uma porta aberta não significa

Uma porta aberta indica que existe um serviço aceitando conexões a partir da perspectiva da varredura.

Isso não significa necessariamente que:

- O serviço esteja acessível pela internet.
- O serviço esteja vulnerável.
- O serviço permita acesso sem autenticação.
- O serviço ofereça permissões administrativas.
- O host esteja comprometido.

Cada uma dessas hipóteses exige investigação própria.

## Construindo hipóteses

Os resultados do Nmap podem ajudar a formular perguntas para as próximas etapas.

Exemplos:

| Evidência | Possível investigação |
|---|---|
| Porta 21/tcp aberta | Identificar o serviço FTP e avaliar sua configuração. |
| Porta 22/tcp aberta | Investigar a configuração e os mecanismos de autenticação SSH. |
| Porta 80/tcp aberta | Identificar a aplicação HTTP e suas tecnologias. |
| Porta 3306/tcp aberta | Investigar a exposição e as restrições de acesso ao MySQL. |
| Versão de serviço identificada | Verificar se existem vulnerabilidades conhecidas e aplicáveis. |

Essas são possibilidades de investigação, não conclusões sobre a segurança do host.

## Próximos passos

Depois de interpretar uma varredura, o estudante pode:

1. Identificar quais serviços merecem atenção.
2. Investigar informações adicionais sobre esses serviços.
3. Consultar a documentação oficial das tecnologias identificadas.
4. Pesquisar vulnerabilidades conhecidas, considerando versão, configuração e aplicabilidade.
5. Registrar as evidências e as dúvidas que ainda precisam ser esclarecidas.

O próximo passo deve ser escolhido de acordo com o objetivo da investigação.

## Referências

- [Nmap Reference Guide — Port Scanning Basics](https://nmap.org/book/man-port-scanning-basics.html)
- [Nmap Reference Guide — Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [Nmap Reference Guide — Port States](https://nmap.org/book/man-port-scanning-basics.html#port-scanning-basics-states)
