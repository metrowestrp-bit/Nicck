# Comandos da Metro West

---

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

---

# Polícia / DAC

> Lembrete: **RPS, BOPE e CORE foram unificados num cargo só, chamado "Policia"** (14 patentes). Todo comando/permissão que antes checava "RPS", "BOPE" ou "CORE" separadamente hoje checa só "Policia". **DAC continua sendo um cargo separado**, não foi mexido — tem a mesma hierarquia de 14 patentes, mas é seu próprio grupo.

## Hierarquia — Policia

| Nível | Patente | Permissão |
|---|---|---|
| 1 | Coronel | `Policia-1` |
| 2 | Tenente Coronel | `Policia-2` |
| 3 | Major | `Policia-3` |
| 4 | Capitão | `Policia-4` |
| 5 | 1º Tenente | `Policia-5` |
| 6 | 2º Tenente | `Policia-6` |
| 7 | Aspirante | `Policia-7` |
| 8 | Subtenente | `Policia-8` |
| 9 | 1º Sargento | `Policia-9` |
| 10 | 2º Sargento | `Policia-10` |
| 11 | 3º Sargento | `Policia-11` |
| 12 | Cabo | `Policia-12` |
| 13 | Soldado | `Policia-13` |
| 14 | Recruta | `Policia-14` |

## Hierarquia — DAC

Mesma estrutura de 14 patentes (Coronel → Recruta), só que sob o cargo `DAC` (`DAC-1` até `DAC-14`). Cargo separado da Polícia, não foi mexido nessa atualização.

## Comandos de chat / atalhos

| Comando | O que faz | Permissão |
|---|---|---|
| `/Police` | Abre o painel **MDT** (multas, prisões, procurados, gerenciamento de cargo) | Abrir: qualquer patente de Policia (`Policia-14`). Funções de gerenciamento (contratar/promover/demitir): Major ou acima (`Policia-3`) |
| `F2` (tecla) | Abre o menu de ações policiais (algemar, revistar, etc) | `Police`, `Policia-14` ou `DAC-14` |
| `/perimetros` | Ativa a ferramenta de criar perímetro de bloqueio de rua | `Policia-14` |
| `/placa [placa]` | Consulta o dono (nome, passaporte, telefone) de uma placa de veículo | `Police`, `Policia-14` ou `DAC-14` |

## Sem comando — por interação/proximidade

| Ação | O que faz | Permissão |
|---|---|---|
| Aproximar-se de uma das 3 estações policiais e apertar E ("Entrar de Serviço") | Coloca o jogador em serviço como Policia | Qualquer patente de Policia |
| Rádio policial (proximidade) | Comunicação por canal de rádio | `Police`, `Policia-14` ou `DAC-14` |
| ATM / Registradora | Uso normal de caixa eletrônico dentro da delegacia | `Policia-14` ou `DAC-14` |
| Garagem da Polícia (3 unidades) | Retirar/guardar viaturas | `Policia-14` |
| Arsenal / Farmácia da Polícia | Pegar equipamento/munição/remédio de cargo | `Policia-14` (níveis específicos por armário) |
| Arsenal — M4 (novo) | Fuzil M4 (`WEAPON_CARBINERIFLE`) adicionado ao arsenal | `Policia-14` |
| Arsenal — PARAFAL (novo) | Fuzil PARAFAL adicionado ao arsenal, **restrito** — só quem já tem a patente permite a compra | Só **Coronel** (`Policia-1`) |
| Baú da Polícia (Baú comum + Baú "AP") | Guardar itens do cargo | `Policia-14` (comum) / patentes mais altas pro Baú AP |

## Comandos genéricos que também se aplicam à Polícia (ver capítulo Admin)

`/car`, `/dv` (spawn/despawn de viatura), `/status`, `/verstatus`, `/group`/`/ungroup` (é assim que staff promove alguém a Policia ou DAC).

---

# Facções Ilegais (Distrito 01-24)

> Todas as facções ilegais (favela/gueto/mansão ilegal) foram renomeadas em sequência: **Distrito01** até **Distrito24**. Cada Distrito é seu próprio cargo/permissão (ex: `Distrito03-8` = nível 8 no Distrito03). Quem já era membro continua sendo — só mudou o nome/etiqueta do cargo.

