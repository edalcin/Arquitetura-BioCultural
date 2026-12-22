---
type: Glossário
description: "Glossário oficial dos termos que atravessam todos os repositórios da federação (unidade federada, Harvest, Envio, Relato, Ponto-Focal e outros), com os sinônimos a evitar."
---

# Arquitetura BioCultural — Linguagem da Federação

Glossário dos termos que atravessam **todos** os repositórios da Arquitetura BioCultural.
Termos internos a uma única ferramenta vivem no `docs/tecnico/CONTEXT.md` daquele repositório
(ex.: *Evidência*, *Curadoria* e *Extração por IA* pertencem ao `BioCultDB/CONTEXT.md`).

Este arquivo é **apenas glossário**. Decisões e mecanismos ficam em
`docs/tecnico/architecture-decisions/`.

## Language

### Federação

**Unidade Federada**:
Uma instalação soberana da Arquitetura BioCultural, com um arquivo SQLite próprio e as
ferramentas que aquela unidade opera. Pode ser um container web (BioCultDB, o caso implementado) ou, nas propostas, um pen-drive (BioCultRelatos) ou
um computador (BioCultNaturalistas). Cada pen-drive é uma unidade, da comunidade e não de uma
pessoa. Soberana sobre seus dados; nunca sobre seu código.
_Avoid_: Instância, Nó, Deployment, Aparelho (é onde a unidade roda, não a unidade)

**Unidade Hospedeira**:
A Unidade Federada considerada do ponto de vista de um Módulo Compartilhado que ela embarca.
Hoje só o BioCultDB é unidade hospedeira do BioCultTermos ([ADR-021](architecture-decisions/ADR-021-escopo-de-implementacao.md)). Nas propostas, só unidades web hospedariam; os apps (BioCultRelatos, BioCultNaturalistas) receberiam o Pacote de
Vocabulário. O termo só se usa quando o assunto é o módulo que a unidade carrega.
_Avoid_: Consumidor, Host, Container pai, Repositório pai

**Custódia Local**:
O dado nasce e fica no aparelho de quem o provê (pen-drive, computador), funciona sem internet
e só sai por ato dessa pessoa. O aparelho é a fonte da verdade; o pluriverso guarda um índice
derivado.
_Avoid_: Offline-first, Armazenamento local, Cache

**Harvest**:
A entrada em que o pluriverso **busca**, periodicamente, os registros `public` de uma unidade
web. A iniciativa é do pluriverso.
_Avoid_: Coleta (ambíguo com a coleta de campo), Sincronização, Importação

**Envio**:
A entrada em que a pessoa, num app de Custódia Local, **manda** os registros `public` a um
pluriverso em que o app está inscrito. É o par do Harvest, com a iniciativa do lado de quem
provê. É de uma via só: o pluriverso devolve recibo, nunca dado.
_Avoid_: Sincronizar (promete duas vias), Upload, Push, Publicação

**Comitê Federado**:
O corpo que decide admissão de membros, mapeamentos entre vocabulários e vocabulário de
arquitetura. Nenhuma unidade decide por outra.

**Compromissos de Adesão**:
As regras que toda instância aceita ao pedir entrada na federação: onze, em cinco grupos
(territórios e maretórios; governança participativa; consentimento; ciências ancestrais; soberania
sobre os dados). São declaração de quem adere, avaliada por pessoas, nunca teste automático. Texto
de referência em `docs/Governanca/Proposta/propostaGovernanca.md` §7.4, a ratificar pelo Comitê
Federado.
_Avoid_: Carta de adesão, Princípios mínimos, Termo de uso

**Ponto-Focal**:
A pessoa que uma iniciativa parceira designa para a interlocução com a arquitetura: recebe as
pendências que dependem de consideração humana, sistematiza demandas e encaminha ao corpo que
decide dentro da iniciativa. É **canal**, nunca **titular** — a resposta de um Ponto-Focal é a
posição da iniciativa que o designou, e nunca substitui o consentimento da Comunidade Tradicional
detentora sobre um registro concreto, que é coletivo e se dá registro a registro. Quem indica o
Ponto-Focal é a iniciativa, nunca a arquitetura.
A interlocução com o Ponto-Focal acontece nas Reuniões de Governança da Arquitetura; é por ela
que a visão de uso, impacto e benefício da arquitetura em campo chega ao desenho.
_Avoid_: Representante, Interlocutor, Mediador, Contato

