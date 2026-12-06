## 1. Arquivos, diretórios e filesystem

Um **arquivo** é uma unidade de informação identificada por um nome e localizada em algum lugar do sistema. Pode conter um documento, uma imagem, um programa, uma configuração ou outros dados.

Um **diretório** é um local usado para organizar arquivos e outros diretórios. Diretórios também são chamados informalmente de pastas. Por exemplo, um diretório `documentos/` pode conter arquivos de texto e outros diretórios, como `escola/` ou `trabalho.md`.

O **sistema de arquivos** é o conjunto de mecanismos e estruturas que permite ao sistema operacional organizar, localizar, ler e gravar dados em um dispositivo de armazenamento, como um SSD, HD ou pendrive. Sistemas de arquivos conhecidos incluem ext4, Btrfs, XFS e FAT32.

É útil distinguir dois conceitos relacionados:

- **Filesystem**: como os dados são armazenados e organizados em um dispositivo.
- **Hierarquia de diretórios**: como os arquivos e diretórios são apresentados e organizados para o usuário.

Nesta aula, o foco principal é a hierarquia de diretórios do Linux e a forma de indicar a localização dos arquivos.

## 2. A hierarquia de diretórios do Linux

No Linux, os diretórios são organizados em uma estrutura em forma de árvore. Essa árvore começa em um diretório especial chamado **root**, representado por uma barra:

```text
/
```

Todos os demais diretórios e arquivos estão dentro dessa raiz, direta ou indiretamente. Uma estrutura simplificada pode ser representada assim:

```text
/
├── home/
│   ├── iseiko/
│   │   ├── Music/
│   │   └── Pictures/
│   │       ├── gatinhos.png
│   │       └── mais\ gatinhos/
│   └── gathddu/
│       └── miau/
├── etc/
├── usr/
├── var/
├── tmp/
└── root/
```

Nesse exemplo, `iseiko` e `gathddu` ficam dentro de `/home`. O diretório `Music` fica dentro do diretório pessoal de `iseiko`.

Essa organização é hierárquica: cada diretório, com exceção da raiz `/`, está dentro de outro diretório. A raiz não tem um diretório “acima” dela.

### 2.1 Diretórios importantes

A tabela abaixo apresenta alguns diretórios que você encontrará com frequência. O conteúdo exato pode variar conforme a distribuição Linux e a configuração do sistema.

| Diretório | Uso comum                                                                                                    |
| --------- | ------------------------------------------------------------------------------------------------------------ |
| `/`       | Raiz da hierarquia de diretórios. Todos os caminhos absolutos começam aqui.                                  |
| `/home`   | Contém os diretórios pessoais da maioria dos usuários comuns.                                                |
| `/root`   | Diretório pessoal do usuário administrador chamado `root`.                                                   |
| `/etc`    | Contém muitos arquivos de configuração do sistema e de serviços.                                             |
| `/var`    | Guarda dados que mudam durante o uso, como logs e filas de serviços.                                         |
| `/tmp`    | Usado por programas para arquivos temporários. O conteúdo pode ser removido pelo sistema.                    |
| `/usr`    | Contém muitos programas, bibliotecas e outros recursos usados pelo sistema.                                  |
| `/bin`    | Contém comandos essenciais em muitos sistemas; em algumas distribuições, pode ser um link para `/usr/bin`.   |
| `/dev`    | Apresenta arquivos especiais usados para interagir com dispositivos.                                         |
| `/proc`   | Apresenta informações sobre processos e sobre o kernel. Seu conteúdo é fornecido dinamicamente pelo sistema. |
| `/boot`   | Contém arquivos necessários para iniciar o sistema, como arquivos do kernel e do bootloader.                 |
| `/mnt`    | Usado frequentemente como ponto de montagem.                                                                 |
| `/media`  | Usado por muitas distribuições para montar mídias removíveis, como pendrives.                                |

Não é necessário memorizar todos esses diretórios de uma vez. O mais importante é entender que cada um tem uma finalidade e que os arquivos do sistema não ficam todos misturados com os arquivos pessoais dos usuários.

### 2.2 `/`, `/root` e `/home` não são a mesma coisa

A semelhança entre os nomes pode causar confusão:

