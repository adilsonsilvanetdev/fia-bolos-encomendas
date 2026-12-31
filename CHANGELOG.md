# Histórico de versões

## 1.5.0 — 2026-12-30

- Situação por encomenda: Pendente, Entregue ou Finalizada
  (entregue e paga), trocável só no cartão em Pedidos
  (botões pequenos, um toque); encomenda nova entra Pendente. Encomendas antigas entram como Pendente.
- Filtro por situação combinando com os demais filtros.
- Relatório do período filtrado: Já recebido (Finalizada),
  Entregue, A receber e Total geral, com contagem e valor.
- Planilha exportada ganha a coluna Situação; importar
  planilha antiga sem a coluna continua funcionando.

## 1.4.1 — 2026-12-21

- Cartão completo com fonte menor e novo layout em linhas:
  Telefone/WhatsApp + Data do Pedido, Produto, Descrição,
  Sabor, Quantidade + Peso, Endereço, Valor + Taxa de
  entrega + Total do pedido, Forma de pagto, Observações.

## 1.4.0 — 2026-12-21

- Filtro por mês e por período (de/até) na consulta de pedidos,
  combinando com busca, data e forma de pagamento.

## 1.3.3 — 2026-12-21

- Resumo preenchendo a largura com os demais campos após a
  retirada do telefone: texto inteiro, sem corte, fonte
  ajustada automaticamente para caber numa linha só.

## 1.3.2 — 2026-12-21

- Resumo sem a coluna Telefone (relatório interno):
  Nome | Data | Hora | Produto | Valor, com Data e Hora
  em colunas fixas estreitas.

## 1.3.1 — 2026-12-21

- Fonte menor na tabela Resumo para cada pedido caber numa
  única linha, sem quebras.

## 1.3.0 — 2026-12-21

- Resumo em tabela na consulta de pedidos, similar ao app de
  churrasqueiro: Nome | Telefone | Data | Hora | Produto | Valor,
  com linha de total, respeitando busca e filtros.

## 1.2.3 — 2026-12-20

- Parte rosa do topo (logo e título) alinhada dentro do cartão,
  na mesma largura e contorno dos demais cartões.

## 1.2.2 — 2026-12-20

- Fundo cinza, para o contorno dos cartões brancos aparecer bem.
- Títulos das seções dentro do contorno do cartão.

## 1.2.1 — 2026-12-19

- Botões − e + da quantidade e o número menores.

## 1.2.0 — 2026-12-18

- Quantidade com botões − e + no cadastro.
- Campo "Taxa de entrega" quando a opção é entrega, somado ao
  valor a pagar no "Total do pedido" (cadastro, consulta, resumo,
  WhatsApp e planilha).

## 1.1.1 — 2026-12-18

- Espaçamento maior nos cartões de pedido: o rótulo
  "Telefone/WhatsApp" não fica mais sobre o número no celular.

## 1.1.0 — 2026-12-18

- Seção "4. Valor e pagamento" no cadastro: valor a pagar em R$ e
  forma de pagamento selecionável (Crédito, Débito, Pix, Dinheiro).
- Consulta de pedidos em tela: busca, filtro por data de entrega e
  por forma de pagamento, resumo com quantidade e total a pagar.
- Planilha e mensagem do WhatsApp incluem valor e forma de pagamento;
  importação continua aceitando planilhas da v1.0.0.
- Ícone de aplicativo com a logo original, tela cheia e offline.

## 1.0.0 — 2026-12-18

Primeira versão para o GitHub.

- Cadastro de encomendas igual à ficha em PDF, sem valores.
- Produto e sabor com marcação múltipla (10 sabores mais comuns).
- Peso selecionável de 500 g a 5 kg, com opção "Outro".
- Data com calendário do aparelho e campo de horário.
- Tela Pedidos com dados completos, editar e excluir.
- Botão "WhatsApp do cliente" com mensagem de resumo pronta.
- Exportar e importar planilha (CSV), sem duplicar.
- Sem banco de dados: pedidos salvos no aparelho (localStorage).
- Visual claro em rosa claro, com a logo original.
