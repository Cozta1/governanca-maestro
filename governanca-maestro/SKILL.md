---
name: governanca-maestro
description: Metodologia de governança para projetos de software orquestrados por IA. Claude é o maestro e delega a agentes Claude/Codex/Gemini (canvas Maestri ou subagentes). Cobre o segundo cérebro em brain/ como camada de informações e armazenamento (o que fica onde, protocolos de leitura e escrita, ciclo de vida, busca em grafo), a escolha de modelo por custo, a economia de tokens, os limites de uso e a retomada agendada, a criação de skills, ADRs, commits verificados e regras não negociáveis. Use ao INICIAR um projeto (siga o repo, estrutura base e governança, monte a estrutura, aplique a governança, bootstrap) para montar a estrutura e em seguida conduzir o planejamento com o usuário; ao organizar o trabalho com agentes, ou quando o usuário perguntar como o processo funciona.
---

# governanca-maestro: método para projetos orquestrados por IA

Esta skill não trata do conteúdo de nenhum projeto. Ela define **como** um projeto é conduzido: quem decide, onde fica o conhecimento, quem executa, quanto isso custa e como o trabalho sobrevive a limites de uso e trocas de sessão.

Arquivos desta skill:
- `scripts/grafo.py`: busca em grafo no `brain/`. Python 3 puro, sem dependências.
- `scripts/uso.py`: limites de uso do Claude, do Codex e do Gemini (exatos: janela de 5 h e semana) e criação do Sentinela (`uso.py sentinela`).
- `referencias/modelos.md`: modelos prontos de cada arquivo (CLAUDE.md, notas, skills, hook). Leia só a seção que for usar.
- `referencias/planejamento.md`: roteiro da entrevista de planejamento e formato do plano (seção 12).

## 1. Princípios
1. **Sonnet constrói, Haiku explora, Opus revisa.** A sessão principal (o maestro) roda em **Sonnet**: planeja, escreve código, delega e integra. **Haiku** explora arquivos e documentação em paralelo, como subagente. **Opus** fica como **assessor** (advisor) e só entra nas decisões importantes. No Codex vale a mesma estrutura: **gpt-6.1-sol** constrói, **gpt-6-luna** explora e **gpt-6.1-sol em xhigh** revisa, **sem nunca usar o gpt-6-astra** (seção 4.2). No Antigravity (Gemini): **gemini-4-neon-high** constrói, **gemini-3.8-flash-low** explora e **gemini-3.1-pro-high** revisa (seção 4.2.1). As três famílias se revisam entre si (revisão cruzada).
2. **Fonte única de contexto: `brain/`.** É a camada de informações e armazenamento do projeto: todo agente consulta o brain antes de agir e grava nele o que descobre. Nenhum conhecimento depende da memória de uma conversa (seção 3).
3. **Custo mínimo suficiente.** Use o modelo e o esforço mais baratos que resolvem bem a tarefa. Só suba de nível quando ela exigir ou quando a tentativa barata falhar.
4. **Diversidade na revisão.** Quem implementa nunca revisa o próprio trabalho. A revisão é de preferência cruzada entre famílias (Claude ↔ GPT ↔ Gemini).
5. **Nada entra sem verificação.** Typecheck, testes ou execução real antes de dar algo como pronto. Commit só com tudo verde.
6. **Procedimento repetível vira skill.** Quando algo é feito pela segunda vez, empacote.
7. **Autonomia com limites claros.** Decisões técnicas e commits locais não precisam de pedido. Confirme antes de qualquer coisa destrutiva ou externa (push, deploy, envio, exclusão, escrita em sistemas de terceiros).
8. **O trabalho sobrevive a interrupções.** Checkpoint no `status.md` e retomada agendada quando um limite aparece.

## 2. Estrutura de um projeto
```
CLAUDE.md                  # regras do projeto + ponteiros (curto; carregado em toda sessão)
brain/                     # segundo cérebro (Obsidian-compatível)
  README.md                # índice das notas
  status.md                # onde estamos (lido no início de TODA sessão)
  diario.md                # log cronológico das sessões
  inbox.md                 # captura rápida
  perguntas-abertas.md     # dúvidas pendentes / respondidas
  glossario.md             # termos
  roadmap.md               # etapas
  orquestracao.md          # time, modelos, roles, notas do canvas, lições
  visao.md, requisitos.md, arquitetura.md, ...   # conteúdo do projeto
  decisoes/                # ADRs: README.md (índice), _modelo.md, 0001-*.md
.claude/skills/<nome>/     # skills do projeto (versionadas): SKILL.md + scripts
.githooks/pre-commit       # bloqueia segredos e artefatos (core.hooksPath)
dados-locais/              # dados brutos e extrações (no .gitignore; o brain guarda só o resumo)
```
O que fica em cada lugar (memória do usuário, brain, código, canvas, dados): veja a seção 3.1.

## 3. Segundo cérebro: camada de informações e armazenamento
O `brain/` é a **memória externa do projeto**. Ele fica entre as fontes (usuário, documentos, bancos, código) e quem trabalha (maestro, recrutas, sessões futuras).
- **Como camada de informação**, é o lugar onde todo agente consulta o que já se sabe antes de agir.
- **Como armazenamento**, é o lugar onde todo resultado durável é gravado assim que surge.

Com isso, o conhecimento fica separado de qualquer conversa, modelo ou ferramenta: troca de sessão, compactação de contexto, limite de uso ou troca de agente não apagam nada. É texto puro (Markdown), versionado no git, compatível com o Obsidian e lido por qualquer modelo.

### 3.1 Mapa de armazenamento: cada informação em uma camada
| Camada | Guarda | Vida útil | Quem lê |
|---|---|---|---|
| `CLAUDE.md` | regras não negociáveis + ponteiros para o brain | permanente; curto | toda sessão (carga automática) |
| Memória do usuário | preferências de trabalho e perfil do usuário | entre projetos | o maestro |
| **`brain/`** | **conhecimento do projeto**: domínio, decisões, estado, dúvidas, lições | permanente, versionado | todos, via busca |
| Código + git | a implementação e o histórico de mudanças | permanente | quem implementa |
| `.claude/skills/` | procedimentos executáveis (como fazer) | permanente, versionado | todos, via gatilho |
| Notas do canvas | coordenação viva (tarefas, achados de revisão) | enquanto durar a rodada | agentes conectados |
| `dados-locais/` (fora do git) | dados brutos, extrações, CSVs | descartável/regenerável | scripts |
| Scratchpad / temp | rascunhos, saídas intermediárias | a sessão | quem criou |

