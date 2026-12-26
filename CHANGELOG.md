# Novidades

## 2.9.0

- Menu em camadas também no modo painel (`assets/menu-camadas/`), sem mudar o HTML do menu. Variante `neutro`. Exemplo em `exemplos/menu-camadas.html`.

## 2.8.1

- Modo `garimpo`, menu: bordas em onda entre as camadas, cartão do produto em foco, bateia que balança na escada, conexões com luzes, um módulo aberto por vez e soma de avisos no módulo fechado.

## 2.8.0

- Modo `garimpo`, inspirado na v0.4 do Garimpo: céu que muda com a hora, mapa de curvas de nível, terreno em corte, menu em camadas com recolher e fixar, manchete centralizada, funil em losangos, fila do que fazer, faixa de números e esteira em colunas. Claro, escuro e celular.
- Exemplo em `exemplos/garimpo.html`.

## 2.7.0

- Carteira: widget de resumo (`MongardeCarteira.widget`), com interruptor, total que se esconde pelo olho, destaque, lista do que vem, escala de renda contra inflação e juros e cartõezinhos. `flutuante` abre como painel a partir de um botão.
- Célula editável na tabela (`celula`), cartão de dados faltando com gaveta lateral (`pendencias`) e preço sugerido pela data da compra (`precoNaData`).
- Exemplo em `exemplos/carteira-widget.html`.

## 2.6.0

- Carteira: tela de abertura (`.ct-abertura`). Mural de cotações no fundo (`MongardeCarteira.mural`), em linhas que correm em sentidos alternados e somem no centro; selo da marca, chamada grande, placar com números em mono, botão em pílula e letra miúda.
- Etapas de entrada com `data-ct-passos`: tracinhos no topo, uma tela por vez, voltar e avançar, e escolha única com `.ct-opcoes`.
- Exemplo em `exemplos/carteira-abertura.html`.

## 2.5.1

- Carteira: o exemplo abria rolado até a linha do tempo; agora abre no topo. A linha do tempo só rola a própria fileira.
- Menu lateral: não fica mais cortado em tela baixa nem no fim da página. Links `#seção` levam à seção e marcam o item da seção que está na tela.
- Exemplo com menu que funciona: Início, Números, Agenda, Crises e Gráfico.

## 2.5.0

- Modo `carteira`: linha do tempo (`MongardeCarteira.linhaTempo`). Pontos clicáveis com ano, variação e nome; embaixo, o detalhe com título, texto, lição, impacto grande, pílulas do que mexeu e barras por ativo. Funciona com as setas do teclado.
- Selo com número nos itens do menu (`.ct-conta`) e variante com item ativo cheio de acento (`.ct-trilho.is-cheio`).

## 2.4.0

- Modo `carteira`, para painel de investimentos, finanças ou métricas, inspirado no Carteirada, de Matheus Mongarde. Código próprio, sem dependências.
- Tema claro (areia e caramelo) e escuro (terminal e laranja), trocados por um botão.
- Peças: trilho flutuante, abas em pílula, fita de cotações, números que contam com centavos menores, mini-gráficos, barra de meta, régua de distribuição, calendário com marcações, simulador de reinvestimento, quedas em crises, velas e tabela densa.
- Exemplo em `exemplos/carteira.html`, tutorial em `docs/carteira.md` e guia em `references/carteira.md`.

## 2.3.1

- Vitrine com cara própria: borda de toldo, piso xadrez, barras de progresso, pausa que abre em círculo e outra comemoração do mascote.
- Textos dos exemplos reescritos. Alguns estavam iguais ou muito próximos dos de deidegraca.com.br.
- `.vt-onda` agora é `.vt-toldo`. Quem já usava deve trocar a classe e o SVG pelos do exemplo.

## 2.3.0

- Cinco demos novas no modo `vitrine`: cartas de aprovar ou passar, conversa, antes e depois com placar, cofre com dicas e cena que anda com a rolagem. Exemplo em `exemplos/vitrine-pecas.html`.
- Tutorial passo a passo em `docs/vitrine.md`, com página pronta para copiar, cores e solução de problemas.
- Animação dos bonecos e imagem das demos no README.
- A onda do topo emenda na cor da seção seguinte (`--vt-depois`).

## 2.2.0

- Modo `vitrine`, para landing page, inspirado em deidegraca.com.br, de Matheus Mongarde. Código e bonecos próprios.
- Desfile de bonecos e robozinhos de pelúcia em 3D: andam, piscam, acenam, pulam e seguem o mouse. Quatro formas, quatro rostos e quatro acessórios.
- Demo jogável com mascote, palavra riscada, abas e entrada ao rolar.
- Guia em `references/vitrine.md` e exemplo em `exemplos/vitrine.html`.

## 2.1.0

- O instalador também coloca a skill em `~/.agents/skills` (Codex e outras IAs).
- `--uninstall` só apaga cópias criadas pelo instalador.
- Vindo da 2.0.0: atualize pelo comando de instalação do README. O `install.sh` antigo, na primeira rodada, ainda instala só no Claude Code.

## 2.0.0
- Instalador (`install.sh` e `install.ps1`) com busca de atualizações no git.
- Versões de tema: `energia`, `oceano` e `floresta`.
- Peças novas: cartões de número grande, gráfico em blocos, anel, barras com anilhas, calendário de calor e faixa por hora.
- Exemplo novo: `exemplos/academia.html`.

## 1.0.0
- Primeira versão: CSS completo, ícones, componentes, telas de referência e exemplos.