## Hierarquia (igual pra todos os 24 Distritos)

| Nível | Patente |
|---|---|
| 1 | Líder |
| 2 | Sub-Líder |
| 3 | Gerente Geral |
| 4 | Gerente de Ação |
| 5 | Sub-Gerente |
| 6 | Fuzileiro |
| 7 | Membro |
| 8 | Novato |

## Lista completa, em ordem

| Distrito | Nome antigo | Atividade | Permissão do cargo |
|---|---|---|---|
| **Distrito01** | Morrão | Munição/armas | `Distrito01-1` até `Distrito01-8` |
| **Distrito02** | Helipa | Armas | `Distrito02-1` até `Distrito02-8` |
| **Distrito03** | Auditório | Maconha | `Distrito03-1` até `Distrito03-8` |
| **Distrito04** | Caixa D'água | LSD | `Distrito04-1` até `Distrito04-8` |
| **Distrito05** | Túnel | Armas | `Distrito05-1` até `Distrito05-8` |
| **Distrito06** | Cemitério | Munição | `Distrito06-1` até `Distrito06-8` |
| **Distrito07** | Igreja | Munição | `Distrito07-1` até `Distrito07-8` |
| **Distrito08** | Rotatória | Metanfetamina | `Distrito08-1` até `Distrito08-8` |
| **Distrito09** | Ponte | Lean | `Distrito09-1` até `Distrito09-8` |
| **Distrito10** | Beira-mar | Desmanche de carro | `Distrito10-1` até `Distrito10-8` |
| **Distrito11** | Fazenda | Desmanche de carro | `Distrito11-1` até `Distrito11-8` |
| **Distrito12** | Dino | Armas | `Distrito12-1` até `Distrito12-8` |
| **Distrito13** | Petróleo | Armas | `Distrito13-1` até `Distrito13-8` |
| **Distrito14** | Mansão Dourada | Lavagem de dinheiro | `Distrito14-1` até `Distrito14-8` |
| **Distrito15** | Gueto 01 | Cocaína | `Distrito15-1` até `Distrito15-8` |
| **Distrito16** | Gueto 02 | Cocaína | `Distrito16-1` até `Distrito16-8` |
| **Distrito17** | Gueto 03 | Cocaína | `Distrito17-1` até `Distrito17-8` |
| **Distrito18** | Malibu | Lavagem de dinheiro | `Distrito18-1` até `Distrito18-8` |
| **Distrito19** | Colinas | Lavagem de dinheiro | `Distrito19-1` até `Distrito19-8` |
| **Distrito20** | Vinhedo | Munição | `Distrito20-1` até `Distrito20-8` |
| **Distrito21** | Vanilla | Lavagem de dinheiro (fachada de bar) | `Distrito21-1` até `Distrito21-8` |
| **Distrito22** | Bahamas | Lavagem de dinheiro (fachada de bar) | `Distrito22-1` até `Distrito22-8` |
| **Distrito23** | Indústria | Fabricação ilegal geral | `Distrito23-1` até `Distrito23-8` |
| **Distrito24** | Mansão Ilha | Munição | `Distrito24-1` até `Distrito24-8` |

*(Mansão01 não faz parte dessa lista — é propriedade legal, não facção ilegal.)*

## Comandos / ações de cada facção

A maioria das ações da facção **não é um comando de chat** — é feita por proximidade de uma zona (E) ou pelo NUI do próprio sistema, e funciona igual pra qualquer Distrito (o sistema olha automaticamente o cargo do jogador, não é "hardcoded" pra um Distrito específico).

| Ação | O que faz | Permissão |
|---|---|---|
| Painel de gerenciamento (`tablet`, wnGroupsv2) | Contratar, promover, demitir, banco da facção, chat interno | Genérico — carrega automaticamente as facções do próprio jogador |
| Zona de rota de produção (`Config.Rotas`) | Produzir a matéria-prima do Distrito (droga/arma/munição crua) | `DistritoNN-8` — cada zona é fixa a um Distrito, mas a lógica é genérica |
| Mesa de fabricação (`Config.Mesas`) | Fabricar o produto final (droga pronta, arma montada, munição) | Fabricar: `DistritoNN-4` · Estocar: `DistritoNN-8` |
| Ponto de venda (`Config.Rotas` de venda) | Vender a droga pronta pra NPC em troca de dinheiro | **Público — sem checagem de cargo**, só cooldown/proximidade |
| Baú da facção | Guardar itens/produção do Distrito | `DistritoNN-8` (baú comum) |
| Baú Líder da facção | Guardar itens restritos à liderança | `DistritoNN-4` ou superior |
| Garagem "Publica" da facção | Retirar/guardar veículos do Distrito | `DistritoNN-8` |
| Interfone/portão do esconderijo | Abre porta/portão do território do Distrito | `DistritoNN` (qualquer nível) |
| "Ações" (assaltos a Ammunation, Banco Central, Joalheria, Fleeca, etc) | Rouba/extorque estabelecimentos NPC por dinheiro | Lista de Distritos autorizados por local (a maioria dos Distrito01-24 tem acesso a pelo menos um tipo de ação) |

## Comandos genéricos que staff usa pra gerenciar facção (ver capítulo Admin)

`/group [id] DistritoNN [nivel]` — promove alguém pra dentro de um Distrito · `/ungroup [id] DistritoNN` — remove alguém do Distrito · `/rbl` / `/rblg` (dentro do wnGroupsv2) — limpam flag de blacklist de um jogador ou de todos · `/blipsfac` (Admin) — liga/desliga no mapa os blips de cada facção, incluindo os Distritos ilegais (ver [Painéis e Menus](09-paineis-e-menus.md)).

---

# Mercado Ilegal

O Mercado Ilegal **não tem nenhum comando de chat** — é 100% por proximidade (aperte E perto do ponto de venda) e NUI. Documentado aqui porque teve mudança grande nesta atualização (ver detalhes no capítulo [Novidades](08-novidades-desta-atualizacao.md)).

## Localização rotativa (novo)

O mercado não fica mais fixo num único ponto. A cada **3 horas**, o sistema sorteia (fora de ordem) um novo local entre **5 pontos** cadastrados e avisa os jogadores conectados. Só existe **um ponto ativo por vez** — o marcador com a imagem "MERCADO ILEGAL" aparece apenas na localização sorteada daquele momento.

| Ação (dentro do NUI) | O que faz | Quem pode usar |
|---|---|---|
| Abrir o mercado | Abre a interface de compra/venda | Público, qualquer jogador |
| Comprar item | Compra um anúncio (de outro jogador ou do próprio sistema, reabastecido automaticamente) | Público — itens do sistema têm limite de compra por jogador |
| Vender item | Cria um anúncio pra vender algo (dentro do preço mínimo/máximo do item) | Público |
| Pegar item | Retira um anúncio próprio que não foi vendido | Público, só o dono do anúncio |
| Receber dinheiro | Saca o dinheiro acumulado de vendas (desconta 20% de taxa) | Público |

## Reabastecimento automático (novo)

O sistema agora se reabastece sozinho, sem precisar de jogador vendendo:

- **A cada 24h:** Algemas, Capuz e Lockpick (60 unidades cada) + pistola Five/WEAPON_SNSPISTOL e MK2 (25 unidades cada, limite de **2 por jogador** por ciclo)
- **A cada 7 dias:** Ticket de corrida ilegal (60 unidades, limite de **5 por jogador** por ciclo, com no mínimo 1h entre compras)

## Lavagem de Dinheiro Ilegal (novo)

Ponto público de lavagem de dinheiro, também **sem comando de chat** — por proximidade (aperte E no local).

| Ação | Detalhe |
|---|---|
| Quem pode usar | Público, qualquer jogador |
| Limite por transação | Até **$500.000** por vez |
| Tempo de espera | Proporcional ao valor — no máximo **~4 minutos** (quantidades menores lavam mais rápido) |
| Retorno | **50%** do valor lavado é depositado no banco ao final da espera |

---

# VIP

Tiers existentes (do mais baixo pro mais alto): **VipPrata, VipOuro, VipRuby, VipEsmeralda, VipDiamante, VipMaui, VipHavai**.

## Comandos