Regras de fronteira:
- **O brain não duplica o código nem o git.** Ele registra o *porquê*, o *estado* e o *que se sabe*. O *como está feito* é o código, e o *quando mudou* é o git. Aponte para arquivos e commits em vez de copiá-los.
- **Dados brutos nunca vão para o brain.** Ele guarda o resumo (números agregados, perfil, regras de limpeza), a origem, a data da extração e o caminho do script que a regenera.
- **Nada de segredos nem dados pessoais no brain**, porque ele é versionado e lido por todos os agentes. Use só agregados ou dados pseudonimizados.
- **O efêmero converge para o brain.** Ao fim de cada rodada, as notas do canvas, os relatórios dos agentes e as conclusões de subagentes são consolidados pelo maestro numa nota ou no diário.

### 3.2 Tipos de nota
| Tipo | Exemplos | Regra de escrita |
|---|---|---|
| Índice (hub) | `README.md`, `decisoes/README.md` | uma linha por nota; toda nota nova entra aqui |
| Estado | `status.md` | sobrescrito; curto e atual (feito / em andamento / próximos / bloqueios) |
| Registro | `diario.md`, ADRs | só acréscimo. Um ADR não se edita: é **substituído** por outro ADR, que aponta para ele |
| Fila | `inbox.md`, `perguntas-abertas.md` | os itens entram, são processados e saem (para uma nota ou para "Respondidas") |
| Referência | `glossario.md`, `orquestracao.md`, dados/fontes | consolidado; atualize a seção em vez de acrescentar uma nova |
| Domínio | visão, requisitos, arquitetura, indicadores... | uma ideia por `##`; dividir quando passar de ~150 linhas ou misturar assuntos |

### 3.3 Convenções (o que torna a busca possível)
- Frontmatter em toda nota: `resumo` (uma linha, que entra na busca e no `mapa`), `tags` (minúsculas, sem acento, de um **vocabulário controlado** listado na skill brain-search; amplie o vocabulário lá antes de usar uma tag nova) e `aliases` (sinônimos que o usuário usaria).
- Uma ideia por seção `##`, com título descritivo: a busca pesa o título e devolve a seção como unidade de leitura.
- Links `[[nota]]` ou `[[pasta/nota]]`, com pelo menos um backlink por nota. O grafo é o que permite expandir o contexto sem ler tudo.
- Fatos com **origem e data** ("medido em 2026-10-06 via `consulta.py`", "decidido pelo usuário em ..."). Datas sempre absolutas, nunca "ontem".
- Arquivos que começam com `_` são modelos e ficam fora do grafo.

### 3.4 Protocolo de leitura (camada de informação)
1. **Início de sessão:** `status.md` e mais nada.
2. **Precisa de algo:** `grafo.py busca "<2-4 termos>"` devolve as seções com intervalo `L<ini>-<fim>`. Leia **só esse intervalo** (`Read` com offset/limit).
3. **Faltou contexto:** `grafo.py vizinhos <nota>` mostra links, backlinks e tags em comum. Leia a seção vizinha mais relevante. Para uma visão geral barata: `grafo.py mapa`.
4. **Não achou:** a informação não existe. Pergunte ao usuário ou investigue, e **grave o resultado** (passo 3.5) antes de seguir.
5. **Agentes recebem ponteiros, não cópias:** "leia `brain/dados.md` L40-62". Recrutas também usam `grafo.py`. Quando a ferramenta não alcança o brain (sandbox), copie o trecho para um arquivo na pasta do role.

### 3.5 Protocolo de escrita (armazenamento)
Grave **no momento em que a informação surge**, não no fim da sessão: uma sessão pode cair a qualquer momento.

| Gatilho | Destino |
|---|---|
| Ideia ou informação ainda sem lugar | `inbox.md` |
| Decisão técnica ou de produto | novo ADR (copie `decisoes/_modelo.md`) + índice; reflita na nota de domínio afetada |
| Resposta do usuário a uma dúvida | mova o item para "Respondidas" em `perguntas-abertas.md` **e** atualize a nota afetada |
| Dúvida que depende do usuário ou do cliente | `perguntas-abertas.md`, por criticidade, com a nota afetada |
| Descoberta sobre dados, sistemas ou domínio (medição, perfil, regra) | a nota de domínio correspondente, com origem e data |
| Termo novo | `glossario.md` |
| Resultado de agente (revisão, análise, auditoria) | conclusões na nota de domínio ou em `orquestracao.md`; detalhes de achados podem ficar na nota do canvas até a rodada fechar |
| Armadilha de ferramenta ou processo | `orquestracao.md` → "Lições" (se repetir, vira skill) |
| Checkpoint antes de limite ou tarefa longa | `status.md` → `## Retomada agendada` |
| Fim de sessão ou de bloco | `status.md` (sobrescrever) + `diario.md` (acrescentar: data, bullets, links, hashes de commit) |

Depois de qualquer escrita: `grafo.py checar` até 0 problemas. Commit das notas junto com o código da rodada (ou um commit "Brain: ...").

### 3.6 Ciclo de vida da informação
```
inbox ──────────────► nota de domínio
pergunta-aberta ────► respondida ──► nota de domínio / ADR
nota do canvas ─────► (fim da rodada) ──► nota de domínio / diário
status (estado) ────► (substituído) ──► diário (histórico)
lição ──────────────► orquestracao.md ──► (2ª ocorrência) skill
documento de escopo ► destilado em visao / requisitos / arquitetura (original citado, não copiado)
```

