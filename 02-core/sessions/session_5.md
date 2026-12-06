# Session V

## **16. Shell**

O shell não é apenas para digitar comandos, ele é o programa que interpreta o que escrevemos e organiza o ambiente no qual esses comandos serão executados. No dia a dia, tratamos o shell e o terminal como se fossem a mesma coisa, mas eles cumprem papéis diferentes. O terminal é a interface textual, o shell é o interpretador.

Ou seja, uma linha digitada não vai do teclado pra um programa. O shell reconhece o nome do comando, separa os argumentos, interpreta as expressões e prepara a execução. O terminal apresenta essa interação e o shell que dá significado à linha.

O shell também é um ambiente. Ele guarda variáveis, conhece o diretório atual, sabe em quais diretórios procurar executáveis, entende operadores de redirecionamento, consegue substituir expressões, expandir padrões e combinar instruções. O shell não é apenas uma forma alternativa de usar o computador, ele é um ambiente programável de interação com o sistema.

Esse ambiente continua existindo entre um comando e outro. Quando usamos `cd`, o diretório atual muda para as próximas operações. Quando definimos uma variável, o seu valor pode ser consultado nas próximas linhas. Duas sessões no mesmo computador podem trabalhar em diretórios diferentes, ter variáveis diferentes e encontrar programar diferentes pro mesmo nome.

### Antes do Comando

Em uma linha como `ls /home`, `/home` é um argumento: uma informação entregue ao comando pra indicar o que listar. Já em `ls "$HOME"`, o shell vai substituir `$HOME` pelo valor da variável e entregar esse caminho ao `ls`.

Há comandos internos, implementados pelo shell, e programas externos, iniciados por ele. No Bash, `cd` é interno porque precisamos mudar o diretório da sessão em que continuaremos trabalhando. Se um programa separado mudasse o próprio diretório, isso não mudaria o diretório do shell que o iniciou. `ls` costuma ser um programa externo.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.12)" radius="md" padding={3} width="100%" align="center">
    **Você digita `ls`**
    <text color="secondary" size="xs">Entrada do usuário</text>
  </box>

  <icon name="arrow-down" color="secondary" size="lg"/>

  <box background="rgba(16,185,129,0.12)" radius="md" padding={3} width="100%" align="center">
    **Shell (Bash)**
    <text color="secondary" size="xs">Interpreta o comando e identifica como executá-lo</text>
  </box>

  <icon name="arrow-down" color="secondary" size="lg"/>

  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
        **Comando interno**
        <text color="secondary" size="xs" textAlign="center">Executado pelo próprio Bash</text>
      </box>
    </grid-item>

    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
        **Programa externo**
        <text color="secondary" size="xs" textAlign="center">Outro executável é iniciado</text>
      </box>
    </grid-item>
  </grid>

  <text color="secondary" size="xs">Dois caminhos possíveis para executar um comando.</text>
</box>