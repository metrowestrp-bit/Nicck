# Admin / Staff

## Painel principal (não é comando de texto, é uma tela — ver detalhes em [Painéis e Menus](09-paineis-e-menus.md))

| Comando | O que faz | Permissão |
|---|---|---|
| `/painel` | Abre o painel de staff completo: teleportes, entradas, itens, permissões/cargos, advertências, scan, garagens, contador de quem está em serviço | Admin |
| `/blipsfac` | Painel pra ligar/desligar blips de facção no mapa | Admin |
| `/puniradm [id] [motivo]` | Prende um jogador como punição administrativa | Admin |
| `/removerp [id]` | Remove a punição/prisão administrativa de um jogador | Admin |

## Contas e whitelist

| Comando | O que faz | Permissão |
|---|---|---|
| `/wl [id]` | Libera a whitelist do passaporte informado | Admin |
| `/unwl [id]` | Remove a whitelist do passaporte informado | Admin |
| `/dhex [id]` | Deleta o registro de hex (identificador de segurança) de um jogador | Admin |
| `/sethex [id]` | Troca a hex registrada de um jogador (pede o novo valor) | Admin |
| `/tdiscord [id]` | Troca o Discord vinculado a um jogador (pede o novo valor) | Admin |
| `/gerarhwid` | Registra os próprios identificadores de hardware (uso interno anti-cheat/ban) | Público (autoatendimento) |
| `/trocarid [id_antigo] [id_novo]` | Troca o número de passaporte de um jogador pra outro, com confirmação — migra grupos, banco e personagem junto | Admin |
| `/id [id]` | Mostra informações completas de um passaporte: grupos/cargos, saldo do banco, telefone | Admin-1 |
| `/vergroups [id]` | Lista todos os cargos/grupos que um jogador tem | Admin |
| `/limparperms [id]` | Remove todos os cargos de um jogador e deixa só Admin nível 1 | Admin |
| `/group [id] [cargo] [nivel]` | Adiciona um cargo/grupo a um jogador (é assim que staff promove alguém pra "Policia", "DistritoNN", etc) | Admin-1 |
| `/ungroup [id] [cargo]` | Remove um cargo/grupo de um jogador | Admin-1 |
| `/groupc`, `/ungroupc` | Mesma coisa que `/group`/`/ungroup`, mas rodado direto pelo console do servidor | Console |

## Moderação

| Comando | O que faz | Permissão |
|---|---|---|
| `/ban [id]` | Bane um jogador (registra a steam banida) | Admin |
| `/unban [id]` | Remove o ban de um jogador | Admin |
| `/unbanc [id]` | Remove ban via console do servidor | Console |
| `/kick [id]` | Expulsa um jogador da cidade | Admin-2 |
| `/kickall` | Expulsa todos os jogadores online | Admin-2 |
| `/kickallc` | Expulsa todos, rodado pelo console | Console |
| `/resetp [id]` | Reseta a aparência de um jogador (não perde item nem veículo) | Admin-1 |
| `/limparinv [id]` | Limpa o inventário/mochila de um jogador | Admin-1 |
| `/mochilareset [id]` | Reseta o tamanho da mochila de um jogador | Admin-1 |
| `/setmochila [id] [quantidade]` | Aumenta o tamanho da mochila de um jogador | Admin-1 |

## Ferramentas de suporte/moderação em jogo

| Comando | O que faz | Permissão |
|---|---|---|
| `/god [id opcional]` | Ativa invencibilidade em si mesmo ou em outro jogador | Admin-4 |
| `/godc [id]` | Mesma coisa, via console | Console |
| `/good [id opcional]` | Regenera fome/sede/colete (versão "leve" do god) | Admin-1 |
| `/nc` | Ativa noclip (voar/atravessar tudo) | Admin-4 |
| `/tpto [id]` | Teleporta você até um jogador | Admin-4 |
| `/tptome [id]` | Puxa um jogador até você | Admin-4 |
| `/tpway` | Teleporta você até o waypoint marcado no mapa | Admin-4 |
| `/tpcds [coordenadas]` | Teleporta pra uma coordenada digitada | Admin-2 |
| `/cds` | Pega a coordenada atual (ferramenta de mapeamento/spawn) | Sem restrição de permissão |
| `/limparea` | Limpa objetos/marcas/entulho da área ao redor | Admin-4, Policia |
| `/guardinha` | Avisa a cidade e, após 1 minuto, remove veículos abandonados sem condutor | Admin |
| `/mundo [numero]` | Muda a dimensão (isolamento) do próprio personagem | Admin-1 |
| `/derrubar [id] [quantidade]` | Força um jogador a repetir uma animação (`/emote2`) | Admin-1 |

## Economia e itens (staff)

| Comando | O que faz | Permissão |
|---|---|---|
| `/money [quantidade]` ou `/money [id] [quantidade]` | Adiciona dinheiro (a si mesmo ou a um jogador) | Admin-1 (console também aceita) |
| `/rdinheiro [id] [quantidade]` | Remove dinheiro do banco de um jogador | Admin-1 |
| `/gem [id] [quantidade]` | Adiciona gemas a um jogador | Admin-1 |
| `/remgem [id] [quantidade]` | Remove gemas de um jogador | Admin-1 |
| `/gemc`, `/remgemc` | Mesma coisa, via console | Console |
| `/item [spawn] [quantidade]` | Cria um item no próprio inventário | Admin-1 |

## Veículos (staff)

| Comando | O que faz | Permissão |
|---|---|---|
| `/fix` | Repara o veículo atual | Admin-3 |
| `/tuning` | Tuna automaticamente o veículo atual | Admin-1 |
| `/carcolor` | Troca a cor do veículo que está dirigindo | Admin-1 |
| `/addnitro` | Adiciona nitro ao veículo atual | Admin-1 |
| `/addfuel` | Reabastece o veículo atual | Admin-1 |
| `/blindado` | Deixa o veículo atual blindado | Admin-1 |
| `/energetico` | Ativa energético infinito no próprio personagem | Admin-1 |

