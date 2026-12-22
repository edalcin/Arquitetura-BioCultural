---
type: Histórico de versões
description: "Histórico de todas as versões da arquitetura BioCultural, da 1.0.0 à atual, com o que foi adicionado, alterado e pendente em cada uma."
---

# Histórico de Versões - Arquitetura do Sistema de Conhecimento Tradicional

Todas as mudanças significativas nesta proposta de arquitetura serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/), e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

---

## [4.4.1] - 2026-12-22

**Domesticação e manejo, lista de povos indígenas e numeração das ADRs.** Prompts P-0044 a P-0047.

### Adicionado

- I-19 atualizado com a posição da gestão; segue aberto. O resumo da reunião de 26/10/2026 (Carolina Levis, Nivaldo Peroni e Eduardo Dalcin) está em revisão pelos participantes e só entra depois de aprovado.
- *Issues* [#58](https://github.com/edalcin/Arquitetura-BioCultural/issues/58) (lista de referência de povos indígenas) e [#59](https://github.com/edalcin/Arquitetura-BioCultural/issues/59) (evidências de manejo e domesticação).

### Corrigido

- Número repetido: a ADR da identificação do detentor, ainda não escrita, passa de 018 a **022**. A ADR-018 continua sendo a Custódia Local, já publicada e citada em outros repositórios. Documentos datados não mudam; a nota está em `impactos-na-arquitetura.md` §3.

---

## [4.4.0] - 2026-12-22

**Compromissos de adesão à federação.** Respostas dadas nas *Issues* #13, #14 e #15 levadas aos documentos. Prompts P-0042 e P-0043.

### Adicionado

- `propostaGovernanca.md` §7.4: os onze compromissos propostos por Sofia Zank em 22/12 ([#14](https://github.com/edalcin/Arquitetura-BioCultural/issues/14#issuecomment-7962198265)), com o que a arquitetura já prevê e o que falta em cada um; lacuna 15 em §8.1 (ratificação e verificação).
- Verbete **Compromissos de Adesão** no `CONTEXT.md` e no glossário de `ComecePorAqui/`; parágrafo no guia de comunidades e dados.

### Alterado

- Notas datadas na ADR-004 (D3) e na ADR-006 (E1): a declaração de quem pede entrada tem os compromissos como referência. As decisões não mudam.
- `impactos-na-arquitetura.md`: I-20 confirmado, com parte aberta; I-14 e I-15 reforçados; I-16 (lista da FUNAI recebida, de 1998) e I-19 (reunião com Nivaldo e Carol) atualizados.
- `proximosPassos.md` e informes da próxima pauta: estado das três questões.

### Pendente

- Alcance do consentimento de entrada quando a fonte é um artigo publicado (compromisso 6): duas leituras, pergunta ao Ponto-Focal na *Issue* [#57](https://github.com/edalcin/Arquitetura-BioCultural/issues/57).

---

## [4.3.1] - 2026-12-14

**Respostas do Ponto-Focal nas *Issues*.** Prompts P-0038 e P-0039.

### Adicionado

- Item de impacto [I-20](impactos-na-arquitetura.md#i-20--compromissos-de-adesão-à-federação-3ª-oficina-do-useflora): os cinco princípios da 3ª oficina participativa do UseFlora (16/11), trazidos por Sofia Zank na *Issue* #14 em 01/12. Pergunta de volta na #14: os princípios já são as regras mínimas de entrada?

### Alterado

- Licença: concordância de Sofia Zank com a CC BY 4.0 (06/11, *Issue* #35) registrada no `README.md`, em `proximosPassos.md` (não bloqueia mais o release) e em `propostaGovernanca.md` (§1, §6.4 e lacuna 4 de §8.1, agora resolvida neste repositório).
- `proximosPassos.md` ⑭ e pauta da próxima reunião: estado da #14.

---

## [4.3.0] - 2026-11-01

**Escopo de implementação (Aceito).** Nova [ADR-021](architecture-decisions/ADR-021-escopo-de-implementacao.md): BioCultDB integrado ao BioCultTermos é o único caso implementado; BioCultRelatos, BioCultAcervos, BioCultNaturalistas e Pluriverso são propostas, sem implementação e sem stack.

### Alterado

- Notas datadas nas ADRs 005, 007, 008, 009, 012, 013 e 018 restringindo o escopo.
- Estados nos README, `ComecePorAqui/`, `Governanca/Ferramentas/`, `CONTEXT.md`, `proximosPassos.md`, C4 e `gestaoBioCultTermos/`; `bin/termos-status.ps1` reporta só o BioCultDB.

---

## [4.2.1] - 2026-10-28

**OKF v0.2 em vigor.** Todos os `.md` (menos `CLAUDE.md`) têm a ficha, e o CI valida a cada *push* ao `main` e a cada PR ([ADR-020](architecture-decisions/ADR-020-adocao-do-okf.md), O7). Prompt P-0034. *Issue* #56.

### Adicionado

- `docs/tecnico/okf-base.yaml` — manifesto do `okflint`: 19 valores de `type`, `type` e `description` obrigatórios, `status` em `draft | stable | deprecated`, campo desconhecido = erro, link quebrado = aviso
- `.github/workflows/okf.yml` — `okflint==0.5.1 validate` em todo *push* ao `main` e todo PR

### Modificado

- Ficha OKF em 93 arquivos `.md`; `status: draft` nas ADRs propostas, em `contrato-harvest.md` e em `modelo-de-dados-unificado.md`; `status: deprecated` na ADR-001
- `ComecePorAqui/README.md` — a tabela no topo é a ficha do documento
- `ComecePorAqui/guia-github.md` — não mexer nas linhas entre os dois `---`; "memória de reunião" → "resumo de reunião"

---

## [4.2.0] - 2026-10-28

**Open Knowledge Format (OKF) v0.2 (Aceito).** Nova [ADR-020](architecture-decisions/ADR-020-adocao-do-okf.md): o repositório inteiro é um bundle OKF v0.2; todo `.md` (menos `CLAUDE.md`) começa com uma ficha YAML (`type` de lista fechada, `description`; `status` nas ADRs e onde não for `stable`). Mudança de método M-19. Decisões em conversa com a gestão (prompts P-0027 a P-0033). Mapa: *Issue* #47.

### Adicionado

- **ADR-020** (*Aceito*) — O1 a O8: bundle = repositório inteiro; nenhum `index.md` nem `log.md`, `README.md` e `CHANGELOG.md` com ficha; ficha mínima; `type` = gênero do documento, lista só no manifesto `docs/tecnico/okf-base.yaml`; `status` das ADRs (Proposto → `draft`, Aceito/Implementado → `stable`, Depreciado/Substituído/Rejeitado → `deprecated`); `generated` e `verified` não usados; `okflint` 0.5.1 no CI; regra para agentes
- `docs/tecnico/agents/okf.md` — regra de escrita da ficha para agentes de IA

### Modificado

- `CLAUDE.md` — seção "Ficha OKF em todo `.md`"; o arquivo de prompts do dia nasce com a ficha
- `docs/Pesquisa/IA/registro-de-prompts.md` — "Como registrar" mostra a ficha do arquivo do dia
- `docs/Governanca/Arquitetura/metodo-de-evolucao.md` §5 — M-19

### Pendente

- Manifesto `docs/tecnico/okf-base.yaml`, ficha nos arquivos existentes, *workflow* do CI e avisos nos guias: *Issue* #56

---

## [4.1.0] - 2026-10-27

**Custódia Local e Envio (Proposto).** Nova [ADR-018](architecture-decisions/ADR-018-custodia-local-e-envio.md): BioCultRelatos vira app Windows em pen-drive (sem app de celular por ora) e BioCultNaturalistas vira app desktop; os dois guardam o dado no aparelho e fazem **Envio** de só `public` ao pluriverso. BioCultDB e BioCultAcervos continuam web, com Harvest. Decisões em conversa com a gestão (prompts P-0023 a P-0026); pesquisa em `docs/tecnico/pesquisa/envio-apps-offline.md`. Mapa: *Issue* #36.

### Adicionado

- **ADR-018** (*Proposto*) — L1 a L13: forma de cada ferramenta, Custódia Local e Envio, Unidade Federada = uma instalação (`member_id` separado da credencial do aparelho), só `public` com tombstone uniforme e "retirar tudo", cifra por senha da comunidade, Pacote de Vocabulário, inscrição de apps, Envio idempotente por `(id, rev)` com recibo por item, mídia só como referência, Kotlin + Compose Desktop, quem está usando o pen-drive, critérios de aceitação técnicos, pergunta à comunidade
- `docs/tecnico/pesquisa/envio-apps-offline.md` — como CoMapeo, ODK/Kobo, GBIF IPT e Mukurtu enviam dados a um agregador

### Pendente

- Notas "em revisão" em ADR-004, 005, 006, 007, 009 e 016; emendas ao contrato de Harvest (§3, §4.2, §6); glossário e C4

---

## [4.0.0] - 2026-10-03

**Versão 4.0 da arquitetura:** a governança da arquitetura em operação (v3.12) e o repositório reorganizado por público. Nenhuma ADR, o UDM ou o contrato de harvest muda. Mudança de método M-11 em `docs/Governanca/Arquitetura/metodo-de-evolucao.md` §5. Decisões tomadas em sessão de perguntas com Eduardo (prompts P-0003 a P-0006 em `docs/Pesquisa/IA/registro-de-prompts.md`).

### Alterado

- **Estrutura de pastas.** Raiz só com `README.md`, `LICENSE` e `CLAUDE.md`. Para humanos: `ComecePorAqui/` (resumo executivo, glossário, guias por perfil, como usar o GitHub), `docs/Governanca/` (proposta, uma pasta por camada — `Dados/`, `Ferramentas/`, `Arquitetura/` — reuniões em `docs/Governanca/Arquitetura/Reunioes/`, pauta das comunidades, C.A.R.E. na prática) e `docs/Pesquisa/` (projeto de pesquisa inteiro, resumo executivo completo, referências, conhecimento, iniciativas, apresentações, `IA/`). Técnico: `docs/tecnico/`, com os caminhos estáveis (ADRs, C4, UDM, contrato, rótulos), mais `CONTEXT.md`, `CHANGELOG.md`, `impactos-na-arquitetura.md` e `bin/` vindos de outras pastas
- **`README.md`** reescrito como porta de entrada: o que é, o que mudou na 4.0, mapa das pastas, camadas, ferramentas, como participar, citação. A descrição técnica completa anterior passa a `docs/tecnico/README.md`, com índice técnico
- **Links** internos reescritos; textos das *Issues* #6 a #34 e um comentário da #5 atualizados; um link em BioCultDB, hermes e projeto-gef-mcti-entre-ciencias atualizados
- **Licença:** `LICENSE` passa de GPL-3.0 a **CC BY 4.0** (documentação, como prevê `docs/Governanca/Proposta/propostaGovernanca.md` §6.4); script `docs/tecnico/bin/termos-status.ps1` sob MIT (cabeçalho SPDX); PDFs de terceiros excluídos; dados de CTA nunca sob licença aberta. Concordância de Sofia Zank para as contribuições dela pedida na questão #35
- **`docs/` em três partes:** `docs/tecnico/` (toda a documentação técnica: ADRs, C4, diagramas, UDM, contrato de harvest, rótulos, `CONTEXT.md`, `CHANGELOG.md`, `proximosPassos.md`, impactos, `agents/`, `bin/`, imagens), `docs/Governanca/` e `docs/Pesquisa/`; `docs/README.md` passa a índice das três. Links atualizados neste repositório, nas *Issues* e em BioCultTermos, BioCultDB, BioCultRelatos, BioCultAcervos, BioCultNaturalistas, pluriverso, hermes e projeto-gef-mcti-entre-ciencias (BioCultPapers está arquivado e não foi alterado)
- **`docs/tecnico/proximosPassos.md` só olha para frente:** sem seções de sessão nem itens concluídos; próximas ações em ordem, pendências numeradas abertas, mapa de dependências, pendências das ferramentas. A verificação da lacuna de pesquisa (antiga §0.2) passou a `docs/Pesquisa/verificacao-da-lacuna.md`
- **Registro de prompts por dia:** `docs/Pesquisa/IA/registro-de-prompts.md` vira índice e regras; os prompts ficam em `docs/Pesquisa/IA/prompts/AAAA/AAAA-MM-DD.md`, agrupados por sessão, com numeração `P-NNNN` contínua

### Adicionado

- `ComecePorAqui/` — resumo executivo de uma página, `glossario.md` (linguagem simples, remete a `docs/tecnico/CONTEXT.md`), guias para governança da arquitetura, comunidades e dados, ferramentas, pesquisadores
- READMEs de `docs/Governanca/`, `docs/Governanca/Dados/`, `docs/Governanca/Ferramentas/`, `docs/Governanca/Proposta/`, `docs/Pesquisa/`

### Removido

- `docs/anthropicProposal.md` e `docs/v3.1-migration-progress.md`

---

## [3.12.0] - 2026-10-03

Mudança de **método**, não de modelo: nenhuma ADR, o UDM ou o contrato de harvest muda. Histórico das mudanças de método em `docs/Governanca/Arquitetura/metodo-de-evolucao.md` §5 (M-10).

### Adicionado

- **Governança da arquitetura por *Issues* (Cenário B de `docs/Governanca/Arquitetura/novaFaseArquitetura-analise.md`)** — cada questão aberta que depende de uma pessoa é uma *Issue* com número fixo, escrita para quem conhece o conhecimento tradicional e não é da área de sistemas, com a seção obrigatória "Para fechar esta questão". No GitHub: 11 etiquetas (quem responde: `para-ponto-focal`, `para-comunidades`, `para-gestao`; tipo: `decisao`, `informe`, `duvida`; situação: `aguarda-terceiros`; **tipo de fonte**: `fonte-primaria`, `fonte-secundaria`, `fonte-acervos`, `fonte-naturalistas`), mais `wayfinder:map`; *milestone* "Próxima reunião"; modelos `.github/ISSUE_TEMPLATE/questao.yml` e `duvida.yml`; painel fixado #6 (mapa das questões de desenho até o fechamento normativo, com sub-*issues* e bloqueios); questões #7 a #34
- **`docs/Governanca/Arquitetura/metodo-de-evolucao.md`** — porta de entrada do método: instrumentos, governança da arquitetura em operação, transparência no uso de IA e **histórico das mudanças de método** (M-01 a M-10)
- **`docs/Pesquisa/IA/registro-de-prompts.md`** — registro literal, em ordem cronológica, de todo prompt executado sobre a arquitetura (P-0001 e P-0002); regra para agentes em `CLAUDE.md`
- **`docs/Governanca/Arquitetura/Reunioes/2026-10-03-retrato-pauta-formato-antigo.md`** — a pauta antiga congelada sem uso, com a correspondência item a item para as *Issues*
- **`docs/tecnico/CONTEXT.md`** — verbetes **Reunião de Governança da Arquitetura**, **Questão** e **Tipo de Fonte**

### Modificado

- **`README.md`** — versão 3.12: seção "Novidade da v3.12 — A governança da arquitetura em operação", metodologia reescrita, estrutura e navegação da documentação, contribuição por *Issues*
- **`docs/Governanca/Arquitetura/Reunioes/proxima-pauta-reuniao-sofia.md`** — refeita no formato curto: até três decisões (conteúdo sagrado de artigo, sagrado e sigilo, composição da governança), informes em uma linha, perguntas às comunidades, sem códigos (cerca de 930 palavras, contra 3.212)
- **`docs/Governanca/Arquitetura/README.md`** — ciclo novo, com diagrama do registro da reunião aos documentos, regra "primeiro validar, depois derivar" e **Revisão das Issues** obrigatória em toda geração de impactos e de pauta
- **`docs/tecnico/impactos-na-arquitetura.md`** — índice e um bloco de campos fixos por item; *Situação* em vocabulário fechado; destino por seção, não por linha; *Questão aberta* ligada às *Issues*
- **`ComecePorAqui/guia-github.md`** e **`docs/tecnico/agents/issue-tracker.md`** — como participar pelas *Issues*; convenções de escrita, etiquetas, fechamento e mapa
- **`docs/Pesquisa/projetoPesquisa.md`** §7.2 (itens 7 a 9), §7.5, §8, §10, §11; **`docs/Pesquisa/IA/uso-de-ia.md`**; **`docs/Pesquisa/resumoExecutivo-completo.md`** §5 e §8; **`docs/tecnico/proximosPassos.md`** (§10-quinquies; pendências de pessoas → *Issues*); **`docs/Governanca/Arquitetura/novaFaseArquitetura-analise.md`** (estado: implementado)

---

## [3.11.4] - 2026-09-29

### Adicionado

- **`docs/Governanca/Arquitetura/Reunioes/2026-09-29-reuniao-sofia.md`** — resumo da terceira reunião com o Ponto-Focal (Sofia Zank; Viviane Kruel convidada): anuência para transcrição e IA; aviso de sagrado publicável; existe secreto não-sagrado; cada coletivo define o que é privado; em conflito entre coletivos, o privado prevalece; classificação muda nos dois sentidos; "não tenho certeza" como classificação válida; uma forma de nomeação por pessoa; raiz legal na Lei nº 13.123/2015, com listas de categorias não exaustivas
- **`docs/Governanca/Arquitetura/Reunioes/2026-09-29-impactos-reuniao-sofia.md`** — itens novos I-16 (raiz legal com três grupos), I-17 (conflito entre coletivos), I-18 (incerteza declarada), I-19 (evidência de domesticação e manejo); I-04 posto em revisão; I-05 fora do escopo do canal UseFlora
- **`docs/Governanca/Arquitetura/Reunioes/proxima-pauta-reuniao-sofia.md`** — pauta da quarta reunião, ainda sem data, no formato didático: cada decisão com o que está em jogo, o que a arquitetura faz hoje e opções com consequências
- **`docs/Governanca/Arquitetura/README.md`** — convenção dos três documentos por reunião (resumo, impactos, próxima pauta), regras de cada um e índice das reuniões
- **`docs/Pesquisa/IA/uso-de-ia.md`, episódio E-04**; **`ComecePorAqui/guia-github.md`** — dúvidas sobre a pauta por *Issue*

### Modificado

- **`docs/tecnico/impactos-na-arquitetura.md`** — deixa de ser log corrido e passa a **estado consolidado** (tabela de itens com origem e estado, buraco estrutural, plano de documentos, verificações). A análise de 16/09 e de 18/09 foi para `2026-09-16-impactos-reuniao-sofia.md` e `2026-09-18-impactos-reuniao-sofia.md`, sem mudança de conteúdo
- **`docs/Pesquisa/projetoPesquisa.md` §7.2, itens 7 e 8, e §11**; **`docs/tecnico/CONTEXT.md`** (Ponto-Focal); **`docs/Pesquisa/resumoExecutivo-completo.md`** §5 — o ciclo do Ponto-Focal passa a gerar três documentos por reunião, com estado consolidado único e pauta didática
- **`docs/tecnico/proximosPassos.md`** — §10-quater (sessão de 2026-09-29); §8, §11.1 e §11.2 atualizadas: ADR-018 liberada, ADR-019 bloqueada pela próxima pauta

---

## [3.11.3] - 2026-09-19

### Adicionado

- **`docs/Pesquisa/projetoPesquisa.md` §7.2, item 7 — o ciclo de reuniões com o Ponto-Focal passa a ser procedimento declarado de pesquisa**, e não consulta acessória: reunião → resumo versionado em `docs/Governanca/Arquitetura/Reunioes/` → confronto com os documentos de arquitetura no log `docs/tecnico/impactos-na-arquitetura.md`, que classifica cada decisão em *fecha*, *contradiz*, *acrescenta*, *confirma* ou *abre* e nomeia o documento de destino → alteração do destino por ato próprio. É por esse canal que o **uso real, o impacto e o benefício** da arquitetura em campo entram no desenho. A fronteira do papel permanece: o Ponto-Focal responde pelas pautas de desenho, nunca pelo consentimento da comunidade detentora sobre um registro concreto
- **Parágrafo de evidência na mesma §7.2** — das duas primeiras reuniões com o Ponto-Focal (16 e 18/09/2026) saíram quinze itens de impacto, **cinco contradizendo** texto normativo vigente (detentor sempre coletivo; coletivo como entidade e não *string*; nome real opcional na persistência; sagrado como dimensão e não nível de acesso; recusa individual suprimindo a pessoa e não o registro coletivo) e **dois abrindo** problema sem solução no texto. Nenhum deles nasceu da especificação: todos vêm de caso concreto de campo. Especificação sem esse canal produz modelo internamente coerente e falso no uso
- **`docs/tecnico/proximosPassos.md` §10-ter** — sessão de 2026-09-19, com o que mudou e onde, e o que a sessão explicitamente **não** faz: nenhuma ADR, o UDM e o contrato de harvest seguem intactos, e os quinze itens do log continuam com estado *Não aplicado*

### Alterado

- **`docs/Pesquisa/projetoPesquisa.md` §8** — a Fase B passa a chamar-se "Validação por estudos de caso **e ciclo do Ponto-Focal**", com o ciclo no escopo; **§10** ganha o Ponto-Focal por iniciativa parceira (Dra. Sofia Zank, UseFlora, formalizada em 17/09/2026), com a nota de que o papel é canal e não equipe de pesquisa; **§11** ganha a linha do log de impacto
- **`docs/tecnico/CONTEXT.md`, verbete `Ponto-Focal`** — acrescentado o ciclo e o log de impacto como método de projeto; a fronteira canal × titular fica intacta
- **`docs/Governanca/Proposta/propostaGovernanca.md` §2** — atualização de 2026-09-19 na nota de estado: a indicação do Ponto-Focal do UseFlora, registrada como "ainda não ocorrida", foi atendida em 17/09/2026; o único mecanismo de governança em operação real agora opera como ciclo, com log de impacto
- **`docs/Pesquisa/resumoExecutivo-completo.md` §5 e §7** — o ciclo do Ponto-Focal descrito na governança, e a pendência "a indicação ainda não ocorreu" corrigida
- **`docs/Governanca/pautaComunidades/pauta-comunidades.md`** — estado do ponto-focal do USEFLORA: designado, com duas reuniões realizadas
- **`docs/tecnico/proximosPassos.md`** — pendência **⑬** (indicação do ponto-focal do USEFLORA) marcada como **resolvida**; §8 ganha a linha do ciclo e do log; §11.2 passa a apontar a aplicação dos itens do log (ADR-018 e ADR-019) como próximo ato de arquitetura

### Notas

Nenhuma decisão de modelo de dados. A versão declara como **método** aquilo que já era prática: a arquitetura avança pelo confronto entre o texto normativo e o que o Ponto-Focal traz do mundo real. O que o ciclo produz continua sendo aplicado por ato próprio no documento de destino — o log aponta, não altera.

---

## [3.11.2] - 2026-09-17

### Adicionado

- **`docs/Pesquisa/iniciativas/guardianConnector.md`** — análise do **Guardian Connector** (Conservation Metrics, Inc. com Nia Tero e 12 organizações indígenas parceiras, entre elas **Instituto Iepé** e **UNIVAJA**): topologia real da plataforma (uma VM com CapRover, warehouse PostgreSQL privado, Windmill/GC Scripts Hub, GC Explorer, Superset, File Browser), integrações de coleta (CoMapeo, KoboToolbox, Timelapse, ODK, iNaturalist, GFW e outras), o que ela **não** resolve (não modela conhecimento, sem vocabulário controlado, sem federação, sem fonte secundária, CLPI como prática e não como estado do registro) e as divergências de stack, incluindo a dependência de SaaS externo (Auth0, Mapbox, Twilio) numa plataforma cuja tese é soberania de infraestrutura
- **Precedente implementado para a pendência ②** (`docs/tecnico/proximosPassos.md` §4) e para a **Q4 do ADR-015**: o Guardian Connector — *Integration Partner* certificada do Local Contexts — opera a opção recomendada aqui (identificador do rótulo em tabela companheira ao dataset, texto e ícone em cache sincronizado por API, nunca editados, exibição por junção). A diferença que resta é de granularidade: lá o rótulo vale para a tabela inteira, aqui precisa valer por registro. Registrada uma segunda consequência: no Guardian Connector a legitimidade do **Label** decorre de a própria comunidade operar a instalação, enquanto aqui a distinção Label × Notice é mecanismo de código (ADR-015 K1) — o desenho deles não se copia sem perder a distinção
- **Quinta entrada em `docs/Pesquisa/iniciativas/README.md`**, primeira iniciativa internacional do diretório, com nota de escopo na abertura e dois links novos (Guardian Connector, Local Contexts Hub) na lista de sistemas e plataformas
- **Referência ABNT** em `docs/Pesquisa/Referencias.md` §10 e citação na seção "Referências" do `ADR-015`

---

## [3.11.1] - 2026-09-16

### Adicionado

- **`docs/Governanca/Arquitetura/Reunioes/2026-09-16-reuniao-sofia.md`** — resumo revisado da reunião com Sofia Zank (Ponto-Focal do USEFLORA), reescrito a partir da transcrição integral, com seções **Decisões** (12) e **Insights** (15), e uma nota de leitura que mapeia os nomes corrompidos pela transcrição automática (CGen, APIB, Local Contexts, Pluriverso, BioCultDB)
- **Regra no `.gitignore` para `docs/reunioes/*.txt`** — transcrições brutas atribuem fala não revisada a terceiros nomeados e não vão para o remoto público; a versão versionada é o resumo em Markdown

### Alterado

- **`docs/reunioes/reuniao-useflora-2026-08-18.md` → `docs/Governanca/Arquitetura/Reunioes/2026-08-18-reuniao-useflora.md`** — padrão data-primeiro para memórias de reunião
- **Todas as referências de caminho atualizadas** após a movimentação de `governanca/` para `docs/Governanca/Proposta/` e a renomeação acima: `README.md`, `docs/Pesquisa/resumoExecutivo-completo.md`, `docs/tecnico/CONTEXT.md`-adjacentes, ADR-004, ADR-011, ADR-014, ADR-015, ADR-016, ADR-017, `docs/tecnico/contrato-harvest.md`, `docs/tecnico/modelo-de-dados-unificado.md`, `docs/Pesquisa/projetoPesquisa.md`, `docs/tecnico/proximosPassos.md`, `docs/Pesquisa/conhecimento/caracterizacao-do-conhecimento-tradicional.md`, `docs/pautaComunidades/*` e os dois documentos de `docs/Governanca/Proposta/`. A árvore de documentação do `README.md` foi corrigida (`governanca/` aparecia na raiz). As entradas anteriores deste changelog ficam com os caminhos da época, como registro histórico

---

## [3.11.0] - 2026-09-03

### Adicionado

- **`docs/Pesquisa/resumoExecutivo-completo.md`** na raiz — introdução objetiva, didática e sintética à proposta: o problema, a arquitetura federada com diagrama Mermaid da topologia, os dois eixos (fonte e regime enunciativo), o estado real de cada componente, a governança com a nota honesta de que o Comitê Federado não existe, o que a plataforma nunca fará, e o que ainda não está resolvido. É a porta de entrada para quem chega ao projeto sem leitura prévia
- **Verbete `Ponto-Focal` no glossário da federação** (`docs/tecnico/CONTEXT.md`, seção "Federação") — a pessoa que uma **iniciativa parceira designa** para a interlocução com a arquitetura. É **canal, nunca titular**: a resposta de um Ponto-Focal é a posição da iniciativa que o designou, e nunca substitui o consentimento da comunidade detentora sobre um registro concreto, que é coletivo (Lei nº 13.123/2015, art. 10, §1º) e se dá registro a registro. Quem indica é a iniciativa, nunca a arquitetura. `_Avoid_: Representante, Interlocutor, Mediador, Contato` — `representante` já significa, no repositório, quem senta no Comitê Federado por um membro
- **Nota de estado na `governanca/propostaGovernanca.md` §2** — as três camadas de governança são **proposta em consulta**, não estrutura existente; o **Comitê Federado não está constituído** (o bloqueador E4 de §6.1 é uma das razões); hoje o pesquisador proponente acumula as três camadas. O único mecanismo em operação real é o Ponto-Focal por iniciativa parceira, e ele **nasceu de baixo**, pela necessidade prática de resolver pendências, antes e independentemente da estrutura formal proposta
- **`propostaGovernanca.md` §5.12, item 9** — compromisso negativo novo: nunca fazer trafegar por provedor externo de IA conteúdo de registro cujo nível efetivo de acesso seja diferente de `public`. Alcança extração de metadados, sumarização, *embeddings* e busca conversacional, e vale para o conteúdo e para o prompt que o carrega. Torna verificável o item 3, que proíbe o treinamento mas não o **envio** — que é o que de fato acontece a cada chamada
- **`docs/Governanca/Arquitetura/Reunioes/`** — pasta nova para memórias de reunião com iniciativas parceiras, e a primeira delas: **`reuniao-useflora-2026-08-18.md`**, versão publicável (sem atribuição nominal de falas, nomes apenas nos encaminhamentos com responsável, termos técnicos da transcrição automática corrigidos, nota de que é sumário e não ata aprovada)
- **Pauta 7 — o detentor apagado pela publicação**, com roteiro completo, em `docs/conhecimento/pauta-comunidades.md`: em fonte secundária, o detentor foi frequentemente registrado pelo autor como "informante, 62 anos" e é inalcançável. Classificar como Evidência do autor resolve *quem manda no registro*; não resolve que o conhecimento tem dono e o dono foi apagado. É a única pauta que o USEFLORA pode responder de imediato, e bloqueia dado já em produção no BioCultDB
- **Roteiro das pautas 5 (gravações e oficinas coletivas) e 6 (o sagrado)**, que estavam nomeadas sem roteiro desde a v3.9.0 e a v3.10.0
- **Nota de retificação no `ADR-011`** — a afirmação de que "não há demanda reportada por uso offline até o momento" deixou de ser verdadeira: a demanda foi levantada em 18/08/2026 (sincronização assíncrona por laptop ou pen-drive para comunidades com baixa conectividade). A nota **não** decide o mecanismo: o `ADR-005` fixou um SQLite com WAL por unidade, que é *single-writer*, e não há alternativas comparáveis ainda. Registra-se também que os diagramas C4 já traziam "offline-first para coleta" — a contradição era interna ao repositório
- **§10-bis do `docs/tecnico/proximosPassos.md`** — a sessão de 2026-09-03, com seis pendências novas vindas da reunião: ⑬ indicação do ponto-focal do USEFLORA (em atraso), ⑭ princípios mínimos da federação, ⑮ proposta de governança operacional a receber, ⑯ sincronização assíncrona, ⑰ política de IA × dado sensível, ⑱ capacitação como repartição não monetária
- **§15 da caracterização** — o arquivo `conhecimentoPanara.mp4` (61,9 MB, não rastreado) passa a ser documentado: o que é, povo indicado no nome, detentor e consentimento `[não verificado]`, e o registro de que o destino correto é armazenamento soberano fora da árvore de qualquer repositório (pendência ⑩)

### Modificado

- **`conhecimento/` migrado para `docs/Pesquisa/conhecimento/`.** Referências atualizadas em `README.md` (árvore da documentação e navegação), `docs/Pesquisa/projetoPesquisa.md` §11, `ADR-015` (Referências) e `docs/tecnico/proximosPassos.md`. As entradas da v3.7.0 deste changelog preservam os caminhos antigos por serem registro histórico
- **`sessao-2026-08-13-decisoes-e-pendencias.md` renomeado para `docs/conhecimento/pauta-comunidades.md`** e reescrito: deixa de ser registro de sessão — cujas camadas já estavam duplicadas em `docs/tecnico/proximosPassos.md` §1, §2, §3, §10.1 e §11.2 — e passa a ser **o documento objetivo do Ponto-Focal**. A antiga §5 sobreviveu reorganizada em **duas seções estruturais**: *Pautas de desenho*, decidíveis com um corpo de representação mista e cada uma com estado em duas colunas (consideração do parceiro / validação com a comunidade afetada), e *Pautas de consentimento*, que só a comunidade detentora responde, registro a registro. A fronteira é estrutural, não uma nota de rodapé: fica visualmente impossível levar uma pauta de consentimento a uma reunião de comitê
- **Seção de iniciativas parceiras** no mesmo documento, com o estado do USEFLORA: ponto-focal **solicitado em 18/08/2026, prazo sugerido de duas semanas, em atraso**; quais pautas se aplicam a ele e quais não (as pautas 3, 4 e 5 nascem de gravação de campo e não são a pauta de quem trabalha com artigos já publicados); e o registro de que ele serve, informalmente, como interlocução **por procuração** para pendências do BioCultRelatos e do Pluriverso. Nas pautas de consentimento, o campo "com quem" fica **explicitamente vazio** para essas duas unidades — mostrar o vazio é o ponto
- **`docs/tecnico/proximosPassos.md`** consolidado como **o único documento de pendências**: §5 passa a apontar para a pauta e lista sete pautas; §6 acrescenta a auditoria de prompts do BioCultDB; §8 remapeia os caminhos; §11.2 recebe as próximas ações
- **`BioCultDB/docs/proximosPassos.md`** (outro repositório) — pendência nova de auditoria dos prompts de extração por IA contra vazamento de dado sensível, explicitamente distinta da pendência de acurácia já registrada lá

### Contexto da Versão

Nenhuma decisão de modelo de dados. A versão faz duas coisas: consolida os documentos de pendência em um só, e dá registro ao mecanismo pelo qual a arquitetura de fato evolui — a interlocução com iniciativas parceiras. Não houve ADR nova: o papel do Ponto-Focal não resultou de alternativa descartada, é a prática que emergiu quando ficou claro que há pendências que a arquitetura não pode resolver sozinha. Registrar isso é, ele mesmo, resultado de pesquisa (`docs/Pesquisa/projetoPesquisa.md` §7.2, procedimento 6).

## [3.10.2] - 2026-08-16

### Adicionado

- **Apresentação `Arquitetura BioCultural v3.pptx`** (28 slides), evolução narrativa da v2 sem alteração de conteúdo técnico:
  - **Novo slide 2 — a analogia da casa**: "Uma casa se constrói para quem vai morar nela". A analogia (plano da casa = arquitetura; moradores = comunidades; chave = soberania; cômodos = camadas de acesso; praça = Pluriverso; alicerces = CARE; regras da casa = governança) vira o fio condutor de toda a apresentação
  - **Agenda e slides de seção reescritos na imagem da casa**: "Por que esta casa precisa existir", "Os materiais", "A planta", "A obra", "As regras da casa"
  - **Reordenação da seção da federação**: o medo (biopirataria) antes da resposta (chave), a resposta antes do diagrama, o diagrama antes das camadas de acesso. Diagrama de repartição de benefícios movido para o bloco de governança, depois do ciclo de CLPI
  - **Notas do apresentador realinhadas**: na v2, as notas dos slides finais estavam deslocadas do conteúdo (a nota do slide 24 pertencia ao 27, a do 26 ao 24, a do 27 ao 25); todas reescritas por slide, com o conteúdo de apoio acadêmico e o contexto das cinco perguntas preservados nos slides certos
- **`docs/apresentacoes/roteiro.md`** — roteiro completo da apresentação: fala sugerida por slide, transições, tempos por bloco, tabela da analogia da casa, conteúdo "para acadêmicos" separado da fala principal e contexto de apoio das cinco perguntas do slide de escuta

## [3.10.1] - 2026-08-14

### Modificado

- **Apresentação `Arquitetura BioCultural v2` — paleta harmonizada com os diagramas.** Os diagramas embutidos já tinham fundo `#FAF6EF`; os slides eram brancos (`FFFFFF` do tema) ou cinza-frio (`F3F2F2`), e a moldura aparecia em volta de cada imagem. Agora:
  - **Fundo de todos os 27 slides**: `#FAF6EF`. Aplicado nos dois lugares que decidem a cor — `p:bg` explícito dos slides e `lt1` do tema do slide-mestre (`theme2.xml`), que é de onde vinham os slides sem fundo próprio
  - **Slides de seção** (3, 6, 9, 17, 19): o quase-preto frio `#262525` passa a `#26221D`, mesma luminosidade, matiz da família do fundo. O texto claro sobre eles vira o próprio creme
  - **Tinta do texto**: `#000000` passa a `#201F1D` — a cor que já dominava o restante do deck (205 ocorrências). Preto puro sobre creme é duro; contraste do novo par é 15,3:1, bem acima de WCAG AAA
  - **Quatro imagens-tira** (`image6`, `image8`, `image9`, `image11`), que traziam fundo `F3F2F2` embutido: neutros claros re-tingidos para a família do creme, preservando os glifos e os acentos de cor
- PDF exportado regenerado a partir do `.pptx`

### Contexto da Versão

Só estética, nenhuma decisão de arquitetura. Verificado por renderização, não por inspeção de XML: os 27 slides foram convertidos e a cor dominante de cada um conferida — 22 em `#FAF6EF`, 5 em `#26221D`, nenhum branco restante.

## [3.10.0] - 2026-08-14

### Adicionado

- **ADR-016 — Contrato de Harvest da Federação** (`docs/tecnico/architecture-decisions/ADR-016-contrato-de-harvest.md`), status *Proposto*. Extrai o ponto **K6** da ADR-015 para ADR própria, com quatro pontos: **H1** payload com nível efetivo e supressão declarada; **H2** redação na fronteira da API, com *redaction at rest* rejeitada; **H3** vocabulário fechado de `relationshipType`; **H4** condição de aceitação do endpoint. Motivo da extração: K6 supersede o ADR-004 D6, que está **Aceito**, a partir de texto *Proposto* que depende de validação com comunidades. O contrato de harvest é consequência técnica e não precisa dessa espera — passa a ter ciclo de aceitação próprio
- **Vocabulário de `relationshipType` fechado em três valores** (ADR-016 H3, `contrato-harvest.md` §6): `refers to` (o registro fala sobre recurso de outro membro), `same as` (mesmo objeto, duplicata entre acervos) e `derived from` (versão editada, transcrição, tradução). Ampliar é ato do Comitê Federado

### Corrigido

- **`same as` estava errado no vínculo entre Relato e item de acervo.** O Relato **não é** a exsicata do herbário; ele fala sobre ela. `same as` afirma identidade e colapsaria os dois no índice do Pluriverso, apagando exatamente a distinção que a ADR-015 existe para preservar. O caso normal passa a ser `refers to`
- **ADR-015, §"O que esta ADR não decide"**: Q1 (regime no glossário da federação) constava como aberta desde a v3.7.0, que já a respondeu. Fechada. A contagem passa de seis para **quatro questões abertas** (Q3 em diante), refletida no Status e na Data de Revisão

### Modificado

- **`docs/tecnico/contrato-harvest.md`**: passa a ser normativo em conjunto com a ADR-016; §4.1 marca a equivalência `sacred` ≡ `private` como **regra interina, conservadora**, com a pendência aberta em destaque; nova pendência ⑤ em §8
- **ADR-004 D6** e **ADR-015 K6/Relações**: notas repontadas para a ADR-016
- **Apresentação** (`docs/apresentacoes/Arquitetura BioCultural v2.pptx` e o PDF exportado): o slide de perguntas às lideranças passa de quatro para **cinco perguntas**, com a nova — "O que é sagrado — e o que acontece com ele" — em card de largura inteira; grade re-espaçada em três linhas
- **`conhecimento/proximosPassos.md`**: estado do repositório, pendências ③ e ⑤ fechadas, ④ movida para a pauta da reunião, e referência residual a projeto externo removida de §8

### Contexto da Versão

Sessão de triagem: separar o que se decide na mesa do que só se decide na roda.

Três pendências de arquitetura pura estavam paradas junto com as que dependem das comunidades, e não precisavam estar. Duas foram decididas (③ extração de K6, ⑤ vocabulário de vínculo). A terceira, ④ — se `sacred` equivale a `private` —, parecia técnica e não é: **o que é sagrado quem diz é a comunidade**, e a equivalência pode estar tecnicamente certa e semanticamente errada. Foi para a pauta da reunião com as lideranças, e virou a quinta pergunta da apresentação. Até a resposta vale a regra interina, que erra para o lado de não publicar.

A extração de K6 resolve um impasse de status que se arrastava desde a v3.8.0: um ADR *Aceito* sendo supersedido por um *Proposto*, sem prazo. Agora o contrato pode ser aceito sozinho, e a ADR-015 continua o ciclo dela, no tempo das comunidades.

## [3.9.1] - 2026-08-13

### Modificado

- **Reorganização de `docs/tecnico/`**: as 12 imagens soltas na raiz (`arquitetura-biocultural`, `integracao-federada`, `pluriverso-multi-instancia` em `.png`/`.svg`, mais `arquiteturaV1.4{,b}.png` e as quatro `IlustraBlog*.png`) e a pasta `etnoImagens/` movidas para `docs/tecnico/images/`, com `legacy/` (diagramas de versões anteriores) e `blog/` (ilustrações do artigo externo) como subpastas; `etnoImagens/` renomeada para `docs/tecnico/images/etno/`. Movidas com `git mv`, histórico preservado. Nenhum arquivo perdido; nenhuma pasta já organizada (`architecture-decisions/`, `c4-model/`, `gestaoBioCultTermos/`, `iniciativas/`, `agents/`, `diagrams/`, `apresentacoes/`) foi alterada
- Referências atualizadas em `README.md` (3 imagens embutidas + diagrama de estrutura da documentação) e `governanca/planoPropostaGovernanca.md` (3 citações do SVG-fonte)

### Contexto da Versão

Organização puramente estrutural, sem mudança de conteúdo técnico ou decisão de arquitetura.

## [3.9.0] - 2026-08-13

### Adicionado

- **ADR-015, ponto K8: Relato de prática** — a ADR-015 foi escrita a partir de um caso de fala (um homem descrevendo uma árvore) e generalizou desse caso. K8 corrige a generalização em três frentes, antes que ela vire esquema:
  - **K8.1 — o ato de enunciação inclui o ato de demonstração.** Alguém preparando um chá, trançando uma cesta com fibra de palmeira, escolhendo qual folha colher: **o conhecimento está no gesto, na sequência e no material**, e pode não haver uma palavra dita. Consequência que muda o modelo: em Relato de prática, **a mídia não é anexo do Relato — ela é o Relato**, e a descrição escrita é derivada dela, com a mesma cadeia PROV-O que K5 impõe à tradução
  - **K8.2 — língua obrigatória passa a língua declarada.** Deixar `language` vazio reintroduz o problema que K5 existe para resolver, porque campo nulo é lido como português. Registro sem fala recebe **`zxx`** (*No linguistic content*) e língua não identificada recebe **`und`** (*Undetermined*) — ambos ISO 639-3 *Active*, escopo *Special*, verificados na fonte primária. Fala em mais de uma língua vira lista, na ordem em que ocorrem
  - **K8.3 — enunciação coletiva.** Oficina, mutirão, roda de conversa: cada participante identificável é detentor com direito próprio sobre voz e imagem (LGPD art. 11; CARE A1; Lei 13.123). O nível efetivo da mídia é **o mais restritivo entre as pessoas gravadas** — a regra de K3 aplicada a um eixo novo, entre pessoas. Revogação por um participante retira a mídia da publicação, sem exigir justificativa; **editar a gravação para suprimir alguém não é decisão da plataforma**, é derivado novo e só existe se a comunidade pedir. Consentimento individual sobre voz e imagem e CLPI da comunidade são **dois consentimentos**, e nenhum substitui o outro
  - **K8.4** reafirma para vídeo o corolário de K5: nasce `restricted` no BioCultRelatos da comunidade, formato aberto sem DRM, e **o único original nunca reside em plataforma de terceiros** — vídeo é justamente onde o custo de armazenamento torna a cessão tentadora
- **Três cenários novos na condição de aceitação do harvest** (§7 de `docs/tecnico/contrato-harvest.md`, agora dez): gravação coletiva com **um** participante `restricted` não atravessa; revogação de um participante retira a mídia na coleta seguinte, sem gerar versão editada; registro de prática sem fala publica `language: zxx`, e falha se vier vazio ou inferido como `por`

### Modificado

- **`docs/tecnico/contrato-harvest.md`**: §4.1 ganha o **quarto eixo** do nível efetivo — entre as pessoas gravadas —, com a consequência explícita para quem implementa o filtro: não basta olhar o `accessLevel` do registro e do Relato, é preciso percorrer a lista de participantes; `holderPeople` passa a cobrir explicitamente o Relato de enunciação coletiva
- **Nota de retificação do ADR-003** estendida com K8: `media` em Relato de prática **é** o Relato; `language` aceita `zxx` e `und`; detentor coletivo com direito individual sobre voz e imagem; nova linha de acréscimo "acesso de mídia coletiva"
- **ADR-015**: cabeçalho da Decisão passa de K1–K7 para **K1–K8**, com notas de "Ampliado por K8" em K2 e K5, nos pontos exatos que pressupunham fala
- **`proximosPassos.md`**: quinta pauta para a conversa com a comunidade — gravações de prática e oficinas coletivas, incluindo o que fazer quando um participante muda de ideia depois
- **Apresentação** (`Arquitetura BioCultural.pptx`, fora deste repositório): o slide de perguntas às lideranças deixa de falar em "gravações de fala" e passa a tratar de prática filmada e oficinas coletivas

### Contexto da Versão

A v3.9.0 nasce de uma observação de campo, não de uma revisão de documento: **vídeo não é fala com imagem.** Uma pessoa fazendo um chá ou trançando uma cesta com determinada planta está registrando conhecimento inteiro, e uma gravação de oficina registra várias pessoas ao mesmo tempo, cada uma com direito próprio sobre a própria imagem.

As duas coisas quebravam premissas da ADR-015 escritas dias antes: K5 exigia "a língua em que foi proferido", e K2 tratava o detentor coletivo como um bloco que decide junto. A correção foi feita como ponto novo (K8) em vez de reescrita, para que a premissa antiga e sua correção fiquem visíveis lado a lado — o mesmo critério das notas de retificação da v3.6.0 e da v3.8.0.

A regra adotada para o caso difícil — um participante de gravação coletiva muda de ideia — é deliberadamente a mais conservadora: **a gravação inteira sai**. É pergunta aberta para as comunidades, registrada como quinta pauta em `proximosPassos.md` §5. A plataforma não decide isso; enquanto não houver decisão, obedece ao mais restritivo.

---

## [3.8.0] - 2026-08-13

### Adicionado

- **`docs/tecnico/contrato-harvest.md`** (status **Proposto**) — o contrato de payload do harvest especificado **campo a campo**, decorrente de K6 da ADR-015. Fixa a envoltória (inalterada), o registro (`id`, `regime`, `accessLevel`, `informationWithheld`, `dataGeneralizations`, `culturalLabels`, `holderPeople`, `relatedResources`, `updated_at`, `data`), a ordem de restritividade `public < restricted < community-only < private` para o cálculo do **nível efetivo** de K3, e a regra de que campo **ausente** e campo **retido** são coisas distintas — retido exige `informationWithheld` preenchido, e campo restringido nunca fica nulo (`propostaGovernanca.md:300`)
- **`relatedResources`** no payload — resolve o requisito que a ADR-015 registrou e deixou sem especificação: "este registro trata do mesmo objeto que aquele registro de outro membro". Subconjunto da tabela `resource-relationship` do DwC-DP com os nomes de campo do padrão preservados, verificados na fonte primária (`relationshipType`, `relatedResourceID`, `externalRelatedResourceID`, `externalRelatedResourceSource`, `relatedResourceType`, `relationshipAccordingTo`, `relationshipEstablishedDate`, `relationshipRemarks`). É a lição do Mukurtu (`propostaGovernanca.md:419`) implementada **na federação** — Relato na unidade da comunidade, ficha do museu na unidade do museu, os dois vinculados e nenhum gravado dentro do banco do outro
- **Condição de aceitação do endpoint de harvest** (§7 do contrato) — sete cenários que o teste automatizado obrigatório de K6 deve cobrir, inclusive os dois que costumam faltar: registro `public` de regime `conhecimento` **sem CLPI válido** deve estar ausente, e mudança de nível de `public` para `restricted` deve desaparecer da coleta seguinte, com `purge` no índice do Pluriverso (ADR-004 D4)

### Modificado

- **Nota de retificação** acrescentada à seção "1. Registro Principal (Record)" do **ADR-003**, apontando para a ADR-015 — três retificações (`type` constante ganha `regime` de K1; `media: []` deixa de ser "(futuro)" por K5; `metadata.language: "pt-BR"` migra para ISO 639-3 por K5) e quatro acréscimos (entidade `relato` de K2, `accessLevel` por nível de K3, `permissions.restrictions.reviewDate` de K3, padrão de acesso por regime de K7). Texto original preservado integralmente abaixo da nota, seguindo a convenção do ADR-001 e da v3.6.0. A nota **não promove nem reescreve** o ADR-003, que segue *Proposto*
- **Nota de retificação** acrescentada ao ponto **D6** do **ADR-004** e ao bloco "Contrato de Publicação", registrando a supersessão do payload por K6 e o que **permanece válido**: paginação obrigatória, `updated_since`, identificador estável `member_id` + `record_id` e a regra de que só o nível efetivo `public` atravessa o harvest. Fica **sinalizado no próprio texto** que o ADR-004 está *Aceito* e a ADR-015 está *Proposta* — a supersessão só tem efeito quando a ADR-015 for aceita; até lá a nota registra a decisão em discussão, não a aplica
- **Nota de retificação** acrescentada ao ponto **E3** do **ADR-006** — o probe de admissão conferia a presença de `visibility` na resposta do endpoint, campo que K6 remove. Um membro que implementasse o contrato vigente **falharia o probe**. A conferência passa a ser `member_id`, `id`, `regime` e `accessLevel`; o probe como **sinal, nunca gate**, e a mitigação anti-SSRF permanecem intactos
- **ADR-015**: corrigida a citação "entidade `enunciado`" em Relações, que contradizia K2 e a decisão de 2026-08-13 pelo termo **`Relato`**; K6 e as Referências passam a apontar para `docs/tecnico/contrato-harvest.md`
- **README** e **`docs/tecnico/CONTEXT.md`**: `docs/tecnico/contrato-harvest.md` acrescentado à Estrutura da Documentação, à Navegação da Documentação (item 9) e às Referências da linguagem da federação

### Contexto da Versão

A v3.8.0 executa os três passos que a v3.7.0 deixou prontos e sem dependência: leva a decisão da ADR-015 aos lugares normativos que ela toca (ADR-003, ADR-004 D6 e — descoberto no caminho — ADR-006 E3) e converte o esqueleto de K6 em contrato implementável.

Nada aqui decide o que a ADR-015 deixou aberto. As duas pendências que bloqueiam o esquema do Relato continuam abertas e agora estão nomeadas dentro do próprio contrato (§8): o **formato do detentor individual** — nome protegido, atribuição só coletiva, ou pseudônimo escolhido pela própria pessoa, sendo esta a única que exige perguntar — e o **texto dos rótulos culturais**, API do Local Contexts Hub ou cache local. A segunda não bloqueia o contrato: as duas resoluções consomem o mesmo identificador, e o texto do rótulo não trafega no payload em nenhuma hipótese.

Uma regra derivada foi introduzida e está marcada como tal, para que não passe por decisão tomada: o `accessLevel` `sacred` do nível de Termo não pertence à escala de quatro camadas de `propostaGovernanca.md:277-282` e, para efeito de cálculo do nível efetivo, equivale a `private` — nunca atravessa. Se o Comitê discordar, o lugar de corrigir é §4.1 do contrato.

---

## [3.7.0] - 2026-08-13

### Adicionado

- **ADR-015: Regime Enunciativo e os Três Níveis de Rotulagem de Acesso** (status **Proposto**) — responde à pendência de vocabulário de arquitetura deixada em aberto pela v3.5.0 e conclui que ela não era de vocabulário: BioCultDB e BioCultRelatos não usam termos diferentes para o mesmo conceito, guardam **conceitos diferentes com o mesmo termo**. Acrescenta um segundo eixo, ortogonal ao da procedência — o **Regime Enunciativo**, com dois valores: `conhecimento` (a relação com a biodiversidade enunciada por quem a detém, em primeira pessoa, presa a um ato de enunciação) e `evidencia` (a atestação, por um terceiro, de que essa relação existe, em terceira pessoa, presa a um artefato). A distinção é **deôntica, não epistêmica**: Evidência não é regime inferior, é conhecimento com outro dono; o que ela decide é **quem pode classificar o acesso** — e portanto se cabe um TK/BC Label (comunidade) ou apenas um Notice (instituição), regra que `propostaGovernanca.md` §5.5 já aplicava sem ter a propriedade do dado que a determina. Sete pontos de decisão: **K1** regime é campo do registro, nunca propriedade do provedor — na prática BioCultDB, BioCultAcervos e BioCultNaturalistas são `evidencia` sempre, e o único provedor com os dois regimes é o BioCultRelatos, onde a nota de campo do pesquisador é Evidência por falhar Q2 do teste; **K2** a unidade de Conhecimento é o **Relato** — detentor, ato de enunciação, mídia-fonte e classificação de acesso —, mapeado para `dwc:Assertion` do Darwin Core Data Package, e vivendo **sempre na unidade da comunidade detentora**, nunca na de quem custodia o objeto de que ele fala; **K3** três níveis de rotulagem (Termo `skosxl:Label`, Relato, Registro/Mídia) com **nível efetivo pelo mais restritivo** e herança descendente proibida; **K4** Label sobre Conhecimento, Notice sobre Evidência, em campo separado de `permissions.license`; **K5** língua do Relato em ISO 639-3 obrigatória, com transcrição e tradução como entidades derivadas que nunca substituem a gravação; **K6** o payload de harvest passa a carregar regime, nível efetivo e supressão declarada (`dwc:informationWithheld`, `dwc:dataGeneralizations`), com redação na fronteira do endpoint e teste automatizado como condição de aceitação; **K7** Relato nasce `restricted` e só se torna público por ato positivo da comunidade, enquanto o Termo mantém o padrão `public` do vocabulário. Cinco questões ficam **explicitamente abertas** antes da promoção a *Aceito*, entre elas como identificar o detentor sem expor a pessoa
- **`conhecimento/sessao-2026-08-13-decisoes-e-pendencias.md`** — registro da sessão, com destaque para a **pauta do que precisa ser conversado com a comunidade** (§5): identificação de quem fala, rótulos culturais, pendências de consentimento e registro de mídia sensível, e o que não deve ser registrado, com roteiro de perguntas em linguagem não-técnica
- **`proximosPassos.md`** — guia de retomada para a próxima sessão
- **`conhecimento/caracterizacao-do-conhecimento-tradicional.md`** — estudo que originou a ADR-015, com o prompt que o encomendou, o levantamento das dez ambiguidades atuais (com arquivo e linha), a fundamentação conceitual e jurídica, os ganchos técnicos verificados nas fontes primárias (tabelas `*-assertion` e `usage-policy` do DwC-DP, TK/BC Labels e a API do Local Contexts Hub, PROV-O, ISO 639-3), um caso de registro primário modelado ponta a ponta e as decisões pendentes
- **Quatro termos no glossário da federação** (`docs/tecnico/CONTEXT.md`), em nova seção "Conhecimento e evidência": **Conhecimento**, **Evidência**, **Relato** e **Regime Enunciativo**, cada um com sua lista `_Avoid_`. Fecha a lacuna de o glossário da federação não definir nenhum dos dois conceitos centrais — "Evidência" só existia, e em sentido mais estreito, no `BioCultDB/CONTEXT.md`
- **`.gitignore`**: `*.mp4` em todo o repositório. Motivação imediata é tamanho; o efeito é exigido por `propostaGovernanca.md` §5.10 — nenhuma unidade mantém o único original de gravação de CLPI em plataforma de terceiros, e um remoto público é plataforma de terceiros

### Modificado

- **README**: seção "O Problema" renomeada para "Conhecimento e Evidências Dispersos e Não Registrados" e reescrita para nomear as duas naturezas em vez de subordinar conhecimento a evidência; "Quatro Fontes de Evidência" passa a **"Quatro Fontes"**, com nova coluna *Regime predominante* e o BioCultRelatos promovido à primeira linha; nota de escopo esclarecendo que **regime é do registro, não da ferramenta**; item 8 na Navegação da Documentação; `conhecimento/` e `docs/tecnico/CONTEXT.md` acrescentados à árvore de Estrutura da Documentação
- **`docs/tecnico/architecture-decisions/README.md`**: nova entrada da ADR-015 na Lista de ADRs e no Histórico de Mudanças
- **`docs/tecnico/CONTEXT.md`**: ADR-015 acrescentada às Referências

### Contexto da Versão

A v3.7.0 não altera infraestrutura, persistência nem topologia da federação. Ela fecha uma lacuna **conceitual** que estava travando duas coisas ao mesmo tempo: a aplicação precisa dos rótulos de nível de acesso (`public` / `restricted` / `sacred`) e a promessa de que só a comunidade classifica o que é seu.

O sintoma que a expôs é estrutural e verificável: o registro em primeira pessoa, enunciado por quem detém o conhecimento — na língua da comunidade, em campo, junto à planta —, não tinha onde existir no modelo de dados. `ADR-003:337-338` é `media: []` com o comentário `// (futuro)`, sem nenhum campo de nível de acesso, consentimento ou detentor associado a uma mídia primária. O modelo formalizado protegia evidência de terceiros; o registro em primeira pessoa ficava de fora.

A ADR-015 é a primeira a **superseder o contrato de payload do ADR-004 D6** (K6): `{id, visibility, updated_at, data}` é um booleano e não consegue expressar o caso comum — registro público contendo rótulo sagrado, que deve ser publicado com o rótulo suprimido e a supressão declarada. Sem isso, a regra de `propostaGovernanca.md:300` ("campo restringido nunca fica nulo") não tinha implementação possível do lado do consumidor.

Duas retificações menores ficam registradas na própria ADR-015, sem reescrever o ADR-003, que segue em status *Proposto* e entra na mesma rodada de validação com comunidades: `metadata.language: "pt-BR"` migra para ISO 639-3 (K5) — `pt-BR` não codifica língua indígena sem código ISO 639-1, e o BioCultTermos já exige ISO 639-3 desde a migração de 2601 conceitos de `pt` para `por` —, e `media` deixa de ser "(futuro)".

Pendências abertas e nomeadas: as seis questões de decisão da ADR-015; e nenhuma unidade implementou ainda os campos de acesso do ADR-003.

---

## [3.6.0] - 2026-08-10

### Adicionado

- **ADR-014: Nomenclatura Científica Fora do Escopo do Vocabulário Controlado** — nomenclatura biológica científica sai do escopo do vocabulário controlado do BioCultTermos em todas as unidades: sua autoridade é externa e já constituída (ICN, ICZN, WFO, IPNI, POWO, GBIF), sem decisão de curadoria legítima a tomar. O nome científico permanece dado de primeira classe da Unidade Hospedeira (N2); a ponte com o nome tradicional passa a ser associação no dado, nunca conceito espelho (N4). Os conceitos SKOS-XL de nome científico são removidos do `etnotermos` — rótulos, relações, e a opção "Nomes Científicos de Plantas" sai do pulldown "Campo semântico" do Admin —, exceto onde um conceito tiver `sourceFields` misto (nome científico + outro campo em escopo), caso em que só a entrada do campo científico é removida do `sourceFields`; relações órfãs são limpas e o SQLite é copiado em backup antes da purga (N5). `biocultdb_records` é dado de origem e não é tocado: o nome científico segue ali, na Evidência, exibido no BioCultDB. Origem operacional: `BioCultDB/docs/curadoria/decisao-nomes-cientificos-fora-de-escopo.md`, `BioCultTermos@2bbe950`.

### Modificado

- **Nota de retificação** acrescentada à seção G5 do **ADR-012**, apontando para a ADR-014 — a citação de `nomeCientifico` na travessia do `AcquisitionService` está incorreta desde 2026-08-10; texto original preservado abaixo da nota, seguindo a convenção já usada no ADR-001
- **Nota de retificação** acrescentada à seção F5 do **ADR-007**, registrando que a configurabilidade de campos monitorados tem limite de escopo declarado por ADR-014 N3
- **`docs/tecnico/gestaoBioCultTermos/BioCultTermosEstrategia.md`**: árvore de campos monitorados do `AcquisitionService` atualizada para remover `nomeCientifico`, com nota apontando para a ADR-014
- **`docs/tecnico/architecture-decisions/README.md`**: nova entrada da ADR-014 na Lista de ADRs e no Histórico de Mudanças

### Contexto da Versão

A v3.6.0 não altera modelo de dados, contrato de harvest nem infraestrutura — fecha uma lacuna de escopo do vocabulário controlado exposta pela primeira tentativa real de curar o campo de nome científico (864 conceitos candidatos, zero curados em treze meses). Retifica, sem reescrever, os dois lugares normativos onde a travessia do `AcquisitionService` citava `nomeCientifico` entre os campos monitorados. Pendência aberta e fora deste repositório: `BioCultNaturalistas/docs/decisions/ADR-003` V2 precisa remover `bcn_taxons → $.nomeCientificoAtual` do seu contrato de campos monitorados.

---

## [3.5.0] - 2026-08-02

### Adicionado

- **ADR-011: Absorção do BioCultPapers pelo BioCultDB** — o BioCultPapers deixa de ser componente da arquitetura; sua funcionalidade de extração de dados por IA a partir de artigos científicos passa a ser **Extração por IA**, funcionalidade nativa do BioCultDB no contexto de Aquisição, acessível pelo navegador (PDF nunca sai do navegador do usuário; texto extraído vai ao provedor de IA; resultado vira Evidência pendente que entra na Curadoria como qualquer outra). Supersede o ponto D7 do ADR-004 e os pontos DA1 (parcial) e DA6 do ADR-005; registra a premissa corrigida de que o BioCultPapers já não usava MongoDB no momento da absorção — havia migrado para SQLite pelo próprio ADR-005 — e que o ganho real foi eliminar a entrega por arquivo entre as duas aplicações, não trocar de banco de dados. Registra pendência (não resolvida) de vocabulário: o termo "Evidência" adotado pelo BioCultDB precisa, se necessário, ser harmonizado pelo Comitê Federado caso o BioCultRelatos use outro termo para o mesmo conceito.
- Subseção **"Extração por IA"** no README, descrevendo a funcionalidade como parte do BioCultDB, e componente **Extração por IA** no diagrama C4 de componentes (`docs/tecnico/c4-model/03-component-diagram.md`), dentro do container do BioCultDB

### Modificado

- **README**: inventário de componentes ativos, tabela de tipos de membro da federação, seção "Integração Federada entre Projetos" e lista de "Projetos da Arquitetura (Implementados)" atualizados para remover o BioCultPapers como componente separado; título e badge de versão promovidos para 3.5.0
- **Nota de status** adicionada ao ponto D7 do ADR-004 e aos pontos DA1 e DA6 do ADR-005, apontando para o ADR-011 — texto original de cada ponto preservado abaixo da nota, seguindo a convenção já usada no ADR-001
- **`docs/tecnico/c4-model/02-container-diagram.md`**: container `.NET 8/WPF` do BioCultPapers removido do diagrama de containers (nós, relações, estilo e descrição detalhada)
- **BioCultPapers** removido do inventário de componentes ativos da federação — o repositório é congelado (fora do escopo desta versão); dados existentes migrados uma única vez via script de importação já existente entre as duas aplicações

### Contexto da Versão

O BioCultPapers nasceu como aplicativo desktop separado para suprir, no BioCultDB da época, a ausência de uma forma de processar PDFs com IA. Essa lacuna não existe mais: o BioCultDB ganhou a funcionalidade de Extração por IA diretamente no contexto de Aquisição, eliminando a ponte manual de entrega por arquivo entre as duas aplicações (DA6 do ADR-005). A v3.5 não altera o modelo de dados nem o contrato de harvest — apenas remove um componente cuja razão de existir (rodar fora do BioCultDB) deixou de se aplicar. Fica registrada, sem resolver, uma pendência de vocabulário: o termo "Evidência" foi adotado pelo BioCultDB para o resultado da extração; se o BioCultRelatos usa outro termo para o mesmo conceito, é decisão de vocabulário de arquitetura a cargo do Comitê Federado (ADR-011).

---


## [3.4.0] - 2026-08-01

### Adicionado

- **Proposta de Governança** (`governanca/propostaGovernanca.md`) — documento estruturante que define, em três camadas (dados, ferramentas e arquitetura), quem decide o quê, com que processo e o que acontece quando a decisão muda: princípios C.A.R.E. e a regra de precedência sobre FAIR, marco legal brasileiro e internacional artigo por artigo, a lacuna dos dados coletivos entre a LGPD e a Lei 13.123/2015, casos documentados de apropriação indevida, sete salvaguardas com seus limites declarados, CLPI como ciclo revisável, rotulagem cultural TK/BC, repartição de benefícios rastreável, conformidade LGPD, compromissos negativos, matriz de decisão e catorze lacunas abertas nomeadas
- **Plano de elaboração da proposta** (`governanca/planoPropostaGovernanca.md`) — registro do planejamento que originou o documento de governança, com fontes, correções factuais obrigatórias e critérios de verificação
- **Quatro ilustrações** no sistema visual da arquitetura (SVG fonte + PNG embutido), em `governanca/`: `governanca-tres-camadas`, `governanca-camadas-acesso`, `governanca-ciclo-clpi` e `governanca-reparticao`
- Pasta **`governanca/`** na raiz do repositório, reunindo o documento de governança, seu plano de elaboração e as quatro ilustrações
- Seção de destaque **"Novidade da v3.4 — Proposta de Governança"** no README, com a tabela das três camadas de decisão e link para o documento principal

### Modificado

- **README** promovido à versão 3.4: título, badge de versão, novo badge de governança, Visão Geral, seção "Arquitetura do Sistema", Estrutura da Documentação, Navegação (Proposta de Governança como item 1) e blocos de citação
- **Seção "Licença" do README** passa a apontar para a proposta concreta de licenciamento em três regimes (§6.4 da Proposta de Governança), em vez de apenas registrar a lacuna
- **Diagrama `docs/arquitetura-biocultural.svg/.png`** relabelado de "versão 3.3" para "versão 3.4"; o conteúdo técnico do diagrama não mudou

### Contexto da Versão

A v3.4 não altera o modelo de dados, o contrato de harvest nem qualquer ADR: acrescenta a camada de governança que os ADRs pressupõem mas não descrevem. O documento é publicado com status **"Proposta para consulta"**, submetido à validação das comunidades federadas e do Comitê Federado, e nomeia explicitamente o que ainda não existe — inclusive o bloqueador E4 do ADR-006 (autenticação da decisão do Comitê) e a licença do projeto, para a qual passa a haver proposta concreta (código em licença permissiva OSI, documentação em CC BY 4.0, dados de CTA fora de licença aberta).

---

## [3.3.0] - 2026-07-20

### Adicionado

- **ADR-008: Engine de Banco de Dados do Pluriverso** — fixa SQLite embutida (JSON1 + FTS5, WAL,
  `better-sqlite3`) como engine do índice do Pluriverso, arquivo único externo via `SQLITE_DB_PATH`,
  consolidando o DA7 do ADR-005 com análise dedicada ao workload de agregador
- **ADR-009: Topologia Multi-Instância do Pluriverso** — o Pluriverso passa a ser componente instanciável
  (múltiplas instâncias soberanas: global + privadas/escopadas por associação), cada uma com container e
  arquivo SQLite próprios
- Subseção **"Múltiplas Instâncias do Pluriverso"** no README

### Contexto da Versão

A v3.3 não altera o modelo de dados nem o contrato de harvest; apenas (1) fixa a engine de persistência do
Pluriverso alinhada ao padrão SQLite da federação e (2) reconhece múltiplas instâncias do Pluriverso,
estendendo a soberania à camada de federação — associações podem operar sua própria federação privada sobre
seus `BioCultRelatos`.

---

## [3.2.0] - 2026-07-15

### Adicionado

- **BioCultAcervos**: novo tipo de membro da federação — **Acervos Históricos e Museológicos** — para registrar evidências de conhecimento tradicional preservadas em museus e acervos históricos
- **BioCultNaturalistas**: novo tipo de membro da federação — **Obras de Naturalistas (séc. XVII–XIX)** — para registrar evidências de conhecimento tradicional documentadas em obras de naturalistas em visita ao Brasil
- Subseção **"Iniciativas Governamentais e Institucionais Brasileiras"**, recontextualizando GEF Entre-Ciências, RCS e SISGEN como iniciativas complementares (não como motivação da arquitetura)

### Modificado

- **Motivação e Justificativa** redefinida: a motivação central passa a ser registrar e documentar evidências da relação entre comunidades tradicionais e a biodiversidade, provenientes de múltiplas fontes, com respeito pleno e absoluto aos princípios C.A.R.E. — substituindo a narrativa anterior centrada na "fragmentação de iniciativas"
- **Objetivos** reescritos para refletir as quatro fontes de evidência (secundárias, primárias, acervos históricos/museológicos, obras de naturalistas)
- **Diagrama de arquitetura federada e tabela "Tipos de Membros da Federação"** atualizados de 2 para 4 tipos de membro

### Contexto da Versão

Esta versão não altera a infraestrutura técnica (persistência, federação, harvest — inalteradas desde a v3.1), mas redefine o propósito central da arquitetura: de uma resposta à fragmentação de iniciativas institucionais para uma missão própria — registrar e compartilhar evidências da relação entre comunidades tradicionais e a biodiversidade, de qualquer fonte, com respeito pleno e absoluto aos princípios C.A.R.E. Essa redefinição amplia o escopo de fontes suportadas de duas (secundária/científica e primária/campo) para quatro, incorporando acervos históricos/museológicos (BioCultAcervos) e obras de naturalistas dos séculos XVII-XIX (BioCultNaturalistas).

---

## [3.1.0] - 2026-07-11

### Modificado

- **Persistência de cada unidade federada** migrada de MongoDB para **SQLite com JSON** (JSON1): um arquivo SQLite por unidade, compartilhado pelas ferramentas da unidade (tabelas distintas), em modo WAL, um único container por unidade
- **ADR-001** (Seleção de Banco de Dados) marcado como **Depreciado**, substituído pelo ADR-005
- **Decisão D5 do ADR-004** ("Posição do MongoDB: Pertence à Iniciativa #1") **superada** pelo ADR-005 — o MongoDB deixa de existir na arquitetura; cada unidade passa a operar seu próprio arquivo SQLite
- **Harmonização em todas as ferramentas** da federação: BioCultDB, BioCultTermos, BioCultRelatos, BioCultPapers e pluriverso adotam o mesmo padrão de persistência SQLite+JSON
- **BioCultPapers** deixa de sincronizar diretamente com MongoDB e passa a **entregar dados por arquivo** (exportação de JSON, importado pelo BioCultDB)
- **Contrato de harvest REST** do Pluriverso (D6 do ADR-004) permanece inalterado — a mudança de persistência é transparente à federação

### Adicionado

- **ADR-005: Persistência SQLite com JSON** registrando a decisão de substituir o MongoDB por SQLite+JSON (JSON1) em cada unidade federada, com FTS5 para busca textual e empacotamento em container único por unidade

### Contexto da Versão

Esta versão reforça a soberania de dados introduzida pela federação (v3.0): cada unidade federada passa a operar um banco de dados **embutido, portável e sem servidor** (SQLite), eliminando a dependência de um serviço MongoDB e simplificando drasticamente o empacotamento Docker de cada unidade. O BioCultTermos passa a compartilhar o mesmo arquivo SQLite das demais ferramentas de sua unidade (BioCultDB ou BioCultRelatos), e o BioCultPapers — aplicativo desktop fora dos containers de unidade — passa a entregar seus dados por arquivo, importado explicitamente pelo BioCultDB.

---

## [3.0.0] - 2026-06-08

### Adicionado

- **Pluriverso** como novo componente de arquitetura: middleware de federação
  - Harvest periódico via REST paginado dos endpoints públicos de cada membro (D1)
  - Índice central dos dados públicos federados
  - Camada de mapeamento semântico entre `ConceptScheme`s de membros diferentes (`skos:exactMatch`, `skos:closeMatch`, `skos:broadMatch`) (D2)
  - Governança por comitê federado, com representantes de cada membro (D3)
  - API pública de acesso ao conjunto federado de CTAs

- **ADR-004: Arquitetura Federada v3.0** documentando as decisões estruturantes da federação (D1–D7)

### Modificado

- **Arquitetura redefinida como explicitamente federada**: cada entidade (iniciativa de fontes secundárias ou comunidade tradicional) passa a ser completamente independente e soberana
- **BioCultDB** e **BioCultRelatos**: implementação obrigatória do endpoint `GET /api/federation/records` (paginado, com suporte a `updated_since`) para harvest pelo Pluriverso (D6)
- **BioCultTermos**: cada instância torna-se soberana, com `skos:ConceptScheme` próprio publicado para mapeamento pelo Pluriverso (D2)
- **Posição do MongoDB**: deixa de ser "recurso compartilhado da arquitetura" e passa a ser recurso de infraestrutura pertencente à Iniciativa #1 (BioCultDB + BioCultTermos + BioCultPapers); cada novo membro da federação opera seu próprio MongoDB (D5)
- **Política de saída de membro**: remoção imediata e completa dos dados e mapeamentos do índice central do Pluriverso (D4)
- **BioCultPapers**: permanece exclusivo de iniciativas de fontes secundárias; sem alterações funcionais nesta versão (D7)

### Contexto da Versão

Esta versão resolve uma contradição estrutural entre o modelo centralizado da v2.0 (MongoDB compartilhado entre todos os componentes) e os princípios **C.A.R.E.**: uma comunidade tradicional não tem controle real sobre seu conhecimento se ele reside em um banco gerido por terceiros. A federação torna cada membro soberano sobre sua própria infraestrutura de dados, com o Pluriverso atuando como middleware de coleta (harvest), indexação e mapeamento semântico — nunca como detentor direto dos dados dos membros.

---

## [2.0.0] - 2026-06-08

### Adicionado

- **BioCultRelatos** como novo componente da Arquitetura BioCultural
  - Plataforma para aquisição de dados primários sobre conhecimento tradicional associado à biodiversidade
  - Dados provenientes diretamente de comunidades tradicionais (fontes primárias), com protocolo CLPI
  - Contrasta explicitamente com BioCultDB, que lida com fontes secundárias (artigos científicos)
  - Atua no Contexto de Aquisição, alimentando o mesmo MongoDB compartilhado com BioCultDB e BioCultPapers
  - Suporte terminológico do BioCultTermos (SKOS-XL)
  - Projeto em fase inicial de desenvolvimento

### Modificado

- **BioCultTermos** refatorado com integração total ao BioCultDB
  - Migração do padrão ANSI/NISO Z39.19-2005 para **SKOS-XL** (W3C Simple Knowledge Organization System eXtension for Labels)
  - Integração nativa com BioCultDB em todos os contextos (Aquisição, Curadoria, Apresentação)
  - Vocabulários controlados e tesauros agora representados como Linked Data com URIs
  - Labels reificados via `skosxl:prefLabel` / `skosxl:altLabel` — mais expressivos que USE/UF do Z39.19
  - Exportação atualizada: SKOS-XL/RDF, JSON-LD, Dublin Core, CSV
  - Interoperabilidade ampliada com GBIF, SiBBr, Wikidata e iniciativas internacionais

- **Diagrama de contexto no README** simplificado para nível de abstração mais alto
  - Substituído por diagrama didático mostrando os 4 contextos principais sem detalhes de implementação
  - Mais acessível para novos leitores; diagramas C4 detalhados mantidos em `docs/tecnico/c4-model/`

- **Documentação técnica** (C4 Model) atualizada para incluir BioCultRelatos e refletir mudanças no BioCultTermos
  - Diagramas de Contexto (Level 1), Containers (Level 2) e Componentes (Level 3) atualizados

### Contexto da Versão

Esta versão marca a expansão da Arquitetura BioCultural para lidar com **ambas as categorias de fontes** de conhecimento tradicional sobre biodiversidade:

1. **Fontes Secundárias** (BioCultDB + BioCultPapers): conhecimento extraído de artigos científicos, livros e publicações
2. **Fontes Primárias** (BioCultRelatos): conhecimento registrado diretamente com comunidades tradicionais, com todos os protocolos éticos e legais (CLPI, Lei 13.123/2015)

A migração do BioCultTermos para SKOS-XL fortalece a interoperabilidade com padrões da web semântica (Linked Data), facilitando integração com sistemas externos como GBIF, SiBBr e iniciativas internacionais de biodiversidade.

---

## [1.4.0] - 2026-01-04

### Adicionado

- **etnoChat** como componente da camada de Apresentação do BioCultDB
  - Interface conversacional para interação em linguagem natural
  - Integração com Model Context Protocol (MCP) para comunicação com IA
  - Processamento de perguntas sobre comunidades, plantas e usos tradicionais
  - Sugestões automáticas de buscas relacionadas
  - Explicações contextualizadas com citação de fontes
  - Acessível via rota `/etnochat` na porta 3003

- **Painel Analítico** como componente da camada de Apresentação do BioCultDB
  - Dashboard interativo para exploração e análise visual dos dados
  - Cartões resumidos: comunidades, referências, plantas, autores
  - Visualizações geográficas: mapas de calor por estado
  - Gráficos interativos: evolução temporal, top 10 plantas
  - Tabelas analíticas: autores produtivos, diversidade botânica
  - Filtros avançados: estado, tipo de comunidade, período
  - Stack: Google Charts, HTMX, Alpine.js, Tailwind CSS
  - Acessível via rota `/painel` na porta 3003

- **Novos diagramas de componentes** para etnoChat e Painel Analítico
  - NLP Service para processamento de linguagem natural
  - MCP Client Service para comunicação com modelos de IA
  - Query Generator para conversão de intenções em queries MongoDB
  - Aggregation Service para pipelines de análise
  - Cache Service para otimização de performance

### Modificado

- **Diagrama de Contexto** atualizado com novos componentes na Apresentação
- **Diagrama de Containers** atualizado com etnoChat e Painel Analítico
- **Diagrama de Componentes** expandido com detalhamento técnico dos novos serviços
- **README.md** atualizado para versão 1.4 com documentação das novas funcionalidades
- Diagrama de integração entre projetos atualizado para mostrar fluxos do etnoChat e Painel

### Contexto da Versão

Esta versão expande significativamente a camada de Apresentação do sistema com duas novas interfaces de acesso aos dados:

1. **etnoChat** democratiza o acesso ao conhecimento etnobotânico permitindo que usuários façam perguntas em linguagem natural, sem necessidade de conhecer sintaxes de busca ou estrutura do banco de dados. A integração com MCP permite respostas contextualizadas e inteligentes.

2. **Painel Analítico** oferece uma visão macro dos dados através de visualizações interativas, permitindo identificar padrões geográficos, temporais e de frequência que seriam difíceis de perceber através de buscas individuais.

Ambos os componentes utilizam a mesma base de dados MongoDB e respeitam o workflow de curadoria, exibindo apenas dados aprovados ao público.

---

## [1.3.0] - 2026-01-04

### Adicionado

- **BioCultTermos** como container implementado na arquitetura
  - Plataforma de gestão terminológica com glossários, vocabulários controlados e tesauros
  - Conformidade com padrão internacional ANSI/NISO Z39.19-2005
  - Relações hierárquicas (BT/NT), equivalência (USE/UF) e associativas (RT)
  - Sistema de notas Z39.19 (escopo, catalogador, histórica, bibliográfica, privada, definição, exemplos)
  - Busca inteligente com Meilisearch
  - Exportação em formatos padrão (SKOS, RDF, Dublin Core, CSV)
  - APIs REST para integração com outros sistemas
  - Autenticação OAuth Google
  - Containerização com Docker e GitHub Actions

- **Semantic Validation Service** no contexto de Curadoria
  - Validação semântica de termos vernaculares via BioCultTermos
  - Normalização automática de nomenclatura popular
  - Desambiguação de termos homônimos
  - Sugestão de correções para termos não encontrados
  - Enriquecimento com relações hierárquicas e associativas

- **Novo ator: Terminólogo**
  - Responsável por gerenciar glossários, vocabulários e tesauros
  - Garante conformidade com padrão ANSI/NISO Z39.19
  - Documenta termos com notas de escopo, definições e exemplos

### Modificado

- **Diagrama de Contexto** atualizado para incluir BioCultTermos como sistema interno implementado
- **Diagrama de Containers** atualizado com BioCultTermos e Semantic Validation Service
- **Diagrama de Componentes** atualizado com detalhamento do Semantic Validation Service
- **README.md** atualizado para versão 1.3 com documentação completa do BioCultTermos
- Diagrama de integração entre projetos atualizado para mostrar fluxos com BioCultTermos
- Tabela de decisões de tecnologia atualizada com BioCultTermos e Semantic Validation Service

### Contexto da Versão

Esta versão introduz o BioCultTermos como **infraestrutura terminológica transversal** que conecta os três contextos arquiteturais. O BioCultTermos resolve o desafio de padronização terminológica no domínio etnobotânico, onde múltiplos nomes vernaculares podem referir-se à mesma espécie ou uso.

A integração permite:
- **Aquisição**: Autocomplete de termos validados e sugestão de sinônimos durante entrada de dados
- **Curadoria**: Validação semântica automática, normalização de termos e desambiguação
- **Apresentação**: Navegação por tesauros estruturados e busca expandida por sinônimos

O BioCultTermos segue os **princípios CARE** para governança de dados indígenas, garantindo rastreabilidade das fontes de termos (bibliográficas ou conhecimento tradicional) e respeito à autoridade das comunidades sobre sua terminologia.

---

## [1.2.0] - 2025-12-28

### Adicionado

- **BioCultDB** como container implementado na arquitetura
  - Interface web com três contextos distintos (Aquisição, Curadoria, Apresentação)
  - Tecnologias: Node.js, Express, MongoDB, HTMX, Alpine.js, Tailwind CSS
  - Banco de dados para conhecimento tradicional secundário (artigos científicos)
  - Implementação concreta dos princípios C.A.R.E.
  - Portas: 3001 (Aquisição), 3002 (Curadoria), 3003 (Apresentação)

- **BioCultPapers** como container implementado na arquitetura
  - Aplicativo desktop Windows (.NET 8, WPF, MVVM)
  - Extração automatizada de metadados de PDFs usando IA
  - Integração com múltiplos provedores de IA (Google Gemini, OpenAI GPT-4o-mini, Anthropic Claude 3.5 Haiku)
  - Integração nativa com MongoDB (Atlas ou local)
  - Processamento de campos obrigatórios (título, autores, ano, abstract) e opcionais (espécies, usos, comunidades)

- Histórico de versões (este arquivo CHANGELOG.md) documentando toda evolução da arquitetura

### Modificado

- **Diagrama de Containers** atualizado para incluir BioCultDB e BioCultPapers como elementos concretos
- **Diagrama de Contexto** refinado para refletir a integração dos novos containers
- **README.md** atualizado para versão 1.2 com referências aos projetos implementados
- Documentação de integração entre containers no contexto de Aquisição

### Contexto da Versão

Esta versão marca a transição de uma arquitetura puramente conceitual para uma arquitetura com implementações concretas. Os projetos BioCultDB e BioCultPapers representam a materialização dos conceitos de aquisição e curadoria de dados etnobotânicos, validando as decisões arquiteturais anteriores e fornecendo casos de uso reais.

---

## [1.1.0] - 2025-01-06

### Adicionado

- **Territory & Authority Service** no contexto de Curadoria
  - Validação territorial de proveniência do conhecimento
  - Integração com Plataforma de Territórios Tradicionais do MPF
  - Validação contra fontes autoritativas configuráveis
  - Enriquecimento de registros com rastreabilidade territorial

- **Validation Service** expandido com estratégia dual
  - Flora e Funga do Brasil como validação primária para flora/fungos
  - Fauna do Brasil como validação primária para fauna
  - GBIF como fallback para ambos os casos
  - Detecção automática de tipo de organismo

- **Outras Fontes Autoritativas** como categoria de sistema externo
  - Padrão extensível para integração com sistemas especializados
  - Suporte a SISGEN, SiBBr, registros comunitários
  - Validação em cascata configurável

### Modificado

- **Diagrama de Containers** com novo serviço Territory & Authority Service
- **Diagrama de Contexto** incluindo Plataforma de Territórios Tradicionais e Outras Fontes Autoritativas
- Fluxo de curadoria atualizado com validação territorial
- Estratégia de validação taxonômica refinada

### Contexto da Versão

Esta versão fortalece a conformidade legal com a Lei 13.123/2015 através da rastreabilidade territorial e proveniência do conhecimento tradicional. A integração com a Plataforma de Territórios Tradicionais do MPF permite associar registros aos territórios de origem, garantindo que comunidades mantenham autoridade sobre seu conhecimento.

---

## [1.0.0] - 2025-01-05

### Versão Inicial

Primeira versão completa da proposta de arquitetura para Sistema de Informações sobre Conhecimento Tradicional Associado à Biodiversidade.

#### Componentes Principais

- **Três Contextos Arquiteturais:**
  - Aquisição: entrada de dados de múltiplas fontes
  - Curadoria: validação e qualificação de dados
  - Apresentação: acesso público e APIs

- **Diagrama C4 Model:**
  - Level 1 (Contexto): Usuários e sistemas externos
  - Level 2 (Containers): Componentes técnicos
  - Level 3 (Componentes): Detalhamento interno

- **Containers Principais:**
  - Frontend Layer: Web Application, Portal Público
  - API Gateway Layer: Roteamento, autenticação, rate limiting
  - Acquisition Services: API, Crawler, ETL, Message Queue
  - Curation Services: API, Validation Service, Notification Service
  - Presentation Services: Public API, Search Service, Export Service
  - Data Layer: MongoDB, Cache (Redis), Object Storage

- **Integrações Externas:**
  - GBIF para validação taxonômica
  - Periódicos científicos para coleta automática
  - Outros sistemas etnobotânicos

- **Architecture Decision Records (ADRs):**
  - ADR-001: Seleção de Banco de Dados (Orientado a Documentos)
  - ADR-002: Padrões de API (REST + GraphQL)
  - ADR-003: Modelo de Dados (Hierárquico e Flexível)

#### Princípios e Conformidade

- **Princípios C.A.R.E.** (Collective Benefit, Authority to Control, Responsibility, Ethics)
- **Conformidade Legal:**
  - Lei 13.123/2015 (Lei da Biodiversidade)
  - Protocolo de Nagoya
  - LGPD (Lei Geral de Proteção de Dados)

#### Integrações com Iniciativas Brasileiras

- **Projeto GEF Entre-Ciências** (MCTI 2025-2029)
- **Rede de Conhecimentos sobre Sociobiodiversidade** (ICMBio/UFSC)
- **Modernização do SISGEN** (RNP-MMA-BID)
- **Useflora** (UFSC)

#### Padrões de Dados

- Darwin Core para ocorrências de espécies
- Plinian Core para descrições de espécies
- Dublin Core Estendido para metadados
- SocioBio Standard para sociobiodiversidade

#### Características Técnicas

- Arquitetura de microserviços
- Message-driven para processamento assíncrono
- API Gateway para roteamento centralizado
- Cache distribuído para performance
- Search service para busca avançada
- Workflow de curadoria com estados
- Autenticação JWT e OAuth 2.0
- Monitoramento e observabilidade (Prometheus, Grafana, OpenTelemetry)

#### Documentação

- README completo com visão geral
- Referências bibliográficas (Referencias.md) em formato ABNT
- Diagramas Mermaid para visualização
- Documentação de fluxos e padrões de integração

---

## Tipos de Mudanças

- `Adicionado` para novas funcionalidades
- `Modificado` para mudanças em funcionalidades existentes
- `Descontinuado` para funcionalidades que serão removidas
- `Removido` para funcionalidades removidas
- `Corrigido` para correções de bugs
- `Segurança` para vulnerabilidades

---

## Links de Versões

- [3.1.0] - 2026-07-11 (versão atual - persistência SQLite com JSON por unidade federada)
- [3.0.0] - 2026-06-08 (arquitetura federada com Pluriverso)
- [2.0.0] - 2026-06-08 (BioCultRelatos e migração do BioCultTermos para SKOS-XL)
- [1.4.0] - 2026-01-04 (etnoChat e Painel Analítico)
- [1.3.0] - 2026-01-04 (integração BioCultTermos)
- [1.2.0] - 2025-12-28
- [1.1.0] - 2025-01-06
- [1.0.0] - 2025-01-05 (versão inicial publicada no Zenodo: https://doi.org/10.5281/zenodo.17714765)
