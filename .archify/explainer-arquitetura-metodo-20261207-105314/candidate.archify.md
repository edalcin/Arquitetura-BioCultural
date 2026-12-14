# Como a Arquitetura BioCultural é construída e muda {#arquitetura-biocultural}

A arquitetura é **federada**: cada comunidade ou iniciativa opera a sua unidade e decide o que publica. Ela evolui por um **ciclo de governança** em que a IA propõe e traduz, e as pessoas validam e decidem.[](source:metodo)

- Cada pergunta de desenho que depende de alguém vira uma questão pública (*Issue*), com número fixo e etiqueta de quem responde.[](source:ciclo)
- Nada que o Ponto-Focal lê muda antes de ele validar o resumo da reunião: primeiro validar, depois derivar.[](source:ciclo)
- Cada decisão vira um item de impacto `I-xx` e, por ato próprio, uma ADR, o glossário ou o modelo de dados.
- Todo pedido significativo à IA fica registrado, literal, e cada reunião gera um episódio de uso de IA.[](source:prompts)

@answer scope="Repositório Arquitetura-BioCultural · versão 4.0 · método até M-19 (28/10/2026)"
@meta locale=pt-BR
@source readme title="README do repositório" path=README.md
@source metodo title="Método de construção e evolução" path=docs/Governanca/Arquitetura/metodo-de-evolucao.md
@source ciclo title="Governança da arquitetura: o ciclo" path=docs/Governanca/Arquitetura/README.md
@source prompts title="Registro de prompts" path=docs/Pesquisa/IA/registro-de-prompts.md
@source adr021 title="ADR-021: escopo de implementação" path=docs/tecnico/architecture-decisions/ADR-021-escopo-de-implementacao.md

## O que é a arquitetura? {#o-que-e}

O conhecimento tradicional sobre plantas, animais e territórios está espalhado em artigos, museus e obras históricas. Cada tipo de fonte ganha uma ferramenta própria, e as unidades se ligam numa federação sem banco central.[](source:readme)

@architecture id=federacao title="Unidades da federação"
| role frontend | Fonte de conhecimento |
| role backend | Ferramenta da unidade |
| role database | Vocabulário comum |
| role cloud | Conexão federada |
| relatos | Registro com comunidades | frontend |
| artigos | Artigos científicos | frontend |
| acervos | Acervos e museus | frontend |
| naturalistas | Obras de naturalistas | frontend |
| bcrelatos | BioCultRelatos | backend |
| bcdb | BioCultDB | backend |
| bcacervos | BioCultAcervos | backend |
| bcnat | BioCultNaturalistas | backend |
| termos | BioCultTermos | database |
| pluri | Pluriverso | cloud |
| relatos > bcrelatos | |
| artigos > bcdb | | emphasis |
| acervos > bcacervos | |
| naturalistas > bcnat | |
| bcdb > termos | em produção | emphasis |
| bcrelatos > pluri | | dashed |
| bcdb > pluri | | dashed |
| bcacervos > pluri | | dashed |
| bcnat > pluri | | dashed |

@callout level=note title="Só uma parte está implementada"
Hoje só o BioCultDB, integrado ao BioCultTermos, está em produção. As demais unidades e o Pluriverso são propostas, sem stack definida.[](source:adr021)

## Quem decide o quê? {#camadas}

A governança tem três camadas. A fronteira não muda: a governança da arquitetura decide o **desenho** (que campo, que regra); o consentimento sobre um registro concreto é sempre da comunidade detentora.[](source:readme)

| Camada | Quem decide | Hoje |
| --- | --- | --- |
| Dados | A comunidade {good:Soberania} | Ainda sem comunidade com voz direta |
| Ferramentas | Quem mantém cada instalação | Um repositório por ferramenta |
| Arquitetura | Comitê Federado, ainda não constituído | Em operação nas reuniões de governança {good:Ativa} |

Hoje a camada de arquitetura reúne Eduardo Dalcin (gestão da arquitetura, conta `edalcin`) e Sofia Zank (Ponto-Focal do UseFlora, conta `sofiazank`). Um comentário vale pelo papel de quem o escreve: só fecha uma questão a resposta de quem tem o papel que ela pede.[](source:metodo)

