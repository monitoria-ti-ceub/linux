# Session V

## **16. Shell**

O shell não é apenas para digitar comandos, ele é o programa que interpreta o que escrevemos e organiza o ambiente no qual esses comandos serão executados. No dia a dia, tratamos o shell e o terminal como se fossem a mesma coisa, mas eles cumprem papéis diferentes. O terminal é a interface textual, o shell é o interpretador.

Ou seja, uma linha digitada não vai do teclado pra um programa. O shell reconhece o nome do comando, separa os argumentos, interpreta as expressões e prepara a execução. O terminal apresenta essa interação e o shell que dá significado à linha.

O shell também é um ambiente. Ele guarda variáveis, conhece o diretório atual, sabe em quais diretórios procurar executáveis, entende operadores de redirecionamento, consegue substituir expressões, expandir padrões e combinar instruções. O shell não é apenas uma forma alternativa de usar o computador, ele é um ambiente programável de interação com o sistema.

Esse ambiente continua existindo entre um comando e outro. Quando usamos `cd`, o diretório atual muda para as próximas operações. Quando definimos uma variável, o seu valor pode ser consultado nas próximas linhas. Duas sessões no mesmo computador podem trabalhar em diretórios diferentes, ter variáveis diferentes e encontrar programar diferentes pro mesmo nome.

### Antes do Comando

Em uma linha como `ls /home`, `/home` é um argumento: uma informação entregue ao comando pra indicar o que listar. Já em `ls "$HOME"`, o shell vai substituir `$HOME` pelo valor da variável e entregar esse caminho ao `ls`.

Há comandos internos, implementados pelo shell, e programas externos, iniciados por ele. No Bash, `cd` é interno porque precisamos mudar o diretório da sessão em que continuaremos trabalhando. Se um programa separado mudasse o próprio diretório, isso não mudaria o diretório do shell que o iniciou. `ls` costuma ser um programa externo.