- `/` é a **raiz da árvore** de diretórios.
- `/root` é o diretório pessoal do usuário administrador `root`.
- `/home` contém os diretórios pessoais dos usuários comuns, como `/home/gathddu`.

O usuário `root` também não é a mesma coisa que o diretório `/`. `root` é o nome da conta com o máximo privilégio; `/` é o início da hierarquia de diretórios.

### 2.3 Como discos e dispositivos aparecem na árvore

No Windows, é comum encontrar unidades com letras, como `C:\` e `D:\`. No Linux, discos e partições podem ser conectados à árvore de diretórios em locais chamados **pontos de montagem**.

Por exemplo, um pendrive pode aparecer dentro de `/media/gathddu/USB`. Nesse caso, seus arquivos são acessados pela mesma hierarquia de diretórios usada para os demais arquivos.

Isso não significa que o computador tenha apenas um disco. Significa que os dispositivos de armazenamento são apresentados em uma estrutura unificada.

## 3. Caminhos

Um **caminho** indica a localização de um arquivo ou diretório dentro da hierarquia.

Por exemplo:

```text
/home/iseiko/Pictures/gatinhos.png
```

Esse caminho indica o arquivo `gatinhos.png`, está dentro do diretório `Pictures`, dentro do diretório pessoal de `iseiko`, dentro de `/home`.

No Linux, a barra `/` separa os nomes dos diretórios em um caminho. A barra no começo do caminho também indica que ele começa na raiz.

## 4. Caminhos absolutos

Um **caminho absoluto** descreve a localização a partir da raiz `/`.

Exemplos:

```text
/home/iseiko/Pictures/gatinhos.png
/etc/hosts
/var/log
```

Para descobrir em qual diretório você está, use:

```bash
pwd
```

`pwd` significa _print working directory_ e mostra o caminho absoluto do diretório atual.

Para acessar um diretório usando um caminho absoluto:

```bash
cd /etc
```

O comando `cd` significa _change directory_ e altera o diretório atual do shell.

Você pode conferir a mudança com:

```bash
pwd
```

O resultado deverá indicar:

```text
/etc
```

## 5. Caminhos relativos

Um **caminho relativo** é interpretado a partir do diretório atual.

Suponha que o diretório atual seja:

```text
/home/iseiko
```

A partir desse local, o caminho abaixo indica o diretório `Pictures`:

```text
Pictures
```

O shell interpreta esse caminho como:

```text
/home/iseiko/Pictures
```

Para entrar nesse diretório:

```bash
cd Pictures
```

Caminhos relativos costumam ser mais curtos quando você já está próximo do destino. Porém, seu significado depende do diretório atual. O mesmo caminho relativo pode apontar para locais diferentes se você começar de diretórios diferentes.

## 6. Os símbolos `.` e `..`

Em caminhos, há dois símbolos úteis:

- `.` representa o diretório atual;
- `..` representa o diretório pai, ou seja, o diretório que contém o atual.

Se você estiver em `/home/iseiko/Documents`, poderá usar:

```bash
cd ..
```

Isso leva ao diretório pai:

```text
/home/iseiko
```

Para indicar o diretório `Pictures`, que também fica dentro de `/home/iseiko`, você pode escrever:

```bash
cd ../Pictures
```

Esse caminho significa: suba um nível a partir do diretório atual e entre em `Pictures`.

Também é possível usar `.` explicitamente. Por exemplo:

```bash
cd ./Documents
```

Isso indica o diretório `Documents` dentro do diretório atual. Na maioria dos casos, `cd Documents` é suficiente.

## 7. O diretório pessoal e o símbolo `~`

Em shells comuns, como Bash, o símbolo `~` é uma abreviação para o diretório pessoal do usuário atual.

Por exemplo:

```bash
cd ~
```

leva ao diretório pessoal. O caminho completo pode ser algo como `/home/iseiko`.

Também é possível usar `~` para indicar um local dentro do diretório pessoal:

```bash
cd ~/Documents
```

Esse comando acessa o diretório `Documents` dentro da pasta pessoal.

O símbolo `~` é interpretado pelo shell como uma conveniência. Ele não substitui a raiz `/` e não significa o mesmo que `/home`.

## 8. Navegando pelo terminal

Os comandos a seguir ajudam a explorar a estrutura de diretórios.

### Mostrar o diretório atual

```bash
pwd
```

### Listar arquivos e diretórios

```bash
ls
```

Para incluir também arquivos ocultos e mostrar detalhes:

```bash
ls -la
```

No Linux, nomes que começam com `.` são normalmente tratados como ocultos por ferramentas como `ls`. Por exemplo, `.config` pode ser um diretório de configuração do usuário.

### Entrar em um diretório

```bash
cd Documents
```

Esse exemplo usa um caminho relativo, interpretado a partir do diretório atual.

### Ir para um local pelo caminho completo

```bash
cd /etc
```

Esse exemplo usa um caminho absoluto.

### Voltar ao diretório anterior na hierarquia

```bash
cd ..
```

Esse comando sobe um nível na hierarquia.

### Voltar ao diretório em que estava anteriormente (Não segue hierarquia)

```bash
cd -
```

Se você estava em `~/Documents` e foi para `~/Pictures`, ao usar esse comando você será levado de volta para `~/Documents` e não para `~/`

### Voltar ao diretório pessoal

```bash
cd
```

Em shells comuns, executar `cd` sem indicar outro destino leva ao diretório pessoal. Também é possível escrever:

```bash
cd ~
```

## 9. Nomes de arquivos e espaços

No Linux, letras maiúsculas e minúsculas são interpretados como diferentes. Assim, estes podem ser nomes distintos:

```text
Relatorio.txt
relatorio.txt
RELATORIO.txt
```

Espaços também podem fazer parte dos nomes. Se um caminho contém espaços, coloque-o entre aspas:

```bash
cd "Meus Documentos"
```

Outra possibilidade é usar uma barra invertida antes de cada espaço:

```bash
cd Meus\ Documentos
```

As aspas costumam ser mais fáceis de ler, especialmente em caminhos longos.

No Linux, a barra `/` é usada para separar diretórios. Isso é diferente do caminho tradicional do Windows, que costuma usar a barra invertida `\`, como em `C:\Users\gathddu`.

## 10. Exemplos: caminho absoluto e relativo

Imagine a seguinte estrutura:

```text
/home/iseiko/
├── Documents/
│   └── aula.txt
└── Pictures/
    └── gatinhos.png