## Como uma reunião muda a arquitetura? {#ciclo}

Cada reunião segue doze passos. A IA trabalha em cada um, mas para em dois portões humanos: a conferência de Eduardo e a revisão do Ponto-Focal.[](source:ciclo)

@workflow id=ciclo-reuniao title="Ciclo de uma reunião de governança"
| role external | Pessoas |
| role backend | Trabalho da IA |
| role security | Portão humano |
| role database | Registro vivo |
| lane registrar | Registrar |
| lane validar | Validar |
| lane derivar | Derivar |
| lane preparar | Preparar |
| reuniao | Reunião transcrita | external | registrar |
| resumo | Resumo pela IA | backend | registrar |
| conferencia | Conferência de Eduardo | security | registrar |
| pf | Revisão do Ponto-Focal | security | validar |
| validado | Resumo validado | database | validar |
| revisao | Revisão das Issues | backend | derivar |
| impactos | Impactos da reunião | backend | derivar |
| consolidado | Estado consolidado | database | derivar |
| milestone | Milestone: até 3 decisões | external | preparar |
| pauta | Pauta curta | backend | preparar |
| reuniao > resumo | |
| resumo > conferencia | |
| conferencia > pf | pull request |
| pf > validado | | security |
| validado > revisao | | emphasis |
| revisao > impactos | |
| impactos > consolidado | |
| revisao > milestone | Issues |
| milestone > pauta | |

@steps id=ciclo-passos
| s1 | Reunião transcrita | O Tactiq transcreve tudo, com anuência. A transcrição fica fora do repositório. | ciclo-reuniao | reuniao |
| s2 | Resumo pela IA | A IA escreve o resumo a partir da transcrição e da pauta congelada, com "Revisão: pendente". | ciclo-reuniao | resumo |
| s3 | Conferência de Eduardo | Eduardo confere cada decisão contra a transcrição. Leitura incerta vai para as notas de leitura. | ciclo-reuniao | conferencia |
| s4 | Revisão do Ponto-Focal | O Ponto-Focal corrige o resumo por pull request. Sem prazo fixo. | ciclo-reuniao | pf |
| s5 | Resumo validado | Só agora Issues e pauta podem mudar. Antes, só o rascunho técnico dos impactos pode nascer. | ciclo-reuniao | validado |
| s6 | Revisão das Issues | A IA revê todas as abertas e as fechadas desde a última reunião, uma a uma: fecha, cria, comenta, etiqueta. | ciclo-reuniao | revisao |
| s7 | Impactos da reunião | Cada decisão é classificada: fecha, contradiz, acrescenta, confirma ou abre. Aponta o documento de destino por seção. | ciclo-reuniao | impactos |
| s8 | Estado consolidado | Cada item `I-xx` ganha situação: aberto, em revisão, confirmado, aplicado ou fora do canal. ADR e glossário mudam por ato próprio. | ciclo-reuniao | consolidado |
| s9 | Milestone: até 3 decisões | Eduardo escolhe até três decisões, pelo que destrava mais, mais as decisões de abertura. | ciclo-reuniao | milestone |
| s10 | Pauta curta | A IA gera a pauta da milestone, com até 1.000 palavras e sem códigos. A pauta congela no dia da reunião. | ciclo-reuniao | pauta |

## O que a Revisão das Issues pergunta? {#revisao}

A revisão é obrigatória em toda geração de impactos e de pauta. Ela cobre todas as Issues abertas e todas as fechadas desde a última reunião, lendo os comentários.[](source:ciclo)

@list ordered=true
| A reunião, ou um comentário de quem tem o papel certo, respondeu? |
| O estado mudou: resposta parcial, notícia, pedido de troca na pauta? |
| As etiquetas de quem responde, situação e tipo de fonte estão certas? |
| A Issue fica, volta ou sai da milestone? |
| Algum bloqueio caiu? |
| O resumo abriu questões novas? |
| Uma questão fechada precisa reabrir? |
| Alguém de fora contribuiu? Cada contribuição recebe destino. |

A tabela da revisão fica no documento de impactos: `| Issue | Antes | Ação | Depois | Por quê |`. Ela é a cópia versionada do estado das Issues, que o git não guarda.