| Comando | O que faz | Permissão |
|---|---|---|
| `/attachs` | Abre o menu de customização de acessórios de arma (mira, silenciador, etc) | `VipRuby`, `VipEsmeralda`, `VipDiamante`, `VipMaui` (ou `Police`) |
| `/at` | Mesmo menu, versão staff | Admin |
| `/eb` | Abre o menu de emotes/danças — algumas danças dentro do menu são exclusivas por tier VIP | Público (emotes exclusivos exigem o tier correspondente) |

## O que cada tier libera, na hora da compra (novo — `vip_settings`, `base/config/geral.lua`)

| Tier | Duração | Gemas ganhas | Itens de bônus | Prioridade na fila |
|---|---|---|---|---|
| VipPrata | 30 dias | 50 | — | 20% |
| VipOuro | 30 dias | 100 | — | 30% |
| VipRuby | 30 dias | 150 | 1x Chip + 1x Placa Premium | 50% |
| VipEsmeralda | 30 dias | 300 | 1x Chip + 2x Placa Premium | 50% |
| VipDiamante | 30 dias | 600 | 1x Chip + 5x Placa Premium | 50% |
| VipMaui | 30 dias | 1.300 | 1x Chip + 10x Placa Premium | 70% |
| VipHavai | 30 dias | 2.500 | 1x Chip + 10x Placa Premium | 70% |

Todos os tiers têm a opção de **não perder a mochila ao morrer** (`mochila = true`).

## Velocidade extra de veículo por tier (novo — `base/config/geral.lua`)

Sem VIP, o limite de velocidade padrão da cidade é **320 km/h**. Com VIP, cada tier libera mais:

| Tier | Velocidade máxima |
|---|---|
| Sem VIP | 320 km/h |
| VipPrata | 340 km/h |
| VipOuro | 360 km/h |
| VipRuby | 380 km/h |
| VipEsmeralda | 400 km/h |
| VipDiamante | 420 km/h |
| VipMaui | 440 km/h |
| VipHavai | 460 km/h |

## Permissões que cada tier já vem com (acumulativo — novo)

Cada grupo VIP já inclui um pacote de permissões extras automaticamente (não precisa liberar separado):

| Permissão extra | A partir de qual tier | O que libera |
|---|---|---|
| `Spotify` | VipPrata em diante (todos) | Tocar música do Spotify pro personagem |
| `Verificado` + `ItemRoupas` | VipOuro em diante | Selo de verificado + acesso a itens de roupa exclusivos |
| `Attachs` | VipRuby em diante | Usa o `/attachs` (menu de acessórios de arma) |
| `GaragemHeli` | VipEsmeralda em diante | Acesso ao heliponto/garagem de helicóptero (ver tabela de veículos abaixo) |

### Veículos específicos do Heliponto por tier

| Veículo | Tier mínimo |
|---|---|
| Havok | VipOuro |
| Supervolito, Supervolito 2, Swift, Swift 2 | VipRuby |
| Volatus, Frogger, Buzzard 2 | VipRuby (Esmeralda/Diamante/Maui também liberado) |

## Benefícios automáticos por tier (não são comandos, são limites/perks que já vêm liberados)

| Benefício | Onde | Observação |
|---|---|---|
| Mais vagas de garagem | wnGarages | Cada tier libera um número maior de veículos guardados |
| Mais espaço de mochila/inventário | wnInventoryC5 | Limite de peso/slots aumenta por tier |
| Redução de tempo de prisão | wnMdt (`Config.Prisao.cargos`) | Só `VipPrata` tem esse benefício hoje: reduz 2x mais rápido que o padrão |
| Presets de roupa salvos | wnPresetv3 | Guardar/carregar looks salvos |
| Empregos exclusivos | wnEmpregosV3 | Vagas de emprego só disponíveis pra determinado tier |
| Salário maior | `Config.Salarios` (base) | Cada tier tem um valor de salário próprio (de 500 até 9.500, dependendo do tier) |
| Sistemas do vendedor `wnEsc` (clima, rastros, kill effects, luzes) | wnEsc | Ver detalhe em [Painéis e Menus](09-paineis-e-menus.md) — cada sistema exige um tier mínimo diferente (Influencer/Prata pra luzes, Prata pra clima, Prata/Ouro/Diamante pra rastros e kill effects). **Admin tem tudo liberado sem precisar de VIP.** |

---

# Lojas / Personagem

Comandos de acesso administrativo/dev às lojas de roupa, tatuagem e barbearia — pra staff testar ou editar sem precisar ir até a loja física.

