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
