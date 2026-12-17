# 📝 Histórico de versões

[← Voltar ao início](README.pt.md) · [English](CHANGELOG.md) · **Português** · [Español](CHANGELOG.es.md)

Tudo o que mudou no **menu** (`BOOT.ISO`), no **firmware NGCD** (loader + MCU) e nas **ferramentas** (página web e `generate_usb.py`), da versão mais nova para a mais antiga.

- [Menu 1.3.2](#-menu-boot---132)
- [Menu 1.3.1](#-menu-boot---131)
- [Menu 1.3](#-menu-boot---13)
- [Menu 1.2](#-menu-boot---12)
- [Menu — 1.1](#-menu--11)
- [Menu — 1.0](#-menu--10)
- [Menu — antes da 1.0 (versões 0.x)](#-menu--antes-da-10-versões-0x)
- [Firmware NGCD](#-firmware-ngcd)
- [Ferramentas (página, generate_usb.py)](#-ferramentas-página-generate_usbpy)

---

## 🚀 Menu (BOOT) - 1.3.2

*Filtro por tipo de jogo. O firmware é o mesmo da 1.3.*

- **Filtro por tipo**: no filtro (SELECT), a coluna da direita ganhou **TIPO**, com Oficial, Conversão, Homebrew e Port (e Demo, Hack e Protótipo, se houver). Dá para marcar mais de um. Só aparece quando o cartão tem jogos de mais de um tipo.
- **De onde vem o tipo**: do gamelist (`Type=`). Se o jogo não estiver no gamelist, da etiqueta no nome da pasta, como (Homebrew), (Port) ou (Conversion). Sem nenhum dos dois, conta como Oficial.
- **Sobre**: mostra Menu 1.3.2.

### 🌐 Página e generate_usb.py
- **Tipo de cada jogo**: a página e o generate_usb.py gravam o tipo na lista do cartão. Grave o cartão de novo para o filtro por tipo usar o gamelist.
- **Gamelist**: tipo dos 159 jogos (114 Oficial, 26 Conversão, 12 Homebrew, 7 Port), texto novo do The King of Dragons (port do Teo Tormo) e a região que faltava em 8 jogos.

### 🧩 Firmware
- **Sem mudança**: loader NGCD 14, MCU NGCD 00.15, CPLD 00.03 (os mesmos da 1.3).

---

## 🚀 Menu (BOOT) - 1.3.1

*Correções do menu, da página e do generate_usb.py. O firmware é o mesmo da 1.3.*

- **Capas: troca de página**: a página anterior não aparece mais com as cores trocadas, e a troca não tem mais chuvisco. As capas trocam de 2 em 2.
- **Capas: Favoritos**: ao tirar um jogo dos Favoritos, as páginas seguintes não mostram mais capas da lista antiga.
- **Menu em espanhol ou inglês**: um vídeo de prévia grande podia apagar os textos do idioma. Corrigido.
- **Sobre**: mostra Menu 1.3.1.

### 🌐 Página e generate_usb.py
- **Tudo em .ngcd**: o menu vai sempre para .ngcd/boot (antes a página podia criar a pasta .boot na raiz). Pastas antigas na raiz (.boot, .config, .media, .wad, .roms, _BOOT) vão para .ngcd na hora de gravar. As opções ficam sempre em .ngcd/config. Na raiz ficam só os jogos e o .WAD.
- **generate_usb.py**: as listas missing_*.txt ficam em .ngcd quando a pasta de mídias é o próprio cartão.
- **Textos de jogos novos**: Cadillacs and Dinosaurs, Final Fight e Street Fighter II Champion Edition (ports do Teo Tormo).
- **Aviso do firmware**: só instale o firmware NGCD com o SD Loader já no firmware oficial 0.11 (MCU 00.11, CPLD 00.03).

### 🧩 Firmware
- **Sem mudança**: loader NGCD 14, MCU NGCD 00.15, CPLD 00.03 (os mesmos da 1.3).

---

## 🚀 Menu (BOOT) - 1.3

*As mudanças do próprio menu (o `BOOT.ISO`). O loader e o MCU novos estão em [Firmware](#-firmware-ngcd).*

- **Pasta única .ngcd**: tudo o que é do menu fica numa pasta só no cartão (.ngcd): menu, opções, capas, saves, DIPs, BIOS e WADs. Ao ligar, o menu leva as pastas antigas para lá sozinho. Na raiz ficam só os jogos.
- **Saves no cartão em .ngcd/saves**: o gerenciador de armazenamento e o backup da memória gravam lá. Os .SAV que estavam na raiz vão sozinhos.
- **Assistente de configuração**: na primeira vez (e uma vez para quem atualiza) escolhe idioma, exibição dos jogos, música, efeitos e fundo. Também em Opções > Geral.
- **Teste do Dispositivo em linguagem simples**: uma linha por assunto em verde, amarelo ou vermelho, e o que fazer. C mostra os detalhes.
- **Teste de controle com os 2 controles**: números 1 e 2 embaixo do controle: o 1 acende branco, o 2 acende preto.
- **Aviso de cartão quase cheio**: abaixo de 100 MB livres, ao ligar e no Teste do Dispositivo.
- **Informações do SD Loader**: mostra a versão do menu e o espaço do cartão numa linha (livre / total).
- **Sobre**: mostra Menu 1.3.

### ⚡ Melhorias
- **Gravação segura**: opções, favoritos, recentes e estatísticas são gravados num arquivo temporário e só trocados no fim. Se faltar luz no meio, o arquivo antigo continua (precisa do MCU 00.15).
- **Tudo em texto**: os botões de baixo, as janelas e os nomes da tela principal deixaram de ser imagem. As traduções ficam num arquivo à parte, o que prepara outros idiomas.
- **Página e generate_usb.py**: gravam tudo em .ngcd e levam as pastas antigas do cartão para lá.

### 🐛 Bugs corrigidos
- **Lista guardada em cartão quase cheio**: não era gravada (sobrava o ngcdgames.tmp) e o menu dava uma travadinha. Agora o menu espera o SD Loader terminar.
- **Capa, tela ou vídeo que falta no cartão**: o menu travava quando a lista dizia que o arquivo existia e ele não estava no cartão.
- **Espaço livre abaixo de 1 GB**: aparecia arredondado errado (204 MB como 0.1 GB). Agora aparece em MB.

---

## 🚀 Menu (BOOT) - 1.2

*As mudanças do próprio menu (o `BOOT.ISO`). O MCU novo está em [Firmware](#-firmware-ngcd).*

- **Capa padrão nova**: o jogo sem capa mostra um painel escuro com uma linha dourada e o nome ou a sigla do jogo (AOF3, KOF98), centralizado, em todas as exibições. Sai o CD em fundo branco.
- **Pular por letra**: Cima/Baixo vão para a letra anterior/próxima no Carrossel, Carrossel FX, Vitrine e Faixa; na Lista, Esquerda volta uma letra.
- **Vitrine e Faixa**: a descrição rola sozinha quando não cabe (espera uns 3 segundos).
- **Sobre**: mostra Menu 1.2.

### ⚡ Melhorias
- **Capas**: avançar e voltar de página na hora (a página anterior e a seguinte já ficam prontas).
- **Carrossel e Carrossel FX**: a capa do centro e a vizinha são preparadas antes; trocam na hora ao andar.
- **Salvar mais rápido**: grava só o arquivo que mudou (opções, favoritos ou estatísticas), e não os quatro sempre.
- **Voltar com B**: sai da lista na hora; a gravação acontece já na tela principal.
- **Opções**: fecham direto para o menu principal.
- **Carrossel FX**: sem o espelho embaixo da capa.

### 🐛 Bugs corrigidos
- **Reinício ou tela de erro ao abrir as Opções**: depois de usar a exibição Capas.
- **Capinha do Último jogo**: com um pedaço de outra capa embaixo.
- **Capas**: a terceira página aparecia embaralhada.
- **Carrossel**: borda vermelha cortada do lado direito e retângulo preto atrás da capa do centro.
- **Carrossel FX**: o nome do jogo ficava na tela por um instante ao deslizar.
- **WAD de atualização**: depois de instalado, sai da raiz sozinho para a pasta .wad (o console não pisca mais verde a cada ligada).
- **LED**: as cores estavam trocadas.

---

## 🚀 Menu (BOOT) — 1.1

*As mudanças do próprio menu (o `BOOT.ISO`). O menu dentro do jogo (Cheats e DIPs) é do **loader** — veja [Firmware](#-firmware-ngcd).*

- 🔄 **"Ler o SD de novo" com barra de progresso, como no 3DO.** Abre um pop-up com a barra enquanto lê os jogos do cartão e termina com a lista guardada e a contagem.
- 🗂️ **Lista de jogos guardada.** O menu guarda a lista lida do cartão (`.config/ngcdgames.ode`) e, na próxima vez, carrega rápido sem reler tudo. Opção **Ler ao ligar**: Sim, Só se houver novos, ou Não.
- 🧪 **Teste do Dispositivo, como no 3DO.** Confere as versões, o cartão e a lista guardada, e salva um `ngcddiag.txt` no cartão.
- ⭐ **Favoritos, Recentes e Estatísticas vazios** mostram um aviso em pop-up, em vez de abrir uma lista vazia.
- Contagem no singular (**"1 jogo"** em vez de "1 jogos"); tela de carregamento sem o chuviscado.
- **Sobre** mostra **Menu 1.1**.

### 🐛 Bugs corrigidos
- **Lista guardada em 0 bytes.** Se o "Ler o SD de novo" fosse interrompido no meio (controle sem pilha, queda de energia, erro do cartão), o `ngcdgames.ode` ficava zerado e o menu travava no boot seguinte. Agora a lista é gravada num arquivo temporário e só substitui a definitiva quando está inteira; uma lista zerada ou corrompida é apagada e refeita sozinha.

### 🌐 Página (index.html)
- O cabeçalho mostra as versões novas: **menu 1.1** e **loader NGCD 13** (o "No cartão" também passa a reconhecer o loader 13).
- As **Novidades** da página trazem a lista da 1.1 nos 3 idiomas.

---

## 🚀 Menu — 1.0

Primeira versão pública. Reúne tudo o que foi feito nas versões de desenvolvimento (0.x), descritas abaixo, e acrescenta:

- 📊 **Barras do SD e da NVRAM redesenhadas.** O nome na letra do menu com sombra, o trilho escuro com o usado em cor (azul no SD, amarelo na NVRAM) e o espaço livre alinhado à direita, com as letras mais juntas.
- 🌙 **Protetor de tela como no 3DO**: o nosso logo e cada console, **um de cada vez**, passeando pela tela escura; a cada 2 batidas na borda troca de imagem. Os textos e as barras do menu não aparecem mais por cima.
- 📜 **Nome comprido rola até o fim**: com o MCU NGCD 00.12 o menu lê o nome inteiro da pasta (até 63 letras; antes parava na 25ª) e o título do gamelist inteiro (antes parava na 31ª).
- 💿 **Capa padrão com os cantos arredondados**, como as capas de verdade.
- 🎞️ **Carrossel FX mais fluido**: lê antes as capas para o lado em que você está andando, 2 passos à frente.
- **Drive de CD**: saiu a opção "Iniciar pelo drive de CD" das Opções; a caixa **CD** do menu principal já faz isso.
- 🖼️ **Mídias nos jogos com nome de pasta comprido**: capas, telas, vídeos e textos aparecem também quando a pasta tem mais de 25 letras (como os nomes do Redump). Antes o menu só achava as mídias de pastas com até 25 letras. Grave o cartão de novo pela página ou pelo `generate_usb.py`.
- 🔧 **Ajustes do teste no console**: barras do SD e da NVRAM mais compridas, com o número mais espaçado e a unidade (G, M, K) um pouco à direita; teste de controle com o rodapé padrão (**SEGURE Ⓑ PARA SAIR**); informações do SD Loader começando no topo, com o número de série na mesma linha dos outros itens; aba **CONSOLE** no gerenciador de armazenamento; protetor de tela sem pedaços sumindo enquanto o menu ainda carregava capas ou vídeo.
- **Sobre** mostra **Menu 1.00**, o firmware do loader, o MCU e o CPLD.

O que a 1.0 tem, em resumo: 6 modos de exibição (Lista, Capas, Carrossel, Carrossel FX, Vitrine e Faixa), prévia em vídeo, capas e telas em pacote, favoritos, recentes e estatísticas, filtro por gênero e país, ficha de cada jogo em 3 idiomas, gerenciador de saves, caixa CD para o drive de CD, extração da BIOS, atualização do firmware pelo console, 10 músicas, 10 fundos e protetor de tela.

---

## 🧪 Menu — antes da 1.0 (versões 0.x)

As versões de desenvolvimento, da mais nova para a mais antiga.

### 📦 0.70 — Capas em pacote e Carrossel FX deslizando

**Capas e telas em pacote**
- 📦 **Todas as capas num arquivo só** (`.media/covers/cover.pak`, com os 5 tamanhos de cada jogo) e as telas em outro (`.media/screenshots/screenshots.pak`). O menu abre o pacote uma vez e vai direto à imagem, em vez de procurar cada arquivo numa pasta com centenas deles.
- Imagem fora do pacote, ou cartão sem pacote: o menu usa os arquivos soltos.
- Na página, *Mídias → Cartão*: **Formato das capas e telas: PAK ou Individual**. Ao trocar de formato, a página converte o que já está no cartão.

**Carrossel FX**
- 🎞️ **As capas deslizam ao andar**: cada uma vai da sua posição para a da vizinha, girando e mudando de tamanho.
- **Bem mais rápido**: as contas de multiplicar e dividir do menu passaram a usar as instruções do próprio processador (o menu inteiro ficou mais leve), cada capa só muda de tamanho e posição a cada quadro, e a capa grande do vizinho já fica na memória.
- A capa padrão (jogo sem capa) também fica virada para o centro, com reflexo.
- Corrigidos: uma faixa de outra capa embaixo do reflexo (só no console) e a barra do topo e o rodapé cortados do lado direito.

### 📦 0.63 — Correções do teste no console
- Carrossel FX não trava mais ao entrar sem as capas de 96.
- Vitrine e Faixa sem os pontinhos na descrição; Faixa sem meia capa por cima da capa padrão.
- Botões do rodapé mais juntos, para caber na TV.

### 📦 0.62 — Carrossel FX, Vitrine e Faixa
- 🖼️ **Três modos de exibição novos**: **Carrossel FX** (capas dos lados viradas para o centro, em trapézio, com reflexo no chão), **Vitrine** (capa grande, ficha e a descrição inteira com rolagem) e **Faixa** (tela e dados em cima, fileira de capas embaixo).
- **Carrossel com as capas de dentro maiores** (96, entre a de fora e a do centro), numa capa nova de 16 paletas.
- Rodapé de Jogos com **C FAV**, **D INFO** e o botão **SELECT FILTRO**; SELECT ou START abrem o filtro.

### 📦 0.59 a 0.61 — Filtro, extração da BIOS e menu em módulos
- 🔎 **Filtro** por gênero e país, com caixinhas `[ ]`/`[X]`, quantos jogos passam e os botões **A MARCAR**, **B OK**, **C LIMPAR**.
- 💾 **Extrair ROM**: o console copia a própria BIOS (512 KB) para `.roms/` (ex. `frontload_japao.bin`), sem duplicar.
- 🧩 **Menu em módulos**: Opções, saves, drive de CD, filtro e os modos novos só são lidos quando abrem. A memória fixa do menu ganhou ~68 KB livres.
- Os atalhos do loader (A+B+C+D com START/SELECT) não saem mais do menu sem querer.
- Lista com Vídeo: jogo sem vídeo mostra "Sem vídeo".
- Medidor de tempo do CD na faixa de informações da lista.
- A pasta dos firmwares instalados passou a ser `.wad`.

### 📦 0.52 a 0.58 — Cartão no padrão ODE
- 🗂️ **Tudo no padrão ODE**: o menu em `.boot`, as mídias em `.media`, as opções, favoritos, recentes, estatísticas e a lista de jogos em `.config` (`ngcd*.ode`, texto, uma opção por linha), os saves em `.saves`.
- **Mídias fora do `BOOT.ISO`**: o menu ficou pequeno e as capas são lidas direto do cartão, pelo nome do jogo.
- **Vídeo da lista sem travar**: lido aos poucos, começa assim que o primeiro quadro chega.
- **Capas guardadas na memória** e as vizinhas lidas com o controle parado.
- **Topo como no 3DO**: logo no meio, barras do SD e da NVRAM, bandeira da região.
- Opções novas: Barra do SD, Barra da NVRAM e Bandeira (mostrar/esconder).
- Carrossel com a moldura por fora da capa e tamanhos em degraus (48, 64, 128).
- O firmware já instalado não é regravado a cada vez que liga.

### 📦 0.31 a 0.45 — Caixa do jogo nova e Carrossel
- 🎠 **Carrossel**: capa grande de 128 × 128 no centro e duas de cada lado.
- **Info dos jogos**: sobre a mídia ou abaixo dela; tela e vídeo em 4:3.
- **Fim dos riscos ao carregar** capa, tela e vídeo: as cores só são gravadas enquanto a TV não desenha.
- A imagem anterior fica na caixa até a nova estar pronta.
- **Protetor de tela** com os dois consoles e o logo; bandeira da região no topo.
- Vezes jogado na barra de baixo.
- **Espaço do cartão SD** com o MCU NGCD 00.12.

### 📦 0.21 a 0.30 — Caixa CD, saves e leitura silenciosa
- 💿 **Caixa CD** na tela principal, com o disco girando: inicia o CD que está no leitor.
- 💾 **Gerenciador de armazenamento**: console e cartão SD, copiar, restaurar e apagar saves; backup da memória inteira.
- 🤫 **Leitura silenciosa**: o cartão só é lido enquanto a TV não desenha (sem chuvisco na imagem).
- **Sem piscadas**: cada tela é montada por trás e aparece inteira.
- **Nome oficial dos jogos** (Título ou Pasta).
- Faixas translúcidas na capa (transparência de 0 a 100%), capinha do último jogo, Sobre e Agradecimentos.

### 📦 0.1 a 0.20 — A base
- **0.20** — Janela padrão para perguntas, andamento e resultado; drive de CD, modo desenvolvedor, Debug DIPs e medidor de tempo.
- **0.17** — 🎵 10 músicas de fundo, com volume e Aleatória; vídeo começando mais rápido.
- **0.15 e 0.16** — Modo Capas (grade); Opções em sanfona; Letras para o menu todo.
- **0.10 a 0.14** — 🎬 Vídeo na lista; capas com brilho; descrição com margens e troca de jogo.
- **0.7 a 0.9** — Sons, 9 fundos de tela, faixas de ano/país e estrela/gênero; 3 idiomas e os dados de cada jogo; 16 arranjos da tela principal; estrela com efeito ao favoritar.
- **0.4 a 0.6** — ⭐ Favoritos, recentes e estatísticas; teste de controle, ajuste de imagem, acentos; informações do console e do SD Loader; capas e telas.
- **0.1 a 0.3** — A primeira versão: tela principal, lista de jogos e a fonte do padrão ODE; o loader carrega o menu sozinho ao ligar; opções e saves no cartão; região, logo e LEDs do loader.

---

## 🧩 Firmware NGCD

O firmware vem num `.WAD` com três partes: o **loader** (o remendo da BIOS do console), o **MCU** (o programa do microcontrolador do SD Loader) e o **CPLD**. Veja a explicação no [README](README.pt.md#-o-que-tem-no-firmware-wad-loader-mcu-e-cpld).

### NGCD 14 + MCU 00.15 (loader NGCD 14 · MCU NGCD 00.15 · CPLD 00.03)

**🎮 Loader NGCD 14**, o que mudou:
- Procura o menu em **`.ngcd/boot`** (cartões antigos continuam funcionando).
- Os DIPs por jogo ficam em **`.ngcd/dips`**.

**⚙️ MCU NGCD 00.15**, o que mudou:
- Reconhece o menu em `.ngcd/boot`.
- Refaz a lista de jogos depois de mover ou apagar uma pasta.
- Trocar um arquivo por outro na mesma pasta ficou rápido (é o que a gravação segura do menu usa).

**🧩 CPLD 00.03**: sem mudança (o original).

Com o firmware antigo (loader 13 / MCU 00.14) o menu 1.3 funciona: leva opções, mídias, ROMs, WADs e saves para `.ngcd`; o menu e os DIPs vão para `.ngcd` depois de atualizar o firmware.

### NGCD 13 + MCU 00.14 (loader NGCD 13 · MCU NGCD 00.14 · CPLD 00.03)

**⚙️ MCU NGCD 00.14**, o que mudou nesta versão:
- **Abre arquivos mais rápido**: lembra a pasta em uso e não percorre a raiz do cartão a cada arquivo. Salvar as opções e ler capas seguidas ficou mais leve, principalmente em cartões com muitos jogos.

**🎮 Loader NGCD 13**: sem mudança na 1.2.

**🧩 CPLD 00.03**: sem mudança (o original).

### NGCD 13 (loader NGCD 13 · MCU NGCD 00.12 · CPLD 00.03)

**🎮 Loader NGCD 13** — o que mudou nesta versão:
- **Menu dentro do jogo (In-Game Menu)**: o loader desenha, sobre o jogo pausado, o menu com **Cheats** (liga e desliga na hora em que você marca) e os **DIP switches** daquele jogo, usando a camada de texto do console, **no formato visual do ODE** e **traduzido** em português, espanhol e inglês.
- **DIPs guardados por jogo**: a escolha dos DIP switches fica salva na pasta `.dips` (um arquivo por jogo, pelo NGH) e volta sozinha na próxima vez. Salva em silêncio, só o que mudou.
- A tela do SD Loader mostra a versão como **NGCD 00.13**.

**⚙️ MCU NGCD 00.12** — **sem mudança no 1.1.** É o nosso MCU **00.12** do lançamento 1.0 (os comandos de arquivo, o *seek* e o espaço do cartão SD; a versão do furrtek é a **00.11**). As novidades do MCU 00.12 estão no changelog da **1.0**, logo abaixo.

**🧩 CPLD 00.03** — sem mudança (o original).

### NGCD 00.12 (loader NGCD 12 · MCU NGCD 00.12 · CPLD 00.03)

**⚙️ MCU NGCD 00.12 — o nosso MCU.** Partimos do **00.11** do furrtek e criamos o **00.12**, que adiciona:
- 📁 **Comandos de arquivo** para o menu: abrir, ler em qualquer ponto (*seek*), gravar, listar pastas, criar pastas, apagar e renomear.
- 📊 **Espaço do cartão SD** (total e livre).
- É o que permite as mídias em `.media`, os pacotes de capas, as opções em `.config`, o gerenciador de saves, a extração da BIOS e a atualização pelo menu. Compatível com tudo o que o MCU 00.11 fazia.

**Loader NGCD 12**
- ⏳ **Os jogos voltam a mostrar a tela de loading padrão do Neo Geo CD** quando abertos pelo menu NGCD (como no firmware original). Só o próprio menu carrega sem ela.
- 🎮 **"Quit game" no menu do jogo volta ao menu NGCD** (o `BOOT.ISO`), e não mais à lista de pastas do SD Loader. No modo de segurança continua no menu do SD Loader.
- A tela do SD Loader mostra a versão como **NGCD 00.12**.
- 🚀 **Carrega o menu NGCD sozinho ao ligar**, da pasta `.boot` (ou `_BOOT`, nos cartões antigos).
- 🛟 **Modo de segurança**: segurando A, B, C ou D ao ligar, vai direto ao menu original do SD Loader.
- **Tela de aviso** quando o cartão não tem o menu: **A** = menu do SD Loader, **C** = atualizar pelo `.WAD` da raiz.
- **Leitura silenciosa** a pedido do menu (sem chuvisco ao ler o cartão).
- LED com a opção **Desligado**.
- Região, animação ao ligar e LEDs escolhidos no menu valem já no próximo jogo.

---

## 🛠️ Ferramentas (página, generate_usb.py)

### 📅 Novembro de 2026 (menu 1.0)
- **Página**: o cabeçalho mostra a versão do menu (1.0) e do firmware, a desta página e a do cartão alinhadas.
- **Página — Renomear**: 5 padrões de nome (simples, americano, original, compacto e Redump completo), lista separada em identificados, confirmar versão e não identificados, escolha da versão pela busca no Redump, e o `.bat` não sobrescreve nada que já exista.
- **Página — Mídias → Textos**: **Copiar** (Sim/Não) e **Idioma dos textos** (o do menu ou outro). Textos dos jogos também em inglês e espanhol, com os nomes do Redump como apelidos.
- **Página — Renomear**: cada pasta diz em palavras o que acontece com ela (achada no Redump, com o que sai do nome letra a letra; várias versões para escolher; fora da lista; nada muda).
- **Página**: aviso na tela inicial quando há pastas renomeadas ou novas desde a última gravação — o menu só mostra as capas delas depois de **Gravar** de novo.
- **Página — ODE**: boot e WAD iguais aos do cartão já vêm marcados como **Não** (outros, **Sim**).
- **Página e `generate_usb.py`**: os arquivos soltos da `.media` usam o nome da pasta cortado em 31 letras, o mesmo do pak e da lista (o SD Loader só abre caminhos de até 59 letras).
- **Página e `generate_usb.py`**: **Formato das capas e telas: PAK ou Individual**, com a conversão do que já está no cartão (`--individual` no gerador).

### 📅 Novembro de 2026 (menus 0.52 a 0.63)
- **`generate_usb.py` refeito no esquema da página** (`.boot`, `.media`, `.config`) e agora **acerta os discos** para o SD Loader: `.chd` (chdman), `.nrg`, `.img` + `.ccd`, `.iso`/`.img`/`.bin` sem `.cue`, `.iso` + mp3/ogg/flac (as faixas viram `.wav`), `.zip`/`.7z`, jogo solto na raiz e `.cue` com TAB.
- A página **só copia** o menu e o firmware da pasta do kit, e só quando mudaram; gravar de novo não regrava o que já está no cartão.
- A página copia o menu para `.boot` e avisa quando o console ainda está com o loader antigo.
- Capas de 96 de 16 paletas para o Carrossel, criadas também para as capas que já estão no cartão.

### 📅 Novembro de 2026 (menus 0.6 a 0.30)
- **Página web** que grava o cartão inteiro: Passo a passo, Como usar, Manual, Novidades, Renomear pastas, Procurar o jogo (para o jogo sem capa), aviso de nomes com mais de 25 letras e de mais de 200 jogos, ouvir as músicas do menu.
- **`generate_usb.py`**: capas, telas, vídeos e textos dos jogos, com o assistente em passos.