## Que instrumentos sustentam o método? {#instrumentos}

Cada coisa tem um lugar só. A questão é a pergunta a uma pessoa; o item de impacto é o que muda na arquitetura. Os dois ficam, ligados um ao outro.[](source:metodo)

| Instrumento | Para quê |
| --- | --- |
| ADR | Toda escolha de arquitetura, com alternativas e estado |
| Modelo C4 | Diagramas em quatro níveis: contexto, contêiner, componente, código |
| Glossário `CONTEXT.md` | Um termo por coisa em todos os repositórios |
| Contrato antes de código | Modelo de dados e contrato de coleta antes de implementar |
| Issue | Uma por pergunta aberta: o único lugar do estado dela |
| Impactos `I-xx` | O que cada reunião muda, item a item |
| Registro de prompts | Pedido significativo à IA, literal e em ordem |
| Episódios de uso de IA | Cada uso de IA com fonte conferível e a falha observada |
| `proximosPassos.md` | Onde o projeto está, para toda sessão nova |
| Ficha OKF | Gênero e resumo de cada documento, conferidos no CI |

## Como a IA participa sem decidir? {#ia}

A governança reúne pessoas de formações diferentes. A IA traduz nos dois sentidos: da fala da pessoa para a linguagem técnica, e da arquitetura de volta para palavras simples.[](source:metodo)

@facts
| A frase original fica junto | O documento técnico cita a fala, com link, onde o sentido importa |
| Na dúvida, pergunta | Fala com duas leituras não vira regra: volta como pergunta simples |
| A pessoa confere | O resumo é revisado por quem falou; erro vira episódio de uso de IA |
| A tradução não decide | O que a fala não disse fica como questão aberta |

@callout level=warning title="A IA propõe; uma pessoa decide"
Nenhuma questão de desenho é respondida por um agente. Nenhuma decisão de quem detém o conhecimento é delegada a ele.

## Como o próprio método evoluiu? {#historico}

O método tem um histórico próprio, separado do histórico da arquitetura. Cada mudança na forma de trabalhar vira uma entrada `M-xx`, com motivo e evidência.[](source:metodo)

@timeline id=historico-metodo title="Mudanças de método, M-02 a M-19"
| lane doc | Documentação |
| lane gov | Governança |
| lane ia | Uso de IA |
| m02 | 2025-01-05T12:00:00-03:00 | M-02 C4, ADR e Zenodo | doc | change |
| m03 | 2026-08-13T12:00:00-03:00 | M-03 Glossário único | doc | change |
| m04 | 2026-08-19T12:00:00-03:00 | M-04 Projeto de pesquisa | ia | action |
| m06 | 2026-09-16T12:00:00-03:00 | M-06 1ª reunião com Ponto-Focal | gov | action |
| m07 | 2026-09-19T12:00:00-03:00 | M-07 Ciclo vira método | gov | change |
| m08 | 2026-09-24T12:00:00-03:00 | M-08 Episódios de IA | ia | change |
| m09 | 2026-09-29T12:00:00-03:00 | M-09 Pauta didática | gov | alert |
| m10 | 2026-10-03T12:00:00-03:00 | M-10 Governança por Issues | gov | recovery |
| m11 | 2026-10-03T18:00:00-03:00 | M-11 Repositório por público | doc | change |
| m15 | 2026-10-04T12:00:00-03:00 | M-15 A IA traduz | ia | change |
| m16 | 2026-10-04T18:00:00-03:00 | M-16 Issues como canal aberto | gov | change |
| m19 | 2026-10-28T12:00:00-03:00 | M-19 Ficha OKF | doc | change |

A virada é M-10. Em duas reuniões a pauta cresceu de 1.117 para 3.212 palavras e guardava o estado de tudo. Com uma Issue por questão, a primeira pauta curta teve cerca de 930 palavras.[](source:metodo)

## Como participar? {#participar}

- [ ] Comente uma questão no painel, a Issue #6.
- [ ] Abra uma dúvida ou questão nova pelo modelo do GitHub.
- [ ] Corrija um resumo de reunião por pull request.
- [ ] Nunca escreva conhecimento de uma comunidade, nome de detentor ou local sensível: fale do desenho, não do valor.
