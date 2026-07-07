# 🤖 Controle de Vendas do Mercado Livre com n8n

Workflow do n8n para consultar vendas pagas no Mercado Livre, registrar os pedidos no Google Sheets, calcular lucro e margem e atualizar o estoque dos produtos.

> **Atenção:** esta versão processa até 50 pedidos do mês atual por execução e considera apenas o primeiro item de cada pedido. Consulte a seção [Limitações conhecidas](#-limitações-conhecidas).

## 🖼️ Visão geral do workflow

![Visão completa do workflow no n8n](docs/screenshots/workflow-completo.png)

## 📌 O que o workflow faz

1. Executa automaticamente de acordo com o agendamento configurado no n8n.
2. Consulta até 50 vendas do mês atual pela API oficial do Mercado Livre.
3. Mantém apenas os pedidos com status `paid`.
4. Organiza os dados do primeiro item de cada pedido.
5. Localiza o custo do produto pelo nome normalizado na aba `PRODUTOS`.
6. Calcula custo, taxas, valor líquido, lucro, margem e status do resultado.
7. Insere ou atualiza a venda na aba `VENDAS`, usando `codigo_venda` como chave.
8. Localiza o produto pelo `id_anuncio`, atualiza seu estoque e marca a venda com `estoque_baixado = sim`.

## 🏗️ Estrutura do fluxo

### 1. Coleta e organização

![Etapa de coleta e organização das vendas](docs/screenshots/coleta-vendas.png)

- `Atualizar Vendas Ml`
- `Definir Período do Mês`
- `Busca vendas no mercado livre`
- `Organizar Vendas ML`
- `Carregar Produtos`
- `Mapear Produtos`

### 2. Cálculo e registro

![Etapa de cruzamento e cálculo do lucro](docs/screenshots/calculo-lucro.png)

- `calcaula o lucro`
- `Salvar ou Atualizar Venda`
- `Processar Estoque em Lotes`

### 3. Atualização do estoque

![Etapa de atualização do estoque](docs/screenshots/atualizacao-estoque.png)

- `Verificar Estoque Baixado`
- `Buscar Produto para Baixa`
- `Calcular Novo Estoque`
- `Update row in sheet`
- `Marcar Estoque Baixado`

## 🛠️ Tecnologias

- n8n para orquestração
- API do Mercado Livre para consulta dos pedidos
- Google Sheets para vendas, produtos e estoque
- JavaScript para transformação dos dados e cálculos

## ⚙️ Pré-requisitos

- Uma instância do n8n, Cloud ou self-hosted.
- Uma conta de vendedor no Mercado Livre.
- Uma aplicação criada no DevCenter do Mercado Livre.
- Credenciais OAuth2 do Mercado Livre configuradas no n8n.
- Credenciais do Google Sheets configuradas no n8n.
- Uma planilha com as abas `PRODUTOS` e `VENDAS`.

## 📊 Estrutura da planilha

Os cabeçalhos devem ser escritos exatamente como abaixo.

### Aba `PRODUTOS`

| Coluna | Uso |
| --- | --- |
| `id_anuncio` | Identificador do anúncio no Mercado Livre |
| `produto` | Nome usado para localizar o custo do produto |
| `custo_produto` | Custo unitário |
| `estoque_atual` | Quantidade disponível |
| `estoque_minimo` | Quantidade mínima desejada |
| `fornecedor` | Fornecedor do produto |
| `categoria` | Categoria do produto |

### Aba `VENDAS`

```text
codigo_venda
id_anuncio
data_venda
status_venda
produto
quantidade
preco_venda_bruto
custo_produto
tarifa_ml
custo_fixo
frete
valor_liquido
lucro_liquido
margem_percentual
status_lucro
total_taxas
data_entrega
data_liberacao_dinheiro
nf_emitida
link_nf
observacao
ultima_atualizacao
estoque_baixado
```

## 🚀 Instalação e configuração

O arquivo [`Controle mercado livre.json`](./Controle%20mercado%20livre.json) foi sanitizado. Tokens e IDs reais foram removidos.

1. Importe `Controle mercado livre.json` no n8n.
2. Configure a credencial OAuth2 no nó `Busca vendas no mercado livre`.
3. Substitua `000000000`, no parâmetro `seller`, pelo ID da sua conta de vendedor.
4. Configure as credenciais do Google Sheets em todos os nós que acessam a planilha.
5. Selecione sua planilha e as abas corretas nesses nós.
6. Confira se os cabeçalhos da planilha correspondem aos descritos neste README.
7. Revise o horário do nó `Atualizar Vendas Ml`.
8. Execute o fluxo manualmente com dados de teste e confira as duas abas antes de ativá-lo.

O período é definido automaticamente do primeiro dia do mês atual até o momento da execução. Para usar outro período, altere o nó `Definir Período do Mês`.

## 🧮 Regras de cálculo

- `custo_produto = custo_unitario × quantidade`
- `total_taxas = tarifa_ml + custo_fixo + frete`
- `valor_liquido = preco_venda_bruto - total_taxas`
- `lucro_liquido = valor_liquido - custo_produto`
- `margem_percentual = lucro_liquido ÷ preco_venda_bruto`

Apesar do nome, `margem_percentual` é armazenada como valor decimal. Por exemplo, `0,15` corresponde a 15%.

## ⚠️ Limitações conhecidas

- A consulta está limitada aos 50 pedidos mais recentes do período e ainda não possui paginação.
- Somente o primeiro elemento de `order_items` é processado.
- O valor bruto usado no cálculo é o total do pedido; pedidos com vários itens podem produzir cálculos incorretos.
- O custo é associado pelo nome normalizado do produto, enquanto a baixa de estoque usa `id_anuncio`.
- A atualização de vendas usa apenas `codigo_venda` como chave. Portanto, o modelo atual não representa separadamente vários itens de um mesmo pedido.
- `custo_fixo` e `frete` são inicialmente registrados como zero.
- O processamento em lotes é aplicado às atualizações no Google Sheets, não à consulta da API do Mercado Livre.

## 🔐 Segurança

- Nunca publique tokens, segredos, IDs de credenciais ou dados pessoais de clientes.
- Use o gerenciador de credenciais do n8n ou variáveis de ambiente.
- Revise o JSON exportado antes de enviá-lo para um repositório público.
- Teste alterações em uma cópia da planilha.

## 📈 Melhorias sugeridas

- Adicionar paginação à consulta de pedidos.
- Processar todos os itens de cada pedido com uma chave composta.
- Padronizar o cruzamento de produtos pelo `id_anuncio`.
- Obter frete, custo fixo e demais taxas diretamente das APIs correspondentes.
- Criar alertas de estoque baixo.
- Adicionar notificações e um painel de vendas.
- Oferecer suporte a várias contas do Mercado Livre.

---

Projeto desenvolvido para automatizar o controle de vendas e estoque do Mercado Livre.