### 3.7 Manutenção
- **Fim de sessão:** esvazie o inbox, enxugue o `status.md` (o que saiu vai para o diário) e rode `checar`.
- **Nota grande ou misturada:** divida em notas atômicas, mantendo os links, e atualize o índice.
- **Informação desatualizada:** corrija na fonte e não acrescente uma contradição. Quando o histórico importar, registre a mudança no diário ou num novo ADR.
- Não leia o brain inteiro para "se atualizar": isso anula o propósito da camada.

## 4. Orquestração
### 4.1 Configuração base da sessão Claude: Sonnet + Haiku + Opus assessor
| Papel | Modelo | O que faz |
|---|---|---|
| Dirige a sessão (maestro) | **Sonnet** | planeja, escreve código, delega, integra e conversa com o usuário |
| Explora | **Haiku** (subagentes) | lê arquivos, código e documentação em paralelo e devolve só o resumo |
| Assessora | **Opus** (advisor) | revisa planos, desbloqueia erros repetidos e confere o que pode ter ficado de fora |

Como iniciar (verificado no Claude Code 2.1.286):
```sh
# bash / Git Bash
CLAUDE_CODE_SUBAGENT_MODEL=haiku claude --model sonnet --advisor opus
# PowerShell
$env:CLAUDE_CODE_SUBAGENT_MODEL="haiku"; claude --model sonnet --advisor opus
```
Ou, de forma fixa por projeto, em `.claude/settings.json` (o bootstrap cria esse arquivo):
```json
{ "model": "sonnet", "advisorModel": "opus", "env": { "CLAUDE_CODE_SUBAGENT_MODEL": "haiku" } }
```
- `--advisor` / `advisorModel` liga a ferramenta de assessor no servidor. Dentro da sessão, `/advisor` troca ou desliga o assessor. O assessor precisa ser **pelo menos tão capaz** quanto o modelo principal; se não for, ele é ignorado.
- `CLAUDE_CODE_SUBAGENT_MODEL` define o modelo padrão dos subagentes (`CLAUDE_CODE_SUBAGENT_MODEL_FORCE` impõe esse modelo até sobre o `model` pedido pelo agente). **Não existe flag `--subagents`.**
- Use os apelidos (`haiku`, `sonnet`, `opus`): eles apontam sempre para a versão mais recente de cada família.

**Quando chamar o Opus (assessor)**: só nestes momentos. Fora deles, o Sonnet segue sozinho.
1. **Revisar o plano** antes de executar (plano do projeto, plano de uma etapa, mudança de arquitetura, ADR).
2. **Desbloquear** um erro que se repetiu depois de 2 tentativas de correção.
3. **Conferir antes de finalizar** uma etapa ou commit importante: requisitos atendidos, casos de borda, segurança e regras não negociáveis.
4. **Decisões difíceis de reverter**: esquema de dados, contratos públicos, segurança e privacidade.

**Quando usar o Haiku (exploração)**
- Antes de mudar código desconhecido: um ou mais subagentes Haiku em paralelo, cada um com uma pergunta precisa ("onde X é validado? devolva arquivo:linha e 3 linhas de resumo").
- Pesquisa em documentação de bibliotecas, varredura de padrões e inventário de arquivos.
- O Haiku **só lê e resume**: não edita e não decide. O Sonnet confere o trecho apontado antes de agir.

**Recrutas Claude no Maestri** seguem a mesma base: `--preset "Claude Code" --command "claude --model sonnet --advisor opus --add-dir <projeto>"`, com `CLAUDE_CODE_SUBAGENT_MODEL=haiku` no ambiente (ou o `.claude/settings.json` do projeto, que o recruta também lê).

### 4.2 Mesma estrutura no Codex: Sol constrói, Luna explora, Sol xhigh revisa
| Papel | Modelo | Esforço | Como |
|---|---|---|---|
| Dirige e constrói | **gpt-6.1-sol** | medium | `codex -m gpt-6.1-sol -c model_reasoning_effort="medium"` |
| Explora | **gpt-6-luna** | low | subagente papel `explorador` (só leitura) |
| Assessora / revisa | **gpt-6.1-sol** | **xhigh** | subagente papel `revisor` (só leitura) |

- **Nunca use o `gpt-6-astra`** (modelo de fronteira, o mais caro), nem como assessor. O assessor do Codex é o mesmo Sol com raciocínio `xhigh`. Evite também o esforço `max` e o `ultra` (que delega sozinho e multiplica o consumo), salvo pedido explícito.
- O Codex não tem flag de assessor. O equivalente são **papéis de subagente** (`multi_agent`, ligado por padrão): `[agents.<papel>]` com `description` e `config_file` apontando para um `.toml` que define `model`, `model_reasoning_effort` e `sandbox_mode`. O `instalar.sh` registra `explorador` e `revisor` no `~/.codex/config.toml` (camada do usuário) e copia os `.toml` para `~/.codex/agents/` (verificado no codex-cli 0.160.1).
- O agente Codex chama os papéis pela ferramenta `spawn_agent` (`agent_type: explorador | revisor`). Para isso, **diga no prompt da tarefa** quando usá-los, nos mesmos momentos da seção 4.1: "explore com `explorador` em paralelo antes de editar; antes de concluir, peça a conferência ao `revisor`".
- Recruta Codex no Maestri: `--preset "Codex" --command "codex -m gpt-6.1-sol -s workspace-write --add-dir <projeto>"` (no Windows, acrescente `-c windows.sandbox=unelevated`; ver seção 10) (o esforço `medium` vem do `config.toml`; se não vier, acrescente `-c model_reasoning_effort=medium`).
- Modelos mudam: confira os disponíveis em `~/.codex/models_cache.json` e mantenha a regra "o mais recente Sol constrói e revisa, o mais recente Luna explora, nunca Astra".

### 4.2.1 Mesma estrutura no Antigravity (Gemini)
O Gemini CLI foi descontinuado; o substituto é o **Antigravity CLI `agy`** (verificado na 1.3.1, em 2026-10-09). Confira os modelos com `agy models`.
| Papel | Modelo | Como |
|---|---|---|
| Dirige e constrói | **gemini-4-neon-high** | `agy --model gemini-4-neon-high --mode accept-edits --add-dir <projeto>` |
| Explora | **gemini-3.8-flash-low** | recruta (ou prompt) de só leitura |
| Revisa | **gemini-3.1-pro-high** | recruta revisor; não edita |

