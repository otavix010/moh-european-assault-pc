<h1 align="center">Medal of Honor: European Assault — port nativo para PC</h1>

<p align="center"><i>Medal of Honor: European Assault (PS2, europeu e americano): port nativo para PC por recompilação estática (PS2Recomp). Gera a partir da sua ISO. Em desenvolvimento.</i></p>

<p align="center">
  <a href="https://github.com/otavix010/moh-european-assault-pc/commits/main"><img alt="Última atualização" src="https://img.shields.io/github/last-commit/otavix010/moh-european-assault-pc?label=%C3%BAltima%20atualiza%C3%A7%C3%A3o"></a>
  <a href="https://github.com/otavix010/otavix-launcher/releases/latest"><img alt="Baixar o Otavix Launcher" src="https://img.shields.io/badge/Otavix%20Launcher-baixar-b00020"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%2F11-0078d4">
  <img alt="Linux / SteamOS: beta" src="https://img.shields.io/badge/Linux%20%2F%20SteamOS-beta-e0a000">
</p>

<p align="center">
  <a href="#o-que-é">O que é</a> ·
  <a href="#estado-atual-em-desenvolvimento">Estado atual: em desenvolvimento</a> ·
  <a href="#plataformas">Plataformas</a> ·
  <a href="#requisitos">Requisitos</a> ·
  <a href="#desempenho-medido">Desempenho</a> ·
  <a href="#como-gerar">Como gerar</a> ·
  <a href="#perguntas-frequentes">Perguntas frequentes</a> ·
  <a href="#como-funciona">Como funciona</a> ·
  <a href="#licença-e-créditos">Licença e créditos</a> ·
  <a href="#english-summary">English</a>
</p>

> **Projeto de fãs, sem fins lucrativos.** *Medal of Honor* é marca registrada da Electronic Arts; este projeto não tem relação com a Electronic Arts. Este repositório **não contém o jogo**: você precisa da **sua própria cópia** do DVD (a versão europeia, **SLES-53332**).

> [!IMPORTANT]
> **Para jogar, baixe o [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).** Ele baixa este port, pede a sua ISO, gera o jogo no seu PC e o mantém atualizado. Para relatar um problema ou pedir algo, use **"Reportar problema"** na página do jogo no launcher: o relatório já vai com o log e as configurações, e é por ele que as correções saem mais rápido.
>
> **To play, download the [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).** It downloads this port, asks for your ISO, makes the game on your PC and keeps it updated. To report a problem or ask for something, use **"Report a problem"** on the game's page in the launcher: the report carries the log and the settings, and that is how fixes come out fastest.