<svg xmlns="http://www.w3.org/2000/svg" width="800" height="570" viewBox="0 0 800 570" role="img" aria-labelledby="t d">
  <title id="t">Como o shell executa um comando</title>
  <desc id="d">O usuário digita ls. O Bash interpreta o comando e verifica se é um comando interno. Se for, o próprio Bash o executa. Se não for, ele procura o programa no PATH e inicia um novo processo.</desc>
  <style>
    .sans { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif; }
    .mono { font-family: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace; }
    .text   { fill: #1f2328; }
    .muted  { fill: #59636e; }
    .card   { fill: #f6f8fa; stroke: #d1d9e0; stroke-width: 1; }
    .card-a { fill: #f6f8fa; stroke: #0969da; stroke-width: 1.5; }
    .term   { fill: #ffffff; stroke: #d1d9e0; stroke-width: 1; }
    .pill   { fill: #ffffff; stroke: #d1d9e0; stroke-width: 1; }
    .chip   { fill: #ffffff; stroke: #d1d9e0; stroke-width: 1; }
    .chip-a { fill: #ddf4ff; stroke: #0969da; stroke-width: 1; }
    .blue   { fill: #0969da; }
    .green  { fill: #1a7f37; }
    .tag-g  { fill: #dafbe1; }
    .tag-b  { fill: #ddf4ff; }
    .line   { fill: none; stroke: #8c959f; stroke-width: 1.5; }
    .line-a { fill: none; stroke: #0969da; stroke-width: 2; }
    .head   { fill: #8c959f; }
    .head-a { fill: #0969da; }
    .dot    { fill: #d1d9e0; }

    @media (prefers-color-scheme: dark) {
      .text   { fill: #f0f6fc; }
      .muted  { fill: #9198a1; }
      .card   { fill: #151b23; stroke: #3d444d; }
      .card-a { fill: #151b23; stroke: #4493f8; }
      .term   { fill: #0d1117; stroke: #3d444d; }
      .pill   { fill: #0d1117; stroke: #3d444d; }
      .chip   { fill: #0d1117; stroke: #3d444d; }
      .chip-a { fill: #121d2f; stroke: #4493f8; }
      .blue   { fill: #4493f8; }
      .green  { fill: #3fb950; }
      .tag-g  { fill: #12261e; }
      .tag-b  { fill: #121d2f; }
      .line   { stroke: #656c76; }
      .line-a { stroke: #4493f8; }
      .head   { fill: #656c76; }
      .head-a { fill: #4493f8; }
      .dot    { fill: #3d444d; }
    }
  </style>

  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0 L10 5 L0 10 z" class="head"/>
    </marker>
    <marker id="arrow-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0 0 L10 5 L0 10 z" class="head-a"/>
    </marker>
  </defs>

  <text x="400" y="26" text-anchor="middle" class="sans muted" font-size="11" font-weight="600" letter-spacing="1.2">ENTRADA DO USUÁRIO</text>
  <rect x="290" y="38" width="220" height="56" rx="10" class="term"/>
  <circle cx="308" cy="52" r="3.5" class="dot"/>
  <circle cx="320" cy="52" r="3.5" class="dot"/>
  <circle cx="332" cy="52" r="3.5" class="dot"/>
  <text x="400" y="79" text-anchor="middle" class="mono" font-size="20">
    <tspan class="muted">$</tspan><tspan dx="8" class="blue" font-weight="600">ls</tspan>
  </text>

  <path d="M400 94 V134" class="line-a" marker-end="url(#arrow-a)"/>

  <rect x="220" y="140" width="360" height="88" rx="12" class="card"/>
  <text x="400" y="176" text-anchor="middle" class="sans text" font-size="18" font-weight="600">Shell (Bash)</text>
  <text x="400" y="202" text-anchor="middle" class="sans muted" font-size="13.5">Interpreta o comando e identifica como executá-lo</text>

  <path d="M400 228 V256" class="line-a"/>
  <rect x="298" y="256" width="204" height="30" rx="15" class="pill"/>
  <text x="400" y="276" text-anchor="middle" class="sans text" font-size="13">É um comando interno?</text>

  <path d="M400 300 Q400 310 390 310 H214 Q200 310 200 324 V350" class="line" stroke-dasharray="5 4" marker-end="url(#arrow)"/>
  <path d="M400 286 V300 Q400 310 410 310 H586 Q600 310 600 324 V350" class="line-a" marker-end="url(#arrow-a)"/>
  <text x="300" y="302" text-anchor="middle" class="sans muted" font-size="12">sim</text>
  <text x="500" y="302" text-anchor="middle" class="sans blue" font-size="12" font-weight="600">não</text>

  <rect x="50" y="356" width="300" height="170" rx="12" class="card"/>
  <rect x="74" y="378" width="68" height="22" rx="11" class="tag-g"/>
  <text x="108" y="393" text-anchor="middle" class="sans green" font-size="10.5" font-weight="700" letter-spacing="0.8">BUILTIN</text>
  <text x="74" y="430" class="sans text" font-size="17" font-weight="600">Comando interno</text>
  <text x="74" y="454" class="sans muted" font-size="13.5">Executado pelo próprio Bash,</text>
  <text x="74" y="473" class="sans muted" font-size="13.5">sem criar um novo processo.</text>
  <rect x="74" y="488" width="36" height="24" rx="6" class="chip"/>
  <text x="92" y="505" text-anchor="middle" class="mono text" font-size="13">cd</text>
  <rect x="118" y="488" width="52" height="24" rx="6" class="chip"/>
  <text x="144" y="505" text-anchor="middle" class="mono text" font-size="13">echo</text>
  <rect x="178" y="488" width="68" height="24" rx="6" class="chip"/>
  <text x="212" y="505" text-anchor="middle" class="mono text" font-size="13">export</text>

  <rect x="450" y="356" width="300" height="170" rx="12" class="card-a"/>
  <rect x="474" y="378" width="92" height="22" rx="11" class="tag-b"/>
  <text x="520" y="393" text-anchor="middle" class="sans blue" font-size="10.5" font-weight="700" letter-spacing="0.8">EXECUTÁVEL</text>
  <text x="474" y="430" class="sans text" font-size="17" font-weight="600">Programa externo</text>
  <text x="474" y="454" class="sans muted" font-size="13.5">Outro executável é localizado</text>
  <text x="474" y="473" class="sans muted" font-size="13.5">no PATH e iniciado.</text>
  <rect x="474" y="488" width="36" height="24" rx="6" class="chip-a"/>
  <text x="492" y="505" text-anchor="middle" class="mono blue" font-size="13" font-weight="600">ls</text>
  <rect x="518" y="488" width="52" height="24" rx="6" class="chip"/>
  <text x="544" y="505" text-anchor="middle" class="mono text" font-size="13">grep</text>
  <rect x="578" y="488" width="44" height="24" rx="6" class="chip"/>
  <text x="600" y="505" text-anchor="middle" class="mono text" font-size="13">cat</text>

  <text x="400" y="556" text-anchor="middle" class="sans muted" font-size="13">Dois caminhos possíveis para executar um comando.</text>
</svg>