| Comando | O que faz | Permissão |
|---|---|---|
| `/roupas` | Abre a loja de roupas em modo gerente (editar config/permissões da loja) | Admin + permissão "Roupas" |
| `/tattoos` | Abre a loja de tatuagem em modo admin, de qualquer lugar do mapa | Admin, Mod |
| `/barbershop` | Abre a barbearia em modo admin, de qualquer lugar do mapa | Admin |
| `/bvida` | Reaplica a aparência salva do próprio personagem (roupa/tattoo/cabelo) — tipo um "atualizar visual" | Público |
| `/resetchar [id opcional]` | Reseta o criador de personagem (aparência/rosto) — do próprio jogador ou de outro, com confirmação antes de aplicar | Admin ou permissão "resetchar" |

Jogadores comuns usam as lojas **por proximidade** (entrar na loja física e apertar E) — não tem comando de chat pra isso.

---

# MetroChat / Celular (mw_phone)

O celular não usa comandos de chat — só atalhos de teclado e tudo dentro do próprio app.

| Atalho | O que faz |
|---|---|
| Tecla de abrir celular (`+mwAbrirCelular`) | Abre/fecha o celular |
| Aceitar chamado de serviço | Aceita um chamado (mecânica/polícia) recebido pelo celular |
| Recusar chamado de serviço | Recusa o chamado |

## Apps disponíveis (tudo por interface, sem comando)

- **MetroChat** — conversas 1-a-1 **e grupos** (novo: criar grupo, admin troca nome/imagem/descrição, remove/adiciona membro)
- **MetroBank** — saldo, transferências, pagar multa, investimentos/crypto
- **MetroGram** — estilo Instagram (posts, perfil, menção @jogador)
- **MetroDate** — estilo Tinder
- **MetroTok** — estilo TikTok
- **MetroCam** — câmera (foto normal, selfie, modo clipe/rajada)
- **Notas**
- **Darkweb** — loja ilegal do celular
- **Calculadora**
- **Música** — player com xsound
- **Serviços** — chamar mecânica/polícia com waypoint, chamar admin

---

# Novidades desta atualização

Resumo do que mudou de verdade no servidor, pra staff ficar por dentro antes de qualquer jogador perguntar.

## 1. Mercado Ilegal — reabastecimento automático

Antes era 100% jogador-pra-jogador. Agora o próprio mercado se reabastece sozinho:
- **A cada 24h:** Algemas, Capuz, Lockpick (60 un. cada) e pistola Five/WEAPON_SNSPISTOL+MK2 (25 un. cada, **máx. 2 por jogador**)
- **A cada 7 dias:** Ticket de corrida ilegal (60 un., **máx. 5 por jogador**, mínimo 1h entre compras)

Vendedor aparece como "Mercado Ilegal (sistema)" ao invés de nome de jogador.

## 2. MetroChat — Grupos

Agora dá pra criar grupo dentro do MetroChat. O criador vira admin do grupo e pode: trocar nome, trocar imagem (por URL), trocar descrição, adicionar e remover membros.

## 3. Polícia unificada — RPS + BOPE + CORE → "Policia"

Os 3 cargos de polícia com hierarquia idêntica (14 patentes: Coronel → Recruta) viraram **um cargo só, chamado "Policia"**. Jogadores que já eram RPS/BOPE/CORE foram migrados automaticamente pra "Policia" **na mesma patente** assim que o servidor reiniciou. **DAC continua sendo um 4º cargo separado, sem mexer.**

## 4. Facções ilegais → Distrito 01 até Distrito 24

Toda facção ilegal (favela/gueto/mansão ilegal) foi renomeada em sequência. Quem já era membro continua sendo — só mudou o nome/etiqueta do cargo.

