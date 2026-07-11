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
