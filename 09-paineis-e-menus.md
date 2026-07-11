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

## Outros painéis já cobertos em outros capítulos

- **MDT da Polícia** (`/Police`) — ver [Polícia/DAC](02-policia-dac.md)
- **Menu F2 de ações policiais** — ver [Polícia/DAC](02-policia-dac.md)
- **Painel de clima/horário** (`/clima`) — ver [Admin/Staff](01-admin-staff.md)
- **Mercado Ilegal** (proximidade + NUI) — ver [Mercado Ilegal](04-mercado-ilegal.md)
- **Lojas de roupa/tattoo/barbearia** (`/roupas`, `/tattoos`, `/barbershop` em modo admin) — ver [Lojas/Personagem](06-lojas-e-personagem.md)
- **Menu de attachs de arma** (`/attachs`, `/at`) — ver [VIP](05-vip.md)
