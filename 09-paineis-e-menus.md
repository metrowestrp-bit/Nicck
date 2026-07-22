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