| Distrito | Nome antigo | Atividade |
|---|---|---|
| Distrito01 | Morrão | Munição/armas |
| Distrito02 | Helipa | Armas |
| Distrito03 | Auditório | Maconha |
| Distrito04 | Caixa D'água | LSD |
| Distrito05 | Túnel | Armas |
| Distrito06 | Cemitério | Munição |
| Distrito07 | Igreja | Munição |
| Distrito08 | Rotatória | Metanfetamina |
| Distrito09 | Ponte | Lean |
| Distrito10 | Beira-mar | Desmanche de carro |
| Distrito11 | Fazenda | Desmanche de carro |
| Distrito12 | Dino | Armas |
| Distrito13 | Petróleo | Armas |
| Distrito14 | Mansão Dourada | Lavagem de dinheiro |
| Distrito15 | Gueto 01 | Cocaína |
| Distrito16 | Gueto 02 | Cocaína |
| Distrito17 | Gueto 03 | Cocaína |
| Distrito18 | Malibu | Lavagem de dinheiro |
| Distrito19 | Colinas | Lavagem de dinheiro |
| Distrito20 | Vinhedo | Munição |
| Distrito21 | Vanilla | Lavagem de dinheiro (fachada de bar) |
| Distrito22 | Bahamas | Lavagem de dinheiro (fachada de bar) |
| Distrito23 | Indústria | Fabricação ilegal geral |
| Distrito24 | Mansão Ilha | Munição |

*(Mansão01 não faz parte dessa lista — é propriedade legal, não facção ilegal.)*

## 5. Correções de visual (loja de roupa, tatuagem, barbearia)

As 3 lojas já tinham sido pintadas de roxo (cor da cidade) numa atualização anterior, mas um efeito colateral escondia as **imagens/ícones dos itens** (o roxo cobria a foto por baixo). Corrigido nas três — os ícones voltam a aparecer normalmente, mantendo o visual roxo/glass da cidade.

## 6. Pack de roupas "BabyMods Clothing Pack V3"

Instalado (13 resources de roupa add-on, masculino e feminino) na loja de roupa da cidade (`nation_skinshop`) — aparece automaticamente pros jogadores comprarem, sem precisar de comando extra.

## 7. Mercado Ilegal — local rotativo

O ponto de venda não é mais fixo. A cada 3 horas o sistema sorteia um novo local entre 5 pontos cadastrados (fora de ordem) — só um fica ativo por vez. Ver [Mercado Ilegal](04-mercado-ilegal.md).

## 8. Lavagem de Dinheiro Ilegal (novo sistema)

Ponto público novo de lavagem de dinheiro (proximidade, sem comando). Até $500.000 por transação, espera de até ~4 minutos dependendo do valor, devolve 50% pro banco ao final. Ver [Mercado Ilegal](04-mercado-ilegal.md).

## 9. Arsenal da Polícia — M4 e PARAFAL

Dois fuzis novos no arsenal policial: **M4** (liberado pra qualquer patente) e **PARAFAL** (restrito — só quem é **Coronel**). Ver [Polícia/DAC](02-policia-dac.md).

## 10. wnEsc (recompensas/battlepass) — acesso livre pra Admin

Sistemas antes travados por VIP (clima, rastros, kill effects, luzes) agora liberam automaticamente pra qualquer jogador do grupo **Admin**, sem precisar ter VIP. Ver [Painéis e Menus](09-paineis-e-menus.md).

## 11. handlingzap — adicionar veículo à concessionária

Quem tem acesso ao `/configveiculo` agora consegue, direto pela mesma tela, adicionar o veículo atual na concessionária (`wnConcev2`) — escolhendo categoria e se é vendido por dinheiro ou gema. Ver [Painéis e Menus](09-paineis-e-menus.md).

---

# Painéis e Menus (NUI)

Diferente dos comandos de chat, isso aqui são **telas/menus visuais** (abrem uma interface na tela, não só um texto). Alguns já apareceram nos outros capítulos — aqui estão reunidos todos num lugar só, do jeito que a staff costuma pensar neles ("o painel disso", "o painel daquilo").

## Painel de Administração (`wnStaffv3`)

| Como abre | O que faz | Permissão |
|---|---|---|
| `/painel` | Abre o painel principal de staff, com abas pra: criar/gerenciar teleportes, sistema de entradas, adicionar/remover item de jogador, adicionar/remover permissão/cargo, ver e aplicar advertências (adv), sistema de scan, gerenciar garagens, e contador de quantos estão em serviço (staff/polícia/paramédico/mecânico) | Admin |

Esse é o "painel admin" grande — cobre bastante coisa que também existe como comando solto (`/group`, `/gem`, etc), só que numa interface visual em vez de digitar comando.

