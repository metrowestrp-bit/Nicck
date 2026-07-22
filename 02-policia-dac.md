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