- **Gemini 4 Neon high é construtor de primeira linha** (avaliação do usuário em 2026-12-05: "muito bom"). Pode receber features inteiras, inclusive app/UI e trabalho que antes ia só para o Codex; trate-o como par do gpt-6.1-sol na divisão de trabalho, respeitando a revisão cruzada e o equilíbrio de cota.
- **Cota separada:** o `agy models` também lista claude-opus-5-5-*, claude-sonnet-5-5-* e gpt-oss-120b, num grupo "Claude and GPT models" com cota **própria**, distinta da assinatura Claude. Serve de reserva quando o Claude estiver no limite. A cota do grupo Gemini (`gemini-*`) é a que o `uso.py` mede.
- **Instalação (Windows):** o `agy.exe` fica em `~/.gemini/bin` e **não entra no PATH sozinho** (o Maestri mostra "CLI não encontrada"). Acrescente o diretório ao PATH do usuário e reinicie o Maestri: `[Environment]::SetEnvironmentVariable('Path', '<atual>;<dir>', 'User')`. O `agy install` também configura, mas mexe em aliases do perfil. Sem PATH, use o caminho completo no `--command`: `C:/Users/<user>/.gemini/bin/agy.exe`.
- **Recrutar:** `maestri recruit "<Nome>" --preset "Antigravity" --role "<papel>" --command "agy --model gemini-4-neon-high --mode accept-edits --add-dir <projeto>"`.
- **Aprovações:** `--mode accept-edits` aprova edições; comandos pedem permissão (tela "Requesting permission for:", opção 1 = Enter). Não use `--dangerously-skip-permissions`. A skill `vigia-recrutas` (seção 4.8) automatiza as aprovações seguras.
- **Primeira execução:** tema, termos e o **checkbox de compartilhamento de dados com o Google, que vem MARCADO**. Desmarque (a escolha é do usuário: avise-o) e depois confie na pasta.
- **Cota:** `agy -p /usage --output-format json` → `command.data.groups[]` com buckets `5h` e `weekly` (`remaining_fraction`, `reset_time` ISO). No Git Bash use `MSYS_NO_PATHCONV=1`; sem isso, `/usage` vira caminho e a pergunta vai para o modelo (gasta ~15 mil tokens). O `uso.py` já faz isso.
- **Sem papéis de subagente** como no Codex: peça no prompt "explore antes de editar" e "faça uma revisão crítica antes de concluir".

### 4.2.2 Agentes Hermes pelo OpenRouter (pago por uso)
Quarta família, sem assinatura: o **Hermes Agent** (Nous Research) com uma chave do **OpenRouter**, que cobra por token. Serve para **volume** (tarefas bem definidas e repetitivas) e de **reserva** quando as três assinaturas estiverem no limite. Não substitui o maestro nem a revisão.
| Preset do Maestri | Modelo | Papel | US$ por milhão (entrada / saída / cache) |
|---|---|---|---|
| Hermes DeepSeek | `deepseek/deepseek-v4.1-flash-1017` | Constrói em volume: tarefas bem definidas, testes, refatoração mecânica | ~0,10 / 0,29 / 0,003 |
| Hermes Qwen | `qwen/qwen3.8-27b` | Segunda opinião barata do DeepSeek | ~0,06 / 0,41 / 0,006 |
| Hermes MiniMax M3 | `minimax/minimax-m3` | Revisão do trabalho Hermes (família diferente; SWE-bench Verified 80,5 relatado) | ~0,30 / 1,20 / 0,06 |
| Hermes Free | `nvidia/nemotron-3-ultra-550b-a55b:free` + cadeia de reserva grátis | Testes, exploração e tarefas triviais, sem custo | grátis (50 pedidos/dia; 1.000 com US$ 10 em créditos) |

