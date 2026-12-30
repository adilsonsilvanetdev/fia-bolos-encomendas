# Fia Bolos & Doces — Encomendas

App simples de cadastro de encomendas da **Fia Bolos & Doces**
(@bolos_e_doces_da_fia), baseado na ficha de encomenda em PDF.

**Versão 1.5.0** — situação por encomenda (Pendente, Entregue, Finalizada), filtro por situação e relatório do período com já recebido, entregue, a receber e total geral; topo rosa alinhado no cartão, fundo cinza com contorno dos cartões visível e títulos das seções dentro do cartão; quantidade com −/+, taxa de entrega somada ao total, valor a pagar, forma de pagamento, consulta de pedidos, ícone de aplicativo e uso offline.

App no ar: https://adilsonsilvanetdev.github.io/fia-bolos-encomendas/

## Como funciona

- **Primeira tela: cadastro**, igual à ficha (dados do cliente, dados da
  encomenda, data e entrega, valor e pagamento, observações).
- **Valor a pagar** em R$ e **forma de pagamento** selecionável:
  Crédito, Débito, Pix ou Dinheiro. Com entrega, aparece a **taxa de
  entrega**, somada no **total do pedido**.
- **Quantidade** com botões − e + no cadastro.
- Opções selecionáveis: produto (pode marcar mais de um), sabor
  (10 sabores mais comuns, pode marcar mais de um) e peso
  (500 g a 5 kg), sempre com opção "Outro".
- Data com acesso ao calendário do aparelho e campo de horário.
- Botão **Pedidos** no final do cadastro abre a **consulta de pedidos
  em tela**: busca por cliente/telefone/produto/sabor, filtro por data
  de entrega, mês, período (de/até), forma de pagamento e situação
  (Pendente, Entregue, Finalizada), relatório do período com já
  recebido, entregue, a receber e total geral, e os dados completos
  de cada pedido.
- Botão verde **WhatsApp do cliente** em cada pedido, com a mensagem
  de resumo já pronta e editável antes de enviar.
- **Exportar planilha** e **Importar planilha** (CSV que abre no
  Excel e no Google Planilhas), sem duplicar pedidos na importação.
- Visual claro em rosa claro, com a logo original.
- **Ícone de aplicativo** (logo da Fia) ao salvar o atalho na tela
  inicial, abrindo em tela cheia, e **funcionamento offline** depois
  da primeira abertura com internet.

## Sem banco de dados

Os pedidos ficam salvos somente no aparelho de quem usa
(`localStorage` do navegador). Não há servidor nem banco de dados.

> **Importante:** exporte a planilha pelo menos 1 vez por semana e
> guarde o arquivo. Ele é a cópia de segurança. Antes de trocar de
> celular ou limpar os dados do navegador, exporte; no aparelho novo,
> use **Importar planilha** para recuperar os pedidos.

## Como rodar

É um site estático, sem dependências e sem etapa de build:

- Abra `index.html` no navegador, ou
- sirva a pasta com qualquer servidor estático, por exemplo
  `python3 -m http.server`, ou
- publique no **GitHub Pages** (Settings → Pages → Deploy from a
  branch → `main` / raiz) ou na Vercel/Netlify apontando para esta pasta.

## Estrutura

```
index.html           app completo (HTML, CSS, JavaScript e a logo
                     original embutida)
manifest.webmanifest nome/ícone do aplicativo ao salvar na tela inicial
sw.js                funcionamento offline
icons/               ícones do aplicativo (logo original)
INSTRUCOES.txt       texto de instruções para encaminhar a quem vai usar
CHANGELOG.md         histórico de versões
```

## Planilha exportada

Arquivo `encomendas-fia-bolos-e-doces-AAAA-MM-DD.csv`, com separador
`;` e acentos corretos, uma linha por pedido e as colunas da ficha
(cliente, telefone/WhatsApp, datas, produto, descrição, sabor,
recheio, quantidade, tamanho/peso, horário, retirada ou entrega,
endereço, valor a pagar, taxa de entrega, total do pedido, forma de pagamento, situação e observações). Produtos e sabores múltiplos aparecem
juntos, separados por ` + `.
