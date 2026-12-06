## **1. O que é um sistema operacional?**

Um sistema operacional (SO) é o conjunto de programas que coordena o funcionamento do computador e oferece serviços para os aplicativos e para quem usa a máquina.

O sistema operacional ajuda a organizar recursos como o processador, a memória, os arquivos e os dispositivos conectados. Por exemplo, quando você abre um editor de texto e toca uma música ao mesmo tempo, o sistema coordena o uso do processador e da memória para que os dois programas possam funcionar.

Os aplicativos normalmente não controlam o hardware diretamente. Eles solicitam serviços ao sistema operacional, que decide como atender a essas solicitações. Isso ajuda a evitar que cada programa precise conhecer os detalhes de cada modelo de processador, disco ou teclado.

O sistema operacional também inclui diferentes componentes. Um dos mais importantes é o **kernel** (núcleo), que gerencia recursos essenciais e faz a comunicação entre os programas e o hardware. Há também programas e serviços que oferecem funcionalidades como interface gráfica, gerenciamento de arquivos e ferramentas de configuração.

> **Em resumo:** o sistema operacional organiza os recursos do computador e fornece uma base para que programas e usuários interajam com a máquina.

## **2. Unix, Windows e Linux**

**Windows** e **Linux** são nomes associados a sistemas usados em computadores, mas há uma diferença importante: tecnicamente, Linux é o nome do kernel. Uma distribuição Linux combina esse kernel com outros programas e ferramentas para formar um sistema utilizável.

Existem várias distribuições, como Debian, Arch e Fedora. Elas podem escolher diferentes programas, interfaces, ferramentas de configuração e formas de instalar e atualizar softwares. Por isso, duas distribuições podem usar o mesmo kernel Linux e ainda oferecer experiências diferentes.

**Unix** é uma família de sistemas operacionais e também uma influência importante na história da computação. Linux não é Unix, mas é considerado **Unix-like**: foi criado separadamente e compartilha ideias e características comuns a sistemas Unix, como o uso de ferramentas de linha de comando e uma organização hierárquica de arquivos.

Windows e Linux também diferem em quem desenvolve e distribui seus componentes, nas licenças e nas ferramentas disponíveis. Mas não é correto dizer que um deles só pode ser usado por interface gráfica ou que o outro exige terminal: ambos oferecem diferentes formas de interação, dependendo do sistema e da configuração.

> **Uma distinção útil:** Linux é o kernel; uma distribuição Linux reúne o kernel e outros componentes para formar um sistema completo.

## 3. O que acontece quando ligamos o computador?

Ao apertar o botão de ligar, o sistema operacional ainda não está em execução. Primeiro, o computador precisa iniciar componentes básicos e localizar o sistema que deve carregar.

Uma visão simplificada do processo é:

1. O computador recebe energia e inicia o firmware.
2. O firmware verifica e inicializa componentes essenciais.
3. O firmware procura um dispositivo de inicialização, como um SSD ou pendrive.
4. Um carregador de inicialização (bootloader) encontra e inicia o kernel.
5. O kernel começa a gerenciar o hardware e inicia os demais componentes do sistema.

Essa sequência é chamada de **processo de inicialização**, ou _boot_. Os detalhes podem variar de acordo com o computador e o sistema instalado.

## 4. O que são BIOS, EFI e UEFI?

**Firmware** é um tipo de software associado diretamente a um dispositivo. No computador, o firmware da placa-mãe é executado antes do sistema operacional e participa da inicialização da máquina.

**BIOS** significa _Basic Input/Output System_. É o nome associado ao firmware tradicional dos computadores. Em máquinas modernas, geralmente encontramos **UEFI** (_Unified Extensible Firmware Interface_), uma especificação mais recente para a interface entre o firmware e o processo de inicialização.

**EFI** (_Extensible Firmware Interface_) foi uma especificação anterior que serviu de base para a UEFI. Por isso, os termos EFI e UEFI aparecem frequentemente juntos, especialmente quando se fala sobre a partição de sistema usada para iniciar computadores modernos.

No dia a dia, as pessoas ainda podem chamar a tela de configuração do firmware de “BIOS”, mesmo quando o computador utiliza UEFI.

> **Importante:** BIOS/UEFI não é o sistema operacional. O firmware prepara o computador para iniciar; depois, o bootloader e o kernel participam da inicialização do sistema.
