# Como usar o modo carteira

Painel de números com cara de caderno de investimentos: fundo areia, números em letra de máquina, mini-gráficos, calendário e simulador. Tem tema escuro com cara de terminal. Dá para pedir à IA ou montar à mão.

| Claro | Escuro |
|---|---|
| ![Modo carteira claro](../previews/carteira.png) | ![Modo carteira escuro](../previews/carteira-escuro.png) |

![Linha do tempo com detalhe](../previews/carteira-tempo.png)

## Pedir à IA

[Instale a skill](../README.md#instalar) e, na pasta do seu projeto, peça assim no Claude Code:

```
/estilo-mongarde faz meu painel de vendas no modo carteira.
Números do topo: vendido no mês, ticket médio, a receber e meta.
Quero a régua de onde vêm as vendas e o calendário de entregas.
```

No Codex, troque `/estilo-mongarde` por `$estilo-mongarde`. Diga **quais números aparecem no topo e quais peças você quer** (fita, régua, calendário, simulador, quedas, linha do tempo, velas, tabela, tela de abertura).

## Ver o exemplo

Baixe o repositório e abra `exemplos/carteira.html` no navegador. O botão de sol troca claro e escuro. A tela de entrada, com mural de cotações e etapas, está em `exemplos/carteira-abertura.html`; o widget, a célula editável, as pendências e o preço na data, em `exemplos/carteira-widget.html`.

## Montar à mão

### 1. Copie os arquivos

De `skill/estilo-mongarde/assets/carteira/` para o seu projeto: `carteira.css` e `carteira.js`.

### 2. Crie a página

Salve como `index.html` ao lado dos arquivos. Este exemplo já funciona:

```html
<!doctype html>
<html lang="pt-BR" data-tema="claro">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Minhas vendas</title>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=Oswald:wght@500;600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap">
  <link rel="stylesheet" href="carteira.css">
</head>
<body class="ct">
<div class="ct-app">
  <nav class="ct-trilho" aria-label="Menu">
    <div class="ct-marca"><span class="ct-marca-selo">V</span>Vendas</div>
    <a href="#" aria-current="page">Painel</a>
    <a href="#">Pedidos</a>
  </nav>
  <main class="ct-meio">
    <header class="ct-topo">
      <h1 class="ct-titulo">Vendas</h1>
      <button class="ct-redondo" type="button" data-ct-tema aria-label="Trocar tema">◐</button>
    </header>

    <section class="ct-cartao">
      <div class="ct-kpis">
        <div class="ct-kpi">
          <span class="ct-kpi-nome">Vendido em dezembro</span>
          <span class="ct-kpi-valor ct-acento" data-ct-valor="18420.5" data-prefixo="R$ "></span>
          <span data-ct-mini="linha" data-valores="3,5,4,8,6,9,12"></span>
          <span class="ct-kpi-pe">dia a dia, última semana</span>
        </div>
        <div class="ct-kpi">
          <span class="ct-kpi-nome">Meta do mês</span>
          <span class="ct-kpi-valor" data-ct-valor="74" data-sufixo="%" data-casas="0"></span>
          <span class="ct-meta" data-v="74" data-rotulo="74% da meta"></span>
          <span class="ct-kpi-pe">faltam R$ 6.480</span>
        </div>
      </div>
      <hr class="ct-divisa">
      <div id="regua"></div>
    </section>

    <section class="ct-cartao is-claro">
      <h2 class="ct-h2">Entregas</h2>
      <div id="agenda"></div>
    </section>
  </main>
</div>

<script src="carteira.js"></script>
<script>
  MongardeCarteira.regua(document.getElementById('regua'), {
    titulo: 'De onde vêm as vendas',
    fatias: [{ nome: 'Site', pct: 52, valor: 'R$ 9.578' }, { nome: 'Loja', pct: 33, valor: 'R$ 6.079' }, { nome: 'WhatsApp', pct: 15, valor: 'R$ 2.763' }],
  });
  MongardeCarteira.calendario(document.getElementById('agenda'), {
    hoje: '2026-12-19',
    tipos: { com: 'Sai do estoque', paga: 'Entregue' },
    eventos: [{ data: '2026-12-18', cod: '#1042', tipo: 'paga' }, { data: '2026-12-22', cod: '#1051', tipo: 'com', texto: 'Cliente: Ana' }],
  });
</script>
</body>
</html>
```

### 3. Troque a cor

O acento é `--ct-acento`. Ponha no `<body>` ou num `<style>`:

```css
.ct { --ct-acento: #2f6f9f; --ct-acento-suave: #dbe7f0; }               /* claro */
[data-tema='escuro'] .ct { --ct-acento: #5fb0ff; --ct-acento-suave: #13283a; } /* escuro */
```

Mantenha verde para o que entra e vermelho para o que cai. Se o acento já for verde, troque `--ct-sobe` por um azul para não confundir.

### 4. Escolha as peças

| Peça | Para quê | Como |
|---|---|---|
| Faixa de indicadores | 3 a 6 números do topo | HTML com `data-ct-valor` e `data-ct-mini` |
| Fita | Cotações, preços ou placar ao vivo | `MongardeCarteira.fita` |
| Régua | De onde vem o total | `MongardeCarteira.regua` |
| Calendário | Datas com marcações | `MongardeCarteira.calendario` |
| Simulador | "E se eu tivesse começado?" | `MongardeCarteira.neve` |
| Quedas | Comparar meses ou crises | `MongardeCarteira.quedas` |
| Linha do tempo | Escolher um ano e ler a história com números ao lado | `MongardeCarteira.linhaTempo` |
| Velas | Preço ao longo do tempo | `MongardeCarteira.velas` |
| Tabela | Lista com números alinhados | `table.ct-tabela` |
| Widget | Resumo compacto para botão, bandeja ou lateral | `MongardeCarteira.widget` e `.flutuante` |
| Célula editável | Completar um dado direto na tabela | `MongardeCarteira.celula` |
| Pendências | Cobrar dados que faltam numa gaveta lateral | `MongardeCarteira.pendencias` |
| Preço na data | Sugerir o preço do dia da compra | `MongardeCarteira.precoNaData` |
| Abertura | Primeira tela, cadastro em etapas ou login, com mural de cotações no fundo | `.ct-abertura`, `MongardeCarteira.mural` e `data-ct-passos` |

Todas as opções estão em [references/carteira.md](../skill/estilo-mongarde/references/carteira.md); o uso completo, em `exemplos/carteira.html`.

## Se algo der errado

- **Números em zero:** eles contam quando aparecem na tela. Role até eles. Se continuar, confira se `carteira.js` carregou depois do HTML.
- **Letras diferentes do exemplo:** sem internet, o Google Fonts não carrega e entram as do sistema. Instale as fontes no projeto (`@fontsource/oswald`, `@fontsource/ibm-plex-mono`, `@fontsource-variable/plus-jakarta-sans`).
- **Fita ou mural parados:** o aparelho está com "reduzir movimento" ligado. É proposital.
- **Botão "Continuar" apagado na abertura:** ele espera uma escolha em `.ct-opcoes`. Tire o `.ct-opcoes` da tela se não houver pergunta.
- **Simulador:** é uma conta simples com números de exemplo. Não use como recomendação de investimento.

Inspirado no Carteirada, de Matheus Mongarde. O código é deste pacote: não use a marca, os textos nem as telas do produto dele.
