# Prompt para o Claude Code — adicionar uma nova prova ao guia

> Cole o texto abaixo da linha no Claude Code, junto com o PDF da prova.
> Troque `ANO` pelo ano da prova e ajuste a data se souber.

---

## Contexto

Estou estudando para a P1 de Física IV (4323204, Escola Politécnica — USP). Nesta pasta existe
`index.html`: um guia de estudos de arquivo único (~795 KB), sem build, sem dependências locais.
Ele carrega KaTeX por CDN e monta a página inteira por JavaScript a partir de um array `TOPICS`.

Hoje ele contém as Listas 1 e 2 e as quatro P1 de 2022, 2023, 2024 e 2025, todas resolvidas.
**Quero adicionar a P1 de ANO, cujo PDF estou anexando.**

## A diferença importante: esta prova não tem gabarito

As quatro provas que já estão no guia vieram com gabarito oficial da disciplina. **Esta não.**
Você vai ter que resolver cada questão do zero. Isso muda três coisas, e elas não são negociáveis:

1. **Não escreva "Solução oficial".** As resoluções existentes abrem com
   `<span class="tag">Solução oficial</span>`. As suas devem abrir com
   `<span class="tag">Resolução — sem gabarito oficial</span>`.
2. **Verifique a física por fora, programaticamente.** Escreva um script (Python ou Node) que
   confira cada número que você afirmar, incluindo os que aparecem de passagem no meio do texto
   ("isso daria ≈ 2,8 mm", "com λ = 500 nm seria..."). Rode-o e me mostre a saída. Onde houver
   resultado simbólico, confira por um caminho independente — invariante, limite, análise
   dimensional, ou um segundo método que dê a mesma expressão.
3. **Sinalize o que for ambíguo.** Se um enunciado permitir mais de uma leitura (convenção de
   numeração de mínimos, ângulo medido da normal ou do plano, figura que você teve que
   interpretar), escolha a leitura mais provável, **declare a escolha no texto** e diga como o
   resultado mudaria na outra leitura. Não apresente um palpite como se fosse certeza.

Antes de resolver, leia as resoluções das provas que já estão no arquivo. Elas fixam as
convenções da disciplina — por exemplo: mínimo de interferência usa \(\left(m-\tfrac12\right)\)
com \(m\ge1\); em Bragg o ângulo é rasante, medido do plano; em filme fino conta-se salto de fase
reflexão por reflexão, nunca por fórmula decorada. Se a sua resposta contrariar uma convenção já
usada no arquivo, pare e me avise em vez de introduzir uma segunda convenção.

## Anatomia do arquivo

Tudo vive dentro de um único `<script>`. Localize por padrão, não por número de linha.

- `const r = String.raw;` — todo texto com LaTeX usa `r\`...\``.
- `const FIGURAS = { ... }` — figuras dos enunciados, PNG em base64 embutido.
- `const TOPICS = [ ... ]` — 6 tópicos, nesta ordem: `interferencia`, `difracao`, `relatividade`,
  `fotons`, `bohr`, `dualidade`. Cada um tem `id`, `icon`, `label`, `theory` e `exercises`.
- `const PROVA_NOTAS = { '2025': ..., '2024': ..., '2023': ..., '2022': ... }`
- `renderExamModule()` — monta o módulo "Provas P1 · resolvidas" varrendo `TOPICS` atrás de
  `exam:true` e agrupando por ano, mais recente primeiro. **Não mexa nessa função.** Se você
  inserir os exercícios corretamente, a prova nova aparece no módulo sozinha, no ano certo e na
  ordem certa das questões.

### Contrato do objeto de exercício

```js
{tag:'prova', exam:true, src:'P1 · ANO', num:'Questão 1', figs:["ANO-q1"],
  statement:r`...`,
  resolution:r`...`},
```

- `num` aceita as variações que as provas usam: `'Questão 1'`, `'Questão 1 (I)'`,
  `'Questão 1 (II)'`, `'Questão 2 (I e II)'`, `'Questão 1 (completa)'`. A ordenação do módulo
  entende todas.
- `figs` é opcional e só entra se a questão tiver figura.
- Dentro de `r\`...\`` **não pode haver crase nem `${`**. Isso quebra o template literal.

### Onde inserir cada questão

Uma questão vai para o tópico do seu assunto, **não** para um bloco da prova. Se uma questão tem
partes de assuntos diferentes (acontece: a Q1 de 2024 tem (I) difração e (II) interferência),
divida em duas entradas, uma em cada tópico, com `num` `'Questão 1 (I)'` e `'Questão 1 (II)'`.

Dentro do array `exercises` de cada tópico a ordem é: **exercícios de lista primeiro, depois as
provas em ordem cronológica crescente.** Insira a prova nova na posição cronológica correta —
se ANO < 2022, antes da entrada `src:'P1 · 2022'` daquele tópico; se ANO > 2025, no fim do array.

Acrescente também a linha correspondente em `PROVA_NOTAS`, no formato das existentes
(`'ANO': 'aplicada em DD de MÊS de ANO'`).

## Estilo das resoluções — não invente um novo

Abra duas resoluções existentes e use-as como molde: a **Questão 1 da P1 2022** (tópico
Interferência) e a **Questão 3 da P1 2025** (tópico Relatividade). O padrão é:

