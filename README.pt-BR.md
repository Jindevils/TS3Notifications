<h1 align="center">TS3Notifications</h1>

<p align="center">
  <b>Uma gaveta de notificações para The Sims 3.</b><br>
  Todos os avisos do jogo numa lista só, para você nunca mais perder nenhum.
</p>

<p align="center">
  🇺🇸 <a href="README.md">English</a> · 🇧🇷 <b>Português</b>
</p>

> **Situação:** em desenvolvimento. Os arquivos do mod ainda não estão disponíveis; esta página mostra o que ele faz.

<p align="center">
  <img src="docs/gaveta.png" width="420" alt="Gaveta de notificações">
</p>

## O que faz

Troca o painel de avisos do jogo (o do canto de cima, à direita) por uma gaveta com todos os avisos numa lista. Ela abre e fecha pelo próprio botão de notificações do jogo, ou por **Ctrl+Shift+M**.

- **Com cara de jogo:** os balões do próprio jogo (amarelo = bom, vermelho = ruim, azul = neutro), o retrato do sim e o ícone de cada aviso, dentro da moldura do celular do seu sim.
- **Por dia** (Hoje, Ontem, dias anteriores recolhidos), com "marcar como lidos". Os novos ganham um plumbob verde até você ver.
- **Abas:** Tudo, Sims e Avisos, cada uma com o número.
- **Pilha:** avisos repetidos viram um cartão só, com "×N".
- **Texto comprido** aparece cortado, com "Ler tudo".
- **Erro de mod** aparece num cartão vermelho com o nome do mod.
- **Menu •••** em cada cartão: tirar, fixar no topo ou silenciar os avisos daquele mod ou os avisos iguais a esse.
- **Ir até** só quando faz sentido (o sim ou o objeto do aviso).
- **Lixeira** limpa a aba aberta, com "Desfazer" por alguns segundos.
- **Aviso que surge:** com a gaveta fechada, aviso novo aparece sozinho por alguns segundos; um clique abre a gaveta.
- **Histórico no save:** os avisos dos últimos 3 dias (e os fixados) continuam lá depois de salvar e carregar.
- Contador de não lidos no botão do jogo.
- Arraste pela moldura e mude o tamanho pelas bordas. Some em compra, construção, CAS e carregamento e volta como estava.

<p align="center">
  <img src="docs/aviso.png" width="420" alt="Aviso que surge">
</p>

**Opções** (engrenagem): capa do celular em volta da gaveta (qualquer capa do jogo, a mesma do celular do seu sim, ou nenhuma), tamanho de 90% a 130%, transparência com o mouse fora e fechar sozinha depois de 10 s, 30 s ou 1 minuto.

## Arquivos

| Arquivo | Onde | O que faz |
|---|---|---|
| `TS3Notifications.package` | `Documentos\Electronic Arts\The Sims 3\Mods\Packages\` | Mod de script: junta os avisos e guarda o histórico no save. Não substitui nenhum script, tuning ou interface da EA. |
| `TS3Notifications.asi` | `The Sims 3\Game\Bin\` | Desenha a gaveta numa janela própria por cima do jogo. Precisa de um carregador de ASI (veja abaixo). |

## Requisitos

- The Sims 3, **versão Steam 1.67** ou **versão EA App 1.69** (último patch). Os mesmos dois arquivos funcionam nas duas.
- Só o jogo base; nenhuma expansão ou coleção de objetos.
- Um carregador de ASI de **32 bits** (veja abaixo).

## Instalando o carregador de ASI

O jogo não lê arquivos `.asi` sozinho: precisa de uma DLL pequena na pasta do jogo, o **carregador de ASI** (ASI loader). Use o **Ultimate ASI Loader**, do ThirteenAG.

1. Baixe na página oficial: https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases. Pegue o arquivo de **32 bits (Win32)**, `Ultimate-ASI-Loader.zip`, e **não** o marcado como x64. O jogo é de 32 bits, e um carregador de 64 bits é ignorado sem nenhum aviso.
2. Descompacte. Dentro há um `dinput8.dll`. Troque o nome para **`wininet.dll`** (é o nome testado com estes mods, na Steam e na EA App).
3. Coloque o `wininet.dll` e o `TS3Notifications.asi` na pasta `Game\Bin` do jogo:
   - Steam: `...\steamapps\common\The Sims 3\Game\Bin`
   - EA App: `<sua pasta de instalação>\The Sims 3\Game\Bin`
4. Abra o jogo.

- **Já usa outros mods `.asi`** (Sims 3 Performance, ts3native, Apex Radiance, BadgeTracker...)? Então você já tem um carregador: é só pôr o `.asi` ao lado. Use só **um** carregador.
- Para conferir um carregador que você já tem: botão direito na DLL → Propriedades → Detalhes. O nome do produto deve dizer `Ultimate-ASI-Loader-Win32`.
- Se a `Game\Bin` já tem um `d3d9.dll` de outro programa (por exemplo o NVIDIA RTX Remix), não dê ao carregador o nome `d3d9.dll`; `wininet.dll` evita esse choque.

## Instalando o mod

1. Feche o jogo.
2. Confira se a pasta Mods está preparada para mods de script (`Resource.cfg` em `Documentos\Electronic Arts\The Sims 3\Mods`).
3. Coloque o `TS3Notifications.package` em `Documentos\Electronic Arts\The Sims 3\Mods\Packages` (pode ser em qualquer subpasta). Deixe só **uma** cópia.
4. Coloque o `TS3Notifications.asi` em `Game\Bin`, ao lado do carregador de ASI.
5. **Instale sempre os dois arquivos juntos.** Na versão EA App, o `.package` sem o `.asi` pode fechar o jogo ao carregar o save.
6. Para testar: abra uma família, abra o console (Ctrl+Shift+C) e digite `notificationstyle_demo`.

Para remover: feche o jogo e apague o `.package` e o `.asi`.

## Compatibilidade

- Testado junto com a suíte NRaas (MasterController, StoryProgression, ErrorTrap, Overwatch...), Battery Utility, LazyDuchess ld_Common / MonoPatcher e Gamefreak130 Job Overhaul.
- Conflita com outros mods que mudam o painel de avisos, como o Notification History. Use só um deles.
- Mods de interface que trocam o layout do painel de avisos podem ficar estranhos com ele.
- Funciona sozinho; não precisa do [Town Chronicles](https://github.com/Jindevils/TownChronicles), do mesmo autor.

---

<sub>As imagens usam dados de exemplo da prévia da gaveta. Balões, capas e ícones são lidos do jogo instalado no seu computador; nenhuma arte da EA vai nos arquivos do mod. The Sims 3 é marca registrada da Electronic Arts; este é um mod não oficial, feito por fã. Desenvolvido com a ajuda de um assistente de programação com IA (Claude); o mod em si não usa nem contata nenhum serviço de IA.</sub>