**Reunião de Governança da Arquitetura**:
A forma em que a camada de arquitetura da governança opera enquanto o Comitê Federado não
existe: a gestão da arquitetura, os Pontos-Focais e as pessoas convidadas a responder por um
Tipo de Fonte respondem às Questões de desenho. Decide desenho, nunca o consentimento sobre um
registro concreto. Não é o Comitê Federado: não admite membros.
_Avoid_: Reunião com a Sofia, Reunião do Ponto-Focal, Comitê

**Questão**:
Tudo o que espera a resposta de uma pessoa da governança da arquitetura — uma decisão, um
informe, uma pergunta às comunidades, um ato de gestão. Tem um número fixo do nascimento ao
fechamento, e um só lugar para o seu estado. Distinta do **item de impacto**, que é o que uma
resposta muda na arquitetura.
_Avoid_: Pendência (para esta acepção), Item da pauta, Ticket

### Código compartilhado

**Módulo Compartilhado**:
Corpo de código que existe uma única vez na federação e é embarcado, idêntico, por várias
Unidades Hospedeiras. O BioCultTermos é o único da arquitetura. Um Módulo Compartilhado não
tem existência autônoma: ele não é instalado, publicado nem executado fora de uma Unidade
Hospedeira. Só circula entre unidades web; aos apps chega o Pacote de Vocabulário.
_Avoid_: Biblioteca, Pacote, Dependência, Sub-repositório, Submódulo (mecanismo, não conceito)

**Cópia de Trabalho**:
O diretório, na máquina de quem desenvolve, em que o código de um Módulo Compartilhado é
editado. Existe exatamente uma Cópia de Trabalho por Unidade Hospedeira, e nenhuma fora de
uma Unidade Hospedeira. Uma cópia que não pertence a nenhum hospedeiro é, por definição, um
erro — não tem como ser executada nem testada.
_Avoid_: Clone, Checkout, Standalone, Working copy

**Versão Adotada**:
A versão exata do Módulo Compartilhado que uma Unidade Hospedeira carrega no momento. Cada
hospedeira declara a sua explicitamente; duas hospedeiras podem, transitoriamente, ter
Versões Adotadas diferentes.
_Avoid_: Pin, SHA, Release, Tag

**Atraso de Módulo**:
A distância entre a Versão Adotada por uma Unidade Hospedeira e a última versão publicada do
Módulo Compartilhado. É um estado **visível e temporário**, nunca uma escolha permanente:
toda hospedeira deve, eventualmente, zerar o seu. Atraso que deixa de ser medido deixa de ser
atraso e vira bifurcação.
_Avoid_: Divergência, Fork, Defasagem, Drift

### Conhecimento e evidência

**Conhecimento**:
A relação de uma Comunidade Tradicional com a biodiversidade **enunciada por quem a detém**.
Existe sempre como um Relato: um ato de fala ou de demonstração, datado, localizado, numa
língua declarada, atribuído a um detentor individual ou coletivo. Sua autoridade é a da
comunidade detentora, que pode reclassificá-lo ou revogá-lo a qualquer tempo, sem justificativa.
_Avoid_: Saber, Informação, Dado etnobotânico, Conteúdo

**Evidência**:
A **atestação, por um terceiro**, de que a relação entre uma Comunidade Tradicional e a
biodiversidade existe. Está sempre presa a um artefato — artigo, item de acervo, obra de
naturalista — e sua autoridade é a do artefato e de quem o produziu. Documenta o Conhecimento
sem ser o Conhecimento. Não é regime inferior: é conhecimento com outro dono.
_Avoid_: Registro, Record, Referência, Fonte (é a procedência, não a evidência)