1. Abertura de 1–3 linhas dizendo **qual é a ideia central** ou onde está a armadilha da questão.
2. Um item por vez, com título em `<strong>`, na mesma letra do enunciado.
3. Passos numerados e explicados — *por que* aquele passo, não só a álgebra.
4. **Sanity check** ao fim de cada resultado: ordem de grandeza, limite conhecido, caso particular.
5. Caixa `Na prova` no fim, com 3–5 bullets de erro clássico e atalho.
6. Linha final `<strong>Resposta:</strong>` juntando todos os itens, quando forem 3 ou mais.

Classes de CSS disponíveis (já existem, não crie novas):

| classe | uso |
|---|---|
| `<span class="tag">` | selo no topo da resolução |
| `<div class="derive"><span class="derive-title">Dedução — ...</span><ol>...</ol></div>` | dedução passo a passo |
| `<div class="keyeq">\[ ... \]</div>` | equação-chave em destaque âmbar |
| `<div class="tips"><span class="tips-title">Na prova</span><ul>...</ul></div>` | caixa de dicas |
| `<div class="why">` | digressão do tipo "por que isso funciona" |
| `<p class="flag">` | alerta inline |
| `<table class="consts">` | tabelinha de valores |

Tom: direto, segunda pessoa, sem floreio. Explique a intuição física, não só a conta. Onde houver
um atalho que economiza tempo de prova, diga qual é.

### LaTeX

`\( \)` para inline, `\[ \]` para display. Renderizado por KaTeX depois do `renderAll()`.
Funcionam `\begin{cases}`, `\begin{aligned}`, `\boxed`, `\vec`, `\hat`, `\imath`, `\jmath`,
`\operatorname{sen}`, `\textbf`. **`\emph` não funciona** — para ênfase use `<em>` do lado de fora
da fórmula. Antes de terminar, rode uma checagem de `\(`/`\)` e `\[`/`\]` balanceados.

## Figuras

Se a prova tiver figuras, extraia e embuta — as outras quatro provas têm as delas. O caminho que
usei:

1. `pdftoppm -r 150 -png prova.pdf pag` para rasterizar as páginas.
2. Achar a região da figura detectando bandas horizontais de tinta na página: linhas de texto têm
   ~20–25 px de altura a 150 dpi; figura é um bloco contíguo bem mais alto. Ignore a moldura do
   cabeçalho na página 1 (fica em torno de y=108–302).
3. Recortar justo ao conteúdo com ~10 px de margem, limitar a largura a 820 px.
4. Quantizar: paleta adaptativa de 16 cores se a figura for só tons de cinza, 64 se tiver cor de
   verdade (teste: fração de pixels com saturação > 60 deve passar de 0,1%). Salvar PNG com
   `optimize=True`.
5. Adicionar em `FIGURAS` com a chave `'ANO-qN'`:
   `{w:LARGURA, h:ALTURA, cap:r\`legenda\`, src:'data:image/png;base64,...'}`
6. Referenciar com `figs:["ANO-qN"]` no exercício.

A legenda (`cap`) é uma frase descrevendo o que a figura mostra, com LaTeX se precisar nomear
variáveis. Uma questão pode ter mais de uma figura: `figs:["ANO-q2a","ANO-q2b"]`.

Verifique página por página se há figura e me diga quais questões não têm — é informação útil,
não omissão.

## Formulário

A última página da prova costuma trazer o formulário. Compare com o bloco `FORMULARIO` que já
existe no arquivo (seções: constantes, Lorentz, dilatação/contração, intervalo invariante, Doppler
e dinâmica, interferência e difração). **Se a prova nova trouxer alguma fórmula que não está lá,
acrescente**, e anote na nota de rodapé daquela seção em que anos ela apareceu — os formulários
variam entre anos, e saber o que pode *não* vir impresso é parte do estudo.

## Verificação antes de terminar

Não considere a tarefa pronta sem rodar estas checagens e me mostrar a saída:

1. **O JS ainda é válido.** Extraia o conteúdo do `<script>` e passe por `new Function(...)`.
2. **A página monta.** Escreva um shim mínimo de DOM em Node (`document.createElement`,
   `appendChild`, `classList`, `dataset`, `innerHTML`, `querySelectorAll`, `IntersectionObserver`
   e `getComputedStyle` de mentira) e execute `renderAll()`. Confira: as questões novas aparecem
   nos tópicos certos **e** no módulo, o bloco do ano novo tem cabeçalho e chip próprios, a
   contagem do rodapé subiu, e não há `id` duplicado.
3. **LaTeX balanceado** em todos os `statement`, `resolution` e `cap` novos.
4. **Base64 válido:** cada figura nova deve decodificar para um PNG com assinatura correta, e toda
   chave referenciada em `figs:` deve existir em `FIGURAS` (e vice-versa).
5. **Física conferida por script**, como pedi no começo.

## O que não fazer

- Não crie arquivos novos (nem CSS, nem JS, nem pasta de imagens). O guia é um arquivo só, e é
  assim de propósito: eu movo e compartilho ele inteiro.
- Não reescreva questões, teoria ou CSS que já existem. Só adicione.
- Não invente exercícios para "completar" a prova. Se o PDF tem 3 questões, entram 3.
- Não escreva "Solução oficial" em nada que você tenha resolvido sozinho.
- Não me entregue a resposta final sem ter rodado a verificação.

Ao terminar, me diga em poucas linhas: quais questões entraram e em que tópicos, quantas figuras,
quais resultados você teve **menos** confiança e por quê, e se alguma convenção da prova nova
divergiu das que já estavam no guia.
