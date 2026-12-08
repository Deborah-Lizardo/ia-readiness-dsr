# Prontidão IA · Pesquisa, artigo e apresentação

🥈 **2º lugar na Galeria de Projetos 2026/2 · Ciência da Computação · PUCPR**
(resultado final; a premiação será no início do semestre letivo de 2027)

Este repositório reúne a parte de **pesquisa e comunicação** do projeto Prontidão IA, desenvolvido na disciplina de Pesquisa Aplicada (Prof. Antônio David Viniski).

> **Código do sistema:** o código é do repositório do Léo, que desenvolveu a implementação:
> https://github.com/LeoLGuedes/AI_Readiness

## O projeto

O Prontidão IA é um sistema web que acompanha, em ciclos semanais, a prontidão de equipes para usar IA generativa. Ele combina check-ins de confiança e receio de substituição com atividades de letramento em IA, calcula quatro indicadores por time (técnico, confiança, resistência e engajamento) e gera alertas e recomendações à gestão. A gestão só vê dados agregados de times com pelo menos 5 respostas.

## Metodologia: Design Science Research

O projeto seguiu a **Design Science Research (DSR)**, a metodologia central da disciplina. Na DSR, a pesquisa parte de um problema real e responde a ele criando um **artefato** (aqui, o sistema Prontidão IA), que depois é demonstrado e avaliado com rigor. Usamos as etapas da DSRM (Peffers et al., 2007):

1. **Identificação do problema:** levantamento bibliográfico sobre pessoas, cultura e prontidão para IA, que mostrou que a prontidão costuma ser medida uma única vez.
2. **Objetivos da solução:** acompanhar a prontidão das equipes em ciclos semanais, combinando o que as pessoas sabem fazer com o que sentem, sem expor ninguém individualmente.
3. **Projeto e desenvolvimento:** requisitos, BPMN, casos de uso e implementação do sistema web.
4. **Demonstração:** cenário simulado de uma seguradora fictícia, com três times acompanhados por seis ciclos (caso de uso UC01).
5. **Avaliação:** 120 testes automatizados, medição de desempenho do login e uso interno pelo grupo.
6. **Comunicação:** artigo científico, apresentação final e vídeo da Galeria de Projetos.

## O que tem aqui

| Pasta | Conteúdo |
|---|---|
| `article/` | Artigo final em PDF e o código LaTeX (template Elsevier CAS), com referências e figuras |
| `diagrams/` | BPMN e diagrama de casos de uso refinados por Deborah (PNG e SVG), mais as versões originais em `diagrams/original/` |
| `presentation/` | Slides da apresentação na Galeria de Projetos (PDF) |

Para compilar o artigo: `pdflatex artigo`, `bibtex artigo`, depois `pdflatex artigo` duas vezes.

## Diagramas refinados

Os diagramas originais fazem parte da entrega final da disciplina e continuam no artigo, sem alteração. Depois da entrega, **Deborah Santos Lizardo refinou o BPMN e o diagrama de casos de uso** para seguir melhor as notações BPMN 2.0 e UML:

- **BPMN:** modela o caso de uso UC01 (detectar e tratar a queda de prontidão de um time), com raias por papel, tarefas de pessoa e de sistema diferenciadas, fechamento do ciclo pelo gestor (só com mais de 4 atividades feitas), decisões (alguma regra disparou? aceitar, ajustar ou adiar a recomendação), nota de privacidade e o banco de dados como depósito de dados.
- **Casos de uso:** o sistema deixa de ser ator, as associações não têm seta, há generalização entre perfis (Usuário, Colaborador, Líder do time, Gestor dos times), o Visitante faz o próprio cadastro, o líder cadastra colaboradores do próprio departamento, o gestor cadastra nos três e define departamento e papel, e entra a hierarquia da versão final.

### BPMN (UC01)

![BPMN do caso de uso UC01](diagrams/bpmn_process.png)

### Casos de uso

![Diagrama de casos de uso](diagrams/use_case_diagram.png)

## Links

- Vídeo de demonstração do sistema: https://youtu.be/yRCxRRN1wSk
- Galeria de Projetos: https://galeria.ep.pucpr.br/projetos/ (para encontrar o projeto, selecione **6º período** e a disciplina **Pesquisa Aplicada**)
- Código do sistema: https://github.com/LeoLGuedes/AI_Readiness
- Quadro de gestão do projeto (Trello): https://trello.com/b/FpwRsAhN/pesquisa-aplicada

## Equipe

Ana Julia Caetano Bento · Cecília Lucchesi Mardegan · Deborah Santos Lizardo · João Cesar de Padua Timoteo · Leonardo Lino Guedes

## Minha participação (Deborah)

- **Levantamento bibliográfico:** feito pelo grupo, com cada integrante analisando artigos individualmente.
- **Gestão do projeto e produto:** atuei como gerente de projeto e Product Owner do grupo. Depois da escolha do tema, guiei o grupo nos cronogramas e nas entregas, montei e mantive o quadro do Trello da disciplina, ajudei a definir as regras de negócio do sistema e acompanhei o que ainda faltava implementar.
- **Modelagem:** elaborei o diagrama de casos de uso e participei do BPMN, feito em grupo, revisando e corrigindo a modelagem.
- **Artigo:** escrevi as quatro seções iniciais e revisei o artigo completo.
- **Revisão das entregas:** revisei todos os documentos e templates entregues e os testes automatizados.
- **Pós-entrega:** refinei o BPMN e o diagrama de casos de uso deste repositório.