**Relato**:
A unidade de Conhecimento. Tem, obrigatoriamente: um detentor (pessoa ou coletivo), um ato de
enunciação (quando, onde, em que língua, sob que protocolo), uma mídia-fonte quando houver
gravação, e uma classificação de acesso decidida pela comunidade. Um Relato nunca existe sem
detentor; sem detentor, o que existe é Evidência. Vive sempre na unidade da comunidade
detentora — nunca na unidade de quem custodia o objeto de que ele fala.
_Avoid_: Enunciado, Asserção (jargão de implementação), Fato, Afirmação, Depoimento

**Regime Enunciativo**:
A propriedade de todo registro da federação que declara se ele é Conhecimento ou Evidência. É
ortogonal à Fonte de Atribuição e à procedência, e é campo do registro — nunca propriedade da
unidade que o guarda. Determina **quem pode classificar o acesso** daquele registro, e portanto
se a unidade pode aplicar um Label (Conhecimento) ou apenas declarar um Notice (Evidência).
_Avoid_: Tipo de registro, Categoria, Natureza

### Vocabulário e procedência

**Vocabulário Controlado**:
O conjunto de termos aceitos para os campos que o BioCultTermos governa, modelado em SKOS-XL.
_Avoid_: Taxonomia, Dicionário, Lista de valores

**Pacote de Vocabulário**:
O Vocabulário Controlado entregue a um app de Custódia Local como **dado versionado**, nunca
como código. Tem identificador e versão; cada Envio diz com que versão os termos foram
registrados. É o que torna desnecessário embarcar o Módulo Compartilhado num app.
_Avoid_: Módulo, Biblioteca de termos, Dicionário

**Conteúdo Soberano**:
Os termos, rótulos, definições e relações curados por uma Unidade Federada. Vivem no arquivo
SQLite daquela unidade, pertencem a ela, e **nunca** atravessam para outra unidade —
diferentemente do código do Módulo Compartilhado, que atravessa sempre. É a fronteira que a
arquitetura existe para sustentar.
_Avoid_: Dados, Base, Acervo de termos

**Fonte de Atribuição**:
A entidade a que um termo minerado é atribuído — a resposta a "de quem veio este termo?".
Tem sempre um **tipo** e um **nome**. O tipo é declarado pela Unidade Hospedeira e é
semanticamente carregado: `comunidade_tradicional` invoca CLPI, CARE e repartição de
benefícios; `naturalista` e `colecao` são procedência histórica e não invocam nenhum dos três.
A estrutura é única em toda a federação; o tipo nunca é achatado.
_Avoid_: Origem, Comunidade (só um dos tipos), Provenance, Fornecedor

**Tipo de Fonte**:
A procedência de um registro, que define o seu processo de aquisição: **fonte primária**
(registro feito diretamente com a comunidade), **fonte secundária** (artigo científico
publicado), **acervo** (coleção histórica ou museológica) e **obra de naturalista** (séculos XVII a
XIX). Cada tipo tem uma Unidade Federada de referência — BioCultDB (implementada) e as propostas BioCultRelatos,
BioCultAcervos e BioCultNaturalistas, sem implementação — e é ortogonal ao Regime Enunciativo.
_Avoid_: Fonte do conhecimento (Evidência não é Conhecimento), Relatos (para obras de
naturalistas: Relato é a unidade de Conhecimento)

**Comunidade Tradicional**:
Grupo humano culturalmente diferenciado que se reconhece como tal e mantém relação própria
com o território e a biodiversidade. Seu tipo vem da lista de 29 categorias do
Decreto 8.750/2016. É **um** dos tipos possíveis de Fonte de Atribuição, e o único que
carrega consequência jurídica.
_Avoid_: População, Grupo, Etnia

## Referências

- `docs/architecture-decisions/ADR-007` — distribuição do Módulo Compartilhado
- `docs/architecture-decisions/ADR-012` — manutenção do código do BioCultTermos
- `docs/architecture-decisions/ADR-015` — Regime Enunciativo e os três níveis de rotulagem de acesso
- `docs/tecnico/contrato-harvest.md` — contrato de payload do harvest da federação (K6 do ADR-015)
- `docs/architecture-decisions/ADR-018` — Custódia Local, Envio e Pacote de Vocabulário
- `BioCultDB/CONTEXT.md` — linguagem interna da Unidade de Fontes Secundárias
