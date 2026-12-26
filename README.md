# Estilo Mongarde

Skill para Claude Code, Codex e outras IAs que aplica em qualquer sistema o visual do [ZapFlow OS](https://github.com/matheusmongarde/zapflow).

**O estilo é de [Matheus Mongarde](https://github.com/matheusmongarde).** Este pacote só o organiza como skill. Licença MIT (veja `LICENSE`).

| Claro | Escuro |
|---|---|
| ![Financeiro claro](previews/financeiro.png) | ![Financeiro escuro](previews/financeiro-escuro.png) |
| ![Clientes](previews/clientes.png) | ![Formulário](previews/lancamento.png) |
| ![Menu recolhido](previews/financeiro-recolhido.png) | |
| ![Componentes](previews/componentes.png) | ![Componentes escuro](previews/componentes-escuro.png) |

## Instalar

macOS e Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/xCONEx/estilo-mongarde/main/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/xCONEx/estilo-mongarde/main/install.ps1 | iex
```

O instalador coloca a skill em dois lugares:

| Pasta | Quem lê |
|---|---|
| `~/.claude/skills/estilo-mongarde` | Claude Code |
| `~/.agents/skills/estilo-mongarde` | Codex e outras ferramentas que seguem o padrão [Agent Skills](https://agentskills.io) |

É preciso ter o `git`. Se preferir ler antes de rodar, baixe o arquivo e abra.

## Atualizar

Rode o mesmo comando de instalação. Para só consultar se há versão nova:

```bash
bash ~/.estilo-mongarde/install.sh --check
```

A skill também consulta ao ser usada e avisa. Ela não atualiza sozinha. Novidades em [CHANGELOG.md](CHANGELOG.md).

## Usar

No Claude Code, dentro do seu projeto:

```
/estilo-mongarde aplica no meu sistema, mostra o plano antes
```

No Codex (ou digite `/skills` para ver a lista):

```
$estilo-mongarde aplica no meu sistema, mostra o plano antes
```

Em outra IA que não carrega skills sozinha, peça:

```
Leia ~/.agents/skills/estilo-mongarde/SKILL.md e aplique esse estilo no meu sistema, mostra o plano antes
```

Para deixar fixo em um projeto, ponha essa frase no `AGENTS.md` dele.

Sem IA: copie `styles.css` e `kit.css` de `skill/estilo-mongarde/assets/original/`, nessa ordem.

## Versões

![Versão energia](previews/academia.png)

`energia`, `oceano` e `floresta` mudam cor e fundo por cima do original. São acréscimos deste pacote, não do design do Mongarde.

## Vitrine: landing page com bonecos 3D

![Bonecos andando](previews/vitrine-animada.gif)

| Página | Demos |
|---|---|
| ![Modo vitrine](previews/vitrine.png) | ![Demos da vitrine](previews/vitrine-pecas.png) |

Topo em cor chapada, bonecos de pelúcia que andam, acenam e seguem o mouse, e seis demos para escolher: etapas, cartas, conversa, antes e depois, cofre e rolagem.

Peça dizendo o que vende, a cor, os bonecos e a demo:

```
/estilo-mongarde faz uma landing no modo vitrine para minha barbearia, cor verde, com três robozinhos e uma demo de conversa
```

**[Tutorial: como usar a vitrine](docs/vitrine.md)**, com página pronta para copiar. Exemplos: `exemplos/vitrine.html` e `exemplos/vitrine-pecas.html`.

Inspirado em [deidegraca.com.br](https://deidegraca.com.br), de Matheus Mongarde. O código e os bonecos são deste pacote; os personagens do site dele não estão incluídos. Usa [Three.js](https://threejs.org) (MIT), carregado do jsDelivr.

## Garimpo: sistema com funil

| Noite | Claro |
|---|---|
| ![Modo garimpo, tela Hoje](previews/garimpo.png) | ![Modo garimpo claro](previews/garimpo-claro.png) |

![Esteira em colunas](previews/garimpo-esteira.png)

```
/estilo-mongarde faz meu CRM no modo garimpo, com o funil na tela inicial, a esteira e as cobranças
```

Céu que muda com a hora, mapa de curvas de nível, terreno em corte, menu em camadas de terra, manchete grande e esteira. Exemplo: `exemplos/garimpo.html`.

Inspirado no [Garimpo](https://github.com/matheusmongarde/garimpo), de Matheus Mongarde (MIT). Código, desenhos, marca e dados do exemplo são deste pacote.

### O mesmo menu no modo painel

![Menu em camadas no painel](previews/menu-camadas.png)

```
/estilo-mongarde aplica o modo painel com o menu em camadas
```

`class="sidebar camadas"` (ou `camadas neutro`, só cinzas). Exemplo: `exemplos/menu-camadas.html`.

## Carteira: painel de números

| Claro | Escuro |
|---|---|
| ![Modo carteira claro](previews/carteira.png) | ![Modo carteira escuro](previews/carteira-escuro.png) |

![Linha do tempo com detalhe](previews/carteira-tempo.png)

![Tela de abertura com mural de cotações](previews/carteira-abertura.png)

![Widget de resumo, célula editável e pendências](previews/carteira-widget.png)

Para investimentos, renda, finanças pessoais ou vendas. Fundo areia e caramelo, ou escuro com cara de terminal. Números em letra mono com centavos menores, mini-gráficos que se desenham, fita de cotações, régua de onde vem o total, calendário com marcações, simulador "e se eu tivesse começado?", quedas em crises, linha do tempo com a história de cada crise, velas e tela de abertura com mural de cotações e etapas.

```
/estilo-mongarde faz meu painel de investimentos no modo carteira, com a fita, o calendário de proventos e o simulador
```

**[Tutorial: como usar a carteira](docs/carteira.md)**, com página pronta para copiar. Exemplos: `exemplos/carteira.html`, `exemplos/carteira-abertura.html` e `exemplos/carteira-widget.html`.

Inspirado no Carteirada, de Matheus Mongarde. Código, marca e dados do exemplo são deste pacote.

## O que vem

- `skill/estilo-mongarde/assets/original/`: o CSS completo do sistema (claro e escuro).
- `assets/icones/`: 233 ícones em SVG, `sprite.svg` e `galeria.html` (Lucide, licença ISC).
- `assets/componentes/`: componentes React (indicadores, gráficos, medidores, busca, animações).
- `assets/codigo-telas/`: o código das telas originais, como referência.
- `assets/telas/`: imagens das telas originais.
- Menu lateral que recolhe, gaveta no celular, barra de cima e entrada animada (`assets/casca.js` para quem não usa React).
- `assets/vitrine/`: modo vitrine (CSS, comportamento, motor dos bonecos e demos extras).
- `assets/carteira/`: modo carteira (CSS e comportamento, sem dependências).
- `assets/garimpo/`: modo garimpo (CSS e comportamento, sem dependências).
- `references/`: padrões de composição, modos vitrine e carteira, mapa de ícones e índice de classes.
- `exemplos/`: financeiro, clientes, formulário, componentes, academia, vitrine, peças da vitrine e carteira. Abra no navegador; o botão **Tema** alterna claro e escuro. Os dados são fictícios e a fonte vem do Google Fonts.

O logo e o mascote do ZapFlow não fazem parte do pacote.

## Créditos e uso

Mantenha o aviso de licença ao copiar o CSS ou os componentes. Não use o nome nem o logo do ZapFlow no seu produto.