[English summary below](#english-summary)

## O que é

Um port **nativo** do *Medal of Honor: European Assault* (PlayStation 2, 2005) para Windows. Não é um emulador: o código do jogo é **traduzido para C++ e compilado** para x86-64 (recompilação estática), com o motor PS2 próprio do projeto (Otavix).

Como o código do jogo não pode ser distribuído, **o seu PC gera e compila a parte do jogo a partir da sua ISO**. Um comando só faz tudo.

## Estado atual: em desenvolvimento

Jogável nos nossos testes com o motor 0.1.39: passa pelos menus e entra na primeira fase com imagem e som, e o save state salva e carrega. Ainda em desenvolvimento: não jogamos a campanha inteira e o desempenho ainda não foi medido.

## Plataformas

| | **Windows** | **Linux / SteamOS** |
|---|---|---|
| Situação | **em desenvolvimento** (este port) | **beta** (pelo Proton) |
| Como jogar | pelo launcher, ou `gerar.cmd` e `jogar.cmd` | pelo launcher (versão Linux), ou `scripts/linux/gerar.sh --iso <sua ISO>` e `jogar.sh` |

## Requisitos

- **Windows 10/11 64 bits**, com o **Visual Studio 2022 Build Tools** (C++ e CMake; o comando está em [Como gerar](#como-gerar)). O launcher confere isso para você.
- A **sua ISO** do *Medal of Honor: European Assault*, na versão europeia (**SLES-53332**) ou americana (**SLUS-21199**, inclusive a Greatest Hits). O gerador confere o executável e, se não bater, diz se é outra edição (outra região ou versão) ou o mesmo disco com o executável modificado.
- **Memória:** o gerador usa uns 3 GB de RAM por compilação em paralelo e escolhe o paralelismo pela memória livre; com pouca RAM funciona, só demora mais.
- **Disco:** alguns GB livres para os arquivos do disco, o código traduzido e a compilação (um jogo desta família usa uns 5 GB; o seu pode variar com o tamanho do disco).
- **AVX2 não é obrigatório**: o gerador detecta a CPU e usa as bibliotecas AVX2 ou SSE4.

## Desempenho medido

FPS de jogo, no motor publicado, sem a resolução interna (1x). **Só colocamos o que foi medido**; as demais máquinas ainda não foram testadas com este jogo.

| Máquina | CPU | GPU | FPS |
|---|---|---|---|
| **PC 1** | Ryzen 7 9800X3D | RTX 5080 | ainda não medido |
| **PC 2** | Core i5-11400F | RX 9060 XT | não medido |
| **Notebook** | Core i5-10300H (4/8) | GTX 1650 | não medido |
| **Portátil** | Legion Go S (Linux) | Radeon 780M | roda pelo Proton (gerado do zero, jogado, save state salva e carrega); FPS ainda não medido |

## Problemas conhecidos

- Nas versões anteriores do port, o jogo **ficava sem imagem** (tela preta) e **travava ao entrar na fase**. Os dois problemas foram corrigidos nesta versão (motor 0.1.39 e `jogo.json`); se ainda acontecer com você, use "Reportar problema" no launcher.
- Servem a **versão europeia** (SLES-53332) e a **americana** (SLUS-21199), que têm o mesmo executável do jogo; outras regiões e versões são recusadas pelo gerador, com o motivo.

## Como gerar

### Pelo Otavix Launcher

O [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest) lista este port como **em desenvolvimento**: ele baixa o port, pede a ISO, gera o jogo e abre.

### À mão

**1. O que você precisa ter:** a sua cópia do *Medal of Honor: European Assault* **europeu** (SLES-53332, "Medal of Honor - European Assault (Europe) (En,Nl,Sv,Da)") ou **americano** (SLUS-21199, "Medal of Honor - European Assault (USA)") como imagem **.iso** do DVD. O gerador confere o executável do jogo pelo hash: outras versões não servem, porque o mapa de funções é o desse executável (o mesmo nas duas).

**2. Instale as ferramentas (uma vez só)**, num terminal:
```
winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.CMake.Project --includeRecommended"
```
O resto o gerador baixa sozinho: o motor do port (pacote pronto, conferido pelo SHA-256) e o FFmpeg (LGPL). Não precisa de Python nem de Git.

**3. Baixe este repositório** (botão *Code > Download ZIP*, ou `git clone`) e extraia numa pasta **sem espaços no caminho**, por exemplo `C:\moh-european-assault-pc`. Deixe uns 5 GB livres nesse disco (os arquivos do disco, o código traduzido e a compilação).

**4. Clique duas vezes em `gerar.cmd`** e escolha a ISO. Ele:
- confere a ISO e extrai os arquivos do disco para `trabalho\disc`;
- baixa o motor do port (pacote pronto, conferido pelo SHA-256);
- traduz o código do jogo para C++ (só no seu PC);
- compila o código do jogo (de 5 a 30 minutos, conforme o PC; precisa de 16 GB de RAM ou mais).

**5. Jogue com `jogar.cmd`.** O jogo lê os arquivos de `trabalho\disc` e a ISO no lugar onde ela estava na geração (se mudar a ISO de lugar, rode `gerar.cmd -RefazerDe 2`).

Depois de atualizar o port, `gerar.cmd -RefazerDe 3` baixa o motor novo, retraduz e recompila sem extrair o disco de novo.

## Perguntas frequentes

**Este repositório tem o jogo?** Não. Você precisa da sua própria cópia do DVD; o gerador monta o port no seu PC a partir da sua ISO.

**Roda no Linux ou no SteamOS?** Sim, em beta, pelo Proton. Use o GE-Proton (testado: GE-Proton 11; outros Proton podem funcionar, mas não foram testados), instalado na Steam, e abra a Steam uma vez; depois use o launcher (versão Linux) ou gere com `scripts/linux/gerar.sh --iso <sua ISO>` e jogue com `jogar.sh`. Na primeira vez o gerador baixa as ferramentas de compilação (o LLVM e o SDK do Windows); quem já gerou um port do *God of War: Ascension* ou de PSP não baixa de novo. Testamos num portátil com Linux (Legion Go S): gera do zero, joga e o save state salva e carrega.

**O gerador disse "executável modificado" ou "edição diferente". E agora?** "Edição diferente" é outra região ou versão do disco; "executável modificado" é o mesmo disco com um executável alterado (patch, tradução, hack ou outra tiragem). Use uma cópia original sem modificações (SLES-53332 ou SLUS-21199).

**Saiu uma atualização do port. O que faço?** Atualize pelo launcher e gere de novo (`gerar.cmd -RefazerDe 3` à mão): ele baixa o motor novo, retraduz e recompila sem extrair o disco de novo.

**Onde relato um problema?** No launcher, em **"Reportar problema"** na página do jogo.

## Como funciona

- **O motor** (tradutor MIPS R5900 → C++ e runtime: GS, VU1, DMA, IOP, áudio SPU2, cartão de memória) é próprio do projeto e vem pronto (bibliotecas compiladas); o seu PC só traduz e compila o código do jogo.
- **O mapa de funções** (`jogo\ghidra_funcoes.csv`) veio de uma análise com o [Ghidra](https://ghidra-sre.org/) e a extensão ghidra-emotionengine-reloaded: são só endereços e nomes, nada do código do jogo. `jogo\entradas_extra.txt` lista funções chamadas só por ponteiro e alvos de tabelas de salto que a análise não marcou, e `jogo\stubs_extra.txt` as funções trocadas por respostas fixas (por exemplo, vídeos pulados por enquanto).

## Licença e créditos

- **O nosso código** (`gerar.ps1`, `gerar.cmd`, `ferramentas\`): [MIT](LICENSE); os avisos do motor e de marcas estão em [AVISOS.md](AVISOS.md).
- **O motor do port** (pacote `otx-motor-ps2`, baixado pronto pelo gerador) não é coberto pela licença MIT; os avisos de terceiros dele (raylib e glfw: zlib; FFmpeg: LGPL, DLLs à parte) estão no `TERCEIROS.txt` do pacote.
- *Medal of Honor* é marca registrada da Electronic Arts. Este é um projeto de fãs, sem fins lucrativos, sem relação com a Electronic Arts nem endossado por elas.

**Como é feito:** o Otavix é um projeto de fãs, sem fins lucrativos, desenvolvido com a ajuda de assistentes de IA (Claude, da Anthropic), que escrevem e testam boa parte do código sob a direção do autor. Cada versão passa por testes antes de ser publicada, e os reports dos jogadores entram no mesmo ciclo.

## English summary

A **native PC port** of *Medal of Honor: European Assault* (PlayStation 2, 2005) made by **static recompilation** with the project's own PS2 engine. **Work in progress**, playable in our tests with engine 0.1.39 (menus, first level, save states).

**Platforms:** Windows 10/11, and Linux / SteamOS in beta through Proton (tested with GE-Proton 11; other Proton versions may work but were not tested; install it in Steam, then use the Linux launcher or `scripts/linux/gerar.sh --iso <your ISO>` and `jogar.sh`). Performance is listed only where we measured it (see the table above); machines not listed are not measured yet. **Easiest: the [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).**

**Bring your own game**: no game code or data here, only the function map (addresses) and translation settings. You need the **European** release (SLES-53332, Redump "Medal of Honor - European Assault (Europe) (En,Nl,Sv,Da)") or the **US** release (SLUS-21199, Redump "Medal of Honor - European Assault (USA)"; same game executable) as an **.iso**. Install Visual Studio 2022 Build Tools with C++ and CMake (commands above), download this repository to a path without spaces, double-click **`gerar.cmd`** (it checks your ISO, extracts the disc files, downloads the prebuilt engine package (no Git needed), translates the game code on your PC and builds it, in 5 to 30 minutes), then play with **`jogar.cmd`**.

License: our scripts are MIT; the engine package is not covered by it, and its third-party notices are in its `TERCEIROS.txt`. *Medal of Honor* is a trademark of Electronic Arts; this is a non-commercial fan project, not affiliated with or endorsed by Electronic Arts.

**How it is made:** Otavix is a non-profit fan project developed with the help of AI assistants (Anthropic's Claude), which write and test much of the code under the author's direction. Every release is tested before it is published, and player reports feed the same loop.
