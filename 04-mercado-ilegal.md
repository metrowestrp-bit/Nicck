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
