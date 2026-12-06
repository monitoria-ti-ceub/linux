## 1. Interface gráfica

A **interface gráfica**, ou GUI (_Graphical User Interface_), permite interagir com o computador por meio de elementos visuais, como janelas, ícones, menus, botões e ponteiro do mouse.

Por exemplo, para abrir uma pasta, você pode clicar nela em um gerenciador de arquivos. Essa ação visual corresponde a operações que o sistema realiza com arquivos e diretórios.

A interface gráfica é uma forma de interagir com o sistema operacional, mas não é o sistema operacional inteiro. Em muitas distribuições Linux, ela pode ser instalada, removida ou substituída sem trocar o kernel.

### Ambientes de desktop e gerenciadores de janelas

No Linux existem diferentes componentes gráficos, que podem ser combinados de formas variadas:

- Um **ambiente de desktop** reúne componentes para oferecer uma experiência gráfica completa — normalmente inclui painel, menus, configurações e aplicativos. Exemplos: GNOME, KDE Plasma, Xfce, LXQt e Cinnamon.
- Um **gerenciador de janelas** organiza e controla as janelas abertas: posição, tamanho, foco e atalhos. Em algumas configurações, ele é usado junto a outros componentes; em outras, faz parte de uma experiência mais completa.

Alguns projetos, como Hyprland e Niri, oferecem ambientes gráficos baseados em Wayland com gerenciamento de janelas em mosaico. Eles não são equivalentes a ambientes completos como GNOME ou KDE Plasma, embora possam ser usados para montar uma experiência de desktop.

As opções variam em aparência, recursos, consumo de recursos e formas de interação. Também é possível usar um sistema Linux sem interface gráfica, por exemplo, em muitos servidores que são administrados remotamente.

> **Importante:** usar Linux não significa necessariamente usar uma interface gráfica específica. A distribuição e a configuração escolhidas determinam quais componentes gráficos estão disponíveis.

## 2. Terminal

Um **terminal** é um programa que oferece uma interface textual para interagir com o sistema. Nele, você digita comandos e lê os resultados apresentados como texto.

Por exemplo, o comando `pwd` mostra o diretório em que você está. Já `ls` lista arquivos e diretórios. Em vez de escolher uma ação em um menu, você escreve instruções de forma explícita.

O terminal é útil para tarefas repetitivas, automação, administração remota e diagnóstico. Também permite combinar ferramentas para realizar operações mais complexas. Porém, é importante entender os comandos antes de executá-los: alguns podem modificar ou apagar arquivos.

## 3. Terminal, shell e prompt

Esses três termos estão relacionados, mas significam coisas diferentes:

- **Terminal:** a janela ou programa que mostra a interface textual e recebe o que você digita.
- **Shell:** o programa que interpreta os comandos e solicita ao sistema que os execute. Bash e Zsh são exemplos de shells.
- **Prompt:** o texto ou símbolo que aparece quando o shell está pronto para receber um comando.

Por exemplo, em um prompt como:

```text
iseiko@ryujin:~$
```

