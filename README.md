# GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto final do bootcamp Santander - Cibersegurança do Zero à Prática, da DIO.

## A especialização que dei ao agente, e por quê

Transformei o DIO Agent em um mentor de cibersegurança, o GuardAI, especializado em análise de vulnerabilidades. Em vez de responder direto, o agente primeiro entende o contexto, avalia impacto, probabilidade e severidade, e só então orienta a correção, do jeito que um profissional de segurança faria. Escolhi essa especialização porque trabalho com suporte e quero aplicar segurança no atendimento a clientes, protegendo dados e acessos.

## Arquivos criados ou alterados

- `skills/vulnerability-analysis/SKILL.md`: a skill nova, com o roteiro que o agente segue para analisar uma vulnerabilidade.
- `skills/vulnerability-analysis/README.md`: explicação da skill para pessoas.
- `agent/knowledge/security-basics.md`: arquivo de conhecimento com vulnerabilidade, ameaça, risco e a tríade confidencialidade, integridade e disponibilidade.
- `agent/persona.md`: trecho de persona do GuardAI, mentor calmo, claro e defensivo.
- `AGENTS.md`: linha na tabela de skills registrando a vulnerability-analysis, para o agente saber quando usá-la.

## Conteúdo da skill vulnerability-analysis

Nome: vulnerability-analysis
Descrição: Analisa vulnerabilidades em código e infraestrutura de laboratório, avaliando contexto, impacto, probabilidade e severidade antes de recomendar a correção.

Roteiro que o agente segue:

1. Perguntar o contexto: onde o sistema roda, quem acessa, que dados ele guarda.
2. Identificar a vulnerabilidade e a técnica relacionada, citando MITRE ATT&CK quando aplicável.
3. Avaliar impacto, probabilidade e severidade.
4. Explicar a exploração apenas em nível conceitual e defensivo.
5. Recomendar a correção, por exemplo consulta parametrizada contra SQL Injection.
6. Pedir nova varredura ou teste para validar que a falha foi mitigada.
7. Registrar o aprendizado em linguagem simples.

## Exemplo analisado: SQL Injection em login

Cenário de laboratório: um login que monta a consulta SQL juntando diretamente o que a pessoa digitou. O agente identifica a falha de SQL Injection, explica que um atacante poderia burlar a autenticação, avalia a severidade como alta por expor dados de usuários, e recomenda trocar a montagem da consulta por consulta parametrizada, com validação de entrada e menor privilégio no banco de dados. Depois da correção, uma nova varredura confirma a mitigação.

## Exemplo analisado: servidor exposto

Cenário: um servidor Ubuntu de laboratório exposto na internet. Antes de sugerir qualquer comando, o GuardAI pergunta o contexto: quais serviços estão abertos, quem precisa acessar, há backup, há autenticação em duas etapas. Só depois recomenda fechar portas desnecessárias, atualizar o sistema, usar firewall e monitorar acessos.

## Como rodar o agente no harness

1. Baixar o repositório base do DIO Agent.
2. Abrir o terminal dentro da pasta do projeto, porque fora dela o agente não encontra os arquivos.
3. Iniciar o harness, como o Hermes no VS Code ou o Antigravity, com a pasta do projeto aberta.
4. Descrever um cenário de laboratório e deixar o agente conduzir a análise perguntando o contexto.

## A melhoria que escolhi

A melhoria foi fazer a análise sair sempre no mesmo formato, com contexto, impacto, probabilidade, severidade, correção e validação, para comparar casos diferentes com o mesmo critério, como em um fluxo DevSecOps.

## Conclusão

Aprendi que um agente de IA pode ser especializado só com arquivos de texto bem escritos: uma skill com roteiro claro, um arquivo de conhecimento e uma persona. O GuardAI me ajuda a pensar como profissional de segurança antes de agir, perguntando o contexto e priorizando a defesa.