## Comunicação

| Comando | O que faz | Permissão |
|---|---|---|
| `/anuncio [tipo] [mensagem]` | Envia um anúncio global pro servidor inteiro | Admin-1 |
| `/status` | Mostra quantos jogadores estão em serviço em cada emprego (Café, Polícia, Paramédico, etc) | Público |
| `/verstatus [cargo]` | Lista, com nome, quem está em serviço num cargo específico | Admin |
| `/players` | Mostra o total de jogadores online (mesma lógica usada no status do Discord) | Público |
| `/playersc` | Mostra o total de jogadores online | Console |
| `/pl [numero]` | Ajusta um contador de jogadores "extra" (fake), somado no `/players` e no status do Discord | Console |
| `/setupdiscord` | Reenvia a mensagem de status (contagem de jogadores) pro canal do Discord | Console |
| `/msgdc` | Envia o anúncio de "cidade abriu" pro webhook do Discord, marcando @everyone | Console |

## Mundo / Clima

| Comando | O que faz | Permissão |
|---|---|---|
| `/clima` | Abre o painel de clima e horário (`cd_easytime`) | Qualquer jogador pode abrir — mas só quem tem `Admin-1`/`Admin-2` (ou superior) consegue mudar o clima/hora **pra todo mundo**; sem essa permissão, a mudança só afeta a própria tela do jogador (sincronismo pessoal) |
| `/mundo [numero]` | Muda a dimensão (isolamento) do próprio personagem | Admin-1 |

## Placas e veículos (consulta)

| Comando | O que faz | Permissão |
|---|---|---|
| `/placa [placa]` | Consulta o dono (nome, passaporte, telefone) de uma placa de veículo | Police, Policia-14 ou DAC-14 (ver capítulo [Polícia/DAC](02-policia-dac.md)) |

## Roupas — autoatendimento do jogador

Comandos que qualquer jogador pode usar **se tiver o item "roupas" no inventário** (ou o grupo "Roupas") — trocam uma peça de roupa específica sem precisar ir numa loja:

| Comando | O que faz |
|---|---|
| `/mascara [item] [textura]` | Troca a máscara |
| `/acessorios [item] [textura]` | Troca o acessório de pescoço |
| `/sapatos [item] [textura]` | Troca o sapato |
| `/maos [item] [textura]` | Troca as luvas/mãos |
| `/chapeu [item] [textura]` | Troca o chapéu |
| `/mochila [item] [textura]` | Troca a mochila |
| `/oculos [item] [textura]` | Troca os óculos |
| `/calca [item] [textura]` | Troca a calça |
| `/jaqueta [item] [textura]` | Troca a jaqueta |
| `/blusa [item] [textura]` | Troca a blusa |
| `/colete [item] [textura]` | Troca o colete |

| Comando | O que faz | Permissão |
|---|---|---|
| `/copiarroupa [id]` | Mostra (e loga no Discord) a roupa completa que um jogador está usando, item por item | Admin |
| `/verroupas`, `/croupas` | Mostra a própria roupa atual (item/textura de cada peça) — ferramenta de conferência/dev | Sem restrição |
| `/criarpreset` | Gera o bloco de configuração Lua (`{ item = X, texture = Y }`) da roupa atual, pra copiar direto num arquivo de config | Sem restrição visível — uso interno de dev |

## Variantes e comandos em massa

| Comando | O que faz | Permissão |
|---|---|---|
| `/mundo2 [id] [numero]` | Muda a dimensão de **outro** jogador (variante do `/mundo`, que só muda a sua própria) | Admin |
| `/emote2 [animacao] [id]` | Força um jogador específico a repetir uma animação (usado pelo `/derrubar`) | Admin |
| `/god2` | Aplica "god leve" (armadura + fome/sede cheias + zera stress) em todos os jogadores num raio de 20m de uma vez | Admin |
| `/status2` | Mostra o status de **todos** os cargos/grupos do servidor de uma vez (versão completa do `/status`) | Admin-1 |
| `/cds2`, `/cds3` | Variantes do `/cds` — pegam a coordenada atual só que formatada de outro jeito, pra colar direto em configs diferentes | Sem restrição visível |
| `/toggle [emprego]` | Qualquer jogador pode digitar pra tentar entrar de serviço num emprego que ele tenha, sem precisar estar na zona física | Precisa ter o cargo correspondente |
| `/record [start\|save\|discard\|open]` | Controla a gravação de clipe (Rockstar Editor) | Público |

## Ferramentas internas / desenvolvimento

Comandos técnicos, não pensados pra staff usar no dia a dia — listados aqui só pra registro completo:

| Comando | O que faz | Permissão |
|---|---|---|
| `/verifysafezone` | Ferramenta de depuração de zonas seguras (safezone) | Interno |
| `/debug2` | Ativa/desativa um modo visual de debug (linhas/zonas na tela) | Admin |
| `/rosto` | Aciona uma animação/expressão facial de teste | Interno |
| `/criarint [numero]` | Spawna um objeto de interior (casa/apartamento) pra pré-visualização, fixando clima/hora | Interno (staff de construção) |
| `/delint` | Remove o objeto de interior criado pelo `/criarint` | Interno |
| `/addac [id]` / `/remac [id]` | Libera/revoga exceções no anticheat (FiveGuard) pra um jogador específico | Console |
| `/sistema [steam\|discord\|...]` | Ferramenta de migração de conta: troca a Steam/Discord vinculada a um passaporte | Admin (ver `Config.Comandos["/sistema"]`) |
