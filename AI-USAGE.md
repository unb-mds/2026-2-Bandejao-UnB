# Uso de IA

Cada entrada deve informar a tarefa/PR, a ferramenta utilizada, o apoio recebido, as evidências de validação e a situação da revisão humana. Os resultados detalhados dos testes ficam no PR e nas execuções do CI.

## BD-02 — CI com MySQL 8.4

- PR: [#124 — CI com MySQL 8.4](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/124).
- Ferramenta: ChatGPT.
- Apoio: elaboração e revisão dos testes, configuração explícita do isolamento no Django, configuração do banco de testes, job MySQL no GitHub Actions, atualização da documentação e orientação para tratar os comentários do review.
- TDD: testes adicionados no commit `d251466`, antes da implementação; falha inicial registrada pela ausência de isolamento explícito.
- Validação inicial: resultados de SQLite, MySQL e cobertura registrados na descrição do PR e na [execução verde do CI](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/43680330500).
- Prova com migration: `cardapio.0002_prova_bd02` aplicada com sucesso no MySQL no [PR #125](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/125), fechado sem merge.
- Proteção da branch: job `testes-mysql` configurado como obrigatório na `develop`.
- Validação dos ajustes do review: [CI aprovado no commit 62f0e67](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/43730856149).
- Revisão humana: [revisão dos ajustes por AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/124#pullrequestreview-5911855469), com merge autorizado após as correções finais.
- Situação: observações finais registradas neste ajuste; conferir os checks do último commit antes do merge.

## BD-03 — Fixtures e inicialização da pontuação

- PR: [#129 — Fixtures e inicialização da pontuação](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/129).
- Ferramenta: ChatGPT.
- Apoio: elaboração dos testes, fixtures de campi e marcadores, data migration de inicialização da pontuação, campo de disponibilidade da confirmação e atualização da documentação.
- TDD: etapas vermelhas registradas pela ausência das fixtures, da data migration e do campo `confirmacao_ativa`, antes das respectivas implementações.
- Validação específica após o review em SQLite: 16 testes do BD-03 aprovados, além de 7 testes de estrutura e sincronização dos models.
- TDD dos ajustes: 8 testes falharam por ausência de `IntegrityError` antes das constraints; após a implementação, os 11 testes de disponibilidade e invariantes dos raios passaram.
- Dados dos campi: coordenadas aproximadas fornecidas pela equipe a partir de mapas, arredondadas para seis casas decimais e ainda sem validação em campo.
- Raios provisórios: 150 m para Darcy Ribeiro, Ceilândia, Gama e Planaltina, definidos pela equipe e sujeitos à validação do BD-06.
- Fazenda Água Limpa: a coordenada disponível representa a fazenda, não o RU. A fixture registra `confirmacao_ativa = false` e os dois raios iguais a zero, indicando indisponibilidade.
- Detecção de campus: os campos `centro_*` e `raio_deteccao_metros` repetem provisoriamente os valores cadastrados para confirmação, até a definição dos parâmetros no BD-E3.
- Integração com a BE-09: o serviço de confirmação deverá verificar `confirmacao_ativa` antes de calcular a distância e recusar a confirmação quando o campo for falso. O BD-03 registra essa configuração e não implementa o endpoint de check-in.
- Evidências: histórico de commits, descrição e execuções do CI vinculadas ao PR #129.
- Validação completa local anterior aos ajustes do review, em SQLite: 747 testes passaram, 1 foi ignorado por ser específico de MySQL; cobertura de 97,62%.
- Validação completa local após os ajustes do review, em SQLite: 807 testes aprovados, 1 ignorado por ser específico de MySQL; cobertura de 97,67%.
- Validação no CI do commit `e8f3c87`: SQLite com 807 testes aprovados e 1 ignorado; MySQL 8.4 com 808 testes aprovados; cobertura de 97,67% nos dois bancos. Os quatro jobs foram aprovados.
- Evidência da validação: [execução verde dos ajustes do review](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/43990867511).
- Revisão humana: [segunda revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/129#issuecomment-6937610684), com os ajustes obrigatórios conferidos e merge aprovado; [aprovação formal](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/129#pullrequestreview-5932481529).
- Situação: aprovado para merge na segunda revisão. As sugestões remanescentes são opcionais; conferir os checks do último commit antes do merge.

## BE-08 — Lista de campi (`GET /api/campi/`)

- PR: [#128 — BE-08: lista de campi](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/128).
- Ferramenta: Claude (Anthropic).
- Apoio: implementação a partir do guia da BE-08 (testes, `LocalizacaoCampusConfig`, `CampiView` com `ETag` e 304, `openapi.yaml` e nota do C4 N4 4b), redação dos comentários nas issues #89 e #101 e ajustes pedidos na revisão (412 do `get_conditional_response`, `ETag` sobre os bytes do corpo, testes de usuário logado, 405 e listas no `If-None-Match`, log da tabela vazia e textos da documentação).
- TDD: testes no commit 2d39d31, antes da implementação (bfc4b95); nos ajustes da revisão, testes no commit b533e5d, que falhou com o 412, o corpo com indent e a falta do log, antes da correção (08dd145).
- Validação: `pytest` com 779 testes passando e cobertura de 97,68%, `ruff`, `bandit`, `makemigrations --check` e `spectacular --validate --fail-on-warn` rodados localmente; resultado do CI (incluindo `testes-mysql`) no PR.
- Revisão humana: [revisão e recheck por AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/128#pullrequestreview-5924918697), com merge autorizado após os ajustes.
- Situação: mergeado na `develop`.

## #110 — `makemigrations --check` no CI do backend

- PR: [#131 — makemigrations --check no CI do backend](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/131).
- Ferramenta: Claude (Anthropic).
- Apoio: teste `test_models_e_migrations_estao_sincronizados` em `backend/tests/test_estrutura.py`, nota no plano de testes (seção 5.1) e PR de prova.
- TDD: o teste já passa na `develop` ("No changes detected"); a falha foi comprovada localmente mudando `Campus.nome` sem migration e no [PR de prova #130](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/130), fechado sem merge ([execução vermelha](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/43929798081): `testes` no teste novo e `testes-mysql` em "Conferir migrations pendentes").
- Validação: `pytest` com 780 testes passando e cobertura de 97,67%, `ruff` e `makemigrations --check` rodados localmente; resultado do CI no PR.
- Revisão humana: [revisão de Poviovsky](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/131#pullrequestreview-5925503890), aprovada com uma sugestão (falha sem o traceback do Django, com `pytrace=False`) e observações (duplicação intencional no `testes-mysql` e entrada da BE-08), aplicadas nos ajustes da revisão.
- Situação: ajustes da revisão aplicados; pronto para o merge.

## #121 — Formato de erro no 404, no 405 e no 500

- PR: [#132 — formato de erro no 404, no 405 e no 500, e API em pt-br](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/132).
- Ferramenta: Claude (Anthropic).
- Apoio: testes em `backend/tests/test_formato_de_erros.py`, traduções `nao_encontrado` e `metodo_nao_permitido` no tratador (`backend/config/excecoes.py`), `handler404` e `handler500` em JSON para `/api/`, `LANGUAGE_CODE = "pt-br"` e docstring de `backend/config/erros.py`; na revisão, `/api` sem a barra final, `path_info` nos handlers e aviso do `code=` no 404 de rota com parâmetro.
- TDD: testes no commit 2557cfe, antes da implementação (7b448c4). Na `develop`, o módulo nem é coletado (`ImportError` do `erro_500`, importado no topo); isolando esse import, 8 dos testes novos falham (404 e 405 sem `codigo`, `Http404` do Django, rota inexistente da API em HTML, 500 em HTML e 403 padrão em inglês). Nos ajustes da revisão, testes no commit 8c7345f, que falhou com o `/api` sem a barra e com a API num subcaminho, antes da correção (e37fa07).
- Validação: `pytest` com 791 testes passando (depois dos ajustes da revisão) e cobertura de 97,67%, `ruff`, `bandit`, `manage.py check`, `makemigrations --check` e `spectacular --validate --fail-on-warn` (contrato sem mudança, inclusive depois da troca para `pt-br`) rodados localmente; resultado do CI no PR.
- Revisão humana: [revisão de Poviovsky](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/132#pullrequestreview-5927752431), aprovada com duas sugestões no registro (o vermelho do commit `test` e esta situação) e observações (`get_object_or_404`, `/api` sem a barra, `path_info`), aplicadas nos ajustes da revisão.
- Situação: `pt-br` adotado e [registrado na #121](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/121#issuecomment-6929024596); ajustes da revisão aplicados.

## #123 — Limite de taxa no cadastro, no reenvio e no login

- PR: [PR #133](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/133).
- Ferramenta: Claude (Anthropic).
- Apoio: implementação a partir do guia da #123 e ajustes pedidos na revisão: testes em `backend/apps/cadastro/tests/test_limite_de_taxa.py`, `test_formato_de_erros.py` e `test_parametros.py`; `LimitePorIP` e `LimiteReenvioPorConta` (`apps/cadastro/limite_de_taxa.py`), `LimiteDeTaxaConfig`, tradução `throttled` → `limite_excedido`, `NUM_PROXIES` e `CACHES` (cache em banco) no `settings.py`, migration `0003_tabela_do_cache`, 429 no `openapi.yaml`, fixture `db` no teste de CSRF do login atrás do proxy, linhas do Anexo A e notas do C4 N4 4b e 4c. Na revisão: vaga do reenvio por conta gasta só quando o e-mail sai (`enviar_link` devolve se saiu), log quando o contador não é gravado (o `set` do `DatabaseCache` devolve `None` sempre, então a gravação é conferida lendo a chave de volta), IPv6 agrupado por /64, `MAX_ENTRIES` de 100 mil, fixture `cache_limpo` no `conftest.py`, testes do meio da janela e textos (formato do limite, mensagem do 429, `Retry-After` no 429 do login, `NUM_PROXIES` com o Caddy como único proxy).
- TDD: testes no commit ed4e659, antes da implementação (f83a4e7). Com só o `LimiteDeTaxaConfig` provisório (para o módulo importar), 32 dos testes novos falham: nenhuma rota dá 429, o `NUM_PROXIES` e o `CACHES` não existem, o `Throttled` sai como `{"detail": ...}` e o contrato não tem o 429. Nos ajustes da revisão, testes no commit e899935, antes da correção (3668dec): 8 falham (vaga gasta com o SMTP fora, `enviar_link` sem retorno, IPv6 sem agrupar, `MAX_ENTRIES` de 10 mil e falha de gravação sem log); os testes de "pedido normal não gera log de erro" passam ali e travam o falso alarme que conferir o retorno do `set` causaria.
- Validação: `pytest` com 857 testes passando (depois do recheck) e cobertura de 97,79%, `ruff`, `bandit`, `makemigrations --check` (sem mudança), `migrate` num banco novo (cria `cache_bandejao`) e `spectacular --validate --fail-on-warn` (diff de 16 linhas no PR, só nos três 429, e mais 2 na revisão, no 429 do login) rodados localmente; resultado do CI (incluindo `testes-mysql`) no PR.
- Revisão humana: revisão de AlvaroBento12 [Revisão de Álvaro Bento](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/133#issuecomment-6934287007), sem bloqueio, com dois ajustes pedidos (docstring do formato e vaga gasta na falha do SMTP) e cinco sugestões, todas aplicadas nos ajustes da revisão. A sugestão de conferir o retorno do `cache.set` foi aplicada com leitura de volta, porque o `set` do `DatabaseCache` devolve `None` mesmo quando grava. No recheck [recheck](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/133#issuecomment-6937500372), um ajuste: a leitura de volta conferia só se a chave existia, o que não pegava a falha a partir da 2ª gravação da janela (a linha antiga continuava lá). Agora confere se o horário do pedido chegou à lista, com 1 s de folga para pedidos simultâneos; testes no commit 909a8e0 (3 falham antes) e correção em 9cff7e6.
- Situação: números dos limites conforme a proposta do guia (seção 4.1), a confirmar com o grupo na #123.

## Skills — pr-review-toolkit e uso das skills

- PR: [#151 — Skills: pr-review-toolkit e uso das skills](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/151).
- Ferramenta: Claude (Anthropic).
- Apoio: cópia do plugin `pr-review-toolkit` (comando `review-pr` e seis agentes) para `SKILLS/pr-review-toolkit/`, atualização do `SKILLS/README.md`, criação do `SKILLS/USO-DAS-SKILLS.md`, renomeação de `SKILL(1).md` e `SKILL(2).md` para `SKILL.md` e inclusão do `README.md` e da pasta `references/` da `c4-architecture`, que faltavam no repositório (cópia do `softaworks/agent-toolkit`).
- TDD: não se aplica (só documentação, sem código).
- Validação: caminhos citados no `USO-DAS-SKILLS.md` conferidos no repositório; arquivos do plugin conferem com a versão 1.0.1 instalada.
- Revisão humana: [revisão de Poviovsky](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/151#pullrequestreview-5942574990), aprovada com ajustes (licença MIT da `c4-architecture`, link do PR e vírgula neste registro, convenção de commit de revisão, pasta `review-status` em minúsculas e aviso da dependência no `SKILLS/README.md`), aplicados nos ajustes da revisão.
- Situação: ajustes da revisão aplicados; aguardando nova revisão.

## BD-04 — Parâmetros do Anexo A

- PR: [#134 — Parâmetros do Anexo A](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/134). Issue: #90.
- Ferramenta: ChatGPT.
- Apoio: consulta dos requisitos e arquitetura, elaboração de testes, centralização das configurações, refatoração dos consumidores de cadastro e tratamento da revisão pelo CMD.
- TDD inicial: testes antes das implementações. Exemplos: fuso (`9a9b151` → `0339bb8`), horários (`293121a` → `1c9e19d`), login (`b1858d7` → `368e61f`), confirmação/exclusão de pendentes (`608dc1c` → `20e8b9b`) e parâmetros complementares (`1fe2daf` → `fdc1bce`).
- Validação inicial: após integrar a develop em `aaaeb0d`, SQLite com 844 testes aprovados e 1 ignorado, específico de MySQL. Cobertura de `apps`, incluindo branches, exibida como 98%; esse relatório não mede `config/`. Ruff check e format check aprovados.
- CI inicial: [Backend CI aprovado no commit 25e07d5](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/44001699240), incluindo SQLite, MySQL, lint e segurança.
- Revisão humana: [revisão inicial de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/134#issuecomment-6937768384) e [recheck do commit 7c7134e](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/134#issuecomment-6953993502). Os ajustes de código foram aceitos; restou a atualização deste registro antes do merge. Sugestões opcionais podem permanecer fora do PR; arquitetura acompanhada na #153.
- TDD da revisão: testes sem reload em `e667609`, com duas falhas pelos valores fixados no import; implementação em `4abd9b8`. Os 56 testes selecionados passaram após a correção.
- Outros ajustes: alias de validade removido em `360febc`, com 36 testes aprovados; regressões da virada do ano e bordas configuradas do login em `cf81770`, com 10 testes aprovados. Essas regressões passaram desde a inclusão, pois verificam comportamentos já existentes.
- Parâmetros pendentes: datas de término dos semestres sem entradas; precisão mínima e idade máxima da posição sem valores definidos. Nenhum valor foi inventado.
- Limites: disponibilizar parâmetros não implementa endpoints, agendamentos ou integração com o front-end. A mudança de fuso altera o comportamento das datas locais; a classificação do PR já foi corrigida para refletir isso.
- Arquitetura: ajustes da revisão reservados ao Álvaro, para acompanhamento em issue exclusiva da BD-04. Os arquivos de arquitetura não foram alterados nesta rodada.
- Validação após os ajustes da revisão e integração da develop em `440137c`: SQLite com 930 testes aprovados e 1 ignorado, específico de MySQL; cobertura de `apps`, incluindo branches, de 97,78% (não mede `config/`); Ruff check aprovado e 128 arquivos com formatação aprovada.
- Situação: ajustes aplicados e recheck registrado; [CI aprovado no commit 7c7134e](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/44117753566), incluindo MySQL. Arquitetura acompanhada separadamente na #153. Conferir os checks do último commit antes do merge.

## BE-09 — Check-in (`POST /api/checkins/`)

- PR: [#154 — BE-09: check-in](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/154). Issue: #136.
- Ferramenta: Claude (Anthropic), no Claude Code.
- Apoio: leitura da issue, do C4 N4 da Fila (4a) e da Gamificação (4a); testes da distância, da janela de horário, do `CheckinService` e do endpoint; implementação de `CheckinView`, `CheckinService`, `CheckinRepository`, `ConfirmacaoLocalizacaoService`, `DistanciaGeografica`, `Coordenadas`, `LocalizacaoRUConfig`, `JanelaCheckinValidator` e da versão mínima de `PontuacaoService.registrar_contribuicao`; 400 `dados_invalidos` no `openapi.yaml`; nota da BE-09 no C4 N4 da Fila.
- TDD: testes no commit 6769319, que falhou por falta dos módulos (`ModuleNotFoundError` de `apps.fila.distancia_geografica`), antes da implementação (9de4de8).
- Sabotagem manual: 14 defeitos colocados à mão nos módulos do check-in (raio `>` trocado por `>=`, confirmação desativada ignorada, borda do horário, horário em UTC, faixa de 15 min, data em UTC, tentativa não gravada, `IntegrityError` não convertida, aviso conferido dentro do `try`, centro do campus no lugar do centro do RU, entre outros). Quatro sobreviveram na primeira rodada: dois eram lacunas (data em UTC e centro do campus) e ganharam testes; os outros dois eram equivalentes (o savepoint redundante do repositório, que foi retirado, e o aviso conferido dentro do `try`, que não grava tentativa de qualquer forma).
- Validação: `pytest` no SQLite com 998 testes passando e 1 ignorado (específico do MySQL), cobertura de `apps`, incluindo branches, de 97,98%; `ruff check`, `ruff format --check`, `bandit`, `makemigrations --check` e `spectacular --validate --fail-on-warn` rodados localmente; resultado do CI (incluindo `testes-mysql`) no PR.
- Revisão humana: [revisão de Poviovsky](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/154#pullrequestreview-5945731158), com um pedido de mudança e sugestões.
- Ajustes da revisão: o teste de RI09 procura os dígitos da posição que cada caso envia (no `fora-do-raio` a latitude não era conferida; a sabotagem do revisor, um log da latitude no ramo "fora do raio", passou a ser pega), teste de que todo motivo de recusa tem mensagem, `tipoRefeicao` como `ChoiceField` (enum no `openapi.yaml`), `campus` como `PrimaryKeyRelatedField` e comentário sobre a `IntegrityError` no `CheckinRepository`. TDD: testes em 0ee7262, com o teste do enum falhando, antes da implementação (612e6b0). As perguntas de regra (RI03 por campus e check-in em dia sem RU) ficaram para o grupo decidir.
- Validação após os ajustes: `pytest` no SQLite com 1000 testes passando e 1 ignorado, cobertura de `apps` de 97,97%; `ruff`, `bandit`, `makemigrations --check` e `spectacular --validate --fail-on-warn` aprovados localmente.
- Situação: ajustes da revisão enviados; aguardando o CI do último commit e o recheck.

## #135 — Ajustes finais de arquitetura do BD-03

- PR: [#152 — CHECKs de CAMPUS no erDiagram e confirmacao_ativa na LocalizacaoRUConfig](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/152).
- Ferramenta: Claude (Anthropic), com a skill `c4-architecture`.
- Apoio: sugestões 3 e 4 da [segunda revisão do PR #129](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/129#issuecomment-6937610684): CHECKs de `raio_confirmacao_metros` e `raio_deteccao_metros` no erDiagram do Nível 4 do banco e `confirmacao_ativa` na lista de campos lidos pela `LocalizacaoRUConfig`, no Nível 4 da exposição do cardápio.
- TDD: não se aplica (só documentação).
- Validação: anotações conferidas com as constraints `campus_raios_nao_negativos` e `campus_confirmacao_ativa_exige_raio_positivo` do model e da migration `0003`, e com `LocalizacaoRUConfig.confirmacaoAtiva(campus)` do Nível 4 da Fila; diagramas dos dois documentos renderizados sem erro no Mermaid 10.9.3 (versão usada pelo docsify) e no 11.4.1.
- Revisão humana: [revisão de eusojj](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/152#pullrequestreview-5943164631), sem bloqueio, com um ponto importante e quatro sugestões. Aplicadas: `> 0 se confirmacao_ativa` no erDiagram e nomes das constraints na tabela de campos de `CAMPUS`. Sem mudança: o `classDiagram` da exposição do cardápio não tem `LocalizacaoRUConfig` (ela só aparece no Nível 4 da Fila, que já tem `confirmacaoAtiva`); o formato "descrição; CHECK" segue o restante do erDiagram; `Closes` é o padrão dos PRs do grupo.
- Situação: ajustes da revisão aplicados e `develop` integrada; aguardando nova revisão.

## #153 — Arquitetura da BD-04 alinhada à revisão do PR #134

- PR: [#155 — BD-04 alinhada à revisão do #134](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/155).
- Ferramenta: Claude (Anthropic), com a skill `c4-architecture`.
- Apoio: itens 3, 5, 9 e 11 da [revisão do PR #134](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/134#issuecomment-6937768384) e o recheck do commit `7c7134e`: `ParametrosCadastroConfig` completa no diagrama 4c, sem o `MAX_POR_HORA` do `SolicitacaoRedefinicaoTracker`; setas de `MatriculaValidator` (4a), `ConfirmacaoEmailService` e `ExclusaoCadastroPendenteJob` (4b) para a configuração; acesso por instância a `duracao_segundos` e `url_pagina`, sem `reload`; nota do alias `VALIDADE_DO_LINK` removida; separação entre `ParametrosLeitorConfig` e `FonteCardapioConfig` no N3 e no N4c do Leitor; Bandeja de Ouro "fora do escopo atual por decisão do backlog" no N3; linha da BD-16 no backlog alinhada a essa separação.
- TDD: não se aplica (só documentação).
- Validação: diagramas e notas conferidos com `backend/config/parametros.py` e com os consumidores na `develop` (`0343362`); os 8 diagramas dos três documentos renderizados sem erro no Mermaid 10.9.3 (versão usada pelo docsify) e no 11.4.1. O diagrama 4c de Cadastro já não renderizava na `develop` (o `;` no rótulo `abrir(), no POST; encerrarAtual(), no DELETE`); o `;` virou ", e".
- Revisão humana: [revisão de Poviovsky](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/155#pullrequestreview-5947760372), com um pedido de mudança e duas sugestões, e [aprovação](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/155#pullrequestreview-5956708152) depois dos ajustes.
- Ajustes da revisão (08e8406): `ParametrosCadastroConfig` e a seta do `MatriculaValidator` retiradas do 4a de Cadastro, que voltou ao limite de 20 elementos (o ano mínimo segue nas notas e na tabela de parâmetros); seta `SessoesDaConta ..> ParametrosSessaoConfig` tracejada no 4c, com a nota de que quem aplica a duração é o Django (`SESSION_COOKIE_AGE`); nota no Leitor 4c de que as classes entram na BE-12 e de que a convenção cheia/tracejada do Cadastro 4c não vale ali. [Resposta à revisão](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/155#issuecomment-6978749760).
- Validação após os ajustes: os 8 diagramas dos três documentos passam no `mermaid.parse` do Mermaid 10.9.3, sem erro.
- Situação: revisão aprovada; pronto para o merge.

## BD-05 — Docker e publicação

- PR: [#157 — BD-05: Docker e publicação](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/157).
- Ferramenta: Claude (Anthropic).
- Apoio: `backend/Dockerfile` e `entrypoint.sh` (Gunicorn, espera do MySQL, `migrate` e `collectstatic`), `requirements-prod.txt`, `frontend/Dockerfile` (build do PWA na imagem do Caddy), `Caddyfile`, `docker-compose.yml`, `STATIC_ROOT` no `settings.py`, instruções em `docs/deploy/deploy-producao.md` e primeiro deploy na VM.
- TDD: não se aplica (infraestrutura de deploy, sem código de aplicação); os testes de settings e e-mail ficam no PR da dupla do banco.
- Validação: build do PWA com `VITE_USE_MOCK=false`, `collectstatic` e `check --deploy` em modo produção e `ruff` locais; na VM, `docker compose config`, `docker compose up -d --build`, PWA, `/api/campi/`, `/admin/` e `/static/` respondendo por HTTPS com certificado do Let's Encrypt, e teste de reboot com os três containers voltando sozinhos.
- Revisão humana: [revisão de eusojj](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/157#pullrequestreview-5966561757), com 3 pontos importantes e 7 sugestões.
- Ajustes da revisão: senha do root do MySQL num `.env.db` só do container `db`; healthcheck do backend, com o Caddy esperando por ele; prazo de 60 s por relógio no `entrypoint.sh`, que mostra o último erro do banco; cabeçalhos de segurança no PWA e no `/static/`; `.env.db`, `staticfiles/` e os caches do ruff e do pytest no `.gitignore`; lista completa das variáveis no guia de deploy, `/api/campi/` na conferência, certificado pedido na subida e aviso sobre a troca de senhas; nomes dos recursos da Azure retirados do guia. O `/admin/` público e o SSH aberto foram para a [#158](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/158); o backup já é a BD-15 do backlog.
- Validação dos ajustes: a VM passou a rodar a própria branch do PR; `docker compose config` e `up -d --build`; backend `healthy` e sem o `MYSQL_ROOT_PASSWORD` no ambiente; as mesmas respostas por HTTPS; cabeçalhos de segurança no PWA, no `/static/` e na API, sem duplicar os do Django.
- Segunda revisão: [aprovação de eusojj](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/157#pullrequestreview-5967539868), com 7 sugestões. Aplicadas a 1 e da 3 à 6: o `entrypoint.sh` confere que o Django usa o MySQL (a mesma checagem do CI) antes de tudo; cada tentativa de conexão tem `timeout` de 10 s e mostra a última linha do erro; `printf` no lugar do `echo` do dash; e o guia ganhou o `--force-recreate db` e a migração do `MYSQL_ROOT_PASSWORD` de um `.env` antigo. A 2 (healthcheck por HTTP) e a 7 (`lb_try_duration` no Caddy) ficaram para depois.
- Validação da segunda revisão: na VM, backend `healthy`; com `DB_ENGINE` vazio ou `sqlite`, o backend para na hora com a mensagem do MySQL; com host e senha errados, cada tentativa mostra o motivo e o backend desiste no prazo.
- Atualização com a `develop` (FE-01, #119): o `apiClient` passou a ligar o simulado só no servidor de desenvolvimento, então o `VITE_USE_MOCK` saiu do `frontend/Dockerfile` (`d24f27a`). Validação: o build sem a variável não leva o código do simulado; na VM, o PWA reconstruído responde, e o `/api/sessao/` devolve 401 sem login, vindo da API real.
- Situação: aprovado; sugestões da segunda revisão aplicadas e branch atualizada com a `develop`.

## ADR 0015 — Permissões de agentes de IA

- PR: [#156 — ADR 0015: permissões de agentes de IA no repositório](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/156).
- Ferramenta: Claude (Anthropic).
- Apoio: commit da ADR 0015 e das linhas no `docs/_sidebar.md` e no `README.md`, abertura do PR e ajustes da revisão: decisão reescrita (sem commit ou push direto na `main` e na `develop`, merge por um integrante depois da revisão de alguém diferente de quem operou o agente, force-push incluído, branches de trabalho fora da regra), status de volta para "Proposta", data do PR com a da redação entre parênteses, Contexto apoiado na Definition of Done, argumento da alternativa alinhado à ADR 0013, referências trocadas pelas que tratam do tema e ponto em aberto sobre "Require approvals".
- TDD: não se aplica (só documentação).
- Validação: links do sidebar e do README conferidos; afirmações da ADR conferidas com a ADR 0013, o `backlog.md` §1.4, o `plano-de-testes.md` §3.10 e o README (Gitflow).
- Revisão humana: [revisão de eusojj](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/156#pullrequestreview-5967413548), com pedido de mudanças, e [resposta à revisão](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/156#issuecomment-6999016626).
- Proteção da `main`: a `main` não tinha proteção nenhuma. Em 2026-11-19, a pedido de AlvaroBento12, o agente aplicou nela, pela API do GitHub, as mesmas regras da `develop` (PR obrigatório, os 4 jobs do CI verdes, branch atualizada, sem force-push e sem exclusão, 0 aprovações, sem valer para administradores), e a ADR passou a descrever a proteção das duas branches.
- Segunda revisão: [aprovação de eusojj](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/156#pullrequestreview-5969631334), com 3 pontos antes do merge e 4 sugestões. Aplicados os 3 pontos e as sugestões 4 e 5: PR #156 citado no lugar de "neste PR"; exceção dos administradores nas Consequências; status "Aceita"; mutação descrita no futuro, porque ainda não há job de mutação no CI, e sem o trecho de documentação, que a ADR 0013 e o §3.10 não citam; a ADR fixa o mínimo para o trabalho com agentes sem dispensar a DoD. As sugestões 6 (configurações do repositório) e 7 (redação) ficaram de fora.
- Situação: revisão aprovada; pronto para o merge. A decisão sobre "Require approvals" fica para a equipe.

## BD-05 — Banco, settings de produção e e-mail

- PR: [#203 — feat(banco): MySQL, usuários, settings de produção e e-mail (BD-05)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/203).
- Ferramenta: Claude (Anthropic).
- Apoio: `db/conf.d/bandejao.cnf` (`utf8mb4` e `READ-COMMITTED`), `db/init/10-usuarios.sh` (usuário da aplicação com permissões mínimas, papel `equipe_moderacao` e primeiro usuário da equipe), variáveis `DJANGO_*` no `settings.py` com `DJANGO_ALLOWED_HOSTS` obrigatório em produção e parada na subida com os nomes antigos, `.env.example`, `pytest.ini`, CI, `.gitattributes` e seções Banco e E-mail no guia de deploy; decisão de não exigir TLS na conexão com o banco registrada no PR.
- TDD: testes antes do código (`4f41971` antes de `7b09297`): settings lidos do ambiente, envio pelo SMTP do Brevo com `smtplib` simulado e conferência do `.cnf` e das permissões do script.
- Validação: `pytest` local com 1026 testes passando (1 pulado), `ruff check` e `ruff format --check`, `manage.py check` e `check --deploy` com o ambiente de produção; script de usuários conferido com `sh -n` e com o `mysql` simulado.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/203#issuecomment-7016721088), sem bug bloqueante. Ajustes aplicados com TDD (testes no commit `test(banco)` antes do `fix(banco)`): erro do `mysql` no script sai com status 1 e mensagem; `REVOKE` também com o `_` escapado e usuário e banco escapados no SQL; `EMAIL_BACKEND` diferente do SMTP e `DEFAULT_FROM_EMAIL` faltando param a subida em produção; `SHOW GRANTS` obrigatório depois do deploy no guia; ADR da criptografia corrigida (é o item do backlog); aviso do `DELETE` x `RemoverContaCommand`; comentários desatualizados; testes do script com um `mysql` falso, de `DJANGO_DEBUG`, de vários nomes antigos e de nome antigo vindo do `.env`, e meta-teste das variáveis do conftest. Ficou para depois: rodar o CI MySQL com o usuário restrito.
- Validação na VM (19/11, guiada pelo Claude, comandos rodados por AlvaroBento12): `.env` com os nomes `DJANGO_*` e o `DEFAULT_FROM_EMAIL`, `.env.db` com o usuário da equipe; script de usuários rodado à mão (status 0); `SHOW GRANTS` sem `ALL PRIVILEGES` no `DB_USER`, papel `equipe_moderacao` no usuário da equipe e `READ-COMMITTED`; `migrate` com o usuário restrito; `check --deploy` só com W004 e W008; `sendtestemail` pelo Brevo recebido. O `Ssl_cipher` da conexão do backend veio vazio (sem TLS), dentro do que a ADR 0008 considera suficiente; a correção do guia para registrar isso está no [#210](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/210).
- Situação: mesclado em 19/11 e validado na VM.

## BD-16 — Origem do cardápio por campus

- Issue: [#161](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/161). PR: [#162 — origem do cardápio por campus](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/162).
- Ferramenta: Claude (Anthropic).
- Apoio: colunas `rotulo_pagina_ru` e `prefixo_arquivo_pdf` em `CAMPUS` (NOT NULL, UNIQUE), tabela `FONTE_CARDAPIO` (UNIQUE por campus e semana, `ON DELETE CASCADE` no campus), migration `cardapio.0004_origem_cardapio_bd16` com o preenchimento dos campi existentes, fixture `campi` com os rótulos e prefixos do Anexo A, ajuste dos helpers de teste que criam campus e documentação (Nível 4 do banco e README das fixtures), conforme a ADR 0014.
- TDD: testes no commit `92c2f6a`, antes da implementação; falharam na coleta porque `FonteCardapio` ainda não existia.
- Validação local (SQLite): `pytest` com 1012 testes aprovados e 1 ignorado (específico do MySQL), cobertura de 97,94% (mesmos números depois dos ajustes da revisão); `ruff check`, `ruff format --check` e `makemigrations --check` sem achados. Migration no MySQL: job `testes-mysql` do PR.
- Checklist do Plano de Testes (3.10): os testes cobrem os valores do Anexo A, as duas UNIQUE de `CAMPUS`, a UNIQUE e o CASCADE de `FONTE_CARDAPIO` e a data migration com os 5 campi e com um campus fora do Anexo A.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/162#pullrequestreview-5975331117), aprovando a implementação e pedindo a resolução do conflito neste arquivo com o #157.
- Ajustes da revisão: a `develop` foi trazida para a branch e as duas seções foram mantidas; a reserva da migration para campus fora do Anexo A passou a ser `sem-rotulo-<id>` e `sem-prefixo-<id>` (teste em `cb46283`, correção em `f1a40df`; o caso do teste, um "Ceilandia" sem acento, falhava no MySQL já no UNIQUE de `nome`, por causa da collation, e foi trocado em `5f87d02` por um campus "Fazenda" ao lado da FAL, que colide com o prefixo do Anexo A nos dois bancos com a reserva antiga, conferido localmente); o Nível 4 do banco registra que a UNIQUE é exata no SQLite e segue a collation no MySQL.
- Segunda revisão: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/162#pullrequestreview-5979055969), que confirmou os ajustes e apontou um novo conflito neste arquivo com o #156 (ADR 0015). A `develop` foi trazida de novo, com as duas entradas mantidas.
- Aprovação: [aprovação de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/162#pullrequestreview-5986095373). Depois dela, a `develop` recebeu o #203 (BD-05 do banco), e a branch foi atualizada de novo, com as entradas mantidas.

## BD-10 — Índices da previsão e do ranking no MySQL

- Issue: [#150](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/150). PR: [#160 — índices da previsão e do ranking no MySQL](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/160).
- Ferramenta: Claude (Anthropic).
- Apoio: teste `backend/tests/test_indices_bd10.py` (dados de teste em volume, `ANALYZE` e `EXPLAIN` das consultas de previsão de pico, espera estimada e ranking nos dois bancos), passo "EXPLAIN dos índices (BD-10)" no job `testes-mysql`, documento `docs/arquitetura/banco-de-dados/indices-bd10.md` com os planos e as regras para a BE-15 e a BE-17, referência no Nível 4 do banco e nota no plano de testes.
- TDD: teste no commit `0a4fd90`, antes da documentação e do passo do CI. Os índices já existiam desde a BD-01, então o vermelho foi comprovado localmente com uma migration de prova (descartada) que remove os dois índices: os três testes de plano falharam (índice de `data` na previsão e UNIQUE de pontos no ranking).
- Validação local (SQLite): `pytest` com 1005 testes aprovados e 1 ignorado (específico do MySQL), cobertura de 97,97%; `ruff check` e `ruff format --check` sem achados.
- Achado no MySQL 8.4 (CI): a previsão usou o índice desde a primeira execução, mas o ranking com join não usava `pontos_semestre_ranking_idx` (lia todas as contas e ordenava em arquivo temporário). Um teste de diagnóstico temporário (commits `e88e6e8` e `d8c3643`, removido depois) comparou join, `EXISTS`, `IN`, histogramas, dicas de otimizador e `EXISTS` dentro de `CASE`. Só o `EXISTS` dentro de `CASE`, sem `select_related`, usa o índice só com o ORM; a consulta do teste e as regras para a BE-17 passaram a ter essa forma (`410de07`).
- Correção do teste no MySQL (`be9d85f`): o `bulk_create` não devolve o id das contas no MySQL, e a fixture passou a recarregá-las do banco.
- Validação no MySQL: planos da [execução 44466578120](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/44466578120) (`410de07`, 1007 testes aprovados, contando o diagnóstico temporário) no `indices-bd10.md`; depois da remoção do diagnóstico, [execução 44467642301](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/44467642301) (`b0eab3b`) com 1006 testes aprovados no `testes-mysql`.
- Checklist do Plano de Testes (3.10): os testes conferem o índice escolhido e também o resultado das consultas, para o plano não ser de uma consulta vazia ou diferente da previsão e do ranking.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/160#pullrequestreview-5975589822), sem bloqueio para o merge, com três pontos a melhorar e três sugestões.
- Ajustes da revisão (`394382b`): o teste do ranking compara a consulta com o top 10 calculado em Python, com `atualizado_em` embaralhado e um empate no topo fora da ordem dos ids (um desempate por id ou uma elegibilidade que descarte contas faz o teste falhar, conferido localmente); o ranking no MySQL também não pode ter `Using temporary`; o parse do plano do SQLite aceita `SEARCH TABLE`; o passo do EXPLAIN só roda se os testes do MySQL rodaram; os números deste registro foram corrigidos. A `develop` foi trazida para a branch para resolver o conflito neste arquivo com o #157.
- Segunda revisão: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/160#pullrequestreview-5979299475), que confirmou os ajustes e apontou um novo conflito neste arquivo com o #156 (ADR 0015). A `develop` foi trazida de novo, com as duas entradas mantidas, e a sugestão opcional foi aplicada: o teste do ranking busca os usuários elegíveis numa consulta só, no lugar de uma consulta por linha.
- Aprovação: [aprovação de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/160#pullrequestreview-5986084888), no `f0af2b5`. Depois dela, a `develop` recebeu o #203 (BD-05 do banco), e a branch foi atualizada de novo, com as entradas mantidas.
- Depois do merge do #162 (BD-16): a `develop` foi trazida de novo, com a entrada da BD-16 antes desta, e `_criar_campi` passou a preencher `rotulo_pagina_ru` e `prefixo_arquivo_pdf`, as colunas UNIQUE que a BD-16 criou no `Campus`.
- Situação: aprovado; pronto para o merge.

## BE-20 — Login com e-mail institucional

- PR: [#204 — BE-20: login com e-mail institucional e senha](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/204). Issue: #201.
- Ferramenta: Claude (Anthropic).
- Apoio: a partir do guia da BE-20, testes do login, do reenvio, do `ContaRepository.buscar_por_email`, dos serializers e do limite de taxa com `emailInstitucional`; implementação de `buscar_por_email` (no lugar de `buscar_por_identificador`), da normalização e da conferência de domínio no `LoginService` (`EmailInstitucionalValidator`, ADR 0002), de `conta_para_reenvio(email=..., token=...)`, das mensagens do 422 e do 401 genérico (`config/excecoes.py`, troca aprovada por AlvaroBento12) e das descrições do `extend_schema`; `openapi.yaml` regerado.
- TDD: testes no commit 0117583, com 103 testes falhando e 6 erros antes da implementação (corpos ainda com `matriculaSiape` no código e `buscar_por_email` inexistente).
- Validação: `pytest` no SQLite com 1029 testes passando e 1 ignorado (específico do MySQL), cobertura de `apps`, incluindo branches, de 97,99%; `ruff check`, `ruff format --check`, `bandit`, `makemigrations --check` (sem migration) e `spectacular --validate --fail-on-warn` aprovados localmente; diff do `openapi.yaml` só em `POST /api/sessao/` e `POST /api/reenviar-confirmacao/`; resultado do CI (incluindo `testes-mysql`) no PR.
- Revisão humana: revisão de AlvaroBento12 no PR #204, sem bug no código de produção, com dois pontos antes do merge (marcadores deste registro e trava do login sem teste) e sugestões.
- Ajustes da revisão: marcadores deste registro preenchidos; testes da trava (`select_for_update` pedido pelo `LoginService` na linha da conta, e só com `travar=True` no `buscar_por_email`); no reenvio com `emailInstitucional` e `token`, o token passa a ser tentado quando o e-mail não acha conta (a resposta continua sempre 200); testes de log do login e do reenvio procurando qualquer `@` (estudante, professor e e-mail de fora, inclusive com falha do SMTP); reenvio com e-mail só de espaços ou com mais de 254 caracteres; conta inexistente `@unb.br` com a mesma resposta da senha errada. Saiu o teste com `hasattr` do `buscar_por_identificador`. `IdentificadorInvalidoError` e `MENSAGEM_IDENTIFICADOR` mantêm o nome, como o guia decidiu. O 500 do reenvio como oráculo de conta pendente já existia antes do PR e ficou registrado na resposta à revisão, para uma issue separada.
- TDD dos ajustes: testes no commit 98ca6f2, com 2 testes falhando (token ignorado no reenvio com os dois campos) antes da implementação. Os testes da trava já passavam, porque a trava existe; sabotagem manual confirmou que eles pegam a regressão: sem o `if travar:`, sempre com trava e com `travar=False` no `LoginService`, cada caso derrubou de 1 a 2 testes.
- Validação após os ajustes: `pytest` no SQLite com 1038 testes passando e 1 ignorado, cobertura de `apps` de 98,08%; `ruff`, `bandit`, `makemigrations --check` e `spectacular --validate --fail-on-warn` aprovados localmente; o `openapi.yaml` só mudou na descrição do `ReenvioConfirmacaoEntradaRequest`.
- Situação: aprovado por AlvaroBento12 no recheck, com CI verde (incluindo `testes-mysql`); o 500 do reenvio como oráculo ficou na #205; merge aguardando a FE-03 (#101).

## FE-03 — Sessão ao abrir o app e login por e-mail institucional

- Issue: [#101](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/101). PR: [#207 — FE-03: authStore e telas de conta](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/207).
- Ferramenta: Claude (Anthropic).
- Apoio: `carregarSessao()` no `authStore` (`GET /api/sessao/` ao abrir o app, com tempo limite de 3 s e controle por geração para respostas atrasadas), guardas do router reunidos em `instalarGuardas`, opção `avisarSessaoPerdida` no `apiClient`, login e reenvio pelo e-mail institucional nas telas, na store e no servidor simulado (contrato do #204, BE-20, #201) e testes do fluxo 4b com as telas montadas. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: cada `feat`/`fix` veio depois de um commit `test`: `7363c2b` (sessão e fluxo 4b), `a75afdb` (tempo limite), `860c009` (e-mail institucional), `c1d610e` (guardas, log e geração) e `2822f07` (reenvio no login). Os testes novos falharam antes da implementação, e uma sabotagem manual (tirar a geração do `limpar`, tirar a checagem da geração e pôr o limite em 0) derrubou pelo menos um teste em cada caso.
- Validação: `npm run test:ci` com 191 testes passando e cobertura de 85,71% das linhas e 74,39% dos ramos; `npm run lint:ci` sem achados; `npm run build` sem erro.
- Revisão humana: duas revisões de AlvaroBento12 no PR #207 (tempo limite da sessão, sincronia com o #204, guarda ligado no router do app, log no boot, geração no login, testes da geração e do RI09, comentários) e o comentário depois do merge do #204.
- Situação: ajustes das duas revisões aplicados; aguardando o recheck e o teste contra o backend real da `develop`.
 
 ## BD-05 — Registro da validação em produção

- Issue: [#91](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/91). PR: [#211 — docs(deploy): validação em produção e loaddata](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/211).
- Ferramenta: Claude (Anthropic).
- Apoio: seção "Validação em produção (20/11/2026)" no `docs/deploy/deploy-producao.md` e o passo do `loaddata campi marcadores` depois do primeiro deploy, além do roteiro dos comandos rodados na VM (estado dos serviços, HTTPS, porta 3306, permissões dos `.env` e reinício).
- TDD: não se aplica (só documentação).
- Validação: comandos rodados por Luís na VM em 20/11: serviços `Up` (`db` e `backend` `healthy`), `HTTP/2 200`, `www` com `301`, 3306 recusada de fora, `.env` e `.env.db` com `600`. `/api/campi/` devolvia `[]` antes do `loaddata` e passou a listar os 5 campi. Depois do `sudo reboot`, os três serviços voltaram sozinhos e a API continuou com os dados. Teste do IP real atrás do Caddy (`NUM_PROXIES = 1`): de uma rede (casa), o 11º pedido a `/api/reenviar-confirmacao/` deu 429 (limite de `10/hour` por IP); de outra rede (a própria VM, com IP público diferente), o pedido seguinte deu 200. Cada IP é contado separado, como pediu o Poviovsky no #91.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/211). Ajustes aplicados: caractere invisível nas cercas, nome e região da VM fora do guia, `loaddata` no passo 3 e conferência da API pela lista dos 5 campi, número do PR, aviso de que o `loaddata` só roda na primeira subida e nome exato da entrada do AI-USAGE citada no guia.
- Situação: PR aberto; aguardando o merge do #210 (a entrada da BD-05 citada no guia vem dele) e o recheck de AlvaroBento12.

## DOC-12 — Login com e-mail institucional e senha

- Issue: [#202](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/202). PR: [#208 — DOC-12: login com e-mail institucional e senha](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/208).
- Ferramenta: Claude (Anthropic).
- Apoio: levantamento dos trechos que citavam o login por matrícula/SIAPE, redação da ADR 0016 e das notas nas ADRs 0002, 0007 e 0008, e atualização de requisitos (RF02.2, RF03, RF04.1, RN01, L16, Anexo A), Visão, glossários, aviso de privacidade, backlog, README e C4 (Cadastro N4, banco N4 e front).
- TDD: não se aplica (só documentação).
- Validação: os 16 diagramas Mermaid dos três C4 alterados renderizam sem erro no `mmdc` (Mermaid CLI, Mermaid 11.16.1); o site usa o Mermaid 10 pelo Docsify, e a sintaxe é a mesma dos blocos que já existiam. Uma varredura confirmou que nenhum documento descreve o login por matrícula/SIAPE, a não ser como comportamento do MVP. Os nomes conferem com o código da `develop`, onde já estão a BE-20 (#204) e a FE-03 (#207).
- Revisão humana: duas revisões de AlvaroBento12 no PR #208 (sobras no `README.md` e no `CONTEXT.md`, login que confere só o domínio, reenvio sem conferir o domínio, ADR 0016 aceita, aviso de privacidade, selos de release, Anexo B, Visão 5.1, backlog e este registro).
- Ajustes da revisão: `develop` trazida para o branch; sobras corrigidas e ADR 0016 na lista do `README.md`; RF03.1, ADR 0016, ADR 0002 e C4 dizem que o login confere só o domínio; reenvio documentado (e-mail fora do padrão não acha conta; com e-mail e token, vale o e-mail); `contaParaReenvio(email, token)`; nota sobre o nome `IdentificadorInvalidoError`; ADR 0016 aceita; selos *(Release 2)* no RF03.1 e no RF04.1, regra do login do MVP de volta à RN01 e ADR 0016 em ordem nas referências; Visão 5.1 com o login do MVP por matrícula/SIAPE; §11 do aviso de privacidade separando mudança de finalidade de ajuste, com o "revisado em 2026-11-19" no topo, sem nova ciência.
- Situação: ajustes aplicados; aguardando o recheck.

## BE-11 — Cardápio

- Issue: [#138](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/138). PR: #214 — BE-11: `GET /api/cardapio/` com RN05 e filtros.
- Ferramenta: Claude (Anthropic).
- Apoio: a partir do guia da BE-11 (21/11/2026), testes e implementação de `DietaSelecionada`, `FiltroDietaService`, `FiltroMarcadorService`, `HorarioRefeicaoResolver` (RN05 da R2, horários lidos do `HorariosRefeicaoConfig`), `SemanaCardapioResolver` e `Semana` (semana vigente pela `FonteCardapio`), `RefeicaoRepository` (só leitura, com prefetch de categorias, pratos e marcadores), `CardapioQueryService` e `CardapioView` (validação e 400 `parametros_invalidos`), além dos objetos de resposta (`CardapioFiltrado`, `CategoriaFiltrada`, `PratoFiltrado`, `StatusCardapio`) e da nota de implementação no C4 4a (`c4-nivel-4-exposicao-cardapio.md`). O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- TDD: cada `feat` veio depois de um commit `test` com os testes da etapa falhando (`ImportError` nas seis primeiras etapas; 53 testes falhando na da view, que ainda devolvia 501). A sequência foi conferida commit a commit: o arquivo de teste novo falha no commit `test`, e os testes do app `cardapio` passam no `feat` seguinte.
- Sabotagem manual (módulo crítico): 23 alterações, em 14 grupos de regras (dietas permitidas, `all` por `any`, categoria vazia, filtro desativado com alérgenos indisponíveis, início e fim do horário, refeição encerrada, intervalo da semana, próximo dia com serviço, conferência da `FonteCardapio`, ordem do dia pedido, item vazio e nome desconhecido em `marcadores`, dia fora da semana, campus não numérico). Na primeira rodada, uma sobreviveu (o dia pedido com `semana` e sem `dia`): o teste foi corrigido no commit `test` da etapa, e as 23 passaram a derrubar ao menos um teste.
- Validação local (SQLite): `pytest` com 1284 testes aprovados e 1 ignorado (específico do MySQL; eram 1102 na `develop` em `9ef7f90`), cobertura de `apps` (com branches) de 98,31%, e 100% nos módulos novos; `ruff check`, `ruff format --check`, `bandit -lll`, `makemigrations --check` e `spectacular --validate --fail-on-warn` aprovados. O `openapi.yaml` gerado é idêntico ao do repositório (contrato sem mudança). `semgrep`, `pip-audit` e `testes-mysql` ficam com o CI.
- Checklist do Plano de Testes (3.10): toda asserção é sobre o resultado; os valores esperados saem do RF08, do RF09, da RN05 e do Anexo A (tabela 9.2 do guia); nenhum mock da própria unidade (só o relógio, e um resolvedor de semana falso no teste da conferência da `FonteCardapio`); um teste garante que o resolver usa a mesma janela do `JanelaCheckinValidator` no início e no fim de cada refeição.
- Revisão humana: revisão de AlvaroBento12 no PR #214, com o pr-review-toolkit: três pontos antes do merge (parâmetro repetido ou com nome errado ignorado em silêncio, 500 com datas nos extremos do calendário e `leitura_falhou` publicado com o filtro de marcador ativo), seis médios e sugestões.
- Ajustes da revisão: 400 para parâmetro fora dos seis do contrato (ex.: `marcador`, `marcadores[]`) ou repetido, e para `semana` ou `dia` fora de 2000-01-01 a 2099-12-31; refeição com `leitura_falhou` sai `nao_publicado`; próximo dia com serviço buscado em até 7 dias; avisos no log para refeição sem a linha da `FonteCardapio` e para categoria com dietas misturadas; descrições do OpenAPI de `semana`, `dia`, `marcadores` e do 400 (`openapi.yaml` regerado, só descrições); diagrama do C4 4a com as assinaturas do código e a classe `RefeicaoPadrao`, e a nota com as decisões sobre `semana` (qualquer data, só escolhe o dia), semana cruzada pelo item 5 da RN05 e refeição pedida num dia sem serviço; comentários corrigidos. Novos testes das bordas apontadas (`dia_pedido` no início e no fim da semana, `dia` em `semana - 1`, `semana`, `semana + 6` e `semana + 7`, UTC no serviço e em `refeicao_terminou`, refeição pedida em semana não publicada). Ficaram para o autor decidir as sugestões de tipos (`tuple`, `TipoRefeicao`, `@property`) e a consulta dupla da `FonteCardapio`, explicada no docstring de `_publicado`.
- TDD dos ajustes: três pares `test` → `fix`, com 18, 3 e 2 testes falhando antes de cada correção, conferidos commit a commit. Sabotagem das regras novas: 11 alterações, e todas derrubam ao menos um teste (na primeira rodada, o aviso de "refeição sem `FonteCardapio`" com a condição trocada por `True` sobreviveu; entrou um teste da refeição pedida sem nada no banco). As 23 sabotagens da primeira rodada continuam derrubando testes.
- Validação após os ajustes: `pytest` com 1330 testes aprovados e 1 ignorado, cobertura de `apps` de 98,34%; `ruff`, `bandit -lll`, `makemigrations --check` e `spectacular --validate --fail-on-warn` aprovados; o diagrama 4a renderiza no `mmdc`.
- Situação: ajustes da revisão aplicados; aguardando o recheck de AlvaroBento12 e o combinado com o front na #144 sobre como a tela vai saber quais dias e refeições existem na semana (seção 7 do guia).

## FE-06 — Deploy do M2 com BD e BE

- Issue: [#142](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/142). PR: [#215 — FE-06: build de produção sem o simulado e roteiro do deploy do M2](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/215).
- Ferramenta: Claude (Anthropic).
- Apoio: função `deveUsarSimulacao` no `apiClient` (regra do servidor simulado separada numa função, para ser testada), com o teste antes do código, e a seção "Deploy do M2 (FE-06)" no `docs/deploy/deploy-producao.md`, com a checagem antes de subir e o roteiro de ponta a ponta da BD-08 (#148). Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: o commit `test` (`f08b394`) vem antes do `feat` (`9c9f48f`); nele, os 5 casos de `deveUsarSimulacao` falhavam porque a função ainda não existia.
- Validação: `npm run test:ci` com 376 testes passando (cobertura de 90,27% de linhas / 81,41% de ramos), `npm run lint:ci` sem achados e `npm run build` sem erro, no PC da autora. O deploy e o roteiro em produção são feitos na VM pela equipe, e o resultado fica na #142 e na #148.
- Revisão humana: Álvaro Bento revisou o PR #215; os ajustes pedidos (passo 8 do roteiro, texto da garantia do build sem o simulado, link do PR e números nesta entrada) e as sugestões (passo do RI09, branch pelo nome, caso `'FALSE'` no teste, estilo da doc) foram aplicados.
- Situação: aguardando nova revisão.

## FE-07 — CampusView e rotas do campus

- Issue: [#143](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/143). PR: [#216 — FE-07: CampusView e rotas do campus](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/216).
- Ferramenta: Claude (Anthropic).
- Apoio: campus pelo `id` inteiro do `GET /api/campi/` (lista no `cardapioStore`, campus lembrado inteiro na `preferenciasStore`, com o nome antigo convertido no id), rotas `/`, `/campus` (`SeletorCampus`), `/campus/:campusId` (`CampusView`) e redirecionamentos de `/cardapio`, `/cardapio/:campusId` e `/fila`, `CardapioView` e `FilaView` como seções da `CampusView`, `AvisoExecutivo`, `RefeicaoEncerrada`, `CheckinBotao` com o campus da tela e a refeição selecionada, login levando à tela do campus (RF03.4) e servidor simulado com o `GET /campi/`. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: o commit `test` (`ed37de6`: roteamento, tela com uma seção falhando, check-in com a refeição de quando o fluxo começou, stores) vem antes do `feat` (`e66b20a`). O `fix` `b1bdbb8` veio depois, com o teste junto: o redirecionamento sem campus levava o `campusId` e o vue-router avisava `Discarded invalid param(s)`.
- Revisão humana: Álvaro Bento revisou o PR #216. Ajustes aplicados, com os testes antes do código:
  - o `CheckinBotao` descarta o fluxo ao sair da tela, e o POST não sai quando a refeição encerra durante o GPS;
  - "Fila" rola até a seção também com a tela já aberta;
  - `/cardapio/<nome antigo>` abre aquele campus (e outro valor cai no 404), e a preferência antiga vira o id;
  - falha no `GET /api/campi/` aparece no cabeçalho com "Tentar novamente", o `AvisoExecutivo` vai pelo id e o check-in espera a lista confirmar o campus;
  - o 404 do cardápio vira "Campus não encontrado", e o campus lembrado que saiu do banco é esquecido;
  - `carregandoCampi`, a resposta de `/campi/` validada, erro e carregamento do cardápio por campus e a hora da tela atualizada a cada 30 s;
  - testes do `SeletorCampus` e de `idDeCampusValido` (`'01'` passou a ser recusado), "Usar minha localização" no cabeçalho da tela do campus e o C4 atualizado.
- Validação: `npm run test:ci` com 477 testes passando (cobertura de 90,74% de linhas / 82,9% de ramos), `npm run lint:ci` sem achados e `npm run build` sem erro, no PC da autora.
- Situação: aguardando nova revisão.

## BD-11 — Retenção de 4 semanas no app fila

- Issue: [#163](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/163). PR: [#220 — feat(banco): retenção de 4 semanas no app fila (BD-11)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/220).
- Ferramenta: Claude (Anthropic).
- Apoio: `RetencaoFilaService` (`desvincular_antigos` e `desvincular_conta`), `CheckinRepository.desvincular_antes_de` e `desvincular_conta`, comando `desvincular_registros_fila` com o `DesvincularRegistrosFilaJob`, testes em `backend/apps/fila/tests/test_retencao_fila.py` e nota da implementação no Nível 4 da Fila (4d).
- TDD: testes no commit `a90291b`, antes do código; a coleta falhava porque o serviço, o método do repositório e o comando ainda não existiam.
- Testes: registro de 5 semanas sem conta e sem hora; campus, tipo, data, faixa, tempo de espera e marcador de pontos mantidos; borda de 4 semanas (o dia-limite fica); contagem e segunda rodada sem efeito; dois check-ins da mesma refeição sem conta (UNIQUE com NULL); agregação da previsão (contagem e média de espera por campus, tipo, data e faixa) igual antes e depois; resposta de saída sem vínculo; prazo lido da `ParametrosFilaConfig`; exclusão de conta só nos registros dela; dia de Brasília no job; saída e log do comando só com a contagem.
- Validação local (SQLite): `pytest` com 1348 testes aprovados e 1 ignorado (específico do MySQL), cobertura de 98%; `ruff check` e `ruff format --check` sem achados.
- Fora deste PR: o agendamento diário no cron fica com a BD-07 (#147); a previsão (BE-15) ainda não existe, então o teste confere a agregação que ela usa, e não a `PrevisaoView`.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/220#issuecomment-7068712623), sem bloqueio para o merge, com quatro ajustes e sugestões.
- Ajustes da revisão (TDD: testes em `6fcee7c`, antes do código):
  - os docstrings e o C4 (4d) dizem exatamente o que é anulado (a conta, `registrado_em` e `data_hora`) e registram os horários que ficam, sem conta (`pontos_concedidos_em` e os da pergunta e da resposta de saída), a confirmar pela equipe;
  - a justificativa do marcador de pontos passou a ser a gamificação (ADR 0011);
  - testes dos dois lados do `OR` do `_desvincular` (sem conta e com hora, pelo `SET_NULL`; com conta e sem hora), nas duas tabelas; a mutação que tira a hora do filtro faz dois deles falharem (conferido localmente);
  - teste de rollback entre as duas tabelas (falha sem o `transaction.atomic()`, conferido localmente), contagens do `desvincular_conta`, a pergunta de saída mantida e o dia anterior ao limite de Brasília;
  - a falha do job vai para o log (`logger.exception`) e é propagada;
  - parâmetro `limite` no repositório, docstrings sem descrever como existente o que ainda não existe, `int` no diagrama e a explicação do UNIQUE com a conta nula.
- Sugestão não aplicada: as contagens separadas por tabela no log. O contrato continua `int`, como no C4, e os testes conferem cada tabela.
- Validação local depois da revisão (SQLite): `pytest` com 1356 testes aprovados e 1 ignorado, cobertura de 98%; `ruff check` e `ruff format --check` sem achados.
- Situação: mesclado em 21/11 (#220); a #163 foi fechada.

## BD-07 — Cron do sistema operacional

- Issue: [#147](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/147). PR: [#221 — feat(banco): cron da VM com os comandos do Django (BD-07)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/221).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - `deploy/cron/bandejao`, para o `/etc/cron.d/`, com o `excluir_cadastros_pendentes` de hora em hora, o `ler_cardapio` de 3 em 3 horas, e o `clearsessions` e o `desvincular_registros_fila` uma vez por dia;
  - `deploy/cron/rodar-comando.sh`, que roda o comando no container do backend com `timeout`, grava o log por comando, avisa as falhas no syslog (`bandejao-cron`) e tem trava `flock`;
  - `deploy/cron/logrotate`;
  - a regra `deploy/** text eol=lf` no `.gitattributes`;
  - a seção "Tarefas periódicas (cron)" no guia de deploy;
  - os testes em `backend/tests/test_cron_producao.py`.
- TDD: testes no commit `225bead`, antes dos arquivos (`49cc5fa`).
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/221#issuecomment-7069188743), pedindo alterações, com dois itens bloqueantes, seis importantes e sugestões.
- Ajustes da revisão (TDD: testes em `77f0b22`, antes do código):
  - a `develop` com o #220 foi trazida para a branch; o `desvincular_registros_fila` saiu dos pendentes;
  - log ou trava sem escrita (o script rodou com `sudo`) sai com 73, sem chamar o `docker` e com aviso no syslog; o `status` começa em 1, e o guia diz para rodar à mão como `azureuser`, sem `sudo`, e como devolver os arquivos;
  - erros antes do log (uso, nome inválido, `mkdir`, `cd`) e status diferente de 0 vão para o syslog com `logger -t bandejao-cron`; o 75 vai como aviso;
  - `timeout --kill-after=60 2h` dentro do container (o processo do Django morre junto), com o 124 registrado como tempo esgotado;
  - a trava ficou no descritor 9, testada antes do comando: o 75 do comando não vira mais "pulado";
  - a linha do `ler_cardapio` fica comentada até o #218, e o teste exige que a tarefa esteja ativa se e só se o comando existir (no lugar do skip);
  - o texto sobre dados nos logs fala em resumo e traceback, sem e-mail, matrícula nem nome; o guia diz que a conferência é manual (`journalctl -t bandejao-cron`, uma vez por semana ou depois de cada deploy);
  - sugestões: argumento com espaço, falha do `mkdir`, aviso quando roda sem `flock`, trava liberada, teste de concorrência esperando o `docker` (com `kill` e uma chamada só), CRLF no script e no `logrotate`, `git check-attr eol`, conferência do grupo `docker` e `journalctl -u cron` no guia, e os textos corrigidos.
- Achado ao corrigir: a escrita era testada com `: >>arquivo`; quando a redireção falha, o `:`, por ser um builtin especial, encerra o `sh` sem mensagem. O teste do log sem escrita pegou isso, e a checagem passou para um subshell.
- Correção pós-instalação (24/11/2026, Claude): o Álvaro instalou o cron na VM em 22/11 e relatou na issue #147 que o `sh deploy/cron/rodar-comando.sh <comando>` à mão, por SSH, travava o terminal: o `docker compose exec -T` herdava o terminal como entrada e, em segundo plano (o `timeout` cria um grupo próprio), o kernel o parava com SIGTTIN, e o processo parado segurava a trava (as execuções do cron saíam como 75 até 130 min). O cron não é afetado, porque lá a entrada não é um terminal. A correção é o `</dev/null` na chamada do `docker compose exec`, com o motivo comentado e o aviso de não usar `timeout --foreground`; teste novo em `test_cron_producao.py` (entrada que ninguém fecha: sem a correção o `docker` falso espera e o teste estoura o tempo; verificado sem a correção, falha); no guia, o `</dev/null` nos comandos da seção Conferir e o diagnóstico de comando parado. A correção chega à VM com a release `develop` → `main`, pelo deploy automático; não é preciso reinstalar nada. O diagnóstico do bug é do Álvaro; o texto e o patch foram feitos com a IA e revisados pelo autor. Teste e correção ficaram no mesmo commit (não houve TDD estrito: o teste foi escrito depois da correção e verificado falhando sem ela, retirando o `</dev/null`). Revisão do Álvaro no PR #295 (com apoio do PR Review Toolkit), aplicada em seguida: o `kill` da receita só encerra o cliente `docker` (o Django segue até o limite), o `pgid` é o da linha em estado `T`, o teste usa limite de 5 s e um teste confere que não se usa `--foreground`; os problemas do `deploy.sh` (Deploy à mão), do `excluir_cadastros_pendentes` e do `rodar-comando.sh` sem `trap` ficaram fora deste PR.
- Decisão em aberto: alerta ativo quando uma tarefa falha (ping de healthcheck ou e-mail pelo `msmtp`). O monitor da BD-09 (#149) é de disponibilidade (RNF02) e não pega uma falha do `ler_cardapio` com o site no ar; até a equipe decidir, a conferência é manual, como o guia descreve.
- Segunda revisão: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/221#issuecomment-7069612808), sem bloqueante, com um ajuste antes do merge e sugestões.
- Ajustes da segunda revisão (TDD: testes em `cb1c47d`, antes do código):
  - A1: o pulo é guardado numa variável, e um 75 do próprio comando vai ao syslog como erro, e não como "pulado";
  - S1: o 137 (KILL depois do `--kill-after`) aparece no log como "encerrado à força";
  - S2: o cliente do `docker` tem o próprio `timeout` no host (130 min, um pouco maior que o do container);
  - S3: o `docker` herda o descritor da trava, que continua presa se o shell morrer no meio;
  - S4: 73 testado no log e na trava, `mkdir` com status 1 e mensagem, o ramo sem `flock` também no Linux (PATH mínimo), CRLF e `eol` em todos os arquivos de `deploy/`, e sem o `assert` vazio do `.lock`;
  - C1 a C4: motivo do `su` no `logrotate`, lista dos status próprios do script, tabela de status do guia com o 1, o 2 e o 137, e o aviso por e-mail do Leitor condicionado ao #218 e ao `EMAIL_EQUIPE`.
- Validação local (Windows, `sh` do Git, sem `flock`): `pytest` com 1595 testes aprovados e 3 pulados depois do merge do #218 (o do MySQL e os dois da trava, que rodam no CI com `flock`), cobertura de 99%; `ruff check`, `ruff format --check` e `sh -n` sem achados. No CI do primeiro ajuste (`1849e15`), o `testes-mysql` teve 1399 aprovados e só o teste sem `flock` pulado.
- Depois do merge do #218 (BE-12) na `develop`: o CI da segunda rodada falhou no `test_tarefa_ativa_se_e_so_se_o_comando_existe[ler_cardapio]`, como previsto, porque o comando passou a existir. A `develop` foi trazida para a branch, a linha do `ler_cardapio` foi descomentada, a lista `PENDENTES` ficou vazia e o guia passou a descrever o alerta por e-mail do Leitor (`EMAIL_EQUIPE`, com padrão).
- Fora deste PR: instalar o cron na VM e conferir os logs, que fica com quem tem acesso SSH, pelo roteiro do guia. O fechamento do semestre da Gamificação, citado no Nível 3, não é da BD-07 e ainda não tem comando.
- Situação: ajustes da revisão aplicados, aguardando o recheck.

## BE-12 — Leitor do PDF

- Issue: [#139](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/139). PR: [#218 — BE-12: leitor do PDF do cardápio](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/218).
- Ferramenta: Claude (Anthropic).
- Apoio: a partir do guia da BE-12 (21/11/2026) e dos arquivos baixados do RU nessa data (HTML da página e os 10 PDFs das semanas de 16/11 e 23/11), testes e implementação de: correção do cabeçalho com a data entre parênteses (caso 26), divisão dos ícones quase encostados pelo vale de tinta (caso 27, sem mudar o `DISTANCIA_MAX_ICONE`), barra no fim da linha (caso 28, achado nos PDFs de Planaltina e do Darcy); `FonteNaoEncontradaError`, `DownloadError` e leitura do PDF em memória; `FonteCardapioConfig`, `CardapioDownloader` (página lida uma vez por execução, `localizar_pdfs` pelo título do campus, só `h1`–`h6`, conferência do host, da pasta, do prefixo do arquivo e das datas do link; `baixar` com SHA-256), `CardapioRepository` (atualiza a `Refeicao`, troca só categorias e pratos; decisões P1 e P2), `AlertaEquipeService` (3 e-mails por dia, 6 h de intervalo, `EMAIL_EQUIPE`), `LeitorCardapioService` (transação por semana, SHA-256, `_conferir_datas`, `_semana_atrasada`, `zerar_contador`) e o comando `ler_cardapio`. Docs: C4 do Leitor (4a, 4b e 4c com as assinaturas do código, P1 e P2), casos 26 a 28 no teste do BE-04, nota P2 no N4 do banco, `EMAIL_EQUIPE` no `.env.example` e no guia de deploy. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- TDD: cada `feat`/`fix` veio depois de um commit `test` com os testes da etapa falhando (`ImportError` nas etapas de classe nova; 7, 4 e 2 testes falhando nas três correções do parser). A sequência foi conferida commit a commit: os arquivos de teste de cada commit `test` falham nele e passam no commit seguinte. Um par `test` → `fix` a mais veio da conferência final com a ADR 0014 (a página era pedida uma vez por campus, e não uma por execução). Dois commits `test` são só de caracterização e já passam ao entrar: o ponta a ponta com a BE-11 e a borda do prazo de segunda, 12h (este, escrito porque uma sabotagem sobreviveu).
- Fixtures: HTML real da página (`tests/fixtures/pagina_ru/`) e 4 dos 10 PDFs (Gama de 16/11 e 23/11, Fazenda de 16/11 e Planaltina de 23/11). As variações do HTML (blocos em outra ordem, título ausente ou repetido, link de outro campus, semana repetida, datas ilegíveis, host ou pasta errados) são geradas no teste. Os 10 PDFs foram lidos à mão antes e depois de cada correção do parser: só mudaram as páginas afetadas (o almoço de 16/11 dos 5 campi passou a sair com marcadores, com o mesmo texto; três molhos com barra no fim da linha viraram um prato só). Nos 13 PDFs, o pior acerto de ícone ficou em 19,6 (limite 35) e a menor razão entre o 2º e o 1º colocado, em 1,67 (mínimo 1,3).
- Sabotagem manual (módulo crítico): 39 alterações (mais a do cache da página, coberta pelo último par) nas regras novas, entre elas as duas do QA-10 ("associar o link pela posição do bloco" e "ignorar o ícone de um marcador"). Na primeira rodada, uma sobreviveu (o prazo de segunda, 12h, trocado de `>=` para `>`): entrou o teste da borda, e as 39 passaram a derrubar ao menos um teste.
- Validação local (SQLite, Python 3.13): `pytest` com 1475 testes aprovados e 1 ignorado (específico do MySQL; eram 1330 na `develop` em `94e0f25`), cobertura de `apps` (com branches) de 98,59%, 100% nos módulos novos do `leitor` e 97% no parser; `ruff check`, `ruff format --check`, `bandit -lll`, `makemigrations --check` e `pip-audit` aprovados. Os três diagramas do C4 do Leitor renderizam no `mmdc`. `semgrep` (sem acesso às regras daqui) e `testes-mysql` ficam com o CI.
- Checklist do Plano de Testes (3.10): toda asserção é sobre o resultado; os valores esperados saem da imagem das páginas dos PDFs, do HTML real, do RF06, das ADRs 0006 e 0014 e do guia; nenhum mock da própria unidade (só a rede, com o `SiteDoRUFalso`, o e-mail, o relógio, e falhas injetadas num colaborador: o `remover_ausentes` levantando `DatabaseError` no teste da transação e o `processar` levantando erro num campus no teste do comando).
- Dependências novas: `requests==2.34.2` e `beautifulsoup4==4.15.0` (trazem `urllib3`, `certifi`, `idna`, `charset-normalizer`, `soupsieve` e `typing-extensions`).
- Revisão humana: revisão de AlvaroBento12 no PR #218. Três correções obrigatórias: o comando sempre saía com código 0; um erro fora das cinco exceções do Leitor (ex.: `DataError` do MySQL estrito) não gerava alerta; um PDF sem páginas apagava a semana em silêncio. Seis pontos importantes: o limite de e-mails podia prender para sempre o "não publicado"; o `zerar_contador` apagava o `ultimo_envio_em`; o `_enviar` não capturava erro de configuração; um alerta cujo e-mail falhou nunca era reenviado; os alertas da página só em texto ficavam fora da transação; e o P1 apagava sem rastro, confiando nas datas do link. Também testes, documentação e sugestões.
- Ajustes da revisão:
  - O comando sai com código 1 (`CommandError`) quando um campus termina em erro inesperado, depois de processar todos, e grava um alerta para ele.
  - O serviço trata qualquer outra exceção por semana: desfaz a transação, alerta "erro inesperado" e segue para a próxima semana.
  - Um PDF sem refeições é `FormatoPDFInvalidoError`.
  - Os alertas são só gravados durante a execução (os da página só em texto, dentro da transação da semana). No fim, sai **um** e-mail por campus com todos os pendentes dos tipos que o limite deixa enviar. Para isso entrou o campo `ALERTA_LEITURA_CARDAPIO.email_enviado_em`, na migração `0005`.
  - O `zerar_contador` zera só a quantidade.
  - O envio captura qualquer exceção.
  - O tipo do alerta vem de `RefeicaoEstruturada.falha`.
  - O Downloader reprova link de mais de 7 dias ou sobreposto a outro. O P1 registra cada refeição apagada no log e alerta a equipe sobre a mantida por ter avaliação.
  - Sugestões feitas: `FontePDF` imutável e com datas garantidas, `ArquivoPDF` com o SHA-256 calculado do conteúdo, incremento do contador com `F()` e dependências opcionais no `LeitorCardapioService`.
  - Testes: fuso UTC (contador, prazo do "não publicado" e hora do e-mail), rollback de uma releitura, P1 no serviço (PKs e avaliação preservadas) e nos limites da semana, mesmo SHA-256 em URL nova e PDF de 0 páginas. A falha só em texto passou a ser simulada no ponto da associação (`apoio_leitor.falhar_associacao_na_refeicao`), e as trocas no HTML passaram a ser feitas pelo href do link (`trocar_texto_do_link`), sem depender da ordem dos blocos.
  - Documentação: C4 do Leitor, N4 do banco, teste do BE-04, deploy e `.env.example`.
- Ficaram para outro PR (sugestões): download com `stream=True` e teto de tamanho, as exceções do Downloader num `leitor/erros.py` e um `assert` de transação aberta no `CardapioRepository`.
- TDD dos ajustes: quatro pares `test` → `fix`, com 5, 8, 31 e 8 testes falhando antes de cada correção, conferidos commit a commit. Três commits `test` são de caracterização e passam ao entrar: o relógio em UTC, a sobreposição de um dia só e a semana vigente no domingo à noite em UTC. Os dois últimos foram escritos porque duas sabotagens sobreviveram.
- Sabotagem dos ajustes: 30 alterações novas, entre elas as cinco que a revisão apontou como invisíveis à suíte. Na primeira rodada sobreviveram duas (`timezone.localtime` trocado por `agora` no cálculo da segunda-feira vigente, e a sobreposição estrita); entraram os testes, e as 30 derrubam ao menos um teste. As 39 da primeira entrega continuam derrubando (7 delas reescritas para o código novo).
- Validação após os ajustes: `pytest` com 1514 testes aprovados e 1 ignorado, cobertura de `apps` de 98,63% (100% nos módulos novos do `leitor`, 98% no parser); `ruff check`, `ruff format --check`, `bandit -lll` e `makemigrations --check` aprovados; os três diagramas do C4 do Leitor renderizam no `mmdc`.
- Segunda revisão de AlvaroBento12. Três pontos ainda impediam o merge:
  - (A) erro inesperado capturado nas semanas voltava a sair com código 0;
  - (B) `send_mail` que devolve 0 (com `EMAIL_EQUIPE=` vazio) contava como enviado;
  - (C) o corpo do PR estava duplicado em HTML.
- Ajustes da segunda revisão:
  - O `ResultadoLeitura` ganhou `inesperados` e `email_falhou`, e o comando sai com código 1 nos dois casos, depois de processar todos os campi.
  - `enviar_pendentes` devolve `ResultadoEnvio(enviados, falhou)`.
  - `send_mail` diferente de 1 é falha, e o log traz o código SMTP.
  - `EMAIL_EQUIPE` vazio cai no padrão.
  - O alerta do erro inesperado no comando tem `try` e log separados para gravar e enviar, e usa o `AlertaEquipeService` do serviço.
  - O link reprovado por datas, 7 dias ou prefixo não reprova o link certo por sobreposição.
  - O e-mail lista os alertas mais antigos primeiro.
  - Os alertas de uma transação desfeita não entram no resumo.
  - `ParametrosLeitorConfig` passou a ser injetável.
  - A ADR 0006 e o C4 registram o máximo de 4 e-mails numa falha intermitente e que execuções simultâneas não são suportadas.
  - O corpo do PR foi refeito.
- TDD da segunda revisão: um par `test` → `fix`, com 38 testes falhando antes da correção e passando depois (conferido commit a commit), e um commit `test` a mais com dois testes que fecharam brechas achadas na sabotagem.
- Sabotagem da segunda revisão: 12 alterações novas. Na primeira rodada, uma sobreviveu (os alertas de uma transação desfeita contando no resumo), porque o teste derrubava a transação antes do alerta. O teste passou a derrubar a transação no último passo, e as 12 derrubam ao menos um teste.
- Validação após a segunda revisão: `pytest` com 1524 testes aprovados e 1 ignorado, cobertura de `apps` de 98,65% (100% nos módulos novos do `leitor`, 98% no parser); `ruff check`, `ruff format --check`, `bandit -lll` e `makemigrations --check` aprovados; os três diagramas do C4 do Leitor renderizam no `mmdc`.
- Situação: ajustes da segunda revisão aplicados; aguardando o recheck de AlvaroBento12. Para a dupla do banco: o campo novo `email_enviado_em` (migração `0005`) e a mudança do `zerar_contador` estão no N4.

## FE-08 — Seção do cardápio ligada à API

- Issue: [#144](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/144). PR: [#219 — FE-08: seção do cardápio ligada à API](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/219).
- Ferramenta: Claude (Anthropic).
- Apoio: `cardapioStore.carregarRefeicao` ligado ao `GET /api/cardapio/` com campus, dia, refeição, marcadores e dieta como parâmetros (ADR 0005) e cache por combinação, `avaliacoesStore.carregarResumoDoDia` (`GET /api/avaliacoes/resumo/`), `AbasSemana` e `SeletorRefeicao` com a nota média, `CardapioView` com os avisos de "não publicado", "nenhuma opção" e filtro de marcadores desativado, dietas e marcadores com os nomes do backend (com a conversão dos filtros salvos com os nomes antigos), filtro no cliente retirado e servidor simulado no contrato do `GET /cardapio/` e do resumo do dia. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- Contrato da BE-11 (#214) conferido com os comentários da #144: o simulado também dá 400 para marcador desconhecido, item vazio, parâmetro fora da lista e data fora da faixa; o fim do horário entra na refeição (9h30 ainda é café); um dia sem serviço pedido sem refeição passa ao próximo dia com serviço, e a tela avisa "Sem refeições neste dia" mantendo a aba. Enquanto o resumo do dia (`GET /api/avaliacoes/resumo/`) não sai do 501, o `SeletorRefeicao` mostra café, almoço e jantar sem nota.
- TDD, em três pares, sempre com o `test` antes do código:
  - `4438b55` → `0c64c85`: filtros persistidos e mandados como parâmetros, estados vazios, dia sem serviço, contrato do simulado e stores.
  - `84386ee` → `06cd8b5`: sobre a FE-07 revisada (#216). Erro e carregamento do cardápio por pedido, e o campus inexistente (400 "Não existe campus com esse id.") virando "Campus não encontrado".
  - casos da revisão → `fix`: os ajustes listados abaixo.
- Revisão humana: Álvaro Bento revisou o PR #219. Ajustes aplicados:
  - o 501 do resumo do dia não mexe mais no erro da tela de Avaliações (situação do resumo por dia, 501 como "indisponível" e as outras falhas no console);
  - o dia sem serviço vem pelo campo `semServico`, proposto ao backend e já mandado pelo simulado;
  - a refeição que o dia não serve vem publicada e vazia, como no backend, e aparece como "Esta refeição não é servida neste dia";
  - respostas que dependem do relógio e "não publicado" valem 5 minutos no cache, e o mesmo pedido ao mesmo tempo sai uma vez só;
  - o código `campus_nao_encontrado` também é aceito, e um teste do backend fixa a frase do campus inexistente;
  - um 400 com filtros oferece "Limpar filtros";
  - a resposta do cardápio é validada e os marcadores migrados não se repetem;
  - o simulado recusa `" 1"`, `01` e datas que não existem, e responde 501 no resumo com `simulacao.definirResumoDoDiaDisponivel(false)`;
  - testes de resposta fora de ordem, "Tentar novamente", troca de campus e dietas antigas, o C4 e os comentários desatualizados.
  - Ficam com o backend o `semServico` e o código `campus_nao_encontrado` no `GET /api/cardapio/`.
- Validação: `npm run test:ci` com 557 testes passando (cobertura de 91,84% de linhas / 85,22% de ramos), `npm run lint:ci` sem achados e `npm run build` sem erro, no PC da autora.
- Situação: aguardando nova revisão.

## BD-12 — Exclusão de conta

- Issue: [#164](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/164). PR: #225.
- Ferramenta: Claude (Anthropic).
- Apoio: `RemoverContaCommand` (transação única), `PontuacaoService.apagar_contadores`, `SessoesDaConta.encerrar_todas`, `ContaRepository.excluir`, migration `0004_remove_status_removido_bd12`, ajuste de `Usuario.is_active` e testes em `backend/apps/cadastro/tests/test_remover_conta.py`.
- TDD: testes no commit `88831bf`, antes do código.
- Testes: os quatro efeitos (contadores apagados, check-ins desvinculados, sessões de todos os aparelhos encerradas, linha de `USUARIO` apagada); avaliações mantidas com `usuario` nulo; tokens em cascata; mesma matrícula, e-mail e apelido livres para novo cadastro; outras contas intactas; conta já apagada devolve `False`; rollback em cada etapa; cada colaborador removido do comando faz um teste falhar. Como foi conferido: tirei o `transaction.atomic()` e, um a um, cada colaborador do comando, e rodei a suíte; cada remoção derrubou pelo menos um teste.
- Ajustes em testes existentes: o status `removido` e `removido_em` saíram, então os parâmetros `REMOVIDO` foram retirados; o teste de migration da BD-03 passou a fixar o esquema de `cadastro` da época (`0003`).
- Validação local (SQLite): `pytest` sem falhas, `ruff` sem achados nos arquivos alterados, `makemigrations --check` sem mudanças pendentes.
- Atenção: a BE-14 deve chamar `PontuacaoService.apagar_contadores` se criar novos contadores (a BE-14, #235, já está na `develop`; o `apagar_contadores` apaga `PontosSemestreCampus` e `PontuacaoUsuario` pelo `PontuacaoRepository`).
- Ajustes da revisão: a migration 0004 recusa seguir (`RuntimeError` com a contagem e até 20 ids) se houver conta com status `removido`, e o texto manda usar `python manage.py remover_conta <id>`, comando novo que chama o `RemoverContaCommand`; `executar` levanta `ValueError` para conta sem pk e devolve `False` (com log "ignorada") para conta que já não existe; o log de sucesso sai por `transaction.on_commit`, só com o id e as contagens; `SESSION_ENGINE` fixado em banco, que é a premissa de o rollback desfazer o fim das sessões; textos que ainda diziam "conta removida" corrigidos; testes de sessão de visitante válida, de pergunta e resposta de saída mantidas, do log (inclusive rollback de `atomic` externo) e da migration de dados.
- Limite conhecido: o `select_for_update` só garante algo no MySQL; no SQLite é ignorado. A checagem de que nenhum check-in fica sem conta e com hora exata roda nos dois bancos.
- Situação: aguardando revisão.

## BE-11 follow-up — 404 `campus_nao_encontrado` e `semServico` no `GET /api/cardapio/`

- Issue: [#217](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/217) (pendências das revisões do #216 e do #219; desbloqueia o "Campus não encontrado" e o "Sem refeições neste dia" da FE-08, #144). PR: [#222 — BE-11 follow-up: 404 `campus_nao_encontrado` e `semServico`](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/222).
- Ferramenta: Claude (Anthropic).
- Apoio: a partir do texto da issue, testes e implementação do 404 `campus_nao_encontrado` no `GET /api/cardapio/` (`_ler_campus` dividido em `_ler_id_do_campus`, que confere só o formato e devolve o id como `int`, e `_buscar_campus`, chamado depois de todos os 400), resposta 404 no `extend_schema` da `CardapioView`, da `ResumoDoDiaView` e da `PrevisaoView`, `openapi.yaml` regerado e nota no C4 4a (`c4-nivel-4-exposicao-cardapio.md`). O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Decisões: com o campus inexistente e outro parâmetro inválido, o 400 vem antes (sugestão da issue); `campus=000` é só dígitos e dá 404. O 404 também entra no contrato de `GET /api/avaliacoes/resumo/` e `GET /api/fila/previsao/`, que ainda devolvem 501: a FE-09 (#145) e a FE-11 (#172) já podem tratar o caso pelo `codigo`, e a lógica vem na BE de cada endpoint. Na revisão: um id com mais dígitos que o maior pk (19) dá 404 sem consultar o banco, em vez de limitar o formato a 19 dígitos (que mudaria o 20 dígitos de 404 para 400).
- TDD: `f35be55` (`test`, 10 testes falhando: o 404 ainda saía 400, e o 400 de outro parâmetro perdia para o campus inexistente) → `b552c78` (`feat`); docs em `e800fc0`. Conferido commit a commit.
- Sabotagem manual: 5 alterações (404 antes dos 400, busca do campus antes dos marcadores, `NotFound` sem `code=`, volta ao 400 e 404 fora do contrato); todas derrubam ao menos um teste.
- Validação local (SQLite, Python 3.13): `pytest` com 1561 testes aprovados e 1 ignorado (eram 1550 na `develop` em `fe06c0a`), cobertura de `apps` (com branches) de 98,67%; `ruff check`, `ruff format --check`, `bandit -lll` e `spectacular --validate --fail-on-warn` aprovados. `semgrep`, `pip-audit` e `testes-mysql` ficam com o CI.
- Merge da `develop` (com a FE-08, #219, em `aa5c2f1`): conflito em `AI-USAGE.md` (as duas entradas mantidas) e em `test_cardapio_endpoint.py`, onde o `test_campus_inexistente_da_400` com a mensagem fixada pela FE-08 deu lugar ao `test_campus_inexistente_da_404`, que confere o corpo inteiro e portanto a mesma mensagem. A store do cardápio aceita os dois formatos (`codigo` `campus_nao_encontrado`, ou 400 com `MENSAGEM_CAMPUS_INEXISTENTE`), então o front publicado continua funcionando. O mock do front (`servidor.js`) ainda devolve o 400 antigo, confere o campus antes dos outros parâmetros e trata `000` como 400; fica para uma issue do FE.
- Revisão humana: revisão de AlvaroBento12 no PR #222 (head `aa5c2f1`), sem problema crítico, com três ajustes antes do merge (teste do 404 no contrato, teste de id acima do BigInt e a justificativa do comentário em `assert_404_campus`) e sugestões.
- Ajustes da revisão: teste parametrizado do 404 com `$ref` para `Erro` nas três rotas (`test_contrato_openapi.py`); 2**63 e 19 noves dão 404 (hoje pelo IntegerFieldOverflow do Django, o teste avisa se mudar); mais de 19 dígitos dá 404 sem consulta (antes, acima de 4300 dígitos, o `int()` dava 500); `semana=1999-12-31` no teste do 400 com campus inexistente; comentários e docstrings corrigidos (store, e não a view; só o `codigo` igual ao do ranking; "pk 0 não existe no banco de teste"; "erro de quem chamou"; comentário da ordem na chamada de `_buscar_campus`; a justificativa do 400 só na docstring de `_ler_parametros` e no C4); descrição do 400 do resumo e da previsão com a mesma redação da `CardapioView`; nota do C4 4a movida para um item próprio do #217, com a mensagem do 404 e sem detalhe de tela.
- TDD dos ajustes: `94342c1` (`test`, 1 teste falhando: o 500 com 5000 dígitos; os outros testes novos são de caracterização e já passam) → `5125a21` (`fix`), conferido commit a commit. Sabotagem: 6 alterações (sem o corte de tamanho, corte com um dígito a menos, sem tirar os zeros à esquerda, id que não cabe virando 400 e 404 fora do contrato da fila, regerando o yaml); 5 derrubam testes. A que sobrevive (corte com um dígito a mais) é equivalente: o id de 20 dígitos cai no IntegerFieldOverflow do Django, que também dá 404 sem consulta.
- Validação após os ajustes: `pytest` com 1571 testes aprovados e 1 ignorado, cobertura de `apps` de 98,68%; `ruff check`, `ruff format --check`, `bandit -lll` e `spectacular --validate --fail-on-warn` aprovados.
- Recheck de AlvaroBento12 (head `37c38cc`): a parte do 404 aprovada, com o CI todo verde (inclusive `testes-mysql`). Faltava o item 5 da #217 (`semServico`), acrescentado à issue depois do início deste PR, para o merge não fechar a issue com ele em aberto.
- Apoio no item 5: campo `sem_servico` no `CardapioFiltrado` (padrão `False`), `semServico` no `CardapioFiltradoSerializer` e na `CardapioView`, e `_sem_servico` no `CardapioQueryService`: sem `refeicao` no pedido, sem dia com serviço do dia pedido em diante e com a semana dele publicada (`_publicado(campus, inicio)`), a resposta é `publicado`, `semServico: true`, `data` do dia pedido, refeição padrão do Anexo A e `categorias` vazia. Também o `semservico` na lista de campos públicos permitidos (`test_contrato_regras.py`), o `openapi.yaml` regerado e o campo no C4 4a (diagrama e nota "Sem dia com serviço").
- Decisões do item 5: o domingo passa a `semServico` quando a semana dele (segunda a domingo) está publicada e não há serviço depois: o PDF diz que o RU não abre, e a semana seguinte, se ainda não saiu, aparece como não publicada quando a tela pede a segunda. O recesso longo (sem serviço nos 7 dias seguintes, com a semana publicada) também passa de `nao_publicado` a `semServico`, e continua sem pular para uma refeição de semanas à frente. Num dia futuro sem serviço, a refeição padrão é o café, como em qualquer dia futuro.
- TDD do item 5: `603227c` (`test`, 21 testes falhando: o campo ainda não existia) → `e2d3e25` (`feat`), conferido commit a commit. Sabotagem: 7 alterações (semana sempre publicada, nunca "sem serviço", conferir a semana seguinte em vez da do dia pedido, `sem_servico` falso no `_sem_servico`, `status` `nao_publicado` no `_sem_servico`, refeição pedida também como "sem serviço" e `semServico` fixo na view); todas derrubam ao menos um teste.
- Validação após o item 5: `pytest` com 1583 testes aprovados e 1 ignorado, cobertura de `apps` de 98,68%; `ruff check`, `ruff format --check`, `bandit -lll` e `spectacular --validate --fail-on-warn` aprovados. Sem conflito com a `develop` em `f6adc09`.
- Recheck do item 5 (head `0c42103`): regra e testes aprovados; o texto do `semServico` no `help_text` do serializer, na descrição da `CardapioView` e no `openapi.yaml` dizia "nos dias seguintes da semana", mas o código usa os 7 dias seguintes, que passam do fim da semana (o sábado com a segunda seguinte servida mostra a segunda, com `semServico` false). Texto trocado pela redação sugerida na revisão, comentários do `CardapioFiltrado` e do serviço alinhados e `openapi.yaml` regerado; sem mudança de comportamento.
- Situação: ajuste do texto aplicado; aguardando a aprovação de AlvaroBento12. O mock do front segue na #224.

## BD-15 — Backup diário do banco de produção

- Issue: [#183](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/183). PR: [#227 — backup diário do banco](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/227).
- Ferramenta: Claude (Anthropic).
- Apoio: `deploy/backup/backup-banco.sh` (mysqldump no container `db`, conferido e comprimido, rotação por idade de 7 dias), `deploy/backup/testar-restauracao.sh` (MySQL temporário sem rede, restauração e comparação com a produção), `deploy/backup/bandejao-backup` (cron das 03h45 de Brasília, depois da retenção da fila), `docs/deploy/backup-banco.md`, link no sidebar e no guia de deploy.
- Testes: `backend/tests/test_backup_producao.py` escrito junto dos scripts, com `docker` e `logger` falsos no PATH (TDD só no par 2151d8b → f7ada5d; as correções da VM, 41d1c6d e 90fe0d8, vieram antes dos testes delas, e9738e3): dump completo, incompleto e vazio, falha do `mysqldump`, rotação (cópia de 6 dias e 23 h sai, a de 6 dias e 21 h fica, e a rotação roda mesmo com o dump falhando), retenção e banco inválidos, pasta inexistente ou sem escrita, trava contra execução dupla, permissões 600/700, o cron depois da retenção da fila e a restauração com tabelas diferentes, migrações vazias, erro no MySQL e arquivo corrompido.
- Validação local (antes da revisão): `pytest` dos testes novos e do `test_cron_producao.py` juntos (94 passaram, 3 ignorados), `ruff check` e `ruff format --check`.
- Validação na VM (22/11/2026, 02h UTC, branch do PR, como `azureuser` e sem `sudo`): o `backup-banco.sh` gravou `bandejao-20261122T023532Z.sql.gz` (7414 bytes, permissão 600, pasta 700) em menos de um segundo, e o `testar-restauracao.sh` restaurou a cópia num MySQL temporário sem rede e conferiu: 26 tabelas restauradas e 26 em produção, 29 migrações, e linhas por tabela (`cadastro_usuario` 1, `cadastro_token` 1, `django_migrations` 29). Falta conferir a rotação depois de uma semana de cópias.
- Achados na VM, já corrigidos neste PR: o `docker compose exec -T` dentro do `timeout` ficava esperando o teclado quando o script rodava à mão num terminal (o backup travava em silêncio, com o dump em 0 byte; no cron não há terminal), e a lista de linhas do teste de restauração usava a estimativa do MySQL, que mostra 0 logo depois de restaurar. O script passou a fechar a entrada do `docker` (`</dev/null`) e a contar com `COUNT(*)`, cada um com teste.
- Decisão de projeto: a rotação roda antes do dump e mesmo que ele falhe, porque o prazo de 7 dias (RNF07.4) vale mais que ter uma cópia. A rotação é por minutos (6 dias e 22 h), e não por `-mtime +6`, que deixaria 8 cópias.
- Ajustes da revisão (Álvaro, commit `c36a7a0`): a linha do cron perdeu o `>> log 2>&1`, e o `backup-banco.sh` passou a gravar o próprio log, testar a escrita (sai com 73 e avisa o syslog) como o `rodar-comando.sh` do BD-07; o resumo de sucesso vai para o syslog e uma falha que deixa a pasta sem cópia, ou com a mais nova com mais de 26 h, grava `user.crit`; o tamanho que cai a menos da metade da cópia anterior gera aviso; o `timeout` do dump passou para dentro do container (com o do cliente maior, `--foreground`) e os status 124, 137 e 127 têm mensagem própria; a senha vai por `MYSQL_PWD`, e não como `-p`, no backup e na restauração (a do MySQL temporário, pelo ambiente do `docker run`); Ctrl-C e `kill` agora disparam a limpeza (`trap 'exit 130' INT TERM HUP`) e o container temporário sai com `docker rm -f -v`; a restauração falha se todas as tabelas de dados estiverem vazias, mostra o erro do MySQL, falha com lista de tabelas vazia e fecha a entrada do `docker compose exec`; o guia corrige o que dizia sobre a cópia fora da VM (ADR 0012), `sudo`, restauração de emergência e disco, e as datas da retenção (BD-11 no cron do BD-07). Em 8 mutações dos scripts (`-maxdepth`, `gzip -t`, `tail -n 1`, os traps, o `timeout` do container, o `init process done` e o aviso `crit`), os testes passaram a falhar em todas.
- Validação local depois da revisão: `test_backup_producao.py` e `test_cron_producao.py` juntos, 120 passaram e 5 ignorados (testes que precisam de usuário comum no Linux); `ruff check` e `ruff format --check`.
- Ajustes da segunda revisão (Álvaro, commits `4c95c0d..bba020b`): a rotação e o `conferir_pasta` passaram para antes do teste de escrita do log e da trava, e as saídas 73 e 75 também avisam com `crit` (o caso do `sudo`: o log nasce do root e as cópias passavam de 7 dias sem aviso); o guia confere com `-p err`, e não `-p crit`; a restauração exige `cadastro_usuario` povoado e com pelo menos metade das contas da produção, em vez de qualquer tabela de dados (a tabela de cache enche com uma tentativa de login); a `cache_bandejao` saiu do dump e da contagem de tabelas, e o guia manda rodar `createcachetable` num banco vazio; o trap deixa rastro ("interrompido por sinal") no log e no syslog; o `flock` distingue a trava ocupada (status 1) de outro erro; a espera da restauração valida os números e a pausa é configurável; o guia corrigiu as limitações de interrupção e o dono dos arquivos com `sudo`; e o tamanho do dump e as cópias da VM seguem para a conferência na VM. Testes novos para as lacunas das mutações: banco inválido na restauração, senha por `MYSQL_PWD` em toda chamada, `timeout` do cliente, limite exato de metade, `mysqladmin ping`, tmp recente e antigo, e os dois testes de teclado e de `table_rows` que liam o fonte viraram testes de comportamento. Em 12 mutações novas nos scripts, os testes passaram a falhar em 11 (a que sobrou, o `sleep 2` fixo, só deixa a suíte mais lenta).
- Fora deste PR: cópia do backup fora da VM (ADR 0012), registrada no guia como evolução.
- Ajustes da terceira revisão (Álvaro, commits `69e5f54..f8db9d7`): o guia de restauração de emergência ganhou o `createcachetable` depois do `start backend` (com a explicação de por que o login dá 500 sem a tabela de cache) e a conferência feita na VM em 24/11/2026 entrou na "Validação em produção" do guia de deploy: `timeout` do container `db` (GNU coreutils 8.32), backup à mão com saída 0 (`bandejao-20261124T144124Z.sql.gz`, 39334 bytes, 3 cópias) e `testar-restauracao.sh` com `OK` (25 tabelas restauradas e 25 na produção, 31 migrações, contas 2 e 2). Quatro mutações que passavam agora são pegas: o `</dev/null` do `consulta_prod` (o `docker` falso acrescenta a entrada com `>>`), a contagem de tabelas sem o filtro da `cache_bandejao` (a produção do falso tem uma tabela a mais, como a real), o `flock` que sai com status maior que 1 (`flock` falso com status 2) e o `mkdir` do log que falha (sai com 1 e avisa com `crit`). `test_backup_producao.py` e `test_cron_producao.py` juntos: 139 passaram e 7 ignorados como root (os de usuário comum, incluindo a trava e o log sem escrita, precisam de usuário comum no Linux); como usuário comum o Álvaro obteve 144.
- Ajustes da quarta revisão (Álvaro, head `d1cd921`; em 24/11/2026): `BANDEJAO_RETENCAO_DIAS` com zero à esquerda (`00` apagava todas as cópias, `08` quebrava a conta do `sh`, `010` virava octal) ou com mais de 4 dígitos passa a sair com 2, sem apagar nada; pasta de backup inexistente ou sem escrita também avisa com `crit`; as mensagens do `crit` deixam de afirmar que o backup "falhou" quando foi pulado (75); a restauração com 0 contas na produção e no backup passa com `AVISO` (prova só a estrutura); o guia ganhou o limite dos backups do deploy automático em `~/backups` (por quantidade, com mais de 7 dias), a nota sobre a cópia anterior a uma migration e o teste da rotação com arquivos de 8 e de 6 dias. Testes novos para cada item; em 5 mutações (sem `0*`, sem o limite de dígitos, `exit 1` na pasta inexistente, sem o aviso de zero contas, mensagem antiga do 75), os testes falham em todas. A rotação de 7 dias foi conferida na VM (24/11/2026, na branch do PR com esta revisão): um arquivo de teste de 8 dias saiu e o de 6 dias ficou, com a saída 0 e uma cópia nova de 39826 bytes; o resultado está na "Validação em produção" do guia de deploy.
- Fora deste PR: a rotação por idade dos backups do deploy automático em `~/backups` (issue a abrir).
- Revisão humana: Álvaro (primeira a terceira revisões respondidas; quarta com os ajustes acima).
- Situação: aguardando nova aprovação. O #221 (BD-07) já está na `develop`, e a regra do `.gitattributes` e o teste dele cobrem `deploy/`.

## FE-04 — AvisoLocalizacao no App raiz

- Issue: [#102](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/102). PR: [#212 — FE-04: AvisoLocalizacao no App raiz](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/212).
- Ferramenta: Claude (Anthropic).
- Apoio: `AvisoLocalizacao` no `App` raiz em duas etapas, num `<dialog>` modal, com o "Agora não" guardado na `preferenciasStore` (`avisoLocalizacaoAdiado`), o "Usar minha localização" no menu da `HomeView` e o passo a passo quando o navegador bloqueou; `services/permissaoLocalizacao.js` (consulta e pedido da permissão, com prazo próprio, casos de pedido dispensado, sem sinal e HTTP sem TLS, e as coordenadas descartadas na hora, RI09); `composables/avisoLocalizacao.js` (abre o aviso de qualquer tela e devolve o desfecho); visual adaptado dos protótipos mobile e desktop do Figma, seguindo a documentação onde eles divergem; correções das duas revisões do #212. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: testes no commit `d20b10b`, antes da implementação (`b6ac75d`); os três arquivos de teste novos falharam antes do código. Na primeira revisão, testes em `16de957` (54 falhando) antes da correção `2b9d143`. No recheck, testes em `HASH_TESTES` (2 falhando) antes da correção `HASH_CORRECAO`.
- Validação: `npm run test:ci` com 284 testes passando e cobertura de 88,5% das linhas e 80,16% dos ramos; `npm run lint:ci` sem achados; `npm run build` sem erro. Conferência no Chromium (Playwright) em 375 px e 1440 px: o aviso abre como modal, o Tab não sai para a página, o Esc e o fechamento do `<dialog>` pelo navegador valem como "Agora não" e o foco volta ao botão do perfil.
- Revisão humana: [primeira revisão](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/212#pullrequestreview-5999497191) e [recheck](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/212#pullrequestreview-5999769946) de AlvaroBento12, feitos com apoio do pr-review-toolkit. Todos os itens aplicados; no recheck, as duas sugestões também.
- Situação: aprovado no recheck ("pode seguir"); as duas sugestões finais aplicadas.

## FE-09 — AvaliacaoWidget ligado à API

- Issue: [#145](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/145). PR: [#NUMERO — FE-09: AvaliacaoWidget ligado à API](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/NUMERO).
- Ferramenta: Claude (Anthropic).
- Apoio: `AvaliacaoWidget` ligado ao contrato da BE-13 (`GET /api/refeicoes/{refeicaoId}/avaliacoes/` e `POST /api/avaliacoes/`, com o `refeicaoId` do resumo do dia), edição pelo mesmo envio (upsert), motivos de indisponível (`utils/avaliacao.js`), comentários com apelido e "usuário removido", `ConviteLogin` citando os pontos na avaliação e no check-in, `avaliacoesStore` com as funções novas e servidor simulado no contrato. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- Contrato: o backend ainda responde 501 nas três rotas de avaliação (BE-13, #140, aberta). A tela trata o 501 como "As avaliações ainda não estão disponíveis", e o simulado imita isso com `simulacao.definirAvaliacoesDisponiveis(false)`. O contrato não tem rota de "minha avaliação": ela vem da resposta do POST e, depois de recarregar a página, do comentário com o apelido da sessão.
- TDD: `HASH_DO_TEST` (testes) → `HASH_DO_FEAT` (código).
- Validação local: `npm run lint:ci`, `npx vitest run --coverage` (607 testes) e `npm run build`.
- Revisão humana: pendente.
- Situação: PR aberto.

## FE-15 — Canal de contato para reclamações

- Issue: [#170](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/170). PR: [#228 — FE-15: canal de contato visível na tela do campus](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/228).
- Ferramenta: Claude (Anthropic).
- Apoio: troca do canal de contato das issues do GitHub pelo e-mail `equipe@bandejaounb.com.br` (RNF08, ADR 0012, Visão 9.1 e aviso de privacidade), componente `ContatoEquipe` no rodapé da `CampusView` (visível em qualquer largura e sem login, porque a barra do topo some no celular), "Contato" da `NavegacaoTopo` com `mailto` e o endereço para leitor de tela, e os links da `HomeView` e do cadastro sem abrir nova aba. Também tirou as capturas em 360 px e 1366 px. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: `94cfd3a` (testes) → `26f7629` (código).
- Validação local: `npm run lint:ci`, `npx vitest run --coverage` (651 testes) e `npm run build`. Sem rolagem horizontal em 360 px e 1366 px (largura da página igual à da janela).
- Revisão humana: pendente.
- Situação: PR aberto.

## BE-13 — Avaliação

- Issue: [#140](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/140). PR: [#230 — BE-13: avaliação (POST, comentários e resumo do dia)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/230).
- Ferramenta: Claude (Anthropic).
- Apoio: testes e implementação de `JanelaAvaliacaoValidator` (refeição do dia corrente já iniciada, início do Anexo A, aberta até 23h59 no horário local), `NotaValidator` (só inteiro de 1 a 5, recusa `true`, `4.0` e `"4"`), `ComentarioValidator` (até 500 caracteres, sem os espaços das pontas, vazio vira nulo), `AvaliacaoRepository` (consultas públicas sem as ocultas, comentários com o apelido numa consulta só e sem ler matrícula/SIAPE nem e-mail, resumo do dia numa consulta agrupada, média sempre `float`), `AvaliacaoPublicaMapper` ("usuário removido" quando o vínculo com a conta é nulo), `AvaliacaoService` (upsert, pontuação na mesma transação, corrida do duplo toque virando edição, edição gravando só nota, comentário e `editada_em`) e as três views. Os helpers de parâmetro do cardápio (`ler_id_do_campus`, `buscar_campus`, `ler_data`, `ParametrosInvalidos`) saíram da `CardapioView` para `apps/cardapio/parametros_consulta.py`, sem mudança de comportamento, para o resumo seguir o mesmo critério de 400 e 404 (#217). Contrato: 400 `dados_invalidos` no `POST /api/avaliacoes/` (`refeicaoId` que não é inteiro, comentário que não é texto ou corpo que não é objeto), `openapi.yaml` regerado. C4 4a: `inserir` e `salvarEdicao` no lugar de `salvar` e a nota da corrida no upsert. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Decisões: a ordem de conferência é janela, nota e comentário (a do N4): com a refeição fechada, o motivo de indisponível vale mais que um erro no formulário. A mensagem do 422 `janela_avaliacao_fechada` diz o motivo (refeição de outro dia ou horário em que a refeição começa, RF15.1). O serviço chama a pontuação também na edição, com a mesma avaliação; quem impede os pontos em dobro é o marcador da Gamificação (ADR 0011, BE-14). "Usuário removido" depende só do vínculo nulo, e não do status `removido`, que a BD-12 (#225) retira. Sem o campo `distintivo` (Bandeja de Ouro fora do escopo).
- TDD: `c6a7205` (127 testes novos; os arquivos de unidade falham com `ImportError` e os de endpoint com 54 falhas contra o 501) → `abe4b3e`.
- Sabotagem manual (módulo crítico): 19 alterações (ocultas na lista e no resumo, edição gravando a linha inteira, `IntegrityError` qualquer virando edição, janela sem o dia, abrindo um instante depois e em UTC, nota booleana, limite 499, comentário vazio gravado como texto, sem transação, origem errada na pontuação, edição sem `editada_em`, sem validar a nota, sem "usuário removido", sempre 201, `avaliacaoLiberada` fixo, resumo no dia UTC, parâmetro desconhecido aceito). Na primeira rodada, quatro sobreviveram (edição gravando a linha inteira, origem errada, `avaliacaoLiberada` fixo e resumo no dia UTC); os testes foram reforçados, e as 19 passaram a derrubar ao menos um teste.
- Validação local (SQLite, Python 3.14): `pytest` com 1757 testes aprovados e 1 ignorado (eram 1630 na `develop` em `e686520`), cobertura de `apps` de 99% e 100% nos módulos novos; `ruff check`, `ruff format --check`, `bandit -lll` e `spectacular --validate --fail-on-warn` aprovados. `testes-mysql` (trava com `select_for_update`, AVG em `Decimal`), `semgrep` e `pip-audit` ficam com o CI.
- Revisão humana: [revisão de Poviovsky no #230](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/230#pullrequestreview-6012594799), aprovado com sugestões, sob a condição do `testes-mysql` verde no CI. Três sugestões de código, todas aplicadas: `comentario` nulo também no contrato (`allow_null`, `openapi.yaml` regerado), comentário só com caracteres invisíveis (espaços, categoria Unicode `Cf` como U+200B, BOM e ZWJ, e os fillers Hangul) tratado como vazio, e o duplo toque sem marcar a avaliação como editada (as duas respostas saem 201). Duas ficam para issues de acompanhamento, ainda não abertas: paginar os comentários e decidir o que o autor vê quando a avaliação dele está oculta.
- TDD dos ajustes: `9c0b19a` (`test`, 11 testes falhando) → `1205342` (`fix`). Sabotagem das regras novas: 7 alterações (contrato sem `nullable`, sem a categoria `Cf`, sem os fillers, sem `isspace`, `any` no lugar de `all`, duplo toque marcado como editada, edição normal sem `editada_em`); todas derrubam ao menos um teste.
- Validação após os ajustes: `pytest` com 1768 testes aprovados e 1 ignorado, cobertura de `apps` de 99%; `ruff check`, `ruff format --check` e `spectacular --validate --fail-on-warn` aprovados. Conflito com a `develop` no `AI-USAGE.md` (entrada da FE-15, #228) resolvido no merge `acaa7ab`, mantendo as duas entradas.
- Situação: ajustes da revisão aplicados; aguardando o `testes-mysql` do CI e a aprovação.

## FE-10 — gamificacaoStore e PontosAviso

- Issue: [#171](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/171). PR: [#231 — FE-10: gamificacaoStore e PontosAviso](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/231).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - `gamificacaoStore` nova, com `registrarPontos` (guarda o último bloco `pontos`; com `total > 0` abre o aviso e marca o progresso como desatualizado; um bloco fora do contrato é ignorado e vai para o console);
  - `PontosAviso` no `App` raiz: aviso flutuante "+N pontos" ("+1 ponto" quando o total é 1), com uma região `role="status"` só com o texto e o "×" ao lado; some em 4 s ou no "×";
  - repasse do bloco `pontos` pela `filaStore` e pela `avaliacoesStore`, e o "+N pontos" de dentro do `CheckinBotao` e do `AvaliacaoWidget` retirado, para não aparecer duplicado;
  - os 10 pontos do check-in (Anexo A) no simulado. O backend real devolve 0 até a BE-14 (#166), e com 0 o aviso não aparece;
  - nota no C4.

  Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: `b6ce8d4` (testes) → `024b1ed` (código).
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 701 testes passando (95,16% de linhas / 90,62% de ramos; `gamificacao.js` e `PontosAviso.vue` com 100% de linhas, agora na meta de cobertura) e `npm run build` sem erro. Sem as capturas em 360 px e 1366 px: a localização do PC da autora não funcionou no `npm run dev` para fazer o check-in (combinado com o revisor).
- Revisão humana: Álvaro Bento revisou o PR #231. Ajustes aplicados, com os testes antes do código:
  - `gamificacao.js` e `PontosAviso.vue` na meta de cobertura do `vitest.config.js`;
  - plano de testes atualizado (avaliar mostra o aviso, editar não);
  - repasse dos pontos protegido por `try/catch` nas duas stores: um bloco ausente, malformado ou uma falha da store não desfaz o check-in ou a avaliação já gravados;
  - `fila.ultimosPontos` retirado;
  - os três campos validados como no `openapi.yaml`;
  - a store limpa no logout e no 401;
  - testes de dois avisos de mesmo total, aviso aberto antes de montar e bloco ruim depois de um válido;
  - o "×" fora da região viva;
  - C4 e comentário do simulado atualizados.

  Os comentários sugeridos no código (JSDoc, `App.vue` e o `76px`) ficaram de fora por serem sugestão.
- Situação: aguardando nova revisão.

## #205 — Reenvio da confirmação sem 500 que revela conta pendente

- Issue: [#205](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/205), apontada na revisão da BE-20 (#204). PR: [#232 — #205: reenvio responde o mesmo 200 quando dá erro inesperado](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/232).
- Ferramenta: Claude (Anthropic).
- Apoio: teste e correção do `ConfirmacaoEmailService.reenviar()`. O trecho que só roda para conta pendente (leitura do limite por conta, no cache em banco, e `enviar_link`) passou a capturar qualquer exceção, registrar no log só o id da conta, o nome da exceção e o arquivo e a linha do último ponto do código do projeto, sem mensagem nem traceback (ADR 0008), e deixar a rota responder o mesmo 200 de conta inexistente (RF02.2). C4 4b: nota "Erro inesperado no reenvio (#205)". O código foi gerado pela IA.
- Decisões: captura `Exception`, e não só `DatabaseError`, porque qualquer 500 nesse trecho vaza do mesmo jeito, inclusive um bug que só aparece em produção. A BLE001 está ativa no padrão do ruff 0.17.4 (o fixado no `requirements-dev.txt`) e só aceita `except Exception` que registre o traceback, como os `logger.exception` do Leitor de Cardápio. Aqui o traceback não pode ir ao log, então a linha leva `# noqa: BLE001`; sem ele, o `ruff check` falha. Descartados: capturar na view (a busca da conta roda igual para qualquer e-mail e não vaza nada) e `transaction.on_commit(..., robust=True)`, que registra a mensagem e o traceback da exceção e poderia levar o e-mail ao log.
- TDD: `3d6debd` (`test`, 3 casos falhando com 500: erro de banco no INSERT do token, erro de banco na leitura do limite por conta e `ValueError` na montagem do link) → `a320d4c` (`fix`).
- Validação local (SQLite, Python 3.14): `pytest` sem `apps/cardapio` (falta o `bs4` no venv local) com 1144 testes aprovados e 1 ignorado; `ruff check`, `ruff format --check` e `bandit -lll` aprovados. `apps/cardapio`, `testes-mysql`, `semgrep` e `pip-audit` ficam com o CI.
- Revisão humana: [revisão de corinaxc no #232](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/232#issuecomment-7081731700), sem críticos. O ponto importante pedia tirar o `# noqa: BLE001`, por entender que a regra não estava ativa (o padrão do ruff já foi só E4, E7, E9 e F). Conferido no ruff 0.17.4: a regra está ativa, e sem o `noqa` o `ruff check` acusa a linha. Os outros oito `except Exception` passam porque chamam `logger.exception`. O `noqa` ficou, e as frases do C4 e deste registro foram corrigidas para dizer o motivo certo. As três sugestões foram aplicadas: teste do erro depois de o e-mail sair (o link chega, a resposta não muda e a vaga não é contada), arquivo e linha do último ponto do código do projeto no log, e comentário do `except` em duas linhas.
- TDD dos ajustes: `41446a9` (`test`, 4 testes falhando: os três casos sem o local do erro no log e o caso novo) → `3a20853` (`fix`). Conflito com a `develop` no `AI-USAGE.md` (entrada da FE-10, #231) resolvido no merge `26db3a3`, mantendo as duas entradas.
- Validação após os ajustes: `pytest` sem `apps/cardapio` com 1145 testes aprovados e 1 ignorado; `ruff check`, `ruff format --check` e `bandit -lll` aprovados.
- Situação: ajustes da revisão aplicados; aguardando o CI e a aprovação.

## BE-14 — Pontuação

- Issue: [#166](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/166). PR: [#235 — BE-14: pontuação de check-in e avaliação](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/235).
- Ferramenta: Claude (Anthropic).
- Apoio: testes e implementação da regra dos pontos em `PontuacaoService.registrar_contribuicao`, seguindo o guia da BE-14: `PontuacaoRepository` (trava por conta com `select_for_update`, criação da linha faltando num savepoint com o `IntegrityError` do UNIQUE virando nova leitura com trava, soma do semestre carregando e salvando para o `auto_now` do desempate), `OrigemContribuicaoRepository` (marcador `pontos_concedidos_em` lido do banco, mesma refeição por campus + tipo + data, avaliação oculta fora), `PontuacaoPolicy` (só o tipo, RI11) e `SemestreResolver` (RN12, datas pelo construtor nos testes). `ParametrosGamificacaoConfig` ganhou `semestre_inicial = "2026.2"` e o término de 2026.2 em 14/12/2026. `TipoContribuicao`, `RefeicaoRef` e `ResultadoPontuacao` foram para `gamificacao/contribuicao.py` para evitar import circular com a política e o repositório; Fila e Avaliação continuam importando de `pontuacao_service`. C4 4a: `avaliacaoOculta`, `semestreInicial`, `somarPontosSemestre` sem `agora` e as notas da avaliação oculta e do semestre sem data. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Decisões (grupo, 22/11/2026): semestre sem data configurada é `"2026.2"`; término de 2026.2 em 14/12/2026; avaliação ocultada não pontua e os pontos concedidos antes da ocultação ficam; este PR entra antes do #225 (BD-12), que faz o rebase. `apagar_contadores` não entra aqui (é do #225). Sem `bonusSemana` no contrato (sequência é a BE-E6). No check-in que libera a avaliação, os dois pontos são da mesma refeição, então o total e a linha do semestre são gravados uma vez só.
- TDD: `test` (os arquivos de unidade falham com `ImportError`; endpoints, integração e config com 6 falhas) → `feat`.
- Sabotagem manual (módulo crítico): 18 alterações (sem "uma vez só", oculta pontuando, avaliação sem check-in, check-in sem liberar, liberação ignorando o campus, liberando oculta, check-in de outra conta, check-in ignorando o tipo, sem marcar, `.update()` sem `auto_now`, semestre fixo, término exclusivo, semestre seguinte errado, semestre vazio errado, saída valendo 10, `avaliacaoLiberada` zerado, sem trava e sem savepoint). As 16 primeiras derrubam testes no SQLite; as duas da trava e do savepoint, só os testes de concorrência no banco MySQL/MariaDB, como esperado.
- Validação local: SQLite (Python 3.13): `pytest` com 1814 testes aprovados e 6 ignorados (eram 1766 e 3 na `develop` em `1f893c7`; os 3 novos ignorados são os de concorrência), cobertura de `apps` de 99% e 100% nos módulos novos; `ruff check`, `ruff format --check`, `bandit -lll`, `makemigrations --check` (nenhuma migration nova) e `spectacular --validate --fail-on-warn` (`openapi.yaml` idêntico ao gerado, sem mudança no contrato). MariaDB 10.11 com READ COMMITTED: testes de gamificação, fila, avaliação e config (363) aprovados, inclusive os 3 de concorrência. MySQL 8.4 (Docker, Python 3.15): os 3 testes de concorrência aprovados. `testes-mysql` (MySQL 8.4), `semgrep` e `pip-audit` ficam com o CI.
- Revisão humana: Álvaro Bento revisou o PR #235 (com o PR Review Toolkit do Claude Code; o deadlock foi conferido à mão). Ajustes aplicados, com os testes antes do código:
  - deadlock entre editar a avaliação e fazer check-in na mesma refeição (a edição travava a avaliação e depois a conta; o check-in, a conta e depois a avaliação): o `AvaliacaoService` passa a travar a conta antes, com o novo `PontuacaoService.travar_conta`. Reproduzido no MariaDB (erro 1213) pelos services de verdade antes da correção;
  - `marcar_pontuada` devolve se marcou; sem marcar, a pontuação levanta `OrigemContribuicaoNaoEncontradaError` e não concede nada (um `origem_id` inexistente ou de outro tipo pontuava a cada chamada);
  - testes de rollback com a pontuação real no check-in (com avaliação para liberar) e na avaliação: não sobra registro, marcador nem ponto;
  - testes de concorrência com a sobreposição forçada dentro do serviço (sem a trava, o check-in duplo agora falha sempre) e o caso de duas avaliações ao mesmo tempo depois do check-in;
  - sanidade dos rótulos e da ordem dos semestres na config, teste do término de 2026.2 só pela chave, cópia das datas no `SemestreResolver`, política cobrindo todo `TipoContribuicao`, pergunta de saída que não libera a avaliação, `RefeicaoRef.tipo_refeicao` como `TipoRefeicao`;
  - docstrings (passo 3, semestre seguinte, `semestre_inicial` sem prazo de validade, valores dos pontos só na `PontuacaoPolicy`) e C4: `travarConta` e a nota do deadlock no 4a e no C4 da Avaliação, `marcarPontuada` devolvendo `bool`, `avaliacaoOculta` no 4b e `semestreInicial` nos quatro diagramas.

  O check-in não trava a conta antes: a pontuação que roda nele escreve na avaliação, mas a que roda na avaliação só lê o `Checkin`, então não há ciclo desse lado.
- TDD da revisão: `test` (deadlock com erro 1213 no MariaDB; trava, origem inexistente, cópia das datas e política vermelhos no SQLite) → `fix`. Sabotagem dos ajustes: sem `travar_conta` (deadlock de volta), sem `select_for_update` (o check-in duplo falha nas 3 rodadas) e sem o `raise` do marcador (4 testes falham).
- Validação após a revisão: SQLite (Python 3.13): `pytest` com 1828 aprovados e 8 ignorados (os 5 de concorrência), cobertura de `apps` de 99% e 100% nos módulos da pontuação; `ruff check`, `ruff format --check`, `bandit -lll`, `makemigrations --check` e `spectacular --validate --fail-on-warn` (contrato sem mudança). MariaDB 10.11 com READ COMMITTED: gamificação, fila, avaliação e config (381) aprovados, inclusive os 5 de concorrência.
- Situação: ajustes da revisão aplicados; aguardando o `testes-mysql` do CI e a nova revisão.

## BE-15 — Previsão de pico

- Issue: [#167](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/167). PR: [#236 — BE-15: previsão da fila (GET /api/fila/previsao/)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/236).
- Ferramenta: Claude (Anthropic).
- Apoio: testes e implementação dos seis passos do Nível 4c da Fila, uma classe por passo: `JanelaHistoricoResolver` (4 semanas anteriores no mesmo dia da semana, sem o próprio dia), `FaixaHorarioGenerator` (faixas de 15 min cobrindo o horário do Anexo A, última faixa cortada no fim da refeição), `CheckinRepository.contar_por_faixa` com `ContagemDia` (uma consulta agrupada, na forma conferida pela BD-10; só os dias com dados; o check-in do minuto final na última faixa), `SuficienciaDadosValidator` (3 dias distintos), `MediaPorFaixaCalculator` (média só nos dias com dados, faixa vazia conta como zero, em `Fraction`) e `ClassificadorNivelFila` (cortes de 25/50/75%, `NivelFila`). O `PrevisaoService` monta a `PrevisaoPico`; no empate, todas as faixas com a maior média são longas e pico. A `PrevisaoView` sai do 501 com os mesmos 400 `parametros_invalidos` e 404 `campus_nao_encontrado` do cardápio e do resumo das avaliações (#217). Contrato: descrição do endpoint detalhada e `nivel` como enum (`NivelEnum`), `openapi.yaml` regerado. C4 4c: tipos `Fraction` e a nota dos detalhes da BE-15. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Decisões: o dia pedido não entra na janela (a refeição de hoje pode estar em andamento), e a janela só usa dias que já passaram; médias em fração exata, para o corte de 75% e o empate não dependerem de arredondamento; `status` continua texto no contrato (um `ChoiceField` geraria um `StatusEnum` genérico no schema). Sem `esperaEstimadaMin` (passo 7, BE-E1).
- TDD: `e1596ce` (78 testes novos; os arquivos de unidade falham com `ImportError` e os de endpoint contra o 501) → `2114507`.
- Sabotagem manual (módulo crítico): 18 alterações (janela incluindo o dia e com 5 semanas, última faixa sem corte, mínimo exclusivo, dia só com zeros contando, média em `float`, cortes inclusivos, faixa mais cheia moderada, pico aproximado, máxima errada, minuto final fora, faixas sobrepostas, dias sem dados na média, contagem sobrescrita, sem filtro de campus, data padrão em UTC, parâmetro repetido aceito, e uma equivalente, só de comentário). Na primeira rodada, a contagem sobrescrita sobreviveu; ganhou o teste das 14h15 com as 14h30, e as 17 não equivalentes passaram a derrubar ao menos um teste. Cada rodada com `timeout 60` e limite de memória, para uma mutação em loop contar como morta.
- Validação local (SQLite, Python 3.14): `pytest` com 1912 testes aprovados e 6 ignorados (eram 1834 na `develop` em `f2f8920`), cobertura de `apps` de 99% e 100% nos módulos novos; `ruff check`, `ruff format --check`, `bandit -lll` e `spectacular --validate --fail-on-warn` aprovados. `testes-mysql` (inclusive o `EXPLAIN` da BD-10), `semgrep` e `pip-audit` ficam com o CI.
- Revisão humana: [revisão de Poviovsky no #236](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/236#issuecomment-7084263068), com uma mudança pedida e três sugestões. Ajustes:
  - bloqueio: o preenchimento do número e dos hashes deste PR (`ca3edef` e `baeb8e3`) tinha trocado também os marcadores da entrada da FE-09, que é de outro PR; a entrada da FE-09 voltou a ser a da `develop` (`334e07a`);
  - data futura: a janela passa a usar só os dias que já passaram. Pedida a quarta seguinte, a primeira data da janela seria hoje, com a refeição talvez em andamento. O "hoje" de Brasília é calculado uma vez na view e passado ao `PrevisaoService` e ao `JanelaHistoricoResolver`, como o `agora` do check-in; `help_text` de `data`, descrição do endpoint e C4 4c atualizados, `openapi.yaml` regerado;
  - especificação SDD da issue #167 atualizada com o contrato final;
  - a conversão repetida para `Fraction` no classificador ficou, como o revisor sugeriu: ela deixa o método aceitar `int`.
- TDD da revisão: `e1c4703` (`test`, 29 falhas) → ``8649b2f``. Sabotagem da regra nova: janela com `<=`, sem o filtro e "hoje" em UTC; as três derrubam ao menos um teste.
- Validação após a revisão: testes da fila e do contrato (275) aprovados localmente (SQLite, Python 3.14); `ruff check`, `ruff format --check` e `spectacular --validate --fail-on-warn` aprovados. A suíte completa e o `testes-mysql` ficam com o CI.
- Situação: ajustes da revisão aplicados; aguardando a nova revisão.

## FE-11 — FilaPrevisao na tela do campus

- Issue: [#172](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/172). PR: [#234 — FE-11: FilaPrevisao na tela do campus](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/234).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - `FilaPrevisao` nova na seção da fila: chama `GET /api/fila/previsao/` com o campus, a refeição e o dia escolhidos no cardápio, sem login, e mostra as faixas de 15 minutos com o nível de cada uma;
  - pico em destaque em todas as faixas com `ehPico`, com o resumo "Pico previsto" ou "Picos previstos" no empate, e "Dados insuficientes" sem faixas nem valor de reserva (RF13, RN06);
  - estados de carregando, erro com "Tentar novamente" (menos no 400 e no 404) e um 501, como defesa contra um backend sem a rota, como "Previsão fora do ar no momento";
  - a previsão da refeição encerrada sai junto com o check-in (RN05);
  - `carregarPrevisao` na `filaStore`, com cache por campus, refeição e dia, o mesmo pedido saindo uma vez só e a resposta validada;
  - o cartão "Em breve" e a legenda repetida saíram da `FilaView`, e o "Como vai funcionar?" virou "Como funciona?", com o texto no presente;
  - previsão de exemplo no simulado (almoço com 3 picos empatados, café com 1, Fazenda Água Limpa com dados insuficientes), com as validações do contrato e o 501 simulável;
  - nota no C4.

  Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: `16654a4` (testes) → `d93139b` (código).
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 778 testes passando (95,38% de linhas / 91,11% de ramos) e `npm run build` sem erro; layout conferido em 360 px e 1366 px no DevTools, com as capturas no PR.
- Revisão humana: Álvaro Bento revisou o PR #234. Ajustes aplicados, com os testes antes do código:
  - uma resposta `disponivel` sem pico, ou `dados_insuficientes` com faixas, vira erro;
  - a lista de faixas virou um grid único, que encolhe em 360 px;
  - os três trechos contraditórios do C4 foram corrigidos;
  - a previsão carregada e a "indisponível" valem 5 minutos, como o cardápio;
  - testes de corrida com `forcar`, "Tentar novamente" por status, RN05 às 16h, no limite de 19h30/19h31 e com o relógio virando, e dia passado sem previsão;
  - os estados ficam numa região `aria-live`, com a lista fora dela;
  - o erro de resposta inválida leva a chave e o corpo;
  - os cabeçalhos da `filaStore` e do simulado foram atualizados, e as props novas da `FilaView` passaram a ser obrigatórias;
  - a RN06 entrou na rastreabilidade.

  Os comentários novos sugeridos no código ficaram de fora por serem sugestão.

  Na segunda revisão, depois da BE-15 (#236) entrar na develop, os ajustes foram:
  - os textos que tratavam a BE-15 como futura (cabeçalhos da `filaStore` e do simulado, C4) foram atualizados, e o 501 ficou só como defesa;
  - com a tela parada, a `FilaPrevisao` confere a validade a cada minuto e, enquanto revalida, mantém as faixas antigas;
  - um `@supports` cobre os navegadores sem `subgrid`.

  Na terceira conferência, a revalidação passou a rodar em segundo plano: não passa pelo "Carregando…", não insiste num erro (para isso há o "Tentar novamente") e, se falhar, mantém a previsão antiga e tenta de novo no minuto seguinte. Há testes de rede fora e de falha da revalidação.
- Situação: aguardando nova revisão.

## BE-16 — Progresso e adesão

- Issue: [#168](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/168). PR: [#237](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/237)
- Ferramenta: Claude (Anthropic).
- Apoio: testes e implementação seguindo o guia da BE-16: `Patente` (`StrEnum` na ordem dos limiares), `PatenteResolver` (`patente` e `falta_para_proxima` com `bisect_right`, limiares lidos da `ParametrosGamificacaoConfig` e conferidos no construtor: um por patente, o primeiro 0, crescentes), `Progresso` (só os 7 campos do contrato) e `ProgressoService.montar(conta, hoje)` (só leitura, sem trava e sem criar linha; sem `PontuacaoUsuario`, zero ponto e sem adesão). `PontuacaoRepository.alterar_adesao` abre a própria transação, reaproveita `travar_por_conta` (cria a linha que falta e mantém a ordem de travas da BE-14) e grava só `participa_ranking` e `atualizado_em`, sem tocar na `PontosSemestreCampus`. `ProgressoView` e `RankingAdesaoView` saem do 501 (200 e 204). Contrato: `help_text` de `sequencia` e `diasNaSemana` e `openapi.yaml` regerado (só descrição). C4 4c: notas do `Progresso` desta Release e dos campos de sequência. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Decisões (grupo, 22/11/2026): os campos de sequência ficam no contrato, com `sequencia` = `sequencia_atual`, `diasNaSemana` = 0 e `minimoDias` da config até a BE-E6. Sem posição, Bandeja de Ouro nem `distintivo` (backlog, seção 3, item 6). A linha que falta é criada na adesão, nunca no `GET`. O 401 sem sessão não foi duplicado nos testes novos (já coberto por `test_acesso_contrato.py` e `test_csrf_rotas_reais.py`).
- TDD: `test` (os arquivos de unidade falham com `ImportError`; adesão e endpoints com 20 falhas contra o 501) → `feat` → `docs`.
- Sabotagem manual (módulo crítico): 6 alterações (`<=` virando `<` no limiar, limiares fixos no código, falta da patente errada, `save()` sem `update_fields` na adesão, gravar a linha do semestre na adesão, criar linha no `GET`). Todas derrubam ao menos um teste no SQLite.
- Validação local: SQLite (Python 3.13): `pytest` com 1977 testes aprovados e 8 ignorados (eram 1917 na `develop` em `e651805`), cobertura de `apps` de 99% e 100% nos módulos novos e nos alterados; `ruff check`, `ruff format --check`, `bandit -lll`, `makemigrations --check` (nenhuma migration nova) e `spectacular --validate --fail-on-warn` (diff do `openapi.yaml` só de descrição). `testes-mysql`, `semgrep` e `pip-audit` ficam com o CI.
- Revisão humana: pendente (revisão de outra frente, DoD 1.4).
- Situação: aguardando revisão.

## BE-17 — Ranking por campus

- Issue: [#185](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/185). PR: [#239](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/239)
- Ferramenta: Claude (Anthropic), pelo Claude Code.
- Apoio: testes e implementação do `GET /api/ranking/{campusId}/`: `PontuacaoRepository.elegiveis` (na forma do BD-10: `EXISTS` dentro de `CASE`, com `alias`, sem join, ordem `-pontos, atualizado_em`, sem corte), `RankingService` (`semestre_corrente` pelo `SemestreResolver`; `top_publico` com o `LIMIT` do `tamanho_ranking` no banco e as contas numa segunda consulta, por `in_bulk` com a pontuação junto), `LinhaRanking`/`LinhaRankingPublica` e `RankingPublicoMapper` (posição, apelido e patente dos pontos totais, sem pontos nem `distintivo`). A `RankingView` sai do 501 e usa o `buscar_campus` (404 `campus_nao_encontrado`). O `test_indices_bd10.py` passa a chamar o próprio `elegiveis`. Docs: nota da Release no C4 4c e texto do `indices-bd10.md`. O código foi gerado pela IA; os commits foram feitos pelo Claude Code a pedido do autor do PR.
- Decisões: sem `distintivo`, `classificacao` e `posicaoDe` nesta Release (backlog, seção 3, item 6); a patente é a dos pontos totais, os pontos do semestre só ordenam; conta pendente ou removida também fica de fora (filtro por `status = ativo`). Contrato sem mudança: o `openapi.yaml` da BE-03 já tinha a resposta (`test_contrato_openapi` verde).
- TDD: `test` (os três arquivos novos falham com `ImportError` antes do código) → `feat` → `docs`.
- Sabotagem manual (módulo crítico): 9 alterações (sem filtro de adesão, sem filtro de conta ativa, aceitar zero ponto, desempate invertido, desempate por id, sem corte, sem `select_related`, posição a partir de 0, patente pelos pontos do semestre). Todas derrubam ao menos um teste no SQLite.
- Validação local: SQLite (Python 3.14): `apps/gamificacao` e os testes de contrato, de índices (BD-10) e de CSRF com 260 aprovados e 5 ignorados; `ruff check` e `ruff format --check`. A suíte completa, o `testes-mysql` (com o EXPLAIN do BD-10 no MySQL), `semgrep` e `pip-audit` ficam com o CI.
- Revisão humana: pendente (revisão de outra frente, DoD 1.4).
- Situação: aguardando revisão.

## FE-12 — ProgressoView (Meu progresso)

- Issue: [#173](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/173). PR: [#238 — FE-12: ProgressoView (Meu progresso)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/238).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - `ProgressoView` nova em `/progresso`, na versão simplificada da issue: patente, pontos totais e "Faltam N pontos para X" com barra, ou "Você chegou à patente máxima";
  - `RankingAdesaoToggle`: interruptor (`role="switch"`) com o aviso de que o apelido e a patente ficam visíveis para todos no ranking do semestre;
  - `BotaoSair`, que encerra a sessão e volta para a Início;
  - visitante vê o `ConviteLogin`, sem redirecionar e sem pedir o progresso;
  - `gamificacaoStore` com progresso, ranking por campus e adesão: as respostas são validadas contra o OpenAPI, o mesmo pedido sai uma vez só e a mudança de adesão recarrega o progresso e os rankings abertos e limpa os comentários guardados;
  - `constants/patentes.js` com as 5 patentes e os limiares do Anexo A;
  - item "Meu progresso" no menu da Início;
  - progresso, adesão e ranking de exemplo no simulado, com o 501 simulável;
  - nota no C4.

  Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: `7b1944a` (testes) → `acb70f9` (código) → `b48a39d` (docs).
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 829 testes passando (95,57% de linhas / 91,24% de ramos) e `npm run build` sem erro; layout conferido em 360 px e 1366 px no DevTools, com as capturas no PR.
- Dependência: quando o PR foi aberto, a BE-16 (#168) ainda respondia 501, e a tela mostrava "Progresso ainda não disponível", sem erro.
- Revisão humana: Álvaro Bento revisou o PR #238. Ajustes aplicados, com os testes antes do código (`bc8bb4a` → `e17655d` → `202f402` → `c3637a6`):
  - com o 204 da adesão, o `participaRanking` muda na hora e o progresso recarrega sem voltar a "carregando", então o interruptor não some; se o recarregamento falhar, o novo estado fica e o progresso é pedido de novo na próxima abertura;
  - o `limpar()` descarta o pedido de progresso em andamento, os rankings e os pedidos de ranking, e uma resposta que chega depois do logout ou de um pedido mais novo é descartada;
  - o erro de uma mudança de adesão feita antes de um 401 não passa para a próxima sessão;
  - o aviso do interruptor fala só do ranking do semestre, e o título virou "Participar do ranking";
  - se o servidor não confirmar a saída, o `BotaoSair` fica na tela e avisa (`role="alert"`) que o servidor não confirmou;
  - o `campusId` do ranking é convertido para número;
  - o `patenteDosPontos` passou para o simulado;
  - o C4 foi corrigido, e os comentários sugeridos entraram (origem dos limiares, JSDoc da store e notas do simulado);
  - testes novos de corrida, 401, ranking fora do contrato, 501 do ranking, falha ao sair, falha ao desligar e limiares da barra.
- Validação após a revisão: `npm run lint:ci` sem achados, `npm run test:ci` com 858 testes passando (95,73% de linhas / 91,45% de ramos) e `npm run build` sem erro.
- Depois que a BE-16 (#237) entrou na `develop`, o conflito do `AI-USAGE.md` foi resolvido e os textos que a tratavam como futura (cabeçalhos da store e do simulado, nomes de testes, C4 e descrição do PR) foram atualizados: o progresso e a adesão já respondem 200 e 204, e o 501 ficou como defesa; o ranking continua em 501 no backend.
- Na segunda revisão, Álvaro Bento confirmou os ajustes e deixou uma pendência: o `sair()` da `HomeView` ainda redirecionava sem avisar quando o servidor não confirmava. Em vez de abrir outra issue, a correção entrou neste PR (`669f43a` testes → `ae3c022` código → `2634371` C4): a lógica de sair foi para o composable `useSair`, usado pelo `BotaoSair` e pelo item "Sair da conta" do menu da Início. Na Início, a tela continua onde está, recarrega as avaliações de hoje e mostra o mesmo aviso (`role="alert"`) quando o servidor não confirma. O `BotaoSair` não entrou direto no menu porque o menu fecha ao clicar, e o aviso sumiria junto.
- Validação após a segunda revisão: `npm run lint:ci` sem achados, `npm run test:ci` com 864 testes passando (96,09% de linhas / 92,22% de ramos) e `npm run build` sem erro.
- Na terceira revisão, Álvaro Bento pediu três ajustes: resolver o novo conflito do `AI-USAGE.md` (a BE-17, #239, entrou na `develop`), atualizar os textos que ainda diziam que o ranking responde 501 (JSDoc do `estadoDaFalha`, cabeçalho do simulado e descrição do PR; agora as três rotas respondem e o 501 vale só como defesa) e corrigir a formatação do JSDoc do `useSair` apontada pelo Prettier.
- Situação: ajustes da terceira revisão aplicados; aguardando o merge.

## #240 — Deploy automático (CD)

- Issue: [#240](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/240). PR: [#241](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/241)
- Ferramenta: Claude (Anthropic).
- Apoio: desenho do CD e código gerado pela IA: `.github/workflows/deploy.yml` (push na `main`, espera o Backend CI e o Frontend CI do mesmo commit, SSH com a chave do servidor fixada em secret, `concurrency` sem cancelar), `deploy/cd/deploy.sh` (instalado como `/usr/local/bin/bandejao-deploy`: trava, confere branch, mudanças locais e commit na `origin/main`, backup do banco antes das migrations, fast-forward, `docker compose up -d --build --wait` e conferência de `/api/campi/`; pula um commit mais antigo que o que está no ar) e a seção "Deploy automático (CD)" do `deploy-producao.md`. Configuração na VM e no GitHub feita pelo autor, guiada passo a passo no chat. Os commits foram aplicados pelo autor do PR.
- Decisões (autor, 22/11/2026): o deploy dispara pela `main`, sem aprovação manual; a chave do GitHub fica presa ao script por `command=...,restrict` no `authorized_keys`; sem rollback automático (as migrations rodam na subida do backend), com o backup e o commit anterior no log.
- Validação local: o script rodou contra repositórios git locais, com o `docker` e o `curl` simulados: deploy normal, commit atrasado (pulado), re-run do mesmo commit, commit fora da `main`, mudança local, trava ocupada (status 75), falha do Compose (mostra como voltar) e branch errada.
- Validação na VM (22/11/2026): a chave do deploy não roda outro comando (`whoami` respondeu com o uso do script); com um commit real, o script rodou e parou em "a VM está na branch 'develop'", sem mudar nada.
- Ajustes da revisão de eusojj ([CHANGES_REQUESTED em 22/11](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/241)), código gerado pela IA: reload do Caddy quando o `Caddyfile` muda (bind mount); rotação dos backups só depois de um deploy que deu certo, com `ultimo-ok.sql.gz` fora da rotação e falha da rotação no log; tempo limite em cada passo (`fetch`, backup, Compose, reload, prune), com mensagem própria para o status 124; conferência do fast-forward antes do backup; commit inexistente separado de "fora da `main`"; falha do `git status` e do `prune` no log; health check exigindo 200 no PWA e na API; log e trava testados antes do `flock` (status 73), com o "outro deploy rodando" também no syslog. Workflow: `--branch main` e nova tentativa quando o `gh` falha, limite por step (41 e 58 min, job em 100) e `ConnectTimeout=30`. Guia: passo 5 (troca da VM para a `main`), texto da VM no futuro até a release, `fetch` no deploy à mão, variables em vez de secrets e nota em "Cuidados" (merge na `main` é deploy). O item 14 (ADR de CD e "Require approvals" na ADR 0015) ficou para discussão do grupo.
- Testes dos ajustes: `backend/tests/test_deploy_cd.py` (40 testes), com `docker`, `curl` e `logger` falsos e repositórios git de verdade: os cenários do teste local de antes, mais `Caddyfile` alterado, reload que falha, passo travado (tempo limite libera a trava), rotação sem apagar o backup de antes da migration, PWA ou API com 301/502/sem resposta, trava ocupada e log ou trava sem escrita; e leitura do workflow (gatilho, environment, `vars.`, sem `${{ }}` no `run:`). Sabotagem: contra o `deploy.sh` anterior, 18 dos testes do script falham. Validação local: `test_deploy_cd.py` e `test_cron_producao.py` (89 aprovados), `ruff check` e `ruff format --check`; a suíte completa, o `testes-mysql`, o `semgrep` e o `pip-audit` ficam com o CI.
- Ajustes da segunda revisão de eusojj (CHANGES_REQUESTED em 22/11, 23:10), código gerado pela IA: o Caddy passa a ser recriado (`up -d --no-deps --force-recreate caddy`) quando o `Caddyfile` muda, com conferência do conteúdo visto pelo container (`cat | cmp`), porque o bind mount de um arquivo só fica preso ao arquivo antigo e o `caddy reload` leria a configuração velha; o mesmo vale para a instrução à mão em "Atualizar". Tempos: step de deploy em 70 min, job em 115, prune em 2 min. Sugestões: `mysqldump` com `timeout` dentro do container (14 min), `pkill` na mensagem de erro do backup; 5 erros seguidos do `gh` param a espera; AVISO com mais de 20 backups de deploy; guia com qual backup restaurar e tabela dos status (0, 1, 2, 73, 75; 124 e 137); `mkdir` da pasta de log sai com 73; erro do `git merge-base` (128) separado de "não é ancestral"; 137 descrito também como KILL de fora.
- Testes da segunda revisão: `test_deploy_cd.py` passou a 54 testes: espera pelo CI rodando o `run:` do workflow no bash com `gh` e `sleep` falsos (verde, vermelho, cancelado, pendente, erro do `gh` e 5 erros seguidos), conexão que cai no meio (HUP no grupo de processos e saída fechada durante o `compose up`), permissão `600` do backup e `700` da pasta, nova tentativa do health check (502 e 000 antes do 200), Caddy recriado, recriação que falha e Caddy que ainda vê o arquivo antigo, backups acumulados, pasta de log que não pode ser criada, `cancel-in-progress: false` e leitura do workflow como YAML; o `sleep` do teste da trava não fica mais órfão. Sabotagem: sem o `trap '' HUP PIPE`, o teste da conexão falha; contra o `deploy.sh` da rodada anterior, 6 testes falham; contra o workflow anterior, o teste dos 5 erros do `gh` falha. Validação local: `test_deploy_cd.py` (54) e `test_cron_producao.py` (49) aprovados, `ruff check` e `ruff format --check`; a suíte completa e o `testes-mysql` ficam com o CI. Na VM (22/11): o container do `db` (`mysql:8.4`) tem o `timeout` do GNU coreutils (`/usr/bin/timeout`).
- Ajustes da terceira revisão de eusojj (APPROVED em 23/11, com sugestões), código gerado pela IA: a conferência do Caddy passa a ser pelo conteúdo que o container vê, e não pelo `git diff` (num "Re-run" depois de uma falha no meio, o diff vinha vazio e o Caddy ficava com a configuração antiga); a falha do `exec` (Caddy fora do ar, por exemplo por erro de sintaxe) aparece separada de "vê o arquivo antigo", com o `docker compose logs --tail 50 caddy`; contador de erros do `gh` por workflow (`declare -A`); limite do backup em minutos inteiros (`BANDEJAO_LIMITE_BACKUP_MIN`, padrão 15), com o do `mysqldump` sempre 1 min menor; o `mkdir` da pasta de log mostra o motivo da falha; comentários do pior caso acertados (~59 min); `PyYAML==6.0.3` fixado no `requirements-dev.txt`. O `caddy validate` antes da recriação não foi feito: a conferência depois da recriação já pega o Caddy que não sobe.
- Testes da terceira revisão: `test_deploy_cd.py` passou a 69 testes: re-run depois de falha ainda recria o Caddy, Caddy preso ao arquivo antigo, Caddy fora do ar, o `merge-base` com 128 em cada uma das três conferências (`git` falso que repassa ao de verdade), ordem dos steps sem `if`/`continue-on-error`, erros de um só workflow do `gh`, sucesso zerando o contador, limite de 20 backups (`-gt`), limite do backup calculado e inválido; o `gh` falso não usa mais `sed -i` (roda no macOS) e a docstring do SIGHUP foi corrigida. Sabotagem: contra o `deploy.sh` da segunda rodada, 11 testes falham (Caddy e limite do backup); contra o da primeira, os 3 do `merge-base`; contra o workflow da segunda, os 2 do contador do `gh`; com `continue-on-error` na espera, o teste da ordem dos steps. Validação local: `test_deploy_cd.py` e `test_cron_producao.py` (118 aprovados), `ruff check` e `ruff format --check`; a suíte completa e o `testes-mysql` ficam com o CI.
- Pendente: reinstalar o `/usr/local/bin/bandejao-deploy` na VM com a versão nova depois do merge; primeiro deploy pelo workflow, depois da release `develop` → `main` e da troca da VM para a `main`.
- Revisão humana: [revisões de eusojj](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/241): mudanças pedidas em duas rodadas e aprovação na terceira (23/11), com sugestões aplicadas depois.
- Situação: aprovado; ajustes das sugestões da aprovação aguardando o CI. Conflito do `AI-USAGE.md` com a `develop` (entradas da BE-17, #239, e da FE-12, #238) resolvido no merge da `develop`, mantendo as entradas na ordem em que entraram.

## BE-10 — Deploy do M2 (HSTS e log sem token)

- Issue: [#137](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/137). PR: [#247](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/247)
- Ferramenta: Claude (Anthropic). O guia ("o que falta para fechar o deploy do M2") e o protótipo testado numa cópia da `develop` em `9adb85a` foram feitos com o Claude Code em 22/11/2026; a implementação final, a partir do guia, foi feita com o Claude.
- Apoio: `SECURE_HSTS_SECONDS` vindo do `.env` (padrão 3600 sem `DEBUG` e 0 com `DEBUG`), sem subdomínios e sem preload; `SILENCED_SYSTEM_CHECKS` só com `security.W005`, `W008` e `W021`; `config/log_gunicorn.py` (`LogDeAcessoSemToken`, que põe o `MascaraTokenDoPath` no logger `gunicorn.access`); `entrypoint.sh` com `--logger-class` e `--access-logformat` sem o `%(f)s` (Referer); `tzdata==2026.6` no `requirements-prod.txt`; `requirements-ci-mysql.txt` incluindo o `requirements-prod.txt` (o job `testes-mysql` instala e audita o `gunicorn` e o `tzdata`); `cache-dependency-path` e comentário do `check --deploy` no `backend-ci.yml`; `.env.example` e `deploy-producao.md` (tabela do `.env`, "Conferir" e "Ver logs"). O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Decisões (guia da BE-10, 22/11/2026): HSTS no Django, e não no `Caddyfile` (cabeçalho duplicado); começar em 1 hora e subir para 1 ano no `.env` da VM depois do M2 estável (frente de banco, fora do PR); `SECURE_SSL_REDIRECT` desligado (o Caddy já redireciona com 308); o CI continua com `check --deploy` sem `--fail-level WARNING` por causa do W009 da chave curta, e o zero aviso fica com o `test_check_deploy_passa_sem_avisos`; log de acesso mantido, sem o Referer e com o token mascarado. Nenhuma rota, migration ou mudança em `apps/`, no `Dockerfile`, no Compose ou no `Caddyfile`.
- TDD: `test` (`tests/test_deploy_be10.py`: 7 falhas pelo motivo previsto no guia — `SystemCheckError` com W004 e W008, `AttributeError` nos três de HSTS, lista de avisos vazia, `tzdata` faltando e `entrypoint.sh` sem o logger; o do log ignorado sem o gunicorn e com `ModuleNotFoundError` com ele) → `test` (correção: `check --deploy` independente do `.env` local) → `feat` → `docs`.
- Validação local: SQLite (Python 3.14): `pytest` com 2084 testes aprovados e 11 ignorados (eram 2073 na `develop` em `9adb85a`), cobertura de `apps` de 98,8%, com o gunicorn instalado (o teste do log passou, e não ficou ignorado); `ruff check`, `ruff format --check`, `bandit -lll`, `makemigrations --check` (nenhuma migration), `spectacular --validate --fail-on-warn` (contrato sem diff) e `pip-audit` (dev, `gunicorn` e `tzdata`) sem achados. `check --deploy --fail-level WARNING` com chave longa: `no issues (3 silenced)`; com a chave do CI, só o W009. Gunicorn rodado com a linha do `entrypoint.sh`: `POST /api/confirmar-email/***/` no log, zero ocorrências do token e do e-mail do Referer, e `Strict-Transport-Security: max-age=3600` com `X-Forwarded-Proto: https`. O `docker build` foi conferido na VM em 22/11 (guia); a subida com o MySQL fica para o deploy.
- Revisão humana: o autor aplicou os commits e rodou os testes no Windows (venv do projeto). Ao rodar os testes do `feat`, achou uma falha no `test_check_deploy_passa_sem_avisos` com o `DJANGO_DEBUG=True` do `.env` local: o teste herdava o HSTS e os cookies do modo de desenvolvimento. O teste passou a carregar os valores de produção sem o `.env` (commit `test(deploy): check --deploy independente do .env local`).
- Ajustes da revisão de AlvaroBento12 (23/11, feita com o pr-review-toolkit), código gerado pela IA: base do PR trocada da `main` para a `develop`, com o merge da `main` substituído por um merge da `develop` (a `main` dispara o deploy automático); filtro do token também no log de erros do Gunicorn (`Error handling request <método> <uri>`), com guarda contra filtro duplicado no reload (SIGHUP); regex da máscara aceitando barras repetidas e maiúsculas; `SECURE_HSTS_SECONDS` negativo derruba a subida (`ImproperlyConfigured`); `check --deploy --fail-level WARNING` no CI, com uma chave longa só nesse passo (substitui a decisão de deixar o CI sem `--fail-level`); `EXIGIR_GUNICORN=1` no job `testes-mysql`, para a falta do gunicorn ser erro e não um pulo; comentários corrigidos (o `Referer` da página `/confirmar-email` leva `?token=` ou `?email=`, em modos diferentes da página, e não os dois juntos; um motivo por aviso silenciado; "depois do M2" trocado por "depois de alguns dias de HTTPS estável"; docstrings do `log_gunicorn.py` e do `config/logs.py`); `SECURE_HSTS_SECONDS` fora do bloco de e-mail no `.env.example` e no `deploy-producao.md`; atualização do HSTS na ADR 0012.
- Testes da revisão: o teste do log passou a ser ponta a ponta (`Logger.access()` do Gunicorn, com os argumentos lidos da linha do `exec gunicorn` do `entrypoint.sh` e um Referer com token e e-mail) e substitui os testes de texto do `entrypoint.sh`; novos testes do log de erros, do reload, do HSTS atrás do Caddy (`X-Forwarded-Proto` com o `SECURE_PROXY_SSL_HEADER` de produção), do HSTS negativo, da máscara parametrizada (6 formatos de path) e do workflow (`EXIGIR_GUNICORN` e `--fail-level WARNING`). Antes da correção, 7 falharam pelo motivo esperado. Sabotagem: `%(f)s` ou `%({referer}i)s` de volta no formato, `--logger-class` tirado e `ATRAS_DE_PROXY_HTTPS` desligado sem `DEBUG` derrubam ao menos um teste; sem o gunicorn, os 4 testes do Gunicorn são ignorados e, com `EXIGIR_GUNICORN=1`, dão erro.
- Validação local da revisão: SQLite (Python 3.14, com o gunicorn e `EXIGIR_GUNICORN=1`): `pytest` com 2136 aprovados e 11 ignorados, cobertura de `apps` de 98,8%; `ruff check`, `ruff format --check`, `bandit -lll`, `makemigrations --check` e `spectacular --validate` (contrato sem diff); `check --deploy --fail-level WARNING` com a chave do passo do CI: `no issues (3 silenced)`.
- Revisão de outra frente (DoD 1.4): pendente.
- Situação: ajustes da revisão de AlvaroBento12 aplicados; aguardando nova revisão. A #137 só fecha depois da conferência em produção e da BD-08 (#148).

## FE-13 — RankingView

- Issue: [#174](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/174). PR: [#242 — FE-13: RankingView](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/242).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - `RankingView` em `/ranking/:campusId` e `/ranking` (pública), `LinhaRanking` (posição, apelido e patente, sem pontos), `RankingVazio` e a variante `compacto` do `SeletorCampus`;
  - o ranking guardado só com os campos públicos (RI12) e o `GET /ranking/{campusId}/` no servidor simulado;
  - link "Ranking do campus" no menu da Início e as capturas em 360 px e 1366 px.

  Os patches foram gerados pela IA e aplicados e commitados pela autora.
- Junção com a FE-12 (#238): a FE-12 entrou na `develop` com um `carregarRanking` e um `constants/patentes.js` próprios. A FE-13 passou a usar os dela (`rankingDe`, recarga do ranking ao mudar a adesão e o ranking de exemplo do simulado), com `rankingDoCampus`, `situacaoDoRanking` e `erroDoRanking` por cima, sem duas versões da mesma regra.
- Contrato: conferido contra o backend real da BE-17 (#239), rodando o Django local com SQLite e dados de teste: 10 linhas sem pontos e sem quem não aderiu, lista vazia num campus sem ninguém e 404 `campus_nao_encontrado` para um id inexistente. O tratamento do 501 fica como defesa, como na FE-11.
- TDD: `b3e4935` (testes) → `e721ab4` (código); na revisão, testes → correções.
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 929 testes passando e `npm run build` sem erro. Sem rolagem horizontal em 360 px e 1366 px, com as capturas no PR.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/242#issuecomment-7088818035). Ajustes aplicados:
  - só o 404 com `campus_nao_encontrado` vira "Campus não encontrado"; os outros 4xx vão para o erro, com registro no console;
  - a mensagem de erro não se repete na tela;
  - uma falha com o ranking já na tela mostra um aviso com "Tentar de novo", sem tirar a lista, e `invalidarRanking` marca o ranking para buscar de novo;
  - `role="status"` no "Campus não encontrado";
  - testes de pontos na resposta (RI12), id mal formado sem chamar a API, troca rápida de campus com respostas fora de ordem e `aria-pressed` do seletor compacto;
  - a validação da resposta e a corrida entre pedidos já vieram com a FE-12;
  - branch atualizada com a `develop` e a tela conferida contra o backend real da BE-17.
- Segunda revisão (AlvaroBento12): ajustes aplicados:
  - o merge da `develop` tinha apagado o deploy automático da #240 (`deploy.yml`, `deploy.sh`, os testes do CD, a seção do guia de deploy, o PyYAML e a entrada da #240 neste arquivo). O erro foi da IA: o patch do merge foi gerado com uma `develop` mais antiga que a usada no `git merge`. A branch foi atualizada de novo, agora com o commit da `develop` fixado nos comandos, e o PR só acrescenta arquivos do `frontend/` e esta entrada;
  - a tela não fica mais presa em "Carregando ranking…" depois do `limpar()` (logout ou 401): a `RankingView` busca de novo quando o ranking some ou fica `'desatualizado'`, o que também dá uso ao `invalidarRanking`;
  - o `SeletorCampus` compacto separa "carregando" de "lista vazia" e mostra a mensagem do erro;
  - testes: patente `RATO_DE_RU` → "Rato de RU", "Tentar de novo" do aviso atualizando a lista, lista mantida com a situação `'carregando'` ou `'desatualizado'`, erro do seletor compacto, escolha a partir de `/ranking` sem lembrar o campus, e rede e 5xx sem nada no console.
- Situação: aguardando nova revisão.

## #209 — CI MySQL com o usuário restrito do banco

- Issue: [#209](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/209) (pendência aceita na revisão do #203, BD-05). PR: [#246 — ci(banco): job MySQL com o usuário restrito de produção (#209)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/246).
- Ferramenta: Claude (Anthropic).
- Apoio: job `testes-mysql` do `.github/workflows/backend-ci.yml` (o serviço cria o `app_ci`, o `db/init/10-usuarios.sh` roda no container antes de qualquer `manage.py`, o `SHOW GRANTS` é conferido como no guia de deploy e o banco de teste recebe os privilégios copiados do banco da aplicação), testes em `backend/tests/test_ci_usuario_restrito.py` e `backend/tests/test_banco_ci.py`.
- TDD: testes em `d7b0e34`, antes do ajuste do workflow (`46804d7`). O teste que confere a conexão roda no MySQL do CI: com o `root`, falharia.
- Validação no CI do #246: `SHOW GRANTS` do `app_ci` igual ao de produção (`USAGE` global e os 9 privilégios no `bandejao_ci`); `testes-mysql` com todos os testes aprovados e nenhum pulado, como `app_ci` (2090 no primeiro CI; 2130 no último, depois que o #225 da BD-12 entrou na `develop`, com a migration `0004_remove_status_removido_bd12` aplicada pelo `app_ci`).
- Prova de que pega privilégio a mais (critério da issue, à parte, sem commit no PR): PR descartável #248, com uma migration que cria um `TRIGGER` no MySQL. A primeira tentativa falhou por outro motivo (o `schema_editor.execute` recusa DDL dentro da transação da `RunPython` no MySQL) e foi corrigida para usar um cursor direto. Na segunda, o `migrate` parou com `OperationalError (1419, 'You do not have the SUPER privilege and binary logging is enabled ...')`: o usuário restrito não cria o trigger, e com o `root` a migration passaria. O #248 foi fechado sem merge e a branch, apagada.
- Validação local: os testes do workflow passando; o `sed` do escape do `_` não pôde ser conferido no terminal local (o shell desta sessão tira uma barra), e foi conferido pelo CI, que criou e usou o `test_bandejao_ci`.
- Revisão humana: [aprovação de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/246#pullrequestreview-6016317741), com quatro sugestões.
- Sugestões aplicadas (TDD: testes antes do ajuste): o teste do banco de teste acha o passo pelo nome, confere o GRANT com os privilégios lidos e o escape do `_` (uma mutação local sem o escape faz o teste falhar); a contagem de testes deste registro; a senha de root saiu do `env` do job e ficou só nos dois passos que usam o root; o checkbox de critérios na descrição do PR.
- Fora do escopo, apontado na aprovação: o `GRANT` final do `10-usuarios.sh` usa o nome do banco sem escapar o `_`, então em produção os privilégios valem para qualquer banco que case com o padrão. Fica para uma issue própria.
- Situação: aprovado; sugestões aplicadas, aguardando o merge.

## FE-14 — PWA instalável

- Issue: [#188](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/188). PR: [#260 — FE-14: PWA instalável](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/260).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - conferência da instalabilidade no Chromium (`Page.getInstallabilityErrors` e `Page.getAppManifest`, no desktop e num celular emulado), que já não tinha erros antes do PR;
  - manifest com `id`, o ícone maskable separado do `any` e duas `screenshots` (`narrow` e `wide`) tiradas do app;
  - `icone-180.png` e as metas do iPhone no `index.html`, e o aviso no console quando o service worker não registra;
  - testes do registro, do manifest, dos ícones, das metas e do próprio `sw.js`.

  Os patches foram gerados pela IA e aplicados e commitados pela autora.
- Observações: o Lighthouse 12 em diante não tem mais a categoria PWA; a conferência equivalente é o "Installability" do DevTools. Uma página já visitada abre offline, mas uma rota nunca aberta não, o que fica fora do escopo de "instalável". A instalação em Android, iPhone e Chrome/Edge do desktop depende do deploy.
- TDD: `e322da6` (testes) → `7a9d008` (código).
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 951 testes passando (96,38% de linhas / 92,67% de ramos) e `npm run build` sem erro.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/260#issuecomment-7106595531). Ajustes aplicados:
  - o link do PR neste registro (#259 → #260);
  - o teste de "não é GET" usa um caminho fora da API, para não passar só pela regra do `/api/`;
  - testes novos do `sw.js`: resposta 404/500 fora do cache, `clients.claim()` na ativação, os arquivos guardados na instalação existindo no build e o nome do cache tirado do próprio `sw.js`. Conferido sabotando o `sw.js` (sem a checagem de GET, cacheando resposta de erro, sem o `claim`, com um essencial que não existe): cada mudança derruba um teste;
  - os testes do `sw.js` e do manifest rodam no ambiente `node`, com o caminho a partir do `import.meta.url`, e funcionam rodando de qualquer pasta;
  - o teste do ícone do iPhone confere também que o PNG não tem transparência;
  - branch atualizada com a `develop`, com as entradas da #209 e da FE-14.
- Situação: aguardando nova revisão.

## BE-19 — Mutação no CI do backend

- Issue: [#186](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/186). PR: [#255](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/255). PR de prova: [#254](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/254), fechado sem merge (vermelho com 16,7%, verde com 100%, cerca de 9 min de job).
- Ferramenta: Claude (Anthropic). O guia da BE-19 e o protótipo testado numa cópia da `develop` em `0043c26` foram feitos em 23/11/2026; a implementação final, a partir do guia, foi feita com o Claude.
- Apoio: `mutmut==3.8.1` no `requirements-dev.txt`; seção `[mutmut]` no `backend/setup.cfg` (módulos críticos, `do_not_mutate`, `also_copy` com o settings, o `conftest.py`, o `pytest.ini` e o `manage.py`, e só os testes de `apps/`); `backend/mutants/` no `.gitignore` e no `.dockerignore`; `backend/scripts/mutacao_incremental.py` (arquivos alterados → curingas do nome dos mutantes, curingas de cada módulo para a rodada semanal e escore pela fórmula do Plano de Testes 5.1); job `mutacao` no `backend-ci.yml`; workflow `backend-mutacao-semanal.yml` (matriz por módulo e um job que junta os escores); Plano de Testes 5.1 e 5.4. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Decisões (guia da BE-19, 23/11/2026): `mutmut` 3.x com filtro por curinga do nome dos mutantes (a 3.x não tem modo incremental); detecção dos arquivos dentro do job, sem `paths:` no `on:`; teste alterado roda a mutação do módulo de mesmo nome; `no_tests` conta contra e `timeout` conta como morto; a meta vale para cada módulo na rodada semanal.
- Divergências do guia, avisadas ao grupo: (1) o teste alterado também procura o módulo de mesmo nome nos subpacotes do app (`test_cardapio_downloader.py` → `apps/cardapio/leitor/cardapio_downloader.py`), em vez de cair no cardápio inteiro; (2) o `schedule` e o `workflow_dispatch` só valem para o workflow da branch padrão (a `main`), então a rodada agendada faz o checkout da `develop`, e, até a release, a rodada é disparada com push na branch `mutacao/base-inteira`; (3) o PR de prova sugerido no guia (tirar as asserções do `test_patente_resolver.py`) não fica vermelho, porque os testes do progresso e do ranking também matam os mutantes do `PatenteResolver` (escore de 76,9%, igual ao de antes); o PR de prova usa um módulo novo (`apps/gamificacao/prova_mutacao.py`) coberto só por um teste sem asserção. Simulado na máquina: 2 mortos de 12 (16,7%, saída 1) sem as asserções e 12 de 12 (100%) com elas, cerca de 12 a 14 min cada em 2 núcleos.
- TDD: `test` (`tests/test_mutacao_incremental.py`, 49 testes, todos falhando sem o script) → `feat`/`ci` → `docs`.
- Validação local (Python 3.14, 2 núcleos): `mutmut run "apps.gamificacao.*"` passou das fases "stats" e "clean tests" e deu 329 mortos de 356 (92,4%) em 29 min; o `test_cardapio_downloader.py` passa dentro de `mutants/` (a pasta `fixtures/` do app vai junto na cópia); o JSON de uma rodada filtrada conta certo os mortos e sobreviventes, com o `total` em 5.240; `ruff check`, `ruff format --check`, `pytest tests` (478 aprovados) e `pip-audit -r requirements-dev.txt` sem achados. O Semgrep fica com o CI.
- Revisão de outra frente (DoD 1.4): AlvaroBento12, em 23/11/2026, também com o Claude (PR review toolkit). Correções, também feitas com o Claude, em TDD (40 testes novos, 32 falhando antes da correção):
  - **o gate não fica mais verde sem medir:** o `escore` sai com 2 (e não 0) para JSON sem `killed`/`survived`, com tipo errado ou truncado, para zero mutantes avaliados e para rodada interrompida (o `mutmut` imprime `Stopping...` e sai com 0); o job também falha se o log tiver `Stopping...`. Diverge do guia (seção 5.3: "se avaliados == 0, verde"): o "nada a testar" já é decidido antes, no job, então zero avaliados no passo de escore é defeito;
  - **mudança na configuração da mutação** (`setup.cfg`, `conftest.py`, `pytest.ini`, `config/`, `requirements-dev.txt`, o script, o `backend-ci.yml`) roda a mutação no `patente_resolver.py` (alvo fixo de 39 mutantes);
  - **"nothing matches":** novo comando `conferir`, que compara os curingas com `mutmut results --all true` (o `--all` do 3.8.1 exige valor), avisa cada curinga que não casou e falha se nenhum mutante tiver nome em `apps.*` (formato mudou);
  - **tempo:** os testes genéricos do cardápio mutam o cardápio sem o leitor, e os que têm `leitor` no nome mutam só o leitor; `timeout-minutes` do job de 60 para 90; o PR de release (`develop` → `main`) pula o job; `concurrency` com `cancel-in-progress` no job do PR e sem cancelar no semanal;
  - **semanal:** erro se o módulo não tiver curinga; o job do escore falha se algum job de módulo não terminou bem;
  - **shell:** `shell: bash` (com `pipefail`), `mapfile` no lugar do `xargs` (o código de saída é o do `mutmut`), `if-no-files-found: warn`;
  - **escore com duas casas truncadas** em conta inteira (49,999% aparece como 49,99%), mínimo descrito como "do conjunto" no PR e "de cada módulo" no semanal; testes que comparam a matriz e os rótulos do YAML com o script; comentários e Plano de Testes corrigidos; o `openapi.yaml` saiu do `also_copy`, porque nenhum teste de `apps/` lê o arquivo.
  - Validado na máquina, com o passo do YAML rodando de verdade: PR que só mexe no `pontuacao_policy.py` → "nothing matches", aviso e verde, em 16 min; PR que mexe no `setup.cfg` → 30 de 39 (76,92%), verde, em 2 min com as estatísticas em cache. `pytest tests` com 518 aprovados, `ruff`, `actionlint` e `shellcheck` sem achados.
  - Ficaram para depois do merge: pôr o `mutacao` nos checks obrigatórios da `develop` e da `main` e atualizar a ADR 0015, que descreve a proteção como ela está; e uma issue para tirar o gatilho `push` em `mutacao/base-inteira` depois da release.
- Re-revisão de AlvaroBento12, em 23/11/2026 (também com o Claude), e correções, também com o Claude, em TDD (29 testes novos, 20 falhando antes da correção):
  - **`Stopping...`:** o `grep -q '^Stopping\.\.\.'` nunca casava, porque a mensagem cai na mesma linha física da barra de progresso, depois de um `\r`; agora é `grep -qF 'Stopping...'` nos dois workflows. Conferido com um SIGINT de verdade numa rodada do `apps.fila.*`: `grep -c '^Stopping'` deu 0, `grep -cF` deu 1, e o passo falhou;
  - **canário:** o `conferir` sai com 2 se o alvo fixo da configuração não gerar mutantes, e, com `--depois-de-rodar`, se algum mutante dos curingas ficou `not checked` depois de uma saída 0 (rodada parcial). Conferido na máquina: sem os mutantes do `patente_resolver.py`, o passo do YAML terminou com o erro do alvo fixo e saída 2;
  - **gatilhos:** `manage.py`, `requirements.txt`, `apps/__init__.py` e `apps/conftest.py` disparam o alvo fixo; arquivos de dados dos apps críticos (fixtures, PDFs, páginas do RU) disparam a mutação do leitor ou do app;
  - **release:** só o PR da `develop` para a `main` pula o job; um hotfix para a `main` roda;
  - **JSON:** todos os campos que o 3.8.1 grava são obrigatórios;
  - **testes:** cardápio genérico com dois arquivos, `alvos` com git real para o `setup.cfg` e o workflow, contagem do `conferir`, "em cada módulo" e "no conjunto" no resumo, artefatos da matriz contra os caminhos do escore e as guardas dos dois workflows conferidas no YAML.
  - `pytest tests` com 547 aprovados; `ruff`, `actionlint` e `shellcheck` sem achados.
- Situação: correções da re-revisão no PR; aguardando o CI e a aprovação.

## #251 — Início: "Cardápio de hoje" pelo GET /api/cardapio/

- Issue: [#251](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/251). PR: [#257 — fix: Início mostra o Cardápio de hoje pelo GET /api/cardapio/ (#251)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/257).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - o cartão "Cardápio de hoje" da `HomeView` passou a pedir `GET /api/cardapio/?campus=…&dia=hoje`, com as mensagens de sem serviço (`semServico` ou `data` diferente de hoje), de não publicado e de erro (`cardapio.erroDaRefeicao`);
  - a nota do cartão passou a vir do resumo do dia;
  - o `resumoRefeicao` passou a ler o formato da API (`nome` e `descricao`);
  - saíram da `cardapioStore` a carga da semana do MVP e o que só ela usava, e do simulado a rota `/cardapio/<campus>/`;
  - comentário do topo do simulado e C4 atualizados;
  - na conferência pedida pela issue, foi visto que os cartões "Avaliações" e "Satisfação da semana" também não batem com o backend (o resumo só com o campus devolve o dia, não a semana), o que ficou registrado no PR para uma issue própria.

  Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: `ea269e5` (testes) → `a8d99aa` (código) → `fb88eed` (docs); `8984208` aplica o Prettier no import do `servidor.js`, que já vinha da `develop`, e junta numa linha o `const tipo` do `cardapioFiltrado`.
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 865 testes passando (96,03% de linhas / 92,3% de ramos), `npm run build` sem erro e `npx prettier --check` sem achados nos arquivos mexidos.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/257#issuecomment-7105339071). Ajustes subidos por Alana Cristyna Feitosa Dias, também com o Claude, em commits atômicos (teste antes da correção):
  - C4: o "Sair da conta" da Início não recarrega mais as avaliações;
  - o README e o comentário do `cardapios.js` não citam mais a rota da semana do MVP;
  - o cartão confere o dia antes do `status`: sem serviço hoje e a semana do próximo dia sem PDF mostra "sem refeições hoje", não "não publicado";
  - refeição de hoje publicada mas sem pratos: "Os pratos desta refeição ainda não foram cadastrados.", sem a mensagem contraditória;
  - teste de troca de campus com a tela aberta;
  - o resumo do dia só guarda uma lista (um 200 em outro formato derrubava o cartão);
  - o "Prato principal" do cartão prefere o padrão, mesmo com o vegetariano antes na lista;
  - testes da nota com o dia e a refeição exatos, com a guarda sem serviço e com a falha do resumo; saiu o teste da `cardapioStore` por nome de membro;
  - branch atualizada com a `develop`.

  Validação: `npm run lint:ci` sem achados, `npm run test:ci` com 962 testes passando (96,36% de linhas / 92,75% de ramos) e `npm run build` sem erro.
- Situação: aguardando nova revisão.

## #224 — Mock do GET /api/cardapio/ com o 404 campus_nao_encontrado

- Issue: [#224](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/224). PR: [#258 — fix: mock do GET /api/cardapio/ com o 404 campus_nao_encontrado do backend (#224)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/258).
- Ferramenta: Claude (Anthropic).
- Apoio:
  - o simulado do `GET /cardapio/` passou a responder 404 `campus_nao_encontrado` ("Não existe campus com esse id.") para campus só de dígitos que não existe, inclusive `000`, e a conferir o campus depois de todos os 400, como o backend (#217, #222);
  - `campus=01` passou a valer o campus 1, como no `ler_id_do_campus` do backend; o teste antigo do simulado esperava 400 para esse caso;
  - o `ehCampusInexistente` da `cardapioStore` passou a olhar só o código `campus_nao_encontrado` (item opcional da issue).

  Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: `6e6e095` (testes) → `69743aa` (código); `a14f07c` só aplica o Prettier no import do `servidor.js`, que já vinha da `develop` (o mesmo ajuste do #257).
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 875 testes passando (96,09% de linhas / 92,21% de ramos), `npm run build` sem erro e `npx prettier --check` sem achados nos arquivos mexidos.
- Situação: aguardando revisão.

## #262 — Tirar o gatilho `push` em `mutacao/base-inteira`

- Issue: [#262](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/262). PR: [#266](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/266). Relacionadas: BE-19 ([#186](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/186), PR [#255](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/255)).
- Ferramenta: Claude (Anthropic), em 23/11/2026. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Pré-condição conferida: a release [#263](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/263) levou o `backend-mutacao-semanal.yml` para a `main` (igual ao da `develop`), e o workflow aparece ativo na aba Actions; a branch `mutacao/base-inteira` já não existe no GitHub.
- Mudança: sem o gatilho `push` em `mutacao/base-inteira` e sem o comentário "Até a release..." no `backend-mutacao-semanal.yml` (o comentário do `checkout` deixou de citar o push); sem o parágrafo correspondente no Plano de Testes, seção 5.4.
- Situação: aguardando o CI e a revisão de outra frente (DoD 1.4). Depois do merge (e da próxima release, para a `main`), falta disparar a rodada pelo "Run workflow" e pôr o link do run na issue.

## FE-17 — Mutação no CI do front

- Issue: [#189](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/189). PR: [#270 — FE-17: Mutação no CI do front](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/270).
- Ferramenta: Claude (Anthropic).
- Apoio: configuração do StrykerJS com o `vitest-runner` (`frontend/stryker.config.mjs`); `frontend/scripts/mutacao.mjs` (arquivos críticos alterados no PR e escore por módulo, no molde do `mutacao_incremental.py` da BE-19); job `mutacao (front)` no `frontend-ci.yml`; rodada semanal (`frontend-mutacao-semanal.yml`); `fast-check` com o primeiro teste de propriedades do front; ajuste do `defineProps` no `CheckinBotao` e na `FilaPrevisao`; Plano de Testes (5.2 e 5.4) e README do front; PR de prova. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: os testes do `scripts/mutacao.mjs` vieram num commit anterior ao script e falhavam sem ele.
- Validação: rodada local na base inteira com 1.680 mutantes em 22 min e escore geral de 84,68% (api 83,53%, auth 80,56%, avaliacao 87,71%, cardapio 88,28%, fila 81,42%, gamificacao 89,50%); `npm run test:ci` com 1.001 testes passando; `npm run lint:ci` sem achados; `npm run build` sem erro; `npm audit --audit-level=high` limpo. Lint e testes conferidos em cada commit. [PR de prova](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/271): escore de 4% com o teste sem asserção real (job vermelho) e 100% depois da correção (job verde).
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/270#issuecomment-7112564355), com quatro ajustes (teste sem correspondência por nome e servidor simulado sem disparar a mutação, `--minimo` inválido aprovando, linha de comando sem testes, `hashFiles` pulando o escore) e sugestões; todos aplicados nos commits de ajuste da revisão, com os testes antes da correção.
- Situação: ajustes da revisão aplicados; aguardando o recheck.

## BD-14 — Teste de carga do cardápio e da previsão

- Issue: [#184](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/184). PR: [#244 — feat(banco): teste de carga do cardápio e da previsão (BD-14)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/244).
- Ferramenta: Claude (Anthropic).
- Apoio: pacote `backend/carga/` (`dados`, `cenario`, `avaliar` e `locustfile`), `requirements-carga.txt` (Locust 2.46.7), workflow `.github/workflows/carga.yml`, testes em `backend/tests/test_carga_bd14.py` e o resultado em `docs/qualidade/teste-de-carga-bd14.md`, ligado no plano de testes e no menu da documentação.
- TDD: testes em `da6a380`, antes do código (`f7c00b0`); os do modo informativo em `4d21af5`, antes da varredura (`6dfe075`).
- Como foi medido: sem Docker na máquina local, a carga roda no GitHub Actions, com o backend como em produção (Gunicorn com 3 workers e 30 s de timeout, sem `DEBUG`, MySQL 8.4), dados populados por `carga.dados` (semana publicada nos 5 campi e 84.000 check-ins sem conta) e 5 minutos por rodada, com cada usuário fazendo um pedido a cada 3 a 7 s.
- Resultado, em três varreduras: p95 dentro de 3 s com 500 usuários (0,08, 0,16 e 0,19 s); com 1.000, no limite (1,8 e 1,7 s, e 3,2 s na terceira); acima com 1.500 (4,2, 7,5 e 5,2 s) e 2.000 (6,4, 9,6 e 11 s, e 6,9 s numa rodada isolada). A terceira já contava a resposta vazia como falha e deu 0 falhas. Nenhuma falha. O servidor satura entre 120 e 180 pedidos/s, conforme o runner, com fila nos workers do Gunicorn; as consultas por pedido são poucas (8 no cardápio e 2 na previsão).
- Decisão: registrar o resultado e avisar o DOC, como manda o backlog quando a meta não é atingida. O cache das respostas, que mexe na BE-11 e na BE-15, ficou como sugestão no documento.
- Limites registrados: runner com 4 vCPUs (a VM tem 2), sem o Caddy e o HTTPS, sem `304` do `ETag`, e a premissa de um pedido a cada 3 a 7 s por usuário.
- Validação local: `pytest` com 2024 testes aprovados e 8 pulados antes da varredura, cobertura de 99%; os testes da carga passando (21 na época; 49 casos depois da revisão); `ruff check` e `ruff format --check` sem achados.
- Ajuste depois do fluxo novo de deploy (CD pela `main`, #241): a carga saiu do push e do PR de release (`develop` → `main`) e roda só à mão e no PR para a `develop` quando o próprio teste muda; no CI, todas as rodadas ficam informativas (job verde), com o veredito no resumo do job e no documento. Testes dos gatilhos e do `--informativo` lendo o `carga.yml` (`2836b96`, antes do ajuste `0ce223b`).
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/244#pullrequestreview-6016262729), sem bug grave na aplicação, com cinco mudanças antes do merge e sugestões.
- Ajustes da revisão (TDD: testes e o CSV real do Locust em `142face`, antes do código):
  - `carga.dados` só grava com `CARGA_CONFIRMO_BANCO_DESCARTAVEL=1` (definida só no `carga.yml`) e recusa banco com check-in, refeição ou fonte de cardápio; `carga/` e `requirements-carga.txt` no `backend/.dockerignore`; as contagens não mudam na recusa;
  - o `--informativo` não falha por desempenho, mas falha quando a carga não mediu (endpoint sem requisição, mais da metade com falha), para uma task quebrada não sair verde;
  - o `locustfile` conta como falha a resposta 200 sem o conteúdo completo (`nao_publicado`, `dados_insuficientes`), pela função `cenario.resposta_valida`, com teste;
  - `concurrency` no `carga.yml`, log de erros do Gunicorn no artefato e textos alinhados ao comportamento (docstrings, mensagem do informativo, "p95 sem medida", aprovação com falhas, pratos por categoria, janela pela `ParametrosFilaConfig`);
  - testes novos: p95 `N/A` com requisições, fronteira de 1% de falhas (90 e 91 de 9000), p95 ruim sem `--informativo` e o CSV real gerado pelo Locust 2.46.7 (`tests/fixtures`);
  - documento: limites (log de acesso, rampa nas estatísticas, respostas vazias como falha desde a revisão), como as consultas foram contadas e a proteção contra a produção.
- Sugestão não aplicada: `--reset-stats`. As medições do documento incluem a rampa; trocar agora mudaria o método no meio do registro, então a rampa ficou anotada nos limites.
- Situação: aprovado no recheck, aguardando o merge; DOC a ser avisado.

## BD-09 — Monitor de disponibilidade

- Issue: [#149](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/149). PR: [#226 — docs(operacao): monitor de disponibilidade (BD-09)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/226).
- Ferramenta: Claude (Anthropic).
- Apoio: texto do guia `docs/operacao/monitor-disponibilidade.md` (monitores, alertas, o que fazer ao receber um alerta, método de cálculo da disponibilidade na janela de 7h às 19h30), modelo do relatório parcial e links no menu lateral e no guia de deploy. O texto foi gerado pela IA e revisado, commitado e aplicado pelo autor.
- Feito pelo autor, sem a IA: criação da conta e dos dois monitores no UptimeRobot (site e `/api/campi/` com a palavra `Darcy Ribeiro`, a cada 5 minutos, com alerta por e-mail) e conferência de que os dois ficaram `Up`.
- Validação: monitores ativos e em `Up` no painel; a página `/api/campi/` foi aberta no navegador para escolher a palavra. Não há código nem testes nesta entrega.
- Ajustes da revisão (Álvaro): o passo 3 do alerta deixou de mandar seguir "Atualizar" (que faz `git pull` e coloca código novo no meio do incidente) e passou a `docker compose up -d` sem `git pull`; o passo do `loaddata` avisa que ele regrava campi e marcadores; o monitor da API virou a medida oficial do RNF02 (o do site ficou como diagnóstico), para haver um só número e não o "pior dos dois"; o guia e o relatório mandam conferir o fuso da conta do UptimeRobot (America/Sao_Paulo); a meta é avaliada no período, e os 37,5 min por dia são uma média; o relatório ganhou metadados, critério dos dias de refeição, regra do que conta como queda e evidência (CSV exportado no fechamento); o alerta diz a quem avisar (grupo da equipe), como entrar na VM e o `cd` do repositório; e as sugestões menores (log do `db`, falso incidente se o nome do campus mudar, fórmulas em %, links por seção).
- Ajustes da segunda revisão (Josué): o roteiro de alerta deixou de dizer que o backend fica `unhealthy` com o banco fora (o healthcheck só testa a porta do Gunicorn: o `ps` mostra `healthy` e a API dá 500) e cita `docker compose restart <serviço>` para container de pé com erro; o critério dos dias de refeição passou a valer para o RU do Darcy Ribeiro, com o calendário decidindo e sem excluir o fim de semana por regra (o 21/11 é dia incompleto de coleta); o modelo do relatório ganhou a coluna "Min na janela (que contam)" e o passo 3 foi reescrito; e as sugestões: não pausar o monitor da API, guardar o log de incidentes todo mês (com plano B), comandos do passo 4 e aviso de campus renomeado, regra de decisão sem arredondar (≤ 37,5 min × dias de refeição), incidente aberto no fechamento, erro de ±5 min, configuração do monitor de palavra-chave, e detalhes do modelo (print sem o e-mail da conta, linha `_preencher_`, link duplicado, pedir no grupo que ninguém faça merge na `main` durante o incidente).
- Ajustes da terceira revisão (Álvaro): o critério dos dias de refeição passou a dizer que o Darcy serve aos domingos (#229) e que domingo com refeição conta; o passo 3 do alerta manda reiniciar o `db`, e não o backend, quando a causa do 500 é o banco; o texto sobre os campi vazios aponta para o passo 3. Subir (o motivo) e para a entrada do PR #211 no AI-USAGE (o caso em produção, em 20/11); uma nota diz que os links entre pastas seguem o formato do docsify e dão 404 abertos direto pelo GitHub; e a descrição do PR passou a seguir o template, com `Refs #149`.
- Decisões a confirmar com o grupo: o monitor da API como medida oficial; o critério dos dias de refeição (calendário do RU); deploy planejado conta como queda e falso positivo confirmado não conta.
- Fora deste PR: o relatório parcial segue com os campos em branco até haver dias de refeição completos. A issue #149 fecha depois que o relatório for preenchido.
- Revisão humana: revisões de Álvaro e de Josué no [PR #226](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/226), todas respondidas.
- Situação: aguardando nova aprovação.

## FE-18 — Testes de ponta a ponta com Playwright

- Issue: [#190](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/190). PR: [#277 — FE-18: Testes de ponta a ponta com Playwright](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/277).
- Ferramenta: Claude (Anthropic).
- Apoio: pilha Docker dos testes (`frontend/e2e/docker-compose.yml`, com o relógio do backend começando no almoço pela libfaketime a cada subida e o Mailpit como SMTP), fixtures do e2e (cardápio gerado pelo leitor de PDF de verdade, contas e histórico da fila), configuração do Playwright com os projetos de celular e desktop, os quatro fluxos (M1 a M4), o workflow `e2e.yml` e a documentação (Plano de Testes 3.5 e 5.3, README do front). Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: não se aplica. Os testes de ponta a ponta cobrem funcionalidades que já existem; cada fluxo foi escrito contra a pilha real e ajustado até passar, e as falhas encontradas no caminho eram dos testes (fuso do navegador, aviso de localização, regra de pontos da avaliação), não do app.
- Validação: a pilha inteira subiu localmente com o Docker, e `npx playwright test` passou com 8 testes (4 fluxos × 2 projetos) em cerca de 10 s, em seis rodadas seguidas, inclusive uma do zero (`down -v`, `up` e o `globalSetup` carregando as fixtures). `npm run lint:ci` sem achados e os 1.024 testes do Vitest passando.
- Ajustes da [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/277#issuecomment-7119275671), código gerado pela IA: sem segunda tentativa no CI e com o trace da falha; o `globalSetup` recria o backend (o relógio volta ao meio-dia a cada rodada) e o healthcheck confere que o relógio está no almoço de 23/11, o que prova que a libfaketime carregou; ausência no ranking conferida só depois de a tela carregar; motivo real da limpeza do cache (`NUM_PROXIES` 0); testes novos de check-in recusado longe do RU (com duas contas novas), login antes de confirmar o e-mail, pontos no `/progresso`, edição depois de recarregar e o alerta "Contém"; Mailpit com `toBeOK` e caixa limpa a cada rodada; resposta automática ao aviso de localização desligada no M2; portas só em `127.0.0.1`; libfaketime e imagem do Debian fixas, baixadas só uma vez por volume (sobrescrever a biblioteca carregada derrubava o backend); healthcheck do Caddy; e os textos. Validação depois dos ajustes: 10 testes (5 por projeto) passando em rodadas seguidas, `npm run lint:ci` limpo.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/277#issuecomment-7119275671); ajustes aplicados.
- Situação: mergeado na `develop` ([#277](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/277)) e levado à `main` na release [#278](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/278).

## FE-19 — Portas finais do frontend

- Issue: [#191](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/191). PR: [#280 — FE-19: Portas finais do frontend](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/280), aberto para a `develop` (o [#279](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/279) foi aberto para a `main` por engano e fechado sem merge).
- Ferramenta: Claude (Anthropic).
- Apoio: metas de cobertura do `vitest.config.js` montadas a partir do `ARQUIVOS_CRITICOS` do `scripts/mutacao.mjs` (o `CheckinBotao` e a `FilaPrevisao` eram mutados sem meta de cobertura), teste que confere os dois sentidos da lista, `frontend/scripts/cobertura.mjs` (tabela de cobertura por módulo crítico, com saída 2 quando não há o que medir), `lerMinimo` exportada do `mutacao.mjs` para as duas portas validarem o `--minimo` igual, passo da tabela no resumo do run e artefato `cobertura-front` no `frontend-ci.yml`, Plano de Testes 5.2 e README do front. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: o teste dos dois sentidos da lista em `ab052ea`, antes de o `vitest.config.js` usar o `ARQUIVOS_CRITICOS` (`3144a2c`); falhava com os dois componentes da fila sem meta. Os 24 testes do `cobertura.mjs` em `a0e2eb4`, antes do script (`cb54470`); falhavam sem o módulo.
- Validação local: `npm run test:ci` com 1.049 testes passando e todos os arquivos críticos acima de 70% de linhas (conjunto: 703/708, 99,29%; o menor é `stores/auth.js`, com 95,65%); `node scripts/cobertura.mjs resumo coverage/coverage-summary.json --minimo 70` com saída 0; `npm run lint:ci` sem achados; `npm audit --audit-level=high` sem achados altos ou críticos (9 moderados, todos em dependências de desenvolvimento: `glob`, `minimatch` e `qs`, via `@vue/test-utils`, StrykerJS e `typed-rest-client`).
- Validação no CI: [jobs do front verdes no PR](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45394354399), incluindo `seguranca (front)` (Semgrep com severidade ERROR e `npm audit`) e `mutacao (front)`.
- Mutação da base inteira: [rodada semanal](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45395648362) na `main` (mesmo código do front que a `develop`), com escore geral de 85,16% (api 89,63%, auth 80,56%, avaliacao 88,30%, cardapio 88,28%, fila 80,86%, gamificacao 89,50%); relatório também na issue.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/280#issuecomment-7132811325), com dois ajustes obrigatórios, quatro importantes e sugestões.
- Ajustes da revisão, código gerado pela IA (TDD: os testes num commit anterior à correção, com 15 falhando sem ela):
  - linha "Situação" duplicada na FE-19 removida;
  - `cobertura.mjs` só aceita `covered` e `total` inteiros, com `total` > 0 e `covered` entre 0 e `total`; o resto vai para `ausentes` (saída 2) em vez de virar `NaN%` e aprovar. Relatório que não é objeto (`null`, lista, número) também sai com 2;
  - o motivo da reprovação sai também no stdout, no resumo do run (**Não medido** ou **Abaixo de 70%**, com o arquivo), e como `::error::` nos casos de saída 2; porcentagem do `::error::` com duas casas, igual à tabela;
  - exemplo da barra trocado por `frontend/meusrc/stores/auth.js`, no comentário e no teste; conferido que o teste falha sem a barra;
  - o buraco do Vitest (chave de `thresholds` sem arquivo conta como 100%) escrito no `vitest.config.js`, no `cobertura.mjs` e no Plano de Testes 5.2;
  - testes novos: ausente e abaixo ao mesmo tempo saindo com 2 (conferido que falha com os blocos invertidos), JSON válido com formato errado, mensagem do JSON inválido e o uso conferido em cada chamada;
  - meta de 70 numa constante só (`MINIMO_COBERTURA`, `cobertura.mjs`), usada pelo `vitest.config.js` e, como padrão do script, pelo workflow (sem `--minimo 70`);
  - guarda do ponto de entrada com `realpathSync` no `cobertura.mjs` e no `mutacao.mjs`, conferida com o script chamado por um link simbólico;
  - os dois testes da lista no `mutacao.test.js` viraram travas, com o nome dizendo isso, e só olham as chaves de arquivo (`src/`);
  - comentários: o log do Vitest lista tudo, sem a referência ao relatório da FE-19, `MODULOS` em vez de `ARQUIVOS_CRITICOS`, caminho relativo à pasta atual e o histórico tirado do Plano de Testes.
- Validação depois dos ajustes: `npm run test:ci` com 1.062 testes passando e a cobertura dos críticos igual (conjunto 99,29%); `node scripts/cobertura.mjs resumo coverage/coverage-summary.json` com saída 0; `npm run lint:ci` sem achados.
- Situação: ajustes da revisão aplicados; aguardando o recheck.

## BE-18 — Portas finais do backend e contrato OpenAPI final

- Issue: [#187](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/187). PR: [#273](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/273). PR de prova: [#272](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/272), fechado sem merge (vermelho: [run 45263875403](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45263875403); verde: [run 45266279795](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45266279795)). Relacionadas: BE-19 ([#186](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/186), PR [#255](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/255)), [#262](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/262).
- Ferramenta: Claude (Anthropic), em 23 e 24/11/2026, a partir do guia da BE-18. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Apoio: passo "Cobertura por módulo crítico (mínimo 70%)" no job `testes` do `backend-ci.yml`; `precision = 2` no `[report]` do `backend/.coveragerc`; `coverage==7.17.5` fixo no `requirements-dev.txt`; `pypdfium2==5.15.2` no `requirements.txt`; branches `mutacao/leitor-em-partes` e `mutacao/leitor-plano-c`, só para disparar a mutação do leitor.
- Mutação na base inteira: rodada do "Backend mutação semanal" na `develop` ([run 45233918694](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45233918694)), pelo `workflow_dispatch`. Escore = (mortos + timeout) / avaliados, sem nenhum `no_tests` em nenhum módulo: `cadastro` 903 de 1.069 (84,47%); `cardapio/leitor` 1.898 de 2.221, com 1 timeout (85,45%, medido em partes no run 45291049017, ver o item seguinte); `cardapio` sem o leitor 711 de 767 (92,69%); `avaliacao` 297 de 325 (91,38%); `fila` 465 de 502, com 1 timeout (92,62%); `gamificacao` 329 de 356 (92,41%). Todos acima de 50% já na partida: nenhum teste novo para matar mutante, e nenhuma exclusão no `setup.cfg`.
- Leitor: nesse run da `develop`, o job do leitor (2.221 mutantes) passou das 5 horas e foi cancelado sem resultado (testes com PDFs reais, cerca de 1 a 5 mutantes por minuto). Medido em dez partes de 125 a 294 mutantes, com curingas escritos à mão que cobrem os 2.221 mutantes sem repetir nenhum (conferido com `fnmatch` contra o `mutmut results --all true`), pelo `workflow_dispatch` numa branch só para isso, `mutacao/leitor-em-partes`, que não vai para a `develop` ([run 45291049017](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45291049017), job `escore` verde). Partes: de 77,29% (`parser-tinta`) a 92,55% (`parser-pagina`). Uma segunda divisão da parte mais lenta (`mutacao/leitor-plano-c`, [run 45319901175](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45319901175)) foi disparada por precaução e ficou sem uso. Sugestão para o grupo: dividir o leitor também no `backend-mutacao-semanal.yml`, para a rodada de domingo não estourar.
- Cobertura: o job `testes` media só `apps/` inteiro (`--cov-fail-under=70`), e um módulo crítico fraco passava atrás dos outros, ao contrário do Plano de Testes 5.1. Passo novo "Cobertura por módulo crítico (mínimo 70%)": `coverage report --include` para cada um dos seis módulos (o `cardapio` sem o leitor com `--omit` só do leitor; `tests/` e `migrations/` já ficam fora do `.coverage` pelo `[run] omit` do `.coveragerc`), tabela de cada um no resumo do run e falha só depois de medir todos. Na `develop`: 99% em todos (linhas e ramos juntos, `--cov-branch`). O `testes-mysql` continua com a média.
- TDD (do pipeline, Plano de Testes 4.2), com o PR de prova: `apps/avaliacao/prova_cobertura.py`, com cerca de 150 comandos sem teste. Na máquina: `avaliacao` em 66% e passo vermelho, com a média de `apps/` em 94,85% (o passo antigo passaria); com os testes, 99% e verde. A mutação do arquivo da prova deu 645 mortos de 645 no commit verde.
- SAST, no run da `develop` depois do #244 ([45247648227](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45247648227)): `bandit -lll` sem achado alto (na máquina, `bandit -r apps config -ll` também sem nenhum médio); Semgrep com 0 achados (55 regras, 149 arquivos); `pip-audit` sem vulnerabilidades no `requirements-dev.txt` e no `requirements-ci-mysql.txt`. Na máquina, o `bandit` e o `pip-audit -r requirements-dev.txt` deram o mesmo; o Semgrep fica com o CI (sem acesso ao registro de regras).
- `pypdfium2` de 5.15.1 (retirada do PyPI) para [5.15.2](https://pypi.org/project/pypdfium2/5.15.2/): 627 testes de `apps/cardapio` aprovados.
- Contrato: regerado com `spectacular --validate --fail-on-warn`, sem diferença (16 caminhos, 19 operações). Versão mantida em `1.0.0`: o conjunto é exatamente o da v1 (`ENDPOINTS_V1`, igualdade conferida pelo teste), então o nome da lista continua certo. Revisão do contrato pedida ao FE no PR.
- Divergência do guia: a "alternativa" da seção 5.1 (push na `mutacao/base-inteira`) não existe mais desde o #266; só o `workflow_dispatch`.
- Validação local (Python 3.14, 2 núcleos): `pytest --cov=apps --cov-branch` com 2.306 aprovados e 16 pulados, 98,83% em `apps/`; o passo novo rodado de verdade a partir do YAML (verde na branch; vermelho só em `avaliacao` na prova).
- Sem rodada final na ponta da branch: o PR não mexe em código de módulo crítico (só o workflow, o `requirements.txt` e documentação; a troca do `pypdfium2` não muda código, e os testes do leitor passam com a 5.15.2), então o escore é o da `develop`.
- Fica para depois do merge: relatórios na issue, pôr o `mutacao` nos checks obrigatórios da `develop` e da `main` e apagar as branches `mutacao/leitor-em-partes` e `mutacao/leitor-plano-c`.
- Revisão de outra frente (DoD 1.4): AlvaroBento12, em 24/11/2026. Correções, também feitas com o Claude:
  - **meta sem arredondar:** `precision = 2` no `.coveragerc`. Sem isso, o `--fail-under=70` compara o total arredondado (`round(total, 0)`), e 69,6% passava como 70%; vale para o passo por módulo e para o `--cov-fail-under` do `pytest`;
  - **`--omit` do cardápio:** só o leitor. O comentário dizia que o `--omit` da linha de comando substituía o do `.coveragerc`, mas o `.coveragerc` só tem `[run] omit`, que age na medição: o `.coverage` não tem nenhum arquivo de `tests/` nem de `migrations/`, e o relatório do cardápio dá o mesmo total com ou sem os dois padrões (conferido na máquina);
  - **leitor:** o escore aparece com o run em que foi medido (45291049017), e não só com o da `develop`;
  - **resumo e mensagens do passo:** se a tabela markdown falhar, o resumo diz que não há tabela; o `::error::` separa "abaixo de 70%", "sem dados" (módulo renomeado) e outra falha do `coverage report` (por exemplo, "No source for code", que apareceu no teste na máquina com um `.coverage` velho);
  - `coverage==7.17.5` fixo; Plano de Testes com linhas e ramos juntos no back, o escopo do `cardapio` sem o leitor, "passo" no lugar de "job" e a BE-18 no título da 5.1.
- Situação: ajustes da revisão aplicados; aguardando o recheck do AlvaroBento12 e a revisão do contrato pelo FE.

## BD-E5 — Consultas dos indicadores de adesão (RNF09)

- Ferramenta: Claude (Anthropic). PR: [#283](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/283).
- Apoio: `docs/arquitetura/banco-de-dados/indicadores-adesao-bd-e5.md` (quatro consultas, definições, avisos e como rodar na VM) e `backend/tests/test_indicadores_adesao_bd_e5.py`, que lê as consultas do próprio documento e as executa sobre dados de resposta conhecida.
- Decisões que a equipe deve confirmar: a RNF09 não diz a base das porcentagens 3 e 4; o documento usa todas as contas com `status = 'ativo'`. Medir só entre quem fez check-in muda também o numerador, e por isso o documento traz o trecho de `WHERE` (testado) para essa variante, em vez de dizer que as contagens bastam. Os indicadores 1 e 3 saem 0% até a BE-E1 gravar a `PERGUNTA_SAIDA` e a BE-E6 gravar `sequencia_atual`, e o 3 pode superestimar depois, porque nada zera a coluna; ambos os avisos estão no documento.
- Ajustes da [segunda revisão](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/283) de AlvaroBento12, código gerado pela IA: acesso pelo usuário próprio de banco (não mais o root); `SET @inicio` pelo dia de Brasília (`UTC_TIMESTAMP() - 3 h`) e janela de 28 datas, casando com o divisor de 4 semanas; fixture com contas e check-ins que distinguem os indicadores 3 e 4, a ponta de hoje e a conta suspensa no indicador 2; `SET @inicio` conferido pelo teste (formato, deslocamento de Brasília, dias e semanas ligados a `retencao_semanas`; no `testes-mysql`, o comando roda de verdade); contagens `COALESCE` no banco vazio.
- TDD: na primeira versão o teste e o documento vieram no mesmo commit (não se aplicou). Nos ajustes da segunda revisão, o commit `test(banco): fixture mais discriminante e SET @inicio ligado aos parâmetros...` vem antes do `fix(banco): ajustes da segunda revisão...` e falha contra o documento anterior (9 casos vermelhos). No recheck, o commit `test(banco): estados da pergunta com contagens distintas...` vem antes do ajuste de texto do documento; ele derruba as três mutações que passavam.
- Validação local: 9 casos passando e 1 pulado no SQLite (o pulado é o do `SET @inicio` no MySQL, que só roda no job `testes-mysql`, onde os 10 casos passam); 24 mutações nas consultas e no `SET` (`>=` virando `>`, filtro de conta, `LEFT JOIN` virando `JOIN` nas consultas 1 e 3, base sem filtro de status nas consultas 3 e 4, `JOIN` só de contas ativas e `JOIN` com a tabela de pontos na 2, número de semanas, estado da pergunta trocado por `pendente` ou `dispensada` e qualquer linha de pergunta contada como respondida, limiar da sequência, ranking trocado pela sequência, `ROUND` com 0 e com 1 casa, corte da ponta da janela, variante sem filtro de data, `SET` com 14 e 28 dias, com `NULL`, com `CURDATE()` e sem o deslocamento de 3 h) derrubam o teste, todas. Na primeira versão a mensagem do commit dizia que sete de oito mutações caíam (a oitava era texto de prosa) e este arquivo dizia oito; o número certo daquela versão era sete. No recheck, três mutações que passavam (`respondida` trocada por `dispensada`, `JOIN` com a tabela de pontos na consulta 2 e contar qualquer linha de pergunta) passaram a cair: os estados da pergunta têm contagens diferentes (4, 3 e 6) e uma conta ativa sem linha de pontos tem check-ins na janela. O MySQL 8.4 não rodou na máquina local; o job `testes-mysql` do CI é quem confere.
- Execução em produção: feita em 24/11/2026, com o SQL final; data, quem rodou e resultados estão na seção "Execução em produção" do documento (sem check-ins ainda; indicadores 1 e 2 sem dado). Rodar de novo quando houver check-ins.
- Revisão humana: revisões de AlvaroBento12 no #283 (primeira e segunda rodadas); ajustes da segunda aplicados.
- Situação: ajustes do recheck aplicados; aguardando a aprovação.

## BD-13 — Roteiro de moderação

- Issue: [#165](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/165). PR: [#284](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/284).
- Ferramenta: Claude (Anthropic), em 24/11/2026.
- Apoio: texto de `docs/operacao/roteiro-de-moderacao.md` (cinco operações em SQL com checagem, transação e verificação: ocultar avaliação, suspender e reativar conta, excluir conta pelo `remover_conta` em sete passos (conferir o alvo, suspender, backup manual, apagar as avaliações do titular, excluir, conferir e apagar o backup), corrigir pontos nas duas tabelas e matrícula contestada), entrada no menu lateral (`docs/_sidebar.md`) e esta seção. O texto foi gerado pela IA a partir do modelo de dados do código e dos ADRs 0004, 0007 e 0008, e revisado e aplicado pelo autor. As três revisões do Álvaro no PR #284 também foram aplicadas com apoio da IA: a primeira (blocos sem `COMMIT`, backup antes da exclusão, avaliações do titular, `WHERE` da operação 4, links e tabela de acesso), a segunda, a terceira e a quarta (a seguir).
- Segunda revisão (Álvaro, sobre o commit `7974614`, com apoio do PR Review Toolkit): o backup manual passou a ter apagamento obrigatório (o arquivo guarda dados de quem pediu a exclusão; o aviso de privacidade promete 7 dias); o `DELETE` das avaliações exige `COMMIT;` e conferência numa conexão nova, porque sair do `mysql` sem `COMMIT` o desfaz; todo bloco começa com `ROLLBACK;` (o `START TRANSACTION` faz `COMMIT` da transação aberta); a operação 3 passou a conferir o alvo, suspender antes, verificar o backup com `pipefail` e a última linha do dump, e avisar que restaurar volta o banco inteiro; a operação 4 confere `pontos_concedidos_em` antes de retirar pontos e pede a linha do semestre da refeição; a operação 5 busca por `matricula_siape`; saiu o "registre no grupo" que sobrava; as três âncoras ganharam o `_` do docsify; o roteiro ganhou blocos de transação para desfazer a ocultação e reativar a conta, a regra de não deixar transação aberta, a conferência de todas as tabelas depois da exclusão, a observação sobre `mysql.user` (precisa de `root`), a chave do deploy automático e a troca da senha do `root` quando alguém sai. O critério da issue sobre ensaiar cada operação em produção não foi atendido por completo (veja a validação) e ficou registrado no PR.
- Terceira revisão (Álvaro, sobre o commit `4645faa`, por leitura, conferindo no código): a operação 4 passou a explicar como achar o semestre da refeição (o `SemestreResolver` usa o primeiro semestre cujo término é igual ou posterior à data, então as férias contam para o semestre seguinte; exemplo e ponteiro para `ParametrosGamificacaoConfig.datas_termino_semestre`); `<n>` passou a ter valor (avaliação 5, check-in 10, resposta de saída 15, de `config/parametros.py`); ganhou uma linha com os marcadores `fila_checkin.pontos_concedidos_em` e `fila_perguntasaida.pontos_concedidos_em` para os outros erros de pontuação; o comentário da conferência do passo 6 deixou de se contradizer; e o passo 7 passou a listar o arquivo com `ls -l` antes do `rm -f --`. Os valores e o `SemestreResolver` foram conferidos no código da `develop`; o texto novo não foi rodado em MySQL nem em produção.
- Quarta revisão (Álvaro, aprovada, sobre o commit `7919fa7`): a sugestão da l. 193 foi aplicada. Como o BD-15 (#227) já entrou na `develop`, o texto deixou de dizer que o guia "entra com o BD-15" e que o backup diário "só passa a valer quando estiver instalado", e passou a apontar para a seção "Restaurar de verdade (emergência)" do guia e a listar onde ficam as cópias. O link usa o padrão dos outros links do roteiro (`?id=` com o título da seção); o texto novo não foi rodado em MySQL nem em produção.
- Feito pelo autor, sem a IA: execução das operações 1, 2, 4 e 5 na VM de produção, dentro de transação e terminando em `ROLLBACK`; criação do usuário `luis` com o papel `equipe_moderacao`, conferência dos acessos (`authorized_keys` e `mysql.user`) para a tabela "Quem tem acesso", e o ensaio do comando de backup manual e do bloco que apaga as avaliações (terminando em `ROLLBACK`).
- Validação: ensaio em produção em 24/11/2026, sempre dentro de transação e terminando em `ROLLBACK`, **na versão anterior às revisões**. Exceções: a operação 3 (exclusão de conta) não foi ensaiada, de propósito, porque não tem desfazer; na operação 1 a produção não tem avaliações, então o ensaio criou uma dentro da transação, ocultou e desfez; na operação 4 só foi ensaiado o `UPDATE` de `gamificacao_pontuacaousuario` (recusado pelo `CHECK` ao passar de zero), porque `gamificacao_pontossemestrecampus` está vazia em produção, e o `WHERE` novo com `usuario_id` não foi rodado em produção; a operação 5 só tinha `SELECT` e rodou sem erro. Depois da segunda revisão, os blocos SQL do roteiro foram executados num banco de teste (SQLite) só para conferir nomes de tabelas e colunas; o comportamento do MySQL descrito nas regras (o `START TRANSACTION` faz `COMMIT` implícito e sair sem `COMMIT` desfaz) é o documentado e não foi ensaiado em produção. Não há código nem testes nesta entrega.
- Ressalva do ensaio: o ensaio do backup manual em produção foi feito com o bloco antigo. O bloco novo, com `pipefail` e `$arq`, só foi testado com um `docker` falso. Nenhuma das três revisões mudou isso.
- Situação: aguardando nova revisão.

## #286 — Cores e raios pelos tokens do guia de estilo (RF17)

- Issue: [#286](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/286). PR: [#290](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/290). Relacionada: FE-16 ([#192](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/192), PR [#287](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/287)).
- Ferramenta: Claude (Anthropic), em 24/11/2026. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Apoio:
  - tokens novos no `base.css`: `--branco`, `--fundo-dialogo`, `--sombra-cartao`, `--sombra-flutuante`, `--sombra-menu`, `--sombra-destaque`, `--sombra-logo`, `--raio-xs` (6 px) e `--raio-2xs` (2 px);
  - o `#fff` dos 18 arquivos virou `var(--branco)` (também no `cor` do `IconeSvg`, que vai para o `style`); as 9 cores `rgb()`/`rgba()` viraram tokens, e a `ProgressoView` passou a usar o `--branco-75`; a `.caixa` da `CadastroView` usa o `--raio-xs`, e as barras do gráfico da `HomeView`, o `--raio-2xs`;
  - teste-guarda `src/assets/guiaDeEstilo.test.js`: lê do disco todos os `.vue` e `.css` de `src/` (menos o `base.css`; inclui o `AppLogo`) e falha com qualquer cor hexadecimal ou `rgb()`/`rgba()` solta e com raio fora dos tokens (aceita o círculo, 50%, e a pílula, 999px). Os arquivos são lidos com `node:fs` porque o `?raw` de um `.css` chega vazio no Vitest.
- Mudança visual: duas, pequenas. O fundo escurecido da gaveta de filtros (`FiltroCardapio`) passou do preto a 50% para o `--fundo-dialogo` do aviso de localização (verde-escuro a 55%), e as duas sombras quase iguais do aviso no desktop ficaram numa só (`--sombra-destaque`): no botão primário, o desfoque passou de 20px para 22px e a opacidade de 15% para 14%; a sombra do ícone manteve os valores. Os demais valores foram preservados no código após a correção das três sombras.
- Revisão do PR #290: os traços decorativos da `BoasVindasView` e da `HomeView` passam a usar `--branco` via `style`; o teste ignora comentários, verifica referências a tokens e amplia a guarda para hsl/hsla e branco literal em atributos SVG. O 50% e o 999px continuam escritos direto.
- TDD: `aca31c4` (teste, 8 falhando: 33 brancos, 9 `rgb()`/`rgba()` e 2 raios, os números da issue) → código no commit seguinte.
- Validação local: `npm run lint:ci` sem achados, `npm run test:ci` com 1.071 testes passando (96,36% de linhas / 92,74% de ramos) e `npm run build` sem erro.
- Revisão com apoio do ChatGPT (OpenAI), em 24/11/2026: geração do patch de ajustes e atualização do checklist da FE-16, já integrada à develop. A validação local acima refere-se à versão anterior à revisão. Após a revisão: 12/12 testes do guia de estilo e 1.074/1.074 testes da suíte completa (42 arquivos), com 96,36% de linhas e 92,74% de ramos; `npm run lint:ci` sem erros ou avisos e `npm run build` aprovado.
- Commit `f1edef8`: adequação dos estilos da FE-23 aos tokens do guia de estilo, incluindo raios numéricos na faixa de `--raio-3` a `--raio-28` e tokens de cor `--sombra-logo-cor` e `--sombra-cartao-cor`. O commit foi realizado com apoio do ChatGPT (OpenAI) na adequação dos estilos aos tokens do guia de estilo, com aplicação das alterações pela autora.
- Segunda revisão do PR #290, com apoio do ChatGPT (OpenAI), em 25/11/2026:
  - atualização da branch com a develop (`948a3d7`);
  - correção das sombras de `AppLogo.vue`, `IlustracaoRefeicao.vue` e `RankingView.vue`, utilizando os tokens de cor adequados;
  - inclusão do AppLogo no teste-guarda, verificação de sombras completas e detecção de tokens duplicados;
  - TDD: commit `e40773c` (RED: 12 testes aprovados e uma falha esperada, identificando os três usos incorretos); commit `d7a95c8` (GREEN: 13/13 testes aprovados);
  - decisão sobre os raios: manutenção da escala semântica e dos tokens numéricos introduzidos na FE-23, preservando os valores existentes;
  - limites do teste-guarda: análise textual, não um parser CSS/JS completo; a verificação de sombras depende do formato das declarações, e casos mais complexos de sintaxe permanecem fora da cobertura integral.
- Validação local da segunda revisão: 1.131/1.131 testes aprovados em 44 arquivos, cobertura de statements de 95,55%, branches de 93,03%, functions de 95,39% e lines de 96,52%. Lint sem erros ou warnings e build aprovado. Após o ajuste de tokens duplicados, o teste-guarda e o lint foram executados novamente com sucesso.
- Validação visual parcial: telas de início e ranking conferidas no desktop com servidor simulado. Valores computados das sombras, conferência móvel e E2E local não confirmados.
- Atualização com a develop em 25/11/2026, com apoio do ChatGPT (OpenAI):
  - resolução dos conflitos no AI-USAGE.md e no checklist de qualidade do frontend, preservando os registros da BD-13 e as correções da FE-16;
  - integração das alterações da HomeView e da BoasVindasView sem necessidade de correções adicionais nos tokens;
  - teste-guarda: 13/13 testes aprovados, incluindo referências a tokens, cores literais, raios, sombras e tokens duplicados;
  - validação local: 1.165/1.165 testes aprovados em 45 arquivos;
  - cobertura: 96,57% de linhas, 93,11% de ramos, 95,53% de funções e 95,63% de instruções;
  - lint sem erros ou avisos e build de produção aprovado;
  - comandos executados pela autora no ambiente local.
- Limites da atualização: não foram repetidas as verificações visuais, os testes E2E e os testes do backend. CI remoto ainda não confirmado.
- Situação: conflitos resolvidos e validação automatizada do frontend aprovada; aguardando nova revisão do PR #290.

## FE-16 — Checklist de qualidade no celular e no desktop

- Issue: [#192](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/192). PR: [#287 — FE-16: Checklist de qualidade no celular e no desktop](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/287). Bugs abertos: #285 e #286.
- Ferramenta: Claude (Anthropic).
- Apoio: conferência do front no Chromium 157 (Playwright), a 360, 768 e 1366 px, sem e com login, com o servidor simulado; contagem das interações até o cardápio na primeira visita, com e sem a localização permitida; varredura das cores, fontes e raios fora dos tokens do `base.css`; os testes de ponta a ponta `frontend/e2e/qualidade.spec.js` (primeira visita em até 3 interações, visita seguinte sem interação e nenhuma tela rolando para o lado, sem e com login); o checklist `docs/qualidade/checklist-qualidade-front.md`, com uma coluna para celular e outra para desktop; o Plano de Testes (3.4 e 3.5) e o menu da documentação; e o texto das issues dos bugs encontrados (#285 e #286). Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD: não se aplica. Os testes conferem um comportamento que já existe; o que eles achariam de errado está nos bugs abertos.
- Validação: `qualidade.spec.js` rodado contra o servidor simulado (`npm run dev`), nos dois projetos, com uma cópia que troca a conta da fixture pela conta de demonstração do simulado, que não tem as contas do e2e: todos passaram. Na pilha real, roda no job `ponta-a-ponta` do PR. `npm run lint:ci` sem achados.
- Limites: Firefox e Safari não rodam no ambiente da conferência, e o Chromium não substitui as versões do Chrome e do Edge; a seção 4 do checklist fica para conferir no aparelho. A conferência visual foi por capturas de tela, não em celular real.
- Achados: sem permitir a localização, a primeira visita leva 3 interações até o cardápio, e a Release 2 prevê 2, por causa do "Continuar sem login" da boas-vindas (RNF03, #285); cores e raios fora dos tokens do guia de estilo (RF17, #286), de baixa prioridade. Com a localização permitida, 4 interações, porque a detecção do campus (FE-E3) não foi feita: pendência do EXTRA 3, sem issue.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/287#pullrequestreview-6042057073), com oito ajustes e sugestões.
- Ajustes da revisão, código gerado pela IA:
  - **a medição de "rola para o lado" nunca falhava** (também na conferência manual da primeira versão): o `.app` corta o que passa e o `.conteudo` rola sozinho, então a largura do documento ficava sempre igual à da janela. O teste e a conferência passaram a procurar elementos que vão além da borda da janela, com as abas dos dias marcadas com `data-rolagem-horizontal` na `AbasSemana`, e um teste de controle confere que um elemento de 2.000 px é acusado. A conferência foi refeita nas três larguras, sem e com login, e o resultado do checklist não mudou;
  - cada tela só é medida depois de o conteúdo aparecer (sem `networkidle`), e o apelido em `/progresso` prova que a sessão continua ativa; `/confirmar-email` e `/redefinir-senha` entraram no teste;
  - a primeira visita confere a tela de cada toque, o prato do Gama e que nenhum diálogo ficou aberto, nas duas visitas; o contador, que sempre dava 3, saiu;
  - o desvio do caminho sem permissão (o "Continuar sem login", bug 1) e a pendência do EXTRA 3 (com permissão) foram separados no checklist e marcados no spec com `test.fail()`;
  - checklist: coluna do tablet, o que o e2e cobre e o que só foi visto no simulado, a descrição do bug 2 corrigida (cores `rgb()`, a cor de texto da `ProgressoView`, a `.caixa` da `CadastroView` e o raio das barras da `HomeView`), `:campusId` nas rotas e o link da FE-20 (#169);
  - Plano de Testes e comentários do `playwright.config.js` com a conta do M4 reusada só para leitura.
- Validação depois dos ajustes: o spec rodado contra o servidor simulado, com uma cópia que troca a conta e o prato da fixture pelos do simulado: os testes sem login, o controle e a primeira visita passaram, e os dois `test.fail()` falharam onde deviam. O teste com login não roda no simulado, que perde a sessão ao recarregar; na pilha real, [run do `ponta-a-ponta`](https://github.com/unb-mds/2026-2-Bandejao-UnB/actions/runs/45439504101). `npm run lint:ci` sem achados.
- Situação: ajustes da revisão aplicados; aguardando o recheck.

## #285 — Primeira visita em 2 interações sem a localização (RNF03)

- Issue: [#285](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/285). PR: [#289](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/289). Relacionada: FE-16 ([#192](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/192), PR [#287](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/287)).
- Ferramenta: Claude (Anthropic), em 24/11/2026. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Apoio:
  - a `BoasVindasView` passou a ter a escolha do campus (os campi de `GET /api/campi/`, com "Carregando campi…", a falha com "Tentar novamente" e a lista vazia, como o `SeletorCampus`), no lugar do "Continuar sem login"; a escolha fica lembrada (RN04) e leva à tela do campus. O "Entrar na conta" continua;
  - sem permitir a localização, a primeira visita fica com 2 interações até o cardápio: "Agora não" e o campus, como pede o RNF03 da Release 2 (o RF19 já dizia que, depois do "Agora não", o sistema segue com o seletor);
  - o teste de roteamento "2 toques: continuar → campus" virou "1 toque na boas-vindas"; comentário do `router/index.js` e tabela de rotas do C4 atualizados.
- TDD: `e4a8975` (testes, 6 falhando) → `e54a40e` (código) → `6605b4c` (docs).
- Validação local (antes da revisão): `npm run lint:ci` sem achados, `npm run test:ci` com 1.067 testes passando (96,38% de linhas / 92,74% de ramos), `npm run build` sem erro e `npx prettier --check` sem achados nos arquivos mexidos. Boas-vindas conferida no navegador a 360 px, sem rolar para o lado.
- FE-16 (#287): já está na `develop`. Neste PR o `frontend/e2e/qualidade.spec.js` e o `docs/qualidade/checklist-qualidade-front.md` foram atualizados para o caminho de 2 interações (ver os ajustes da revisão abaixo).
- Revisão humana: revisão de AlvaroBento12 neste PR, com dois ajustes que bloqueiam o merge, cinco importantes e sugestões.
- Ajustes da revisão, código gerado pela IA:
  - **`develop` trazida:** conflito resolvido neste `AI-USAGE.md` (as entradas da FE-16 e da #285 ficaram);
  - **e2e e checklist (FE-16):** o `qualidade.spec.js` agora conta "Agora não" e o campus (2), sem o "Continuar sem login", e o `test.fail()` do caminho sem a localização saiu, com o comentário passando para o teste da primeira visita; a tela `/boas-vindas` espera um botão de campus, para a largura ser medida com a grade carregada. No checklist, o caminho sem permissão é 2 interações (✅), o com permissão 3 (pendência 1), e o bug 1 aparece como corrigido neste PR;
  - **paisagem:** `overflow-y: auto` na boas-vindas e `flex-shrink: 0` em `.marca` e `.acoes`, para a grade e o "Tentar novamente" não ficarem cortados em 640×360;
  - **toque no lugar errado:** a área dos campi reserva a altura da grade (`.area-campi`, `min-height: 150px`, 3 fileiras de botões), para o "Entrar na conta" não subir quando os campi carregam;
  - **contraste (WCAG AA):** `--branco-70` na nota (carregando, erro, lista vazia e rodapé) e no rótulo `.chamada-campus`, e uma borda no "Tentar novamente";
  - **testes:** "Carregando campi…" e a lista vazia cobertos (desligar o ramo ou apagar o texto derruba um teste); a visita seguinte agora é simulada com pinia e router novos na raiz; o aviso perde o `open` depois do "Agora não"; o teste dos campi confere os 5 (com a Fazenda Água Limpa); `timeout` maior no `vi.waitFor` do teste do RNF03;
  - **textos:** C4 (`SeletorCampus` não é mais o destino da primeira escolha, a `BoasVindasView` usa stores e API, e a raiz sem campus vai para as boas-vindas), docblock da view, "Fluxo da primeira visita" no `router/index.js` e o diagrama do `frontend/README.md`.
- Validação depois dos ajustes: `npm run lint:ci` sem achados, `npm run test:ci` com 1.069 testes passando (96,38% de linhas / 92,79% de ramos), `npm run build` sem erro e `npx prettier --check` sem achados nos arquivos mexidos.
- Pendente (não foi feito no ambiente da IA): rodar o e2e de novo (`qualidade.spec.js`, Playwright) e conferir a boas-vindas a 360×640 e 640×360 no navegador, com os campi carregando e carregados. O resultado entra aqui.
- Situação: ajustes da revisão aplicados; aguardando o recheck do AlvaroBento12, o e2e e a conferência visual.

## #259 — Início: cartões "Avaliações" e "Satisfação da semana" pelo resumo do dia

- Issue: [#259](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/259). PR: [#288](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/288). Relacionada: [#251](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/251) (PR [#257](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/257)).
- Ferramenta: Claude (Anthropic), em 24/11/2026. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Fonte do resumo da semana: opção **(b)** da issue, o front monta a semana com um `GET /api/avaliacoes/resumo/?campus=…&data=…` por dia, de segunda a domingo (`inicioDaSemana`, como o backend). Sem rota nova no backend e sem mudança no `openapi.yaml`, que a BE-18 fechou como a v1.
- Apoio:
  - `carregarResumoDaSemana` e `estadoDaSemana` na `avaliacoesStore`: estado por campus (`carregando`, `carregado` ou `erro`, com `{ mensagem }` de `mensagemDeErro`), resposta de cada dia conferida (lista de `{ media, quantidade }`), média ponderada pela quantidade, dia sem nenhuma refeição fora do gráfico, nenhum resumo parcial se um dia falhar e resposta antiga que não sobrescreve a nova;
  - `HomeView`: "Não foi possível carregar as avaliações da semana." no lugar do gráfico e "Não foi possível carregar" no cartão "Avaliações", separados de "sem avaliações ainda"; "carregando…" enquanto pede;
  - simulado: `GET /avaliacoes/resumo/` só com o campus devolve a lista do dia corrente, com os 400 antes do 404 `campus_nao_encontrado` (antes, com `data`, o campus inexistente dava 400) e `campus=01` valendo o campus 1, como o backend; saíram o resumo da semana do MVP e a lista `GET /avaliacoes/` (o backend só tem o POST, e a lista só era usada nos testes), com o comentário do topo do `servidor.js` atualizado;
  - saíram da store `carregar`, `daRefeicao`, `carregarResumo`, `resumoPorCampus` e o `erro` compartilhado, que só eles usavam;
  - C4 (texto do fluxo do cardápio e tabela das stores). Os diagramas não mudam: a `HomeView` fica fora deles.
- TDD: `90aeba3` (testes, 27 falhando) → `c5aa8ab` (código) → `81acd6c` (docs).
- Validação local (antes da revisão): `npm run lint:ci` sem achados, `npm run test:ci` com 1.086 testes passando (96,4% de linhas / 92,84% de ramos), `npm run build` sem erro e `npx prettier --check` sem achados nos arquivos mexidos.
- Funcionamento do resumo: a Início faz 8 pedidos públicos de resumo: os 7 dias da semana e o de hoje do cartão "Cardápio de hoje", que sai duas vezes; a `media` de cada refeição vem do `Avg` sem arredondar, então a média da semana ponderada pela quantidade é a média de todas as notas visíveis, sem as ocultadas pela moderação.
- Ajustes da revisão do AlvaroBento12, código gerado pela IA:
  - conflito com a `develop` resolvido neste `AI-USAGE.md` (as seções da FE-16 e da #259 ficaram);
  - **"0 avaliações" falso:** enquanto a semana carrega, o cartão "Satisfação da semana" mostra "carregando…", sem contagem, gráfico nem média, e o cartão "Avaliações" não mostra estrelas sem média (antes anunciavam "Nota 0.0 de 5");
  - **testes:** "carregando…" nos dois cartões; troca de campus com a tela aberta; o stub do resumo do domingo agora só devolve a lista para `data=2026-10-04`; o `console.error` do `ApiError` conferido com `toHaveBeenCalledTimes(1)`. As quatro mutações da revisão (legenda, semana só na montagem, cartão de hoje lendo outro dia, sem o `console.error`), aplicadas uma a uma, passaram a derrubar um teste;
  - **recarga:** decisão de não manter o resumo anterior. Cada volta à Início pede de novo e mostra "carregando…"; se a recarga falhar, aparece o erro, e não um número desatualizado. Registrada no comentário de `carregarResumoDaSemana`;
  - `frontend/README.md` sem as rotas do MVP de avaliações e sem os slugs de campus (o `campus` é o id de `GET /campi/`);
  - trechos que diziam que o backend responde 501 (cabeçalho do `servidor.js`, doc da store e C4) agora dizem que é a defesa contra um backend sem a rota; no C4, "o formato de semana do MVP" no lugar de "o resumo da semana";
  - o texto "campus inexistente dava 400" (só valia com `data`) também precisa ser corrigido na descrição do PR.
- Validação depois dos ajustes: `npm run lint:ci` sem achados, `npm run test:ci` com 1.089 testes passando (96,41% de linhas / 92,79% de ramos), `npm run build` sem erro e `npx prettier --check` sem achados nos arquivos mexidos.
- Conferência com o backend real (critério de aceite da #259): realizada em 24 e 25/11/2026, no commit `55dc763`, com Django 6.1.1, Python 3.13.5, SQLite e `VITE_USE_MOCK=false`, sem Docker.
  - Campus Gama, com 622 objetos carregados de 5 fixtures.
  - Sem avaliações: estado vazio correto e 0 avaliações.
  - Oito requisições de resumo com HTTP 200, confirmadas no Network e no terminal do Django, abrangendo 23 a 29/11 e uma consulta adicional para o dia atual.
  - Primeira avaliação de 4 estrelas: HTTP 201, média 4,0 e contagem 1.
  - Segunda avaliação de 2 estrelas: HTTP 201, média 3,0 e contagem 2.
  - Backend desligado: mensagens de erro corretas nos dois cartões, sem confundir falha com ausência de avaliações.
  - Backend religado: média 3,0 e contagem 2 restauradas, inclusive após a virada do dia.
  - Limitação: SQLite, não o MySQL de produção.
  - Apoio do ChatGPT (OpenAI): orientação na execução do roteiro fornecido pelo revisor, interpretação dos logs e documentação dos resultados. Testes executados manualmente pela autora.
- Ajustes da segunda revisão, com apoio do ChatGPT (OpenAI), em 24/11/2026:
  - interpretação da revisão, elaboração dos patches de correção e teste de regressão, orientação para execução dos testes e comandos Git;
  - atualização com a develop e resolução do conflito no AI-USAGE.md;
  - ocultação das estrelas do cartão "Satisfação da semana" quando não há média, com verificação de regressão no teste existente.
- Validação após a segunda revisão: `npm run lint:ci` sem erros ou avisos, `npm run test:ci` com 1.145 testes aprovados em 43 arquivos e `npm run build` aprovado. Cobertura de linhas: 96,56%; ramos: 93,06%; funções: 95,51%; statements: 95,62%.
- Situação: código aprovado pelo AlvaroBento12 no head `cb11922`; ajustes finais de documentação aplicados.

## FE-23 — Novo design do desktop, nova logo e ilustrações das refeições

- Issue: [#291](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/291). PR: [#293 — FE-23: Novo design do desktop, nova logo e ilustrações das refeições](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/293).
- Ferramenta: Claude (Anthropic).
- Apoio: leitura do protótipo desktop no Figma (camada de código do frame "Bandejão Desktop"), rodado à parte para ter a captura de cada tela como alvo; recorte da nova logo (só a bandeja, sem o texto) e das ilustrações de café da manhã, almoço e jantar a partir das imagens enviadas pela autora, com o fundo branco removido sem abrir buracos nos pratos e na bandeja (os recortes que vinham no Figma tinham esses buracos); `AppLogo` com a imagem nova; ícones do PWA, favicon e capturas do manifesto regerados; componentes `BarraLateral`, `AsideConta` e `IlustracaoRefeicao`; tokens novos no `base.css`; o desenho do desktop (a partir de 1024 px) na Início, na tela do campus (cardápio com o destaque da refeição e a fila em colunas), em Avaliações, Meu progresso, Ranking, boas-vindas, escolha do campus e telas de conta; testes da `BarraLateral` e de onde ela e a `AsideConta` aparecem; C4 do front. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- Escopo: só o desktop mudou de desenho; no celular e no tablet, a única mudança visível é a logo. O protótipo do celular (citado na issue) não foi aplicado. Rotas, stores e chamadas da API não mudaram.
- TDD: no primeiro envio, não foi seguido: os testes da `BarraLateral` vieram no mesmo commit do componente (uma sabotagem, tirar o `login` das telas de entrada, fez o teste falhar). Nos ajustes da revisão, cada comportamento teve o commit de `test(...)` antes do `fix(...)`, com os testes falhando antes da correção.
- Validação: `npm run test:ci` com 1.077 testes passando; `npm run lint:ci` e Prettier sem achados; `npm run build` sem erro; as telas comparadas lado a lado com as capturas do protótipo a 1366 px; o detector de elementos que passam da largura (FE-16) sem achados a 360, 768, 1024 e 1366 px, sem e com login, com o controle de 2.000 px acusado.
- Ajuste depois do CI: o `ponta-a-ponta` falhou em 7 testes nos dois projetos, por seletores que passaram a achar dois elementos (o prato principal também no destaque do cardápio e o apelido também na `BarraLateral`). Os testes passaram a procurar o prato na lista do cardápio e o apelido no cabeçalho da tela ou na lista do ranking; no M4, a ausência do apelido antes de entrar no ranking também ficou restrita à lista, porque no desktop a lateral mostra o apelido. Na segunda rodada, faltava o botão "Sair da conta" do M1, que no desktop também existe na lateral: o teste passou a clicar no da tela (`main`). Conferido no servidor simulado que cada seletor acha um elemento só, a 360 e a 1366 px.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/293#issuecomment-7144272834), com quatro bloqueios, sete itens importantes e sugestões.
- Ajustes da revisão, código gerado pela IA (cada um com o teste antes da correção):
  - Ranking (RF27) na `BarraLateral`, alcançado por clique (Vitest e, no desktop, M4); o único atalho era o menu do perfil da Início, que some no desktop;
  - telas de conta sem cortar o topo numa janela baixa (e2e em 1366x650: o "Voltar" estava em −63 px);
  - "Sair da conta" da lateral como o `BotaoSair` (RF03.3): volta à raiz quando o servidor confirma e avisa com `role="alert"` quando não confirma;
  - destaque do cardápio pelo `destaqueDaRefeicao` (`utils/cardapio.js`), que pula os pratos com marcador evitado (RF08), segue a dieta (RF09) e some sem prato compatível ou sem a informação de alérgenos; também conferido no M3;
  - `/campus` aberto por "Trocar" mostra a lateral, para ter saída (RNF08);
  - saudação e data curta em `utils/datas.js`, testadas nos limites de 12h e 18h; `h1` da Início só fora da vista no desktop; ilustração do cartão de hoje só a partir de 1280 px;
  - título das telas internas a 34 px (a regra do desktop perdia para a base);
  - contraste AA e fontes de 11 a 13 px nos textos novos do desktop, conferidos com uma varredura dos textos visíveis a 1366 px; o que resta abaixo de AA é anterior ao FE-23 e vale também para o celular (`--texto-claro` em legendas, dourado nos títulos de categoria);
  - legenda dos níveis no gráfico da fila;
  - testes da tela do campus, do progresso e do cardápio restritos ao conteúdo (a lateral e o destaque os faziam passar sozinhos; conferido tirando a `FilaView`);
  - lacunas de teste: o passo da `AsideConta`, `/confirmar-email` e `/redefinir-senha`, a lateral sem campus e com falha nos campi, e a visibilidade real da lateral e da `NavegacaoTopo` a 360, 768, 1023, 1024 e 1366 px (e2e);
  - sugestões: rolagem própria da lateral, texto neutro com a busca dos campi em falha, `ORDEM_REFEICOES`, listas de rotas a partir das telas de conta, sem o token `--laranja` e a classe `app--entrada`, sem os `!important` de margem, `fundo-escuro` no destaque e na identidade, `icone.svg` de 70 para 37 KB. Ficou de fora o componente único para a marca (logo e "bandejão"), que aparece em três lugares com tamanhos diferentes;
  - C4 do front e checklist de qualidade com o desktop.
- Validação depois dos ajustes: `npm run test:ci` com 1.118 testes passando; `npm run lint:ci`, Prettier e `npm run build` sem achados; Stryker em `utils/cardapio.js` com 91,89% (sobra um mutante equivalente); o detector de largura sem achados a 360, 768, 1024 e 1366 px; os e2e novos rodados contra o servidor simulado (o cadastro em janela baixa falhou antes da correção e passou depois). Na pilha real, fica para o `ponta-a-ponta` do PR.
- Situação: ajustes da revisão aplicados; aguardando o recheck.

## RNF01 revisto para 500 usuários simultâneos

- Relacionadas: BD-14 ([#184](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/184), PR [#244](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/244)), que mediu o RNF01 e não chegou à meta de 2.000 usuários.
- Ferramenta: Claude (Anthropic), em 23/11/2026.
- Apoio: conferência dos números da BD-14 contra o relatório (`docs/qualidade/teste-de-carga-bd14.md`), busca de onde o "2.000" aparecia na documentação e redação das trocas: RNF01 e justificativa no Documento de Requisitos, tabela de metas do Documento de Visão, tabela do Plano de Testes e uma nota no relatório da BD-14 avisando que o número foi revisto.
- Decisão humana: fechar em 500 usuários (passou nas três varreduras; 1.000 falhou numa), com a ressalva de que o número foi medido no runner de 4 vCPUs e a VM tem 2, sem pedir nova rodada antes da Release 2.
- Fora da mudança: a linha da BD-14 no backlog continua com a meta de 2.000, porque descreve a tarefa como foi pedida; as medições do relatório da BD-14 também não mudam.
- Validação: `git diff --check` sem achados; `git grep "2.000 usu"` no repositório inteiro só acha o backlog, as medições do relatório e o comentário da rampa no `carga.yml`.
- Revisão humana: [revisão de Poviovsky](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/276#pullrequestreview-6040071165), aprovada com sugestões. Aplicadas:
  - comentários com a meta antiga fora de `docs/` (`carga.yml` e `test_carga_bd14.py`) passam a dizer 500;
  - a ressalva dos 4 vCPUs saiu do enunciado do RNF01 e foi para o fim da justificativa (a premissa de 3 a 7 s fica no enunciado);
  - a tabela do Documento de Visão traz a premissa de 3 a 7 s;
  - os exemplos de comando (`teste-de-carga-bd14.md` e docstring do `locustfile.py`) usam 500.
- Ponto para a equipe (não muda este PR): a margem de 500 em produção não está garantida com 2 vCPUs; ficam como opções medir com o servidor limitado a 2 núcleos ou o cache das respostas.
- Situação: ajustes da revisão aplicados; aguardando o recheck. Mexer no `carga.yml` e no `locustfile.py` dispara o teste de carga no PR (informativo).

## Tela da fila (`/fila`)
- Issue: sem issue (pedido direto da equipe). PR: #302.
- Ferramentas: Claude (Anthropic) e ChatGPT (OpenAI).
- Problema: o item "Fila" das navegações levava à tela do campus com `#fila`. A fila ficava embaixo do cardápio, a navegação marcava "Cardápio", e, com o cardápio carregando depois da rolagem, a fila saía da vista: no celular e no desktop, parecia que a tela da fila não existia.
- Apoio inicial (Claude): tela própria `FilaTelaView` em `/fila` (cabeçalho "Fila do RU" com o campus, voltar para a tela do campus, a seção `FilaView` e o contato), com a rota exigindo campus; o composable `useFilaDoCampus`, compartilhado pelas duas telas; C4 do front e README. Os patches foram gerados pela IA e aplicados e commitados pela autora.
- TDD inicial: os testes da tela, da rota e da navegação num commit anterior à correção, com 5 falhando sem ela.
- Validação inicial: `npm run test:ci` com 1.123 testes passando, `npm run lint:ci` sem achados; conferência no navegador a 360 e a 1366 px, conforme registrado na implementação inicial.
- Revisão humana: [revisão de Álvaro](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/302#pullrequestreview-6051341271), com solicitação de alterações.
- Apoio na revisão (ChatGPT), em 25/11/2026:
  - independência da refeição e da data da previsão da fila em relação à seleção do cardápio;
  - tratamento de campus inexistente e falha no carregamento dos campi, com opção de tentar novamente;
  - atualização do card da fila na Home, removendo a indicação de funcionalidade futura;
  - reforço dos testes das três navegações e inclusão de testes de regressão;
  - verificação de que a tela da fila não solicita o cardápio;
  - correção da duplicidade de títulos para leitores de tela;
  - reversão de alterações exclusivamente de formatação apontadas na revisão;
  - substituição das ilustrações de café da manhã, almoço e jantar, compartilhadas pelas versões desktop e mobile, utilizando as imagens fornecidas pela autora;
  - auxílio na atualização deste registro.
- Decisão humana: manter a arquitetura existente, utilizar as ilustrações fornecidas e aplicar as correções na mesma branch do PR #302.
- Validação após os ajustes, executada pela autora:
  - `npm run test:ci -- --maxWorkers=1 --no-file-parallelism`: 44 arquivos de teste e 1.128 testes passando;
  - cobertura: 95,69% de instruções, 93,24% de ramificações, 95,63% de funções e 96,67% de linhas;
  - `npm run lint:ci`: nenhum erro ou aviso;
  - `npm run build`: concluído com sucesso.
- Limitações: a conferência visual dos novos ajustes com os protótipos do Figma, nas versões desktop e mobile, e a validação manual do check-in autenticado ainda estão pendentes. O equipamento da autora apresentou travamentos durante as tentativas de execução local.
- Situação: ajustes da revisão aplicados e validados por testes automatizados; aguardando conferência visual e nova revisão.

### Segunda rodada de revisão

- **Ferramenta utilizada:** ChatGPT, com integração ao Figma.
- **Contexto:** segunda revisão do PR #302, que apontou alterações visuais na Home e no Cardápio mobile ainda não conferidas com os protótipos.
- **Ajustes realizados:**
  - Consulta ao código-fonte dos protótipos desktop e mobile.
  - Adequação da visibilidade da ilustração na Home.
  - Ajuste das proporções, dos espaçamentos e da responsividade do cartão de destaque do Cardápio mobile.
  - Preservação integral dos três arquivos PNG, sem compressão, conversão ou substituição.
  - Preservação das correções funcionais aprovadas na primeira revisão.
- **Decisão humana:** manter as alterações visuais e as ilustrações no próprio PR #302, sem abertura de um PR separado.
- **Validação realizada:**
  - Lint: zero erros e zero avisos.
  - Testes específicos: 46 de 46 aprovados.
  - Build de produção concluído com sucesso.
  - `git diff --check` sem problemas.
- **Validação pendente:** conferência visual da aplicação renderizada a 360 px e 1366 px, devido às limitações de hardware do equipamento utilizado. A comparação com o código-fonte dos protótipos não substitui essa conferência.
## Correção da navegação do Perfil (#297)

- Issue: [#297](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/297). PR: [#301](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/301).
- Ferramenta: ChatGPT (OpenAI).
- Apoio: análise da navegação e geração de patches para os testes de regressão e a correção da rota do Perfil, com atualização dos comentários e separação dos itens da barra lateral.
- Escopo: Perfil aponta para `/progresso` no celular e no tablet, com `aria-current` na página atual. A navegação lateral mantém seus destinos anteriores e o atalho de conta. Sem alteração de API ou de autenticação.
- TDD: patches separados para testes e implementação; execução e validação a cargo da autora.
- Validação local:
  - TDD (RED): 6 falhas esperadas e 29 testes aprovados.
  - TDD (GREEN): 35/35 testes aprovados.
  - Suíte completa: 1.125/1.125 testes aprovados em 43 arquivos.
  - Lint: 0 erros e 0 warnings.
  - Build de produção: aprovado.
  - Cobertura: statements 95,55%; branches 93,02%; functions 95,39%; lines 96,52%.
  - Cobertura de 100% em navegacao.js, NavegacaoInferior.vue, NavegacaoTopo.vue e BarraLateral.vue.
  - Conferência visual: realizada parcialmente pela autora no navegador. A instabilidade do equipamento impediu a conclusão documentada de todos os cenários e a obtenção de capturas de tela.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/301#issuecomment-7151522260).
- Ajustes da revisão com apoio do ChatGPT:
  - Atualização do C4 do frontend com os destinos das navegações superior e lateral.
  - Atualização do checklist de qualidade do frontend.
  - Correção do comentário da BarraLateral.vue.
  - Inclusão do link do PR, da revisão humana e da situação neste registro.
  - Alinhamento dos registros de validação visual com as verificações efetivamente realizadas.
- Situação: ajustes de documentação e comentários da revisão aplicados; aguardando recheck e complementação da validação visual.
## #250 — GRANT com o nome do banco escapado no `10-usuarios.sh`

- Issue: [#250](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/250), achada na revisão do [#246](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/246) (#209). PR: [#298 — fix(banco): GRANT com o nome do banco escapado (#250)](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/298).
- Ferramenta: Claude (Anthropic). O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Mudança:
  - `db/init/10-usuarios.sh`: os `GRANT`s do usuário da aplicação e do papel `equipe_moderacao` usam o nome do banco com o `_` e o `%` escapados. Para rodar de novo na VM, o script tira antes os `GRANT`s antigos, sem escape (os dois `REVOKE` do usuário da aplicação continuam, e o papel ganha um);
  - `backend-ci.yml` (`testes-mysql`): a conferência do `SHOW GRANTS` procura o nome escapado no usuário e no papel e falha com um `GRANT` no nome sem escape; a cópia para o banco de teste lê a linha do nome escapado. As consultas usam `mysql -r`, porque sem ele a saída dobra a barra;
  - guia de deploy: o `SHOW GRANTS` esperado e a seção "Nome do banco no GRANT", com como aplicar na VM.
- TDD: testes em `ac36517`, antes da correção (`ca3b1d4`) — do script com o `mysql` falso, do workflow e, no MySQL do CI, um que confere o escape no `SHOW GRANTS` e outro em que o usuário da aplicação tenta `CREATE DATABASE bandejaoXci` e precisa receber o erro 1044.
- Validação: local, `pytest` com 2262 aprovados e 67 pulados (os do MySQL rodam no CI), `ruff check` e `ruff format --check` sem achados e o YAML do workflow válido. No CI do #298, os 11 checks verdes; no `testes-mysql`, nenhum teste pulado e o `SHOW GRANTS` com `` `bandejao\_ci`.* `` no usuário e no papel.
- Revisão humana: [aprovação de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/298#pullrequestreview-6050603783), com cinco sugestões. Aplicadas (TDD: testes em `ea0a2e6`, antes do ajuste):
  - teste de que todo `REVOKE` vem antes do `GRANT`, no usuário e no papel, também com o nome de produção (`bandejao`), em que os nomes coincidem e o CI não veria a troca; uma mutação local com o `REVOKE` depois do `GRANT` faz o teste falhar;
  - o `testes-mysql` dá os `GRANT`s antigos, sem escape, antes do script, como na VM antes da #250: a conferência passa a provar, num MySQL de verdade, que o script rodado de novo os retira;
  - guia: recriar o `db` só quando o `.env.db` muda; se mudar só o script, basta rodá-lo de novo;
  - este registro, com o link do PR, a validação e a revisão;
  - comentário do script: o usuário da aplicação perde o que tiver nos três nomes, e o papel, só o `GRANT` sem escape.
- Situação: aprovado; sugestões aplicadas, aguardando o recheck. A #250 fica aberta até conferir o `SHOW GRANTS` na VM, depois da release; com o `DB_NAME` recomendado (`bandejao`), nada muda lá.

### Complemento da revisao do PR #289 - integracao com FE-23

- Ferramenta: ChatGPT (OpenAI), em 24/11/2026.
- Apoio: resolucao dos conflitos com a develop em AI-USAGE.md e BoasVindasView.vue, preservando os registros das duas branches e integrando a escolha direta do campus ao novo design da FE-23.
- Ajuste das cores da selecao de campus para o fundo claro no desktop.
- Validacao local: lint sem erros ou avisos, 1125 testes aprovados em 44 arquivos e build sem erros.
- Cobertura: 96,53% de linhas, 93,07% de ramos, 95,41% de funcoes e 95,56% de instrucoes.
- BoasVindasView.vue: 100% de cobertura e 7 testes especificos aprovados.
- Validacao visual com backend simulado: 360x640, 640x360 e desktop.
- Rolagem vertical em paisagem confirmada pela autora.
- Pendente: conferencia visual da estabilidade do login durante o carregamento dos campi.
- E2E com backend real nao executado localmente por indisponibilidade do Docker; aguardando CI.
- Os comandos sugeridos pela IA foram executados pela autora.

## FE-22 — Previsão de pico real no cartão Fila da tela inicial

- Issue: [#269](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/269). PR: [#305](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/305).
- Ferramenta: ChatGPT (OpenAI).
- Apoio: análise da issue, elaboração dos testes, implementação da previsão de pico na HomeView e orientação para validação local.
- Implementação: reutilização da filaStore, com campus lembrado, refeição de hoje e data atual. Exibição dos horários de pico, inclusive empates, e tratamento de dados insuficientes, ausência de refeição e falha da API.
- Escopo: mantidos o cartão Fila, suas classes principais e a navegação para a rota fila. Ajustado o tamanho do texto para acomodar os horários.
- TDD: testes escritos antes da implementação. Fase RED com 6 falhas esperadas e 18 testes passando (commit `788cb83`). Fase GREEN com 24 testes da HomeView passando (commit `fd66bf0`).
- Revisão humana: [AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/305#issuecomment-7153448234).
- Ajustes da revisão, com apoio do ChatGPT:
  - Formatação de três ou mais picos empatados com vírgulas e "e" antes do último, seguindo a regra da FilaPrevisao.
  - Teste de regressão com três picos empatados: RED com 30 testes aprovados e uma falha esperada; GREEN com 31 testes aprovados.
  - Exportação e reutilização de formatarHora de constants/refeicoes.js, removendo a duplicação de horaPico na HomeView.
  - Correção de trocarGet com reserva para getOriginal quando o spy não possui implementação.
  - Atualização com a develop e resolução do conflito no AI-USAGE.md, preservando os registros existentes (commit `27ca4bd`).
  - Consolidação da documentação e dos resultados da validação.
- Validação local:
  - Antes da revisão: 1.125 testes aprovados em 43 arquivos, lint e build aprovados.
  - Cobertura inicial: 96,56% de linhas, 95,61% de instruções, 95,44% de funções e 92,98% de ramificações. HomeView com 96,55% de cobertura de linhas.
  - Após a revisão: 1.160 testes aprovados em 44 arquivos, incluindo os 31 testes da HomeView.
  - Lint com zero erros e avisos, build de produção aprovado e Prettier aplicado aos arquivos alterados.
  - Cobertura após a revisão: 96,62% de linhas, 95,65% de instruções, 95,58% de funções e 93,06% de ramificações.
  - HomeView com 96,72% de cobertura de linhas.
  - Conferência visual anterior à revisão: capturas em 360 e 1366 px, campus Gama, com previsão de pico de 7h45 às 8h, sem cortes visíveis no cartão.
- Limites: integração com backend real, medição explícita de rolagem horizontal e CI após os ajustes ainda não confirmadas. A alteração opcional na FilaPrevisao foi mantida fora do escopo.
- Participação humana: execução dos comandos, aplicação das alterações, testes e commits no ambiente local.
- Situação: ajustes solicitados na revisão aplicados e validados localmente; aguardando recheck.

## Guia de contribuição, guia do usuário e revisão das skills

- PR: [#299](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/299).
- Ferramenta: Claude (Anthropic), em 24/11/2026.
- Apoio: leitura do `CONTRIBUTING.md` e do site docs.flutter.dev, usados como modelo por indicação da professora; redação do `CONTRIBUTING.md` e do `docs/guia-do-usuario.md`; revisão do `SKILLS/USO-DAS-SKILLS.md` (faixa de ADRs até a 0016, ajustes da `estudo-semanal` ao repositório e seção "Como instalar as skills"); link do guia no `docs/_sidebar.md` e no `README.md`, com a seção "Como contribuir" do README resumida e apontando para o `CONTRIBUTING.md`; `contact_links` do `.github/ISSUE_TEMPLATE/config.yml`, que ainda apontava para `SEU_ORG/SEU_REPO`.
- Conferência com o código: os textos, os horários, os pontos, as patentes e as regras do guia do usuário foram conferidos na `develop` (telas do `frontend/src`, `backend/config/parametros.py` e fixture dos campi) e no Documento de Requisitos. O guia descreve só o que está no código: ficam de fora a pergunta de saída da fila, a espera estimada, a sequência semanal, o cardápio da semana seguinte, o histórico de refeições e a detecção automática do campus (EXTRA 3, sem issue).
- Decisões humanas: a recuperação de senha fica, por enquanto, pelo contato com a equipe, porque `GET /api/recuperar-senha/` respondeu 404 em produção em 24/11/2026; a detecção automática do campus não entra no guia.
- Validação: os links relativos dos três documentos novos ou revisados foram conferidos contra os arquivos da `develop`. O site da documentação foi conferido localmente com `python -m http.server 3000 --directory docs`, e a revisão o conferiu no navegador.
- Ajustes da revisão, código gerado pela IA: o filtro de marcadores só sinaliza (não esconde); a avaliação fica na tela **Avaliações**; os dois comentários `[CONFIRMAR]` saíram do guia (um deles quebrava o item da Fazenda Água Limpa no Docsify); níveis da fila com os cortes de 25%, 50% e 75% e o selo **Pico** à parte; ranking com os 10 primeiros; linha do `ponta-a-ponta` na tabela do CI do `CONTRIBUTING.md`; ícone de funil dos filtros. Conferido contra `FiltroMarcadorService`, `AvaliacoesView`, `ClassificadorNivelFila`, `RankingService` e `e2e.yml`. Ainda abertos, por decisão humana: o `config.yml` só vale na `main`; o check-in da Fazenda Água Limpa foi conferido só na fixture, não no banco de produção.
- Revisão humana: [revisão de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/299#issuecomment-7150948242)
- Recheck, texto gerado pela IA: conflito do `AI-USAGE.md` resolvido mantendo as entradas do #302 e do #301; os "Primeiros passos" seguem o #289 (escolha do campus na própria tela de boas-vindas, com os passos 2 e 3 unidos); a navegação segue o #301 e o #302 (barra inferior, barra do topo e barra lateral, **Perfil**, **Fila do RU** e **Ranking**, e os caminhos para sair e abrir **Meu progresso**); o Início com a nota média e a **Satisfação da semana**; a previsão de pico do #305. Conferido contra `BoasVindasView`, `BarraLateral`, `navegacao.js`, `NavegacaoInferior`, `NavegacaoTopo`, `HomeView`, `FilaTelaView` e `FilaView` na `develop`. O site não foi conferido no navegador depois desta mudança.
- Revisão humana do recheck: [recheck de AlvaroBento12](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/299#issuecomment-7152087096)
- Situação: ajustes do recheck aplicados; aguardando nova revisão.

## #311 — Dieta "OVOLACTO-VEGETARIANO" no leitor do PDF

- Issue: [#311](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/311). PR: [#312](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/312).
- Ferramenta: Claude (Anthropic), em 01/12/2026. O código foi gerado pela IA; os commits foram aplicados pelo autor do PR.
- Diagnóstico: o site mostrava "não publicado" nos cinco campi na semana de 30/11. Com o autor rodando os comandos na VM (`/etc/cron.d/bandejao`, `/var/log/bandejao/ler_cardapio.log` e a tabela `alerta_leitura_cardapio`), a IA concluiu que o cron rodava normalmente e que o Leitor recusava os PDFs em duas etapas: "datas", enquanto o link da semana nova apontava para o PDF da semana anterior (até as 12h de 01/12), e "formato", com `linha de dieta desconhecida: 'COMPLEMENTO OVOLACTO VEGETARIANO'`. A segunda é desta issue: os PDFs dos cinco campi da semana de 30/11, baixados da página do RU às 12h50, falham nela.
- Mudança: `_dieta` (`cardapio_pdf_parser.py`) compara a dieta sem espaços nem hífens. Na camada de texto lida pelo pdfplumber, o "OVOLACTO-VEGETARIANO" do PDF chega com espaço no lugar do hífen. Uma dieta desconhecida continua recusando o PDF.
- TDD: testes antes da correção, falhando (3 falhas e 82 aprovados em `test_leitor_pdf.py` e `test_leitor_pdf_novembro.py`); depois da correção, 85 aprovados.
- Fixtures: PDFs do Darcy Ribeiro e do Gama da semana de 30/11. Os cinco PDFs da semana foram lidos com a correção: sem avisos, com os dias de cada campus (Darcy e Planaltina com 7, Ceilândia com 6, Gama e Fazenda Água Limpa com 5) e as três dietas em cada refeição.
- Validação local (SQLite, Python 3.14): `pytest apps/cardapio` com 630 aprovados; `ruff check` e `ruff format --check` sem achados. A suíte completa e o `testes-mysql` ficam com o CI.
- Situação: aguardando revisão.

## #313 — `npm audit` do frontend com o `cross-spawn` corrigido

- Issue: [#313](https://github.com/unb-mds/2026-2-Bandejao-UnB/issues/313), achada no CI do [#312](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/312). PR: [#314](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/314).
- Ferramenta: Claude (Anthropic), em 01/12/2026. A mudança foi gerada pela IA (`npm audit fix`); os commits foram aplicados pelo autor do PR.
- Diagnóstico: o `seguranca (front)` falhava no `npm audit --audit-level=high` por um alerta crítico publicado depois de 25/11 (GHSA-ghv9-86vm-4v8m) no `cross-spawn` 7.0.6, dependência de desenvolvimento do `eslint`, do `execa` e do `npm-run-all2`. A troca do `qs` fecha mais 4 alertas moderados (GHSA-q8mj-m7cp-5q26, GHSA-x5fp-wj9c-mxmx, GHSA-4mjr-xmp4-gh2g e GHSA-6pq8-jhm2-2vcw).
- Mudança: só o `frontend/package-lock.json`, pelo `npm audit fix` sem `--force` (npm 11.19.0, Node 24.21.0). O `cross-spawn` foi para 7.1.2 e o `qs` para 6.17.1. Para isso, o `typed-rest-client`, do `@stryker-mutator/core`, voltou de 2.3.1 para 2.3.0, que aceita o `qs` corrigido. O npm também tirou o `"dev": true` de 34 pacotes opcionais (binários de plataforma, como `@rolldown/binding-*`, `lightningcss-*` e `fsevents`, e o runtime WASM, como `@emnapi/*` e `@napi-rs/wasm-runtime`) e trocou o `tslib` para `devOptional`, sem efeito prático: nenhum workflow instala com `--omit=dev`. O `package.json` não mudou.
- Fora do escopo: os 7 alertas moderados que sobram (`glob`, `js-beautify`, `minimatch`, `editorconfig`), que só saem com `npm audit fix --force` e uma troca incompatível do `@vue/test-utils`.
- Validação local: `npm audit --audit-level=high` com código 0; `npm ci`; `npm run lint:ci` sem achados; `npm run test:ci` com 1190/1190 testes em 46 arquivos (cobertura de linhas de 96,76%); `npm run build` aprovado. O semgrep do mesmo job fica com o CI.
- Revisão humana: [aprovação de Poviovsky](https://github.com/unb-mds/2026-2-Bandejao-UnB/pull/314#pullrequestreview-6142862007), com observações que não bloqueiam. Aplicados os ajustes de texto deste registro (contagem dos pacotes e alertas do `qs`) e o link do recheck do #299, que tinha ficado como placeholder. Ficam para outras issues: fixar a versão do npm no `package.json` (com o npm 10, os `"dev": true` voltam) e um `overrides` do `qs`, para um `npm update` não levar o `typed-rest-client` de volta à 2.3.1.
- Situação: aprovado; ajustes da revisão aplicados.

## Uso de Inteligência Artificial em Atividades Não Relacionadas Diretamente à Implementação

Além dos usos de Inteligência Artificial registrados durante a implementação do software e nos Pull Requests, o projeto Bandejão UnB contou com o auxílio de ferramentas de IA em diferentes etapas do seu desenvolvimento, incluindo prototipação, identidade visual, documentação, arquitetura de software, planejamento e gerenciamento das sprints.

Esta seção tem como objetivo documentar esses usos, evidenciando a finalidade de cada ferramenta, a participação dos integrantes e os limites estabelecidos para sua utilização.

### 1. Design, identidade visual e prototipação

#### 1.1. Construção do protótipo interativo

- **Ferramenta utilizada:** Figma Make.
- **Responsável:** Alana Feitosa.
- **Finalidade:** Construção do protótipo interativo da aplicação Bandejão UnB.

A construção do protótipo contou inicialmente com a colaboração de um designer externo à equipe, que elaborou algumas das primeiras telas da aplicação. Essas telas serviram como referência para o desenvolvimento das demais interfaces e para o estabelecimento de uma direção visual para o projeto.

A partir dessas referências, Alana utilizou a Inteligência Artificial do Figma Make como ferramenta de apoio à construção do protótipo interativo, orientando a geração das interfaces de acordo com as necessidades do projeto.

A utilização da ferramenta envolveu:

- Construção de novas telas a partir das referências visuais existentes;
- Organização dos elementos das interfaces;
- Construção de fluxos interativos de navegação;
- Exploração de alternativas de apresentação das funcionalidades;
- Adequação das interfaces à proposta visual do Bandejão UnB;
- Representação visual dos requisitos funcionais;
- Refinamento da disposição dos componentes das telas.

O protótipo não foi elaborado exclusivamente pela ferramenta de IA, uma vez que sua construção partiu de referências produzidas por um profissional de design, das orientações fornecidas por Alana e dos requisitos discutidos pela equipe.

#### 1.2. Atualização e evolução do protótipo interativo

- **Ferramenta utilizada:** Figma Make.
- **Responsável:** Alana Feitosa.
- **Finalidade:** Manutenção e evolução do protótipo ao longo das sprints.

Com a evolução do projeto, especialmente após os feedbacks recebidos durante a Release 1 e as alterações realizadas nos documentos de requisitos, tornou-se necessário atualizar o protótipo para representar as novas funcionalidades e decisões do grupo.

O Figma Make continuou sendo utilizado como ferramenta de apoio nesse processo, auxiliando em atividades como:

- Atualização das telas existentes;
- Inclusão de novas funcionalidades no protótipo;
- Adequação dos fluxos de navegação às mudanças nos requisitos;
- Representação das funcionalidades de gamificação;
- Representação das telas relacionadas ao progresso do usuário e ao ranking;
- Refinamento da experiência visual da aplicação;
- Adequação das interfaces às versões desktop e mobile;
- Manutenção da consistência visual entre as diferentes telas.

As alterações foram orientadas pelas necessidades do projeto e pelas decisões humanas, sendo a IA utilizada como instrumento de prototipação e refinamento visual.

#### 1.3. Criação da logo do projeto

- **Ferramenta utilizada:** Inteligência Artificial do Canva.
- **Responsável:** Alana Feitosa.
- **Finalidade:** Criação da logo do Bandejão UnB.

A ferramenta de Inteligência Artificial disponibilizada pelo Canva foi utilizada no processo de criação da logo do projeto.

Seu uso teve como objetivo auxiliar na construção de uma identidade visual própria para a aplicação, considerando a temática do Restaurante Universitário, a proposta do produto e a necessidade de estabelecer uma identidade visual reconhecível.

A ferramenta foi utilizada para auxiliar na geração de propostas visuais e na exploração de possibilidades para a representação gráfica do projeto.

A definição da proposta visual e a seleção do resultado utilizado permaneceram sob responsabilidade humana.

### 2. Documentação de gerenciamento do projeto

#### 2.1. Review e retrospectiva das sprints

- **Ferramenta utilizada:** ChatGPT, da OpenAI.
- **Responsável:** Alana Feitosa — Scrum Master.
- **Artefato:** `docs/reviews-sprints/sprint_review_mds.md`.
- **Finalidade:** Apoio na atualização, organização e formatação da documentação de review e retrospectiva das sprints.

O ChatGPT foi utilizado como ferramenta de apoio à atualização do documento de review e retrospectiva das sprints do projeto.

Para a realização dessa atividade, foram disponibilizados à ferramenta:

- A versão anterior do documento de review e retrospectiva;
- As atas das reuniões semanais;
- Informações referentes ao andamento das sprints;
- O contexto das atividades realizadas pela equipe;
- As issues registradas no GitHub;
- O histórico de commits do repositório;
- A avaliação geral sobre o planejamento, a divisão das atividades e as dificuldades enfrentadas durante as sprints.

A avaliação geral fornecida por Alana destacou que as sprints apresentaram um bom planejamento e uma divisão adequada das responsabilidades entre os integrantes, sendo o gerenciamento do tempo o principal ponto de dificuldade ao longo do desenvolvimento.

A ferramenta auxiliou na consolidação dessas informações, na organização do conteúdo por sprint, na elaboração de sugestões de feedback individual para validação e na formatação do documento em Markdown, mantendo a estrutura da documentação anteriormente existente.

Entre as atividades realizadas com o auxílio da ferramenta, destacam-se:

- Organização das informações referentes a cada sprint;
- Estruturação das tabelas de retrospectiva;
- Consolidação dos pontos positivos e das dificuldades identificadas;
- Organização das propostas de melhoria;
- Padronização dos títulos e seções;
- Formatação das referências aos registros do projeto;
- Manutenção da consistência estrutural do documento.

As sugestões de feedback individual elaboradas com auxílio da ferramenta não constituem transcrições literais das falas dos integrantes e devem ser validadas pela equipe.

A responsabilidade pela revisão, validação e publicação do documento permanece com a Scrum Master.

#### 2.2. Conversão das atas de reunião para PDF

- **Ferramenta utilizada:** ChatGPT, da OpenAI.
- **Responsável:** Alana Feitosa — Scrum Master.
- **Artefatos:** Atas de reunião disponibilizadas em `docs/atas-reunioes/`.
- **Finalidade:** Conversão e padronização do formato dos documentos.

As primeiras atas das reuniões do projeto foram originalmente elaboradas em documentos no formato DOCX, contendo os registros das discussões, decisões, responsabilidades, participantes e encaminhamentos das reuniões realizadas pela equipe.

O ChatGPT foi utilizado como ferramenta de apoio à conversão desses documentos para o formato PDF, visando à disponibilização das atas no repositório e na documentação do projeto.

A utilização da ferramenta nessa atividade teve caráter operacional, estando relacionada à transformação do formato dos arquivos.

O conteúdo original das atas, incluindo as informações referentes às reuniões, foi elaborado e registrado pela Scrum Master.

A ferramenta não foi responsável pela condução das reuniões, pela definição das decisões registradas ou pela atribuição das responsabilidades presentes nas atas.

### 3. Documentação de arquitetura de software

#### 3.1. Estruturação e formatação da documentação de arquitetura

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Responsáveis:** Todos os integrantes da equipe.
- **Metodologia de documentação:** C4 Model.
- **Finalidade:** Apoio na organização, estruturação e formatação da documentação arquitetural.

Durante a elaboração da documentação de arquitetura do Bandejão UnB, todos os integrantes utilizaram o Claude como ferramenta de apoio à organização e representação das decisões arquiteturais do sistema.

A elaboração da arquitetura foi dividida de acordo com as responsabilidades estabelecidas pela equipe:

| Integrante | Área de atuação |
| :--- | :--- |
| Alana Feitosa | Frontend / Scrum Master |
| Corina | Frontend |
| Álvaro | Backend / Product Owner |
| Cristiano | Backend |
| Josué | Banco de Dados |
| Luís | Banco de Dados |

Conforme estabelecido nas reuniões do grupo, os níveis 1 e 2 do C4 Model foram trabalhados coletivamente, enquanto os níveis 3 e 4 foram divididos de acordo com as áreas de atuação dos integrantes.

O Claude foi utilizado como ferramenta auxiliar durante esse processo, contribuindo para:

- Organização das informações arquiteturais;
- Estruturação dos documentos;
- Padronização da apresentação dos diferentes níveis do C4 Model;
- Formatação dos conteúdos em Markdown;
- Organização das descrições dos elementos arquiteturais;
- Representação das responsabilidades dos componentes;
- Identificação de possíveis inconsistências entre documentos;
- Melhoria da clareza e legibilidade da documentação.

A definição da arquitetura não foi delegada à ferramenta. Os integrantes permaneceram responsáveis pelas decisões relacionadas à estrutura do sistema e à sua respectiva área de atuação.

#### 3.2. Criação dos diagramas de arquitetura

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Responsáveis:** Todos os integrantes da equipe.
- **Finalidade:** Auxílio na criação, formatação e representação gráfica dos diagramas arquiteturais.

O Claude também foi utilizado na criação dos diagramas presentes na documentação de arquitetura, auxiliando na transformação das definições técnicas discutidas pela equipe em representações estruturadas segundo o C4 Model.

A utilização da ferramenta contemplou os diferentes níveis de abstração da arquitetura:

| Nível | Representação | Utilização da IA |
| :--- | :--- | :--- |
| Nível 1 | Contexto | Apoio na representação do sistema, dos usuários e das relações com elementos externos. |
| Nível 2 | Contêineres | Apoio na representação das principais partes da aplicação e das relações entre elas. |
| Nível 3 | Componentes | Apoio na organização e representação dos componentes internos de cada área do sistema. |
| Nível 4 | Código e detalhamento | Apoio na representação das estruturas e dos fluxos técnicos específicos de cada área. |

A ferramenta auxiliou na elaboração e formatação dos diagramas a partir das informações, definições e orientações fornecidas pelos integrantes.

Os membros responsáveis por cada área permaneceram encarregados de analisar a coerência dos diagramas e verificar sua correspondência com a arquitetura definida para o projeto.

#### 3.3. Atualização dos diagramas e manutenção da coerência arquitetural

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Responsáveis:** Todos os integrantes da equipe.
- **Finalidade:** Apoio na atualização da documentação arquitetural ao longo das sprints.

Após a apresentação da Release 1, o projeto passou por alterações nos requisitos, nas funcionalidades e nas decisões arquiteturais, especialmente em relação à Release 2.

Essas alterações exigiram revisões em diferentes documentos e diagramas da arquitetura.

O Claude foi utilizado como ferramenta de apoio na atualização dessas representações, considerando mudanças relacionadas a:

- Fluxos de cadastro e autenticação;
- Detecção e seleção de campus;
- Consulta ao cardápio;
- Funcionamento da fila e dos check-ins;
- Estimativa de espera;
- Avaliações das refeições;
- Privacidade dos usuários;
- Gamificação;
- Pontuação;
- Ranking;
- Progresso do usuário;
- Bandeja de Ouro;
- Comunicação entre frontend, backend e banco de dados.

A ferramenta auxiliou na organização e representação das alterações, bem como na identificação de possíveis divergências entre os diferentes níveis do C4 Model.

As decisões técnicas que motivaram essas atualizações foram discutidas e definidas pelos integrantes, não sendo estabelecidas autonomamente pela IA.

### 4. Documento de Visão

#### 4.1. Elaboração da versão inicial

- **Responsável:** Alana Feitosa.
- **Referência utilizada:** Template de Documento de Visão da IBM.
- **Utilização de IA:** Não utilizada na elaboração da versão inicial.

A primeira versão do Documento de Visão do Bandejão UnB foi elaborada integralmente de forma manual por Alana Feitosa, utilizando como referência o template de Documento de Visão da IBM.

A elaboração considerou a proposta do projeto, os requisitos apresentados pela professora, as discussões realizadas entre os integrantes e as necessidades identificadas para a aplicação.

É importante distinguir essa etapa das revisões posteriores do documento, uma vez que a utilização de Inteligência Artificial ocorreu durante seu processo de revisão e atualização, e não durante a elaboração da versão inicial.

#### 4.2. Revisão e redução do Documento de Visão

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Skill utilizada:** `grill-with-docs`.
- **Responsáveis:** Equipe do projeto.
- **Finalidade:** Revisão, simplificação e redução da extensão do Documento de Visão.

Após a elaboração da versão inicial e a evolução das discussões referentes ao projeto, identificou-se a necessidade de tornar o Documento de Visão mais objetivo, reduzindo sua extensão e evitando informações excessivamente detalhadas ou redundantes.

Para auxiliar nesse processo, foi utilizado o Claude em conjunto com a skill `grill-with-docs`.

A utilização dessa skill permitiu conduzir um processo de revisão baseado em questionamentos sobre o conteúdo existente, auxiliando a equipe na identificação de informações que poderiam ser reorganizadas, simplificadas ou removidas.

A ferramenta foi utilizada para apoiar atividades como:

- Análise da estrutura do documento existente;
- Identificação de informações redundantes;
- Identificação de trechos excessivamente detalhados;
- Revisão da organização das seções;
- Formulação de questionamentos sobre o conteúdo;
- Auxílio na simplificação da linguagem;
- Redução da extensão do documento;
- Preservação das informações essenciais à compreensão do produto;
- Verificação da coerência com as demais documentações.

A utilização da skill não teve como objetivo permitir que a ferramenta definisse autonomamente a visão do produto.

As decisões referentes à permanência, alteração ou remoção de informações foram de responsabilidade humana, considerando os objetivos do projeto e as orientações recebidas durante a disciplina.

### 5. Atualização das demais documentações do projeto

#### 5.1. Revisão e atualização dos documentos de requisitos

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Finalidade:** Apoio na atualização, organização e simplificação dos documentos de requisitos.

Com a evolução do projeto e os feedbacks recebidos durante a Release 1, a equipe identificou a necessidade de revisar os requisitos funcionais, os requisitos não funcionais e os critérios de aceite da aplicação.

O Claude foi utilizado como ferramenta de apoio à organização dessas alterações, contribuindo para:

- Reestruturação dos requisitos;
- Simplificação de descrições excessivamente extensas;
- Organização dos critérios de aceite;
- Identificação de possíveis redundâncias;
- Padronização da linguagem utilizada;
- Melhoria da clareza das especificações;
- Verificação da correspondência entre os requisitos e as funcionalidades planejadas.

A definição dos requisitos e dos critérios de aceite permaneceu sob responsabilidade da equipe, considerando as exigências da disciplina e as necessidades do produto.

#### 5.2. Atualização e manutenção das documentações complementares

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Finalidade:** Apoio na atualização e manutenção da documentação técnica e organizacional do projeto.

O Claude foi utilizado ao longo das sprints como ferramenta auxiliar na atualização das demais documentações do Bandejão UnB.

Seu uso esteve relacionado principalmente à organização das informações existentes, à representação das decisões discutidas pela equipe e à manutenção da coerência entre os diferentes artefatos do projeto.

Esse apoio contemplou documentações relacionadas a:

- Documento de Visão;
- Documento de Requisitos;
- Glossário;
- Architecture Decision Records (ADRs);
- Documentação de arquitetura;
- Contratos de comunicação entre as áreas;
- Documentações referentes às releases;
- Documentações de planejamento e organização do projeto.

Entre as principais atividades realizadas com o auxílio da ferramenta, destacam-se:

- Formatação dos documentos;
- Organização das seções e subseções;
- Padronização da apresentação das informações;
- Auxílio na atualização de conteúdos existentes;
- Identificação de possíveis inconsistências;
- Organização das justificativas das decisões técnicas;
- Adequação da documentação às mudanças realizadas no projeto;
- Auxílio na manutenção da rastreabilidade entre os artefatos.

A ferramenta não foi utilizada como autoridade para determinar decisões técnicas.

No caso dos ADRs, por exemplo, o auxílio da IA esteve relacionado à organização e documentação das decisões, dos contextos e das justificativas discutidas pelos integrantes, e não à realização autônoma dessas escolhas.

### 6. Planejamento e gerenciamento do projeto

#### 6.1. Estruturação do planejamento das sprints

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Finalidade:** Apoio na organização e estruturação do planejamento das atividades.

O Claude foi utilizado como ferramenta de apoio ao planejamento do projeto, auxiliando na organização das atividades necessárias para o desenvolvimento do Bandejão UnB.

Sua utilização esteve relacionada à transformação das necessidades e prioridades discutidas pela equipe em estruturas de planejamento mais organizadas.

Entre as atividades apoiadas pela ferramenta, encontram-se:

- Organização das atividades previstas para cada sprint;
- Estruturação das etapas de desenvolvimento;
- Organização das demandas por área de atuação;
- Decomposição de atividades mais complexas;
- Identificação de possíveis dependências entre tarefas;
- Organização da sequência de execução das atividades;
- Adequação do planejamento às mudanças no escopo do projeto.

As prioridades, responsabilidades e objetivos das sprints foram estabelecidos pelos integrantes, considerando as atribuições do Product Owner, da Scrum Master e das áreas de desenvolvimento.

#### 6.2. Auxílio na estruturação de prazos

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Finalidade:** Apoio na organização dos prazos e na distribuição temporal das atividades.

A ferramenta também foi utilizada para auxiliar na estruturação dos prazos do projeto, considerando as atividades planejadas, as dependências entre as áreas e as datas de entrega estabelecidas pela disciplina.

Esse apoio incluiu:

- Organização dos prazos das atividades;
- Distribuição das demandas ao longo das sprints;
- Estruturação das etapas necessárias para as releases;
- Identificação de possíveis sobreposições de atividades;
- Apoio na reorganização do planejamento diante de alterações no projeto;
- Auxílio na priorização das atividades considerando o tempo disponível.

As sugestões apresentadas pela ferramenta não foram consideradas determinações obrigatórias.

A definição final dos prazos permaneceu sob responsabilidade da equipe, considerando sua disponibilidade, a complexidade das tarefas e as exigências acadêmicas.

Embora a IA tenha auxiliado na estruturação do planejamento, o gerenciamento efetivo do tempo continuou sendo uma responsabilidade humana e constituiu um dos principais desafios identificados nas retrospectivas das sprints.

#### 6.3. Organização e atualização do backlog

- **Ferramenta utilizada:** Claude, da Anthropic.
- **Finalidade:** Apoio na estruturação e organização das atividades do backlog.

A ferramenta foi utilizada como apoio à organização das demandas do projeto, auxiliando na representação estruturada das atividades necessárias para atender aos requisitos e às prioridades estabelecidas.

O auxílio esteve relacionado à organização das tarefas, à identificação de dependências e à adequação do planejamento às diferentes etapas do desenvolvimento.

A definição das prioridades do backlog, das funcionalidades que deveriam ser implementadas e das alterações de escopo permaneceu sob responsabilidade do Product Owner e da equipe.

### 7. Limites da utilização de Inteligência Artificial

A utilização de Inteligência Artificial nas atividades descritas nesta seção ocorreu como forma de apoio à execução do projeto, não substituindo a participação dos integrantes ou suas responsabilidades.

A equipe estabeleceu como princípio que as ferramentas de IA não deveriam realizar autonomamente decisões técnicas relacionadas ao desenvolvimento do Bandejão UnB.

Dessa forma, permaneceram sob responsabilidade humana:

- A definição da visão do produto;
- A identificação das necessidades dos usuários;
- A definição dos requisitos funcionais e não funcionais;
- A escolha das tecnologias utilizadas;
- A definição da arquitetura de software;
- A avaliação dos trade-offs técnicos;
- A definição das regras de negócio;
- A priorização das funcionalidades;
- A definição dos critérios de aceite;
- A organização das responsabilidades dos integrantes;
- A aprovação dos prazos e do planejamento;
- A validação dos fluxos de navegação;
- A seleção das propostas visuais;
- A revisão e aprovação das documentações.

As ferramentas foram utilizadas principalmente como instrumentos de formatação, organização, representação visual, questionamento, estruturação de informações e apoio ao planejamento.

As sugestões apresentadas pelas ferramentas estiveram sujeitas à análise crítica dos integrantes e não possuíam caráter decisório.

### 8. Resumo consolidado da utilização de IA

| Ferramenta | Atividade | Natureza da utilização | Responsável |
| :--- | :--- | :--- | :--- |
| Figma Make | Construção do protótipo interativo | Prototipação assistida a partir de referências humanas | Alana |
| Figma Make | Atualização do protótipo | Evolução e refinamento das interfaces | Alana |
| Figma Make | Fluxos de navegação | Representação visual e interativa | Alana |
| Figma Make | Interfaces desktop e mobile | Apoio à adaptação visual | Alana |
| Canva AI | Criação da logo | Geração e exploração de propostas visuais | Alana |
| ChatGPT | Review e retrospectiva das sprints | Consolidação, sugestões de feedback e formatação em Markdown | Alana |
| ChatGPT | Primeiras atas de reunião | Conversão de DOCX para PDF | Alana |
| Claude | Documentação de arquitetura | Estruturação e formatação | Todos os integrantes |
| Claude | Diagramas C4 | Criação e representação gráfica assistida | Todos os integrantes |
| Claude | Atualização da arquitetura | Manutenção e verificação de coerência documental | Todos os integrantes |
| Claude + `grill-with-docs` | Documento de Visão | Questionamento, revisão e redução do documento original | Equipe |
| Claude | Documento de Requisitos | Organização, atualização e formatação | Equipe |
| Claude | Critérios de aceite | Apoio à simplificação e estruturação | Equipe |
| Claude | ADRs | Organização e registro de decisões humanas | Equipe |
| Claude | Documentações complementares | Atualização, estruturação e padronização | Equipe |
| Claude | Planejamento das sprints | Apoio à organização das atividades | Equipe |
| Claude | Gerenciamento de prazos | Apoio à estruturação temporal das atividades | Equipe |
| Claude | Backlog | Apoio à organização das demandas | Equipe |

### 9. Considerações finais

A utilização de Inteligência Artificial no Bandejão UnB esteve presente em diferentes etapas do ciclo de desenvolvimento, não se restringindo à implementação do código.

Seu uso teve como principais objetivos reduzir o esforço empregado em atividades repetitivas, facilitar a representação de informações, auxiliar na estruturação das documentações, apoiar o planejamento e contribuir para a evolução visual do produto.

A equipe buscou utilizar essas ferramentas de maneira consciente, mantendo a responsabilidade humana sobre as decisões e reconhecendo a necessidade de revisar e validar os conteúdos produzidos com auxílio de IA.

A utilização das ferramentas não elimina a responsabilidade individual ou coletiva dos integrantes sobre os artefatos produzidos, as decisões tomadas e os resultados apresentados durante a disciplina de Métodos de Desenvolvimento de Software.
A utilização das ferramentas não elimina a responsabilidade individual ou coletiva dos integrantes sobre os artefatos produzidos, as decisões tomadas e os resultados apresentados durante a disciplina de Métodos de Desenvolvimento de Software.
