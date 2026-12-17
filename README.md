## Contexto

Este projeto foi desenvolvido originalmente como parte de um desafio prático do bootcamp de cibersegurança da [DIO](https://www.dio.me/).

A implementação e sua evolução são iniciativas independentes, voltadas ao aprendizado e à experimentação com o padrão Agent Skills.

# Nmap Port Scan

Uma Agent Skill para auxiliar estudantes iniciantes no aprendizado do Nmap, utilizando uma abordagem prática e orientada.

## Objetivo

Ajudar o estudante a compreender o processo de varredura de portas, desde a escolha do comando até a interpretação dos resultados.

A proposta não é apenas fornecer comandos, mas explicar o que está sendo executado e o que pode ser aprendido com os resultados.

## Como funciona

A skill segue um fluxo simples:

1. Apresenta um comando Nmap adequado à atividade.
2. Explica o funcionamento do comando e seus parâmetros.
3. Orienta a execução em um ambiente próprio ou autorizado.
4. Analisa o resultado apresentado pelo estudante.
5. Explica as informações identificadas de maneira acessível.

## Estrutura

```text
nmap/
├── SKILL.md
└── README.md
```

- `SKILL.md`: define as instruções e o comportamento da skill.
- `README.md`: apresenta sua finalidade e funcionamento.

## Utilização

A skill segue o padrão [Agent Skills](https://agentskills.io/).

Para instalá-la utilizando o `skillctl`:

```bash
skillctl install /path/to/skill/nmap-learning/
```

Após a instalação, pode ser utilizada em um harness compatível com Agent Skills, como o Hermes.

## Considerações

A skill foi desenvolvida com foco em estudantes iniciantes em cibersegurança. As atividades devem ser realizadas exclusivamente em ambientes próprios ou com autorização explícita.

Este projeto faz parte de um exercício prático de especialização de agentes utilizando Agent Skills.
