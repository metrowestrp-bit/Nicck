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