## Painel de blips das facções (`wnBlipsFac`)

| Como abre | O que faz | Permissão |
|---|---|---|
| `/blipsfac` | Abre um painel que liga/desliga quais blips de facção (lojas, NPCs, pontos) aparecem no mapa, por facção | Admin |
| `/debugpeds` | Mostra no console informações de debug dos NPCs de cada facção (posição, modelo, distância) | Sem restrição visível — ferramenta de depuração |

## Painel da facção ilegal (`wnGroupsv2` — ver também capítulo [Facções Ilegais](03-faccoes-ilegais.md))

| Como abre | O que faz | Permissão |
|---|---|---|
| `tablet` | Painel de gerenciamento da própria facção: contratar, promover, demitir, ver banco da facção, chat interno | Genérico — carrega automaticamente as facções do próprio jogador, não precisa ser Admin |

## Painel de punição (`wnPrisaoStaff`)

| Comando | O que faz | Permissão |
|---|---|---|
| `/puniradm [id] [motivo]` | Prende um jogador como punição administrativa, pedindo o motivo | Admin |
| `/removerp [id]` | Remove a punição/prisão administrativa de um jogador | Admin |

## Menu veicular (`wnVehmenu`)

| Como abre | O que faz | Permissão |
|---|---|---|
| `F1` (perto de um veículo) | Abre o menu de interação com o veículo (trancar/destrancar, buzina, etc) | Público |

## Identidade / RG (`wnIdentidade`)

| Como abre | O que faz | Permissão |
|---|---|---|
| `F11` | Mostra a carteira de identidade do próprio personagem: nome, passaporte, telefone, avatar, saldo do banco, idade | Público |

## Editor de veículo (`handlingzap`)

| Comando | O que faz | Permissão |
|---|---|---|
| `/configveiculo` | Abre o painel de edição de handling do veículo em que o jogador está (motor, freio, aceleração, etc.) — inclui aba **nova** pra adicionar o veículo atual direto na concessionária (`wnConcev2`), escolhendo categoria e se é vendido por dinheiro ou gema | Dono do servidor ou quem recebeu acesso via `/adminhandling` |
| `/adminhandling [id do jogador online]` | Concede acesso ao `/configveiculo` pra outro jogador | Só o dono do servidor |
| `/removeradminhandling [id do jogador online]` | Remove o acesso ao `/configveiculo` de um jogador | Só o dono do servidor |

## Recompensas / Battlepass (`wnEsc`)

Menu próprio do vendedor (tecla/interação do recurso). O menu em si abre pra qualquer jogador — o que trava por tier é cada **sistema individual** dentro dele:

| Sistema | Libera pra quem |
|---|---|
| Clima (mudar o clima da cidade) | `VipPrata` ou acima |
| Rastros (efeito de rastro de arma/mãos/pés) | `VipPrata`, `VipOuro` ou `VipDiamante` |
| Kill Effects (efeito visual/vídeo ao matar alguém) | `VipPrata`, `VipOuro` ou `VipDiamante` |
| Luzes decorativas (postes de luz equipáveis) | Cargo `Influencer` ou `VipPrata` |
| Pelúcias/mimos equipáveis (dragões, pixies, labubu, pokémon etc.) | Público — não tem trava de tier no config |

**Admin libera os 4 sistemas travados automaticamente, sem precisar de nenhum VIP** (novo). Compra por gema de skin de arma e de pelúcia estão desativadas no config atual (`Config.SistemaGemas`).

## Outros painéis já cobertos em outros capítulos

- **MDT da Polícia** (`/Police`) — ver [Polícia/DAC](02-policia-dac.md)
- **Menu F2 de ações policiais** — ver [Polícia/DAC](02-policia-dac.md)
- **Painel de clima/horário** (`/clima`) — ver [Admin/Staff](01-admin-staff.md)
- **Mercado Ilegal** (proximidade + NUI) — ver [Mercado Ilegal](04-mercado-ilegal.md)
- **Lojas de roupa/tattoo/barbearia** (`/roupas`, `/tattoos`, `/barbershop` em modo admin) — ver [Lojas/Personagem](06-lojas-e-personagem.md)
- **Menu de attachs de arma** (`/attachs`, `/at`) — ver [VIP](05-vip.md)

