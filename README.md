# Comunicação de crise contra FDIA em Smart Grids

Apresentação final da disciplina **Gerência de Projetos** (IFAL, Campus Maceió), em HTML, CSS e JavaScript puros, num único arquivo (`index.html`). Não precisa de build nem de dependências.

**Projeto:** Plano de comunicação de crise e gestão de stakeholders contra ataques de injeção de dados falsos (FDIA) em redes elétricas inteligentes.

**Equipe:** Andrey Joshua Guerreiro Araújo · Carlos Henrique Roque Ferreira · Maryane Santos de Oliveira · Thomas Gabriel Martins Pinheiro

## Como usar

Abra o `index.html` no navegador ou publique no GitHub Pages (veja abaixo).

| Tecla | Ação |
|---|---|
| `→` ou `Espaço` | Próximo slide (ou próximo passo da animação) |
| `←` | Voltar |
| `T` | Sumário (pular para um slide) |
| `N` | Mostrar ou ocultar a **fala** do apresentador |
| `F` | Tela cheia |
| `Home` / `End` | Primeiro / último slide |

Também funciona com toque (deslize) e com o endereço `#N` (por exemplo, `.../#6` abre o slide 6).

No canto superior direito de cada slide aparece **quem fala** e o **tempo previsto**. A fala completa de cada slide está no atributo `data-notes` e aparece com a tecla `N`.

## Publicar no GitHub Pages

1. Crie um repositório e envie `index.html` e `README.md` para a branch `main`.
2. Em **Settings → Pages**, em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Aguarde um minuto. O endereço será `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

As fontes (Space Grotesk e Inter) vêm do Google Fonts. Sem internet, o navegador usa uma fonte padrão e o layout continua funcionando.

## Conteúdo (15 slides, cerca de 15 minutos)

| # | Slide | Quem fala |
|---|---|---|
| 1 | Capa | Andrey |
| 2 | O problema | Andrey |
| 3 | Objetivo e escopo | Andrey |
| 4 | Artigos e decisões | Carlos |
| 5 | O cenário | Carlos |
| 6 | Stakeholders e matriz poder × interesse | Maryane |
| 7 | Fases e gatilhos | Maryane |
| 8 | Porta-vozes, canais e fluxo de aprovação | Maryane |
| 9 | Mensagens-modelo | Carlos |
| 10 | Gestão do projeto | Thomas |
| 11 | Planejado × realizado | Thomas |
| 12 | Ferramenta colaborativa (Trello) | Thomas |
| 13 | Resultados e indicadores | Thomas |
| 14 | Limitações e recomendações | Andrey |
| 15 | Conclusão e lições aprendidas | Andrey |

## Como editar

- **Texto de um slide:** procure o bloco `<section class="slide ...">` correspondente no `index.html`.
- **Fala e responsável:** atributos `data-notes`, `data-who` e `data-time` da `<section>`.
- **Passos de animação:** elementos com a classe `step` aparecem um a um a cada avanço (slides 5 e 15).
- **Cores:** variáveis CSS no início do arquivo (`:root`).