```

O caminho absoluto para `aula.txt` é:

```text
/home/iseiko/Documents/aula.txt
```

Se o diretório atual for `/home/iseiko`, o caminho relativo para o mesmo arquivo é:

```text
Documents/aula.txt
```

Se o diretório atual for `/home/iseiko/Pictures`, você pode voltar para `iseiko` e depois acessar o arquivo com:

```text
../Documents/aula.txt
```

Os três caminhos apontam para o mesmo arquivo, mas os caminhos relativos dependem do local atual.

## 11. Prática guiada

Os comandos abaixo criam uma pequena estrutura de diretórios dentro do seu diretório pessoal. Eles não exigem privilégios administrativos.

Crie os diretórios:

```bash
mkdir -p ~/laboratorio/documentos
mkdir -p ~/laboratorio/imagens
```

Entre no diretório criado:

```bash
cd ~/laboratorio
```

Confira sua localização:

```bash
pwd
```

Liste o conteúdo:

```bash
ls
```

Entre em `documentos` usando um caminho relativo:

```bash
cd documentos
```

Confira a localização e retorne um nível:

```bash
pwd
cd ..
pwd
```

Agora entre em `imagens` usando um caminho relativo:

```bash
cd imagens
pwd
```

Por fim, acesse `documentos` usando um caminho absoluto:

```bash
cd ~/laboratorio/documentos
pwd
```

Essa prática mostra que `pwd` informa o diretório atual e que `cd` aceita tanto caminhos absolutos quanto relativos.

## 12. Cuidados ao trabalhar com caminhos

Antes de executar um comando que altera ou remove arquivos:

1. Confira seu diretório atual com `pwd`.
2. Leia o caminho usado no comando e confirme a localização de destino.
3. Verifique os nomes com `ls` quando tiver dúvida.
4. Tome cuidado com caminhos relativos, pois eles dependem do diretório atual.
5. Evite executar comandos administrativos sem entender o que fazem.

Um caminho escrito incorretamente pode fazer com que você consulte ou altere um local diferente do pretendido. Esse cuidado é especialmente importante ao administrar o sistema ou trabalhar com arquivos fora do seu diretório pessoal.