- **Comando do preset:** `hermes --provider openrouter -m <modelo>`. Recrute com `maestri recruit "<Nome>" --preset "Hermes DeepSeek" --dir <projeto>`.
- **Chave:** `hermes config set OPENROUTER_API_KEY ...` (fica no `.env` do Hermes; no Windows, `%LOCALAPPDATA%\hermes\`). Defina um **limite de gasto** na chave pelo painel do OpenRouter.
- **Qualidade (notas relatadas pelos fabricantes, site Onyx, 2026-10):** o DeepSeek V4.1 Flash empata com o Opus no DeepSWE (74,2), mas faz 31,2 no Terminal-Bench 4.0, contra 66 a 71 dos Claude. Por isso arquitetura, decisões e código difícil ficam com Sonnet/Opus; o Hermes recebe tarefas com escopo e critério de pronto fechados.
- **O maestro revisa tudo** que um Hermes entrega antes de aceitar (testes rodados pelo maestro, não só o relato do agente). No primeiro teste, o Hermes Free entregou 13 testes verdes e uma CLI que quebrava no console do Windows (`UnicodeEncodeError` ao imprimir `✓`).
- **Cache:** 97% dos tokens de um agente são leitura de cache, então o preço de cache pesa mais que o de entrada. Não use `sort`, `:floor` nem `:nitro` no roteamento: desligam o roteamento que mantém a conversa no mesmo provedor e perdem o cache. Para fixar provedores, use `provider_routing.models.<modelo>.only` com dois ou mais.
- **Cadeia de reserva (`fallback_providers` no `config.yaml` do Hermes):** vale para **todos** os presets. Enquanto ela tiver só modelos grátis, um DeepSeek que falhe cai para um modelo grátis mais fraco sem avisar. Com créditos, use uma cadeia paga (DeepSeek → MiniMax M3 → GLM 5.3).
- **Retorno:** o `maestri ask` devolve só a última tela. Em tarefa longa, peça no prompt: "ao terminar, rode `maestri ask \"<maestro>\" \"<resumo>\"`".
- **Segurança:** nunca dê terminal, arquivos ou uso do computador a um modelo *abliterated*/sem censura. Os provedores grátis podem guardar ou treinar com os dados: nada sigiloso no Hermes Free; para o pago, `data_collection: deny` no roteamento.
- **Ferramentas do Hermes:** navegador, uso do computador (`cua-driver`), busca na web, cron e subagentes já vêm prontos; o modelo precisa aceitar imagem para usar navegador e uso do computador. Desative no Hermes os MCPs que o agente não usa (as descrições de ferramentas vão em todo pedido).
- **Medição:** o `uso.py` lê pedidos grátis do dia, créditos e limite da chave (seção 6), e o painel "Uso dos Agentes" do Maestri mostra o mesmo com o provedor `maestri/usage/openrouter.json` deste repositório.

### 4.3 Ferramentas, em ordem de preferência
1. **Canvas Maestri** (skills `maestri-manager`, `maestri`, `maestri-routines`, `maestri-workspace`, `maestri-portal`). Agentes visíveis e persistentes (Claude Code, Codex e Antigravity/`agy`), notas compartilhadas, floors (git worktree), portais de navegador/dispositivo e rotinas.
2. **Subagentes internos do Claude Code** (Haiku por padrão, seção 4.1). São o caminho de **exploração**: paralelos, só leitura, devolvem resumo. O Codex tem `explorador`/`revisor` (seção 4.2); o Antigravity não tem papéis de subagente (seção 4.2.1).
3. **O próprio maestro (Sonnet).** Não delegue o que você resolve em 1 ou 2 comandos: delegar também custa (inicialização e contexto).

### 4.4 Recrutar
- Rode sempre `maestri list` antes e **reaproveite** quem já existe: o contexto dele já está pago.
- Defina um **role** por função (escopo de pastas + o que pode e o que não pode fazer) e um **codinome** curto por agente.
- **Sempre dê ao recruta o diretório do projeto** (`--add-dir <projeto>`; no Codex também `-s workspace-write`; no `agy`, `--add-dir` com `--mode accept-edits`). Sem isso, o recruta fica preso na pasta do role.
- Roles típicos: Dev Backend, Dev App/Front, Dev Testes (E2E), Revisor de Código (não edita), Designer UI/UX, Revisor de Design (não edita), Sentinela (Shell, sem modelo).

### 4.5 Que modelo para cada campo
Ajuste a tabela de `orquestracao.md` aos modelos disponíveis. "Gemini" = Antigravity (seção 4.2.1): **flash-high** constrói, **flash-low** explora, **pro-high** revisa.
| Campo | Primário | Alternativa | Esforço |
|---|---|---|---|
| Arquitetura, ADRs, integração, decisões | maestro (Sonnet) **+ assessor Opus** | Codex `revisor` (Sol xhigh) ou Gemini 3.1 Pro high como 2ª opinião | médio; alto só se crítico |
| Backend / algoritmos | gpt-6.1-sol (+ `explorador`) | Gemini 3.8 Flash high (backend isolado), Sonnet | medium; high em algoritmo |
| Front / app / UI | Sonnet (+ Haiku para explorar) | gpt-6.1-sol, Gemini 3.8 Flash high | médio |
| Análise de dados, SQL, relatórios | Sonnet | Gemini 3.8 Flash, gpt-6-luna | médio |
| Testes, refatoração mecânica | gpt-6-luna | Hermes DeepSeek, Gemini 3.8 Flash low, Haiku | low / medium |
| Revisão de código e segurança | família **diferente** da do autor (autor Claude → gpt-6.1-sol high/xhigh ou Gemini 3.1 Pro high; autor GPT ou Gemini → Sonnet + assessor Opus) | — | médio / alto |
| Documentação, notas, resumos | Haiku | Gemini 3.8 Flash low/medium, gpt-6-luna, Hermes Free | baixo |
| Exploração: arquivos, código, documentação | subagentes Haiku em paralelo | Codex `explorador` (Luna), Gemini 3.8 Flash low | baixo |
| Plano, erro repetido, conferência final | assessor Opus (só nesses momentos) | Codex `revisor` (Sol xhigh), Gemini 3.1 Pro high | — |
| Volume de tarefas bem definidas (lotes, migrações repetitivas) | Hermes DeepSeek (seção 4.2.2) | Hermes Qwen; revisão pelo Hermes MiniMax M3 ou por família de assinatura | — |
| Qualquer campo | **nunca `gpt-6-astra`** | — | — |

### 4.6 Delegar bem
- O prompt é curto e autocontido: objetivo, escopo de arquivos, restrições, critério de pronto e formato da resposta ("responda em até N linhas: arquivos alterados, testes, dúvidas").
- Cite **só** as seções do brain necessárias (caminho + linhas), nunca "leia o brain".
- Tarefas independentes vão em paralelo (`maestri ask --batch`). Tarefas que mexem nos mesmos arquivos vão em sequência ou em floors separados.
- Contratos compartilhados (tipos, schemas) são escritos **antes** pelo maestro e só então distribuídos. Assim backend e front trabalham em paralelo sem colidir.
- Achados de revisão vão para uma **nota do canvas** ("Revisao <área>") conectada ao autor, que marca cada item como `[corrigido]`, `[backlog]` ou `[não procede]`.

### 4.7 Ciclo de entrega que funciona
exploração (Haiku) → plano → **revisão do plano (Opus)** → contrato → implementação em paralelo (Sonnet/Codex/Gemini) → verificação do maestro (typecheck/testes) → revisão cruzada → correções → E2E → conferência visual (se houver UI) → **conferência final (Opus)** → commit da rodada → brain atualizado.

### 4.8 Trabalho em paralelo no mesmo repositório
- **Divida por setor e por família**: backend numa família, front em outra. A revisão cruzada (princípio 4) fica natural, porque cada setor é revisado por quem não o escreveu.
- **Contratos primeiro**: o backend publica os **contratos** (schemas + procedures com stubs) e o maestro os confere **antes** de o front começar.
- **Commits isolados**: cada agente faz `git commit --only <seus caminhos>` e nunca deixa arquivo alheio no index. O lockfile compartilhado é atualizado sem reverter as entradas do outro.
- **Banco de testes compartilhado**: serialize as suítes com `pg_advisory_lock` no setup global. Isso também cobre o pre-commit do maestro (que roda a suíte) durante a QA de um recruta.
- **Aceite do zero** (`down -v`, migrar, seed, suíte completa) pede **janela exclusiva do banco**, coordenada pelo maestro: ninguém mais roda testes enquanto ele dura.
- **Vigia de aprovações** (skill `vigia-recrutas`, em `skills-base/`): recrutas Codex (sandbox) e Antigravity pedem confirmação de comandos. O maestro copia o `vigia.sh` para o scratchpad e o roda em segundo plano. Ele lê `maestri check` e aprova **uma vez** só comandos locais seguros (leitura, `pnpm install/test/typecheck/lint/build`, `docker compose ps/logs`, `git status/diff/add/commit`). Em qualquer outro (push, exclusões, downloads, instalação global, recriar banco) ele para e avisa o maestro. Nunca escolha "não perguntar de novo".

## 5. Economia de tokens
- `status.md` no início; depois disso, **só busca no grafo + leitura por intervalo**.
- `CLAUDE.md` curto: regras e ponteiros, sem conteúdo que já está no brain.
- Saídas longas de comandos: filtre (`tail`, `grep`, `--reporter=dot`) ou mande para um arquivo e leia o trecho. Atenção: **nunca** use pipe dentro da condição de um commit (veja a seção 8).
- Prefira reaproveitar um recruta a criar outro, e recrutar a carregar tudo no contexto do maestro.
- **O contexto do Opus é o mais caro: preserve-o.** Ele só recebe o essencial (o plano, o erro com as tentativas feitas, o diff final) e só nos momentos da seção 4.1. A sessão do dia a dia roda em Sonnet.
- **Exploração em Haiku, não no contexto principal.** Ler muitos arquivos para achar uma coisa é trabalho de subagente: ele devolve `arquivo:linha` e um resumo, e o Sonnet lê só o trecho.
- Implementação mecânica, testes e documentação vão para os modelos mais baratos (Haiku, gpt-6-luna, gemini-3.8-flash em low/medium). No Codex, `xhigh` só no `revisor`; nunca `gpt-6-astra`, `max` ou `ultra` por padrão.
- Respostas dos agentes: concisas por contrato do prompt. Relatórios ao usuário: curtos, com o que foi feito, o que foi verificado e o que falta.
- Skills com divulgação progressiva: um `SKILL.md` enxuto e os detalhes em `referencias/`, lidos só quando necessários.
- Ao esperar um agente, use um laço de verificação com intervalo (ou um aviso de conclusão) em vez de checar a toda hora.

## 6. Limites de uso e continuidade
Skills: `monitor-uso` e `agendar-retomada` (arquivos completos em `skills-base/`, copiados no bootstrap). A `vigia-recrutas` (também em `skills-base/`) é opcional: copie para `.claude/skills/` quando for delegar lotes longos a recrutas Codex ou Antigravity (seção 4.8).
- **Equilíbrio entre as três assinaturas** (Claude, Codex e Gemini/Antigravity). A meta é usar as cotas de forma parecida e nunca parar à força. Antes de distribuir trabalho, rode `python .claude/skills/monitor-uso/uso.py status`:
  - `preferir: codex` → use gpt-6.1-sol/gpt-6-luna também nos campos em que o Claude é o primário (app, análise, documentação);
  - `preferir: gemini` → use gemini-3.8-flash/gemini-3.1-pro nesses mesmos campos (seção 4.2.1);
  - `preferir: claude` → o inverso: traga o trabalho de volta para o Claude;
  - `preferir: equilibrado` → siga a tabela da seção 4.5.
- **Poupe a cota do maestro.** Implementação vai de preferência para a família com mais folga (Codex ou Gemini); o maestro fica com orquestração, decisões e integração.
- **Reserva:** o grupo "Claude and GPT models" do Antigravity tem cota própria, separada da assinatura Claude. Com o Claude no limite, ele ainda atende (o `uso.py` não o mede).
- **Reserva paga (OpenRouter/Hermes, seção 4.2.2):** não entra no equilíbrio, porque é pago por token. Com as três assinaturas acima de 75%, o `status` mostra `reserva: openrouter`: tarefas bem definidas podem ir para o Hermes DeepSeek. O `uso.py` lê os pedidos grátis do dia, o saldo de créditos e o limite de gasto da chave, e o Sentinela avisa em 75% de qualquer um deles.
- **Sentinela, desde o bootstrap.** Um terminal Shell, sem custo de modelo, roda `uso.py vigiar --intervalo 120 --limite 75` e avisa o maestro (nome em `sentinela-alvo.txt`) em 75% de uso numa janela ou no semanal de **qualquer das três famílias**, ou com desequilíbrio de 35 pontos ou mais. O painel mostra barras coloridas por família, os horários de reinício e os últimos alertas. Cada alerta sai uma vez e é rearmado quando normaliza. É criado com `python <projeto>/.claude/skills/monitor-uso/uso.py sentinela` na Fase 1 (seção 11), não depois do plano.
- **Ao receber um alerta:** rode `status`. Família perto do limite → nada longo nela, o próximo trabalho vai para outra; se a tarefa não puder mudar, `agendar-retomada`. Desequilíbrio → priorize a família com folga nas próximas delegações.
- **Maestro acima de 85%:** checkpoint no `status.md`, o restante vai para o Codex ou o Gemini com instruções completas, retomada agendada.
- **Limite atingido (reativo):**
  1. Realoque a tarefa para outro modelo disponível.
  2. Se não der, grave o checkpoint em `## Retomada agendada` no `status.md` (tarefa, feito, próximo passo exato, agentes e resets, rotina).
  3. Agende uma rotina `--once` para o **maior** reset entre os agentes necessários + 5 min, com um comando que **verifica antes de agir**.
- **Tarefa longa (preventivo):** o maestro não enxerga a própria cota. Antes de começar, crie a rotina `Rede: <tarefa>` (agora + 5 h 10 min) com checkpoint. Ao terminar, **desative** a rotina e limpe a seção.
- Rotinas são desativadas, nunca apagadas sem pedido do usuário. Antes de criar, rode `maestri routine list` para não duplicar.
- **"Pare tudo":** deixe terminar o que está em execução, verifique, faça o commit, desative as rotinas, atualize status e diário e não comece nada novo.

## 7. Criação de skills
**Quando:** um procedimento se repete, tem armadilhas ou precisa de trava (por exemplo, acesso a dados sensíveis).

**Anatomia:** `.claude/skills/<nome-kebab>/SKILL.md` + scripts opcionais + `referencias/` opcional.
- Frontmatter: `name` e `description`. A description diz **o que** a skill faz e **quando usar**, com os gatilhos literais (mensagens de erro, palavras do usuário, momentos do fluxo como "ANTES de…" e "depois de…"). É ela que faz a skill disparar.
- Corpo: um fluxo numerado e imperativo, os comandos exatos, as tabelas de decisão e "o que fazer quando der errado". Nada de teoria.
- Scripts: determinísticos, sem dependências quando possível, rodados a partir da raiz do projeto, com saída curta e legível (o modelo vai ler essa saída).
- **Padrão "porta única"** para recursos perigosos (banco de produção, API paga, credenciais): a skill é o **único** caminho permitido, com travas em camadas (usuário só leitura + validação da consulta + transação read-only), sem nunca mostrar segredos nem dados pessoais. Teste a trava com tentativas reais de escrita.
- Revise a skill com outro modelo antes de confiar nela.
- Registre a skill na tabela "Skills do projeto" em `orquestracao.md` (nome, para quê, status) e, se for genérica, promova para `~/.claude/skills/`.
- Skills externas (oficiais de frameworks): instale em `.claude/skills/`, mantenha a LICENSE e registre a origem.

## 8. Qualidade, segurança e git
- Commit só assim: `typecheck && test && git commit`. **Sem pipe no meio da condição**: um `| grep` engole a falha.
- Testes lentos ou instáveis em paralelo: registre no status e rode em série para validar. Não ignore.
- Hook versionado (`.githooks/pre-commit` + `git config core.hooksPath .githooks`) que bloqueia `.env`, chaves, dados locais e artefatos de teste.
- Uma rodada = um commit com mensagem descritiva do que mudou e do que ainda falta ("ainda sem revisão/E2E").
- As **regras não negociáveis** do projeto (segurança, privacidade, somente leitura, UX essencial) ficam no `CLAUDE.md` e são repetidas nos prompts de quem toca a área.
- LGPD e privacidade desde o início: cada perfil vê só o necessário; logs e relatórios só com agregados.

## 9. Comunicação com o usuário
- Idioma e tom do usuário. Relatórios curtos: feito, verificado, pendente e riscos.
- Pergunte só o que for decisão dele. O resto decida, registre (ADR ou diário) e siga.
- Dúvidas que bloqueiam vão para `perguntas-abertas.md` e são agrupadas numa única pergunta ao usuário.
- No modo autopiloto: escolha a próxima frente pelo roadmap, avise em uma linha e siga com rede de segurança ativa.

## 10. Lições operacionais (Maestri, Codex, Claude Code, Antigravity)
- Antes de adotar dicas da internet sobre flags ou modelos, confira na versão instalada (`claude --help`, um teste com `-p`). Um exemplo: um post recomendava `claude --advisor opus --subagents haiku` com "Haiku 5.5". O `--advisor` existe; o `--subagents` não existe (use `CLAUDE_CODE_SUBAGENT_MODEL`), e o Haiku mais recente é o 4.5 (use o apelido `haiku`).
- **Codex: o `.codex/config.toml` do projeto só é lido em projetos marcados como confiáveis.** Num teste, os papéis de subagente declarados nele foram ignorados (e o `spawn_agent` caiu no papel padrão). Por isso os papéis ficam na camada do usuário (`~/.codex/config.toml`, via `instalar.sh`). Para conferir qual modelo um subagente usou, veja a tabela `threads` (`agent_role`, `model`, `reasoning_effort`) em `~/.codex/state_5.sqlite`.
- Prompts longos no Codex podem ficar parados na caixa de entrada. Depois do `ask`, confira com `maestri check`: com o recruta **ocioso**, envie Enter (`maestri ask "<Nome>" --raw "\n"`); com o recruta **ocupado**, envie `--raw "\t"` (enfileira a mensagem).
- O sandbox do Codex não tem o CLI `maestri`. Para passar uma nota a ele, copie o conteúdo para um arquivo na pasta do role.
- Aprovações de comandos do Codex fora do sandbox: aprove **uma vez** (`--raw "y"`), só depois de conferir o comando. Nunca escolha "não perguntar de novo". Para lotes longos, use a skill `vigia-recrutas` (seção 4.8).
- Terminais Windows/PowerShell: evite aspas aninhadas no `--command` e use `.cmd` em vez de `.ps1` para CLIs npm.
- As cotas são compartilhadas entre o maestro e os recrutas da mesma família.
- **Uso do Claude é exato**: `uso.py` lê a API de uso da Anthropic (a mesma do `/usage`) com o login local, com cache de 15 min se a API limitar; a estimativa por blocos de mensagens errava muito (mostrou 1% com 21% reais) e não via o semanal. O equilíbrio usa o maior entre janela e semana de cada família. Codex bloqueado aparecia como 0% (eventos sem `resets_at` agora são ignorados). O Gemini vem de `agy -p /usage` (seção 4.2.1).
- **Codex no Windows**: com `[windows] sandbox = "elevated"`, a versão 0.162 falha em todo comando (`helper_unknown_error: setup refresh had errors`) e pede aprovação para tudo; não depende do modelo. Recrute com `-c windows.sandbox=unelevated` (já está na seção 4.2). O Codex também se autoatualiza ao abrir e sai: reinicie com `maestri recruit --replace`.
- **Codex no limite**: ele oferece trocar para gpt-6-luna. Mantenha o modelo (opção 2) e agende a retomada (`agendar-retomada`).
- **Recruta Claude Code novo** pede "confiar na pasta" do papel: seta para baixo + Enter (`maestri ask "<Nome>" --raw $'\x1b[B'` e depois `--raw $'\r'`).
- **Turborepo** gera `AGENTS.md` sozinho quando detecta um agente: ponha `"agentGuidance": false` no `turbo.json`.
- **Rotina `--once` com horário vencido** some ao ser reativada: crie outra.
- **Recruta reaberto perde o contexto**: rebriefe com o estado do working tree e as decisões (ADRs) antes de continuar.
- **Pre-commit que roda a suíte** (o do maestro): commits do maestro durante a QA de um recruta colidem no banco de testes compartilhado. O `pg_advisory_lock` no setup global (seção 4.8) resolve.
- Processos em segundo plano do maestro (servidores) param no tempo limite; para servidores de dev, use o máximo.
- Revisão visual: confira o DOM e a tela realmente servidos, não só o código (caches de bundler enganam).

## 11. Fase 1: estrutura base (bootstrap)
Gatilho típico: "siga o repo para definir a estrutura base e governança do projeto". Monte a estrutura **sem perguntar nada**: ela não depende do conteúdo. Deixe as notas de domínio como esqueletos que o planejamento (seção 12) vai preencher. Execute na raiz, adaptando `referencias/modelos.md`:
1. `git init -b main` (se preciso), `.gitignore` (inclua `.env`, `dados-locais/`, artefatos de teste), `.env.example`, `.githooks/pre-commit` + `git config core.hooksPath .githooks`.
2. Crie o `brain/` (camada de informações, seção 3):
   - notas-base: README, status, diario, inbox, perguntas-abertas, glossario, roadmap, orquestracao, decisoes/README + _modelo;
   - esqueletos `visao.md`, `requisitos.md`, `arquitetura.md`, com frontmatter e seções `##` marcadas "a definir no planejamento".
   - Se já houver arquivos na pasta (documento de escopo, código), leia-os e destile o que der.
3. Copie as skills-base para `.claude/skills/`:
   - `brain-search/` (SKILL.md do modelo + `scripts/grafo.py` desta skill);
   - `monitor-uso/` (`skills-base/monitor-uso/SKILL.md` + `scripts/uso.py`, sem resumir);
   - `agendar-retomada/` (`skills-base/agendar-retomada/SKILL.md`, sem resumir);
   - use um vocabulário de tags provisório, que será ajustado no planejamento.
4. Escreva o `CLAUDE.md` do modelo (a seção de regras não negociáveis fica "a definir no planejamento") e o `.claude/settings.json` com a base de modelos da seção 4.1 (Sonnet + subagentes Haiku + assessor Opus). Avise o usuário que a base vale a partir da próxima sessão, ou já, se ele reiniciar com `claude --model sonnet --advisor opus`.
5. Salve na memória do usuário as preferências de autonomia e idioma, se ainda não existirem.
6. **Sentinela** (vigia de gasto das três famílias; vale já durante o planejamento):
   - rode `python <projeto>/.claude/skills/monitor-uso/uso.py sentinela`: o comando descobre o seu terminal (linha após "You:" de `maestri list`), grava `sentinela-alvo.txt` ao lado do script e recruta o Sentinela (preset "Shell", sem modelo), ou o recria com `--replace` se já existir;
   - coloque `.claude/skills/monitor-uso/sentinela-alvo.txt` no `.gitignore`;
   - confira com `maestri check "Sentinela"` que ele imprimiu o status e o alvo certo;
   - registre-o em `orquestracao.md` (Roles: "(Shell) | vigia de uso, sem modelo | Sentinela");
   - sem Maestri ou sem Modo Maestro: avise o usuário e, até lá, rode `uso.py status` antes de cada delegação.
7. Verifique:
   - `grafo.py checar` sem problemas;
   - `grafo.py busca` e `uso.py status` funcionando;
   - o hook bloqueando um `.env` falso (apague-o depois).
8. Commit "Bootstrap: governança, brain e skills-base". O `status.md` registra "Fase atual: planejamento".
9. Avise em 2 ou 3 linhas o que foi criado e **entre direto na seção 12**, sem esperar outro pedido.

## 12. Fase 2: planejamento (o primeiro passo de todo projeto)
Nada é implementado e nenhum agente com modelo é recrutado antes de o usuário aprovar o plano (o Sentinela, que não usa modelo, já está de pé desde a Fase 1). Siga `referencias/planejamento.md`:
- Faça a entrevista em blocos curtos (3 a 5 perguntas por vez, com opções quando houver escolhas típicas). Comece pelo problema e pelo objetivo, e não pela tecnologia.
- **Grave cada resposta no brain na hora** (seção 3.5), na nota de domínio correspondente.
- Proponha o que for decisão técnica (stack, arquitetura, hospedagem) com uma recomendação e, quando o usuário aceitar, registre como ADR.
- **Antes de apresentar o plano consolidado, peça a revisão do assessor Opus** (lacunas, riscos, contradições) e incorpore o que proceder.
- Feche com o **plano consolidado** (visão, escopo da 1ª entrega, fora de escopo, requisitos, riscos, roadmap em etapas, primeira tarefa) e peça aprovação explícita.
- Depois de aprovado:
  - preencha as regras não negociáveis no `CLAUDE.md` e o vocabulário de tags;
  - monte a tabela de modelos em `orquestracao.md`;
  - faça o commit "Plano aprovado";
  - se houver Maestri, rode `maestri list`, crie só os roles da primeira tarefa e a nota "Quadro do Projeto" (conecte-a também ao Sentinela) e confira que o Sentinela segue vivo (`maestri check "Sentinela"`);
  - rode `uso.py status` para decidir a família de cada tarefa da Etapa 1 e crie a rede de segurança (`agendar-retomada`, seção 6) se a etapa for longa;
  - comece a Etapa 1.
