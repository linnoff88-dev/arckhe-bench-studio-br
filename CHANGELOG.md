# Changelog

Versionamento `X.XX.YY`: dentro do mesmo major, o `YY` nunca volta a zero â€”
correÃ§Ã£o incrementa `YY`, mudanÃ§a de comportamento incrementa `XX` carregando o
`YY`, e sÃ³ a virada de major zera o resto.

## 1.20.15

### Corrigido
- **O celular mostrava o catÃ¡logo inteiro, nÃ£o os modelos que vocÃª deixou
  ligados.** Ele filtrava sÃ³ por tipo (imagem/vÃ­deo) e ignorava os dois estados
  que o desktop respeita: `enabled` (o que vocÃª escolheu ver na parede de
  modelos) e `available` (a rota tem chave e responde). Resultado: modelo
  desligado no desktop continuava aparecendo no telefone, e modelo sem
  credencial sÃ³ falhava na hora de gerar. Agora o celular aplica o mesmo filtro
  do `src/PromptBar.jsx`.

## 1.20.14

### Mudou
- **A sessÃ£o sobrevive ao restart do estÃºdio.** Antes as sessÃµes viviam sÃ³ na
  memÃ³ria, e todo `./atualizar.sh` â€” que reinicia o serviÃ§o no fim â€” expulsava
  quem estava trabalhando. Pior: a tela mostrava "Something stopped this run /
  Authentication required." no meio de uma geraÃ§Ã£o, que parece erro do provedor
  de imagem e manda procurar o problema no lugar errado. Agora as sessÃµes vÃ£o
  para `data/sessions.json`, e quem estava logado continua logado do outro lado
  do restart.
- O que vai para o disco Ã© o **SHA-256 do token**, nunca o token: quem ler o
  arquivo tem a impressÃ£o digital de uma sessÃ£o, nÃ£o a sessÃ£o. Arquivo em 0600,
  gravado por `write`+`rename` (um kill no meio nÃ£o deixa JSON pela metade), e
  arquivo corrompido nÃ£o impede o estÃºdio de subir â€” sÃ³ custa um login.
- **Trocar a senha continua expulsando todo mundo**, inclusive quando a troca
  acontece com o servidor parado (`npm run set-password` numa VPS): o arquivo
  guarda a impressÃ£o digital da senha vigente e Ã© descartado quando ela muda.
  SessÃ£o expirada tambÃ©m nÃ£o ressuscita.

## 1.19.14

### Novo
- **`scripts/fix-sandbox.sh` â€” o motor Codex volta a construir numa mÃ¡quina
  nova.** No Ubuntu 24.04 o AppArmor bloqueia o `bwrap`, e a build morre
  dizendo "o ambiente recusou todas as gravaÃ§Ãµes no diretÃ³rio do projeto" â€”
  com o disco gravÃ¡vel o tempo todo. A mensagem manda procurar o problema em
  permissÃ£o de pasta, que Ã© o lugar errado. O script diagnostica (`--check`),
  grava um perfil AppArmor sÃ³ para o binÃ¡rio do bwrap, confere que passou, e
  em VPS de container (LXC/Docker) diz que nÃ£o hÃ¡ conserto por dentro em vez
  de mandar rodar comando de root que nÃ£o muda nada.
- **`npm run doctor` testa o sandbox.** Como o doctor roda dentro do
  `./install.sh` e de todo `./atualizar.sh`, toda mÃ¡quina passa a avisar
  sozinha â€” aviso, nÃ£o falha: sem bwrap o estÃºdio sobe e constrÃ³i pelos
  motores `claude` e `ollama`. Detalhes em `docs/SANDBOX-CODEX.md`.

## 1.13.7

### Mudou
- **`npm run update` agora termina o trabalho: ele reinicia.** Antes ele parava
  imprimindo o que vocÃª deveria digitar, o que deixava a mÃ¡quina com o cÃ³digo
  novo no disco e o antigo na memÃ³ria â€” o jeito mais fÃ¡cil de concluir que "a
  correÃ§Ã£o nÃ£o funcionou". Se existe um serviÃ§o systemd ativo, ele reinicia o
  serviÃ§o; se nÃ£o, usa `stop.sh` + `start.sh`. E devolve o que estava no ar:
  se a interface estava publicada na rede, volta publicada; se a interface de
  celular estava de pÃ©, volta tambÃ©m (`start.sh --mobile`). `--no-restart`
  desliga esse passo.
- **`npm install` tambÃ©m roda quando nÃ£o hÃ¡ `node_modules`**, nÃ£o sÃ³ quando o
  `package.json` mudou â€” clone novo nÃ£o tinha por que exigir um passo extra.

## 1.12.7

### Corrigido
- **O `stop.sh` se matava sozinho.** Ele procurava qualquer processo cuja linha
  de comando citasse `server/server.mjs`, `vite` ou `concurrently` â€” e a linha de
  comando do prÃ³prio shell que roda o script cita exatamente isso. Ele derrubava
  o terminal e morria antes de encerrar o estÃºdio, entÃ£o "o stop nÃ£o funcionou"
  era literalmente verdade. O filtro por diretÃ³rio que o comentÃ¡rio prometia
  tambÃ©m nunca era aplicado: a variÃ¡vel ia para o `awk` e nÃ£o era usada, entÃ£o
  outro projeto com Vite na mesma mÃ¡quina estava no alcance. Agora sÃ£o padrÃµes
  que casam com o processo (e nÃ£o com quem fala dele), o diretÃ³rio de trabalho
  precisa estar dentro deste projeto, e nem o script nem o shell que o chamou
  entram na lista.

## 1.12.6

### Novo
- **A interface de celular passa a funcionar na VPS, em `/m` do mesmo domÃ­nio.**
  Sem porta nova, sem segundo certificado: ela divide o domÃ­nio, o TLS e a API
  com o desktop. `production-build.sh` agora constrÃ³i as duas interfaces (a do
  celular com base `/m/`, senÃ£o os arquivos apontariam para `/assets/â€¦`, que
  pertence ao desktop, e a pÃ¡gina abriria em branco sem erro nenhum no log), e
  `production-nginx.sh` publica as duas.
- **`npm run update` reconstrÃ³i o celular tambÃ©m**, quando existe `dist-mobile/`.
  Reconstruir sÃ³ o desktop deixaria o telefone servindo o pacote antigo â€” com o
  service worker ajudando a esconder isso.

### DocumentaÃ§Ã£o
- **Como instalar no celular (PWA), e por que hoje nÃ£o instala.** O manifesto, os
  Ã­cones e o service worker jÃ¡ existiam; o que falta Ã© HTTPS. O Chrome sÃ³ oferece
  "Instalar" em contexto seguro, e `http://192.168.x.x:5300` nÃ£o Ã© â€” entÃ£o o
  worker nem registra. A tabela no README diz o que se obtÃ©m em cada endereÃ§o,
  incluindo que o iPhone adiciona Ã  tela de inÃ­cio mesmo em HTTP (Ã­cone e tela
  cheia, sem offline).

### Detalhes que evitam armadilha
- `/m/` usa `alias` e nÃ£o `root` no nginx: com `root` ele procuraria
  `dist-mobile/m/...` e devolveria 404 em tudo.
- `/m/sw.js` vai com `no-store`: senÃ£o uma versÃ£o nova do app fica presa atrÃ¡s do
  service worker antigo e o telefone continua abrindo o de ontem.
- `/m` sem barra redireciona para `/m/` â€” ninguÃ©m digita a barra no celular.
- O manifesto e os Ã­cones ficaram com caminho relativo, e o worker calcula o
  escopo a partir de `registration.scope`: o mesmo arquivo serve na raiz (dev) e
  em `/m/` (produÃ§Ã£o).

## 1.11.6

### Novo
- **Interface de celular, na porta 5300 (`npm run mobile`).** Duas telas: criar e
  galeria. Fala com a MESMA API, pelas mesmas rotas do desktop â€” nada em `src/`
  foi tocado e nenhuma rota nova foi criada no servidor. Criar tem modo (com os
  subcontroles dele), imagem ou vÃ­deo, provedor, modelo, prompt, refinar, anexo
  pela galeria ou pela cÃ¢mera, o preÃ§o antes de decidir, e um botÃ£o grande.
  Galeria tem 30 por vez com "carregar mais", filtros de tipo, provedor e
  modelo, e toque para ver em tela cheia. Ã‰ instalÃ¡vel (manifesto, Ã­cones e um
  service worker que guarda sÃ³ o esqueleto â€” nunca `/api` nem mÃ­dia, porque um
  histÃ³rico velho em cache mostraria uma galeria vencida como se fosse a atual).
  Fica fora, de propÃ³sito: catÃ¡logo de modelos, projetos e configuraÃ§Ã£o.
- **Modo novo: Reframe (Mudar proporÃ§Ã£o).** Ã‰ o Ãºnico modo que nÃ£o descreve um
  gÃªnero de peÃ§a â€” descreve uma operaÃ§Ã£o, e por isso vale para qualquer assunto.
  Ele instrui o modelo a mudar a proporÃ§Ã£o **estendendo** a imagem, nunca
  cortando, esticando ou pondo faixas: o que jÃ¡ existe permanece intocado na
  mesma escala, e o que falta em cima e embaixo (ou nas laterais) Ã© inventado
  como continuaÃ§Ã£o natural da cena â€” mesma luz, mesmo grÃ£o, mesma perspectiva.
  Existe porque o caminho ingÃªnuo, pedir a mesma imagem noutra proporÃ§Ã£o, faz o
  modelo cortar: de 16:9 para 9:16 sobra cerca de 32% da largura, quase sempre
  decapitando o personagem.

## 1.10.6

### Novo
- **ProduÃ§Ã£o em dois degraus, com os scripts prontos.** O degrau 1 jÃ¡ existia
  (`install-service.sh`: sobe no boot, volta sozinho se morrer, log no
  `journalctl`). O degrau 2 sÃ£o dois scripts novos:
  `production-build.sh` constrÃ³i o `dist/` e troca a unit do systemd para
  `npm run server`; `production-nginx.sh` escreve o site, recarrega o nginx,
  abre 80/443, fecha a 5200 antiga e chama o certbot. Entre um e outro a
  interface fica fora do ar **de propÃ³sito**: o Express serve `/media`,
  `/inputs`, `/previews` e `/projects`, mas nunca o `dist/`. Dois valores da
  config sÃ£o deliberados â€” upload atÃ© 128 MB (o padrÃ£o do nginx, 1 MB, recusaria
  uma referÃªncia comum com um 413 que parece defeito do estÃºdio) e espera de 15
  minutos no proxy (os 60s padrÃ£o cortariam uma geraÃ§Ã£o de vÃ­deo sadia com 504).
  `--print` mostra a config sem gravar nada. O README ganhou a seÃ§Ã£o explicando
  o que cada degrau compra e o que cobra.
- **O `update` reconstrÃ³i sozinho quando existe `dist/`.** Em produÃ§Ã£o quem
  responde Ã© o pacote construÃ­do: sem isso, dava para atualizar e continuar
  servindo o bundle antigo sem perceber.

### Mudou
- **Refinar e Gerar ficaram um sobre o outro**, os dois sempre clicÃ¡veis. Lado a
  lado, o Refinar era lido como enfeite do Gerar e passava despercebido.

## 1.9.6

### Novo
- **CÃ³digo da raia no chip do modelo, com `K` quando hÃ¡ quadro inicial/final.**
  `t2i`, `i2i`, `t2v`, `i2v`, `r2v` â€” e **`i2vK`** quando o modelo trabalha por
  keyframe. Antes essa informaÃ§Ã£o sÃ³ existia como frase ("vÃ¡rias imagens de
  referÃªncia"), que ocupava o chip inteiro, nÃ£o dizia se havia keyframe, e sumia
  assim que o modelo era escolhido. Agora aparece na lista e continua no chip
  depois de selecionado.

### Corrigido
- **O nome do modelo sumia do chip.** Ele era o Ãºnico filho encolhÃ­vel: faltando
  espaÃ§o, ia a zero e o chip exibia provedor, capacidade e tipo â€” tudo menos
  qual modelo estava escolhido. Quem cede espaÃ§o primeiro passa a ser a frase de
  capacidade, e o nome ganhou um piso.
- **O botÃ£o de ampliar do vÃ­deo cobria a etiqueta de custo.** Os dois moravam no
  canto superior direito; o de ampliar desceu para a coluna da esquerda.
- **A tela cheia abria presa dentro da coluna de resultados.** Um ancestral com
  filtro vira bloco de contenÃ§Ã£o e o `position: fixed` passa a se medir por ele.
  Agora ela vai para o `body` por portal, como o seletor de modelos jÃ¡ fazia.

## 1.8.6

### Novo
- **`install.sh`, `start.sh` e `stop.sh` na raiz.** O caminho comum em trÃªs
  verbos. O install para no requisito que falta em vez de deixar vocÃª com uma
  interface que abre e nÃ£o responde; o start sobe destacado, espera a porta e
  mostra o `/api/health` (avisando que `authRequired` Ã© o servidor funcionando);
  o stop encerra servidor e interface pelo padrÃ£o do comando, filtrando pelo
  diretÃ³rio do projeto para nÃ£o derrubar outro Node da mÃ¡quina. README ganhou a
  seÃ§Ã£o **Quick install**.

### Mudou
- **Gerar e Refinar agora sÃ£o dois botÃµes.** Era um sÃ³, que dizia "Refinar
  prompt" e virava "Gerar" depois de refinar â€” entÃ£o o Ãºnico caminho visÃ­vel
  para gerar passava pelo refinamento. Gerar direto jÃ¡ existia, mas sÃ³ pelo
  Ctrl+Enter, que ninguÃ©m adivinha. Gerar Ã© o primÃ¡rio; refinar virou escolha.
  A tecla Enter continua refinando, de propÃ³sito: transformar um hÃ¡bito em
  gasto de crÃ©dito seria uma armadilha cara.
- **Clicar no resultado abre em tela cheia.** Antes o clique nÃ£o fazia nada e a
  Ãºnica forma de ver grande era baixar o arquivo ou abrir a cÃ³pia do provedor.
  VÃ­deo ganhou um botÃ£o de ampliar, porque o clique no quadro cai nos controles
  nativos. Fecha no Esc ou clicando fora.

### Corrigido
- **O card de vÃ­deo saÃ­a torto no mural.** O elemento nÃ£o declara proporÃ§Ã£o
  nenhuma atÃ© o navegador ler os metadados: desenhava na caixa padrÃ£o 300x150,
  o `object-fit: cover` cortava o quadro e o `min-height` deixava faixa preta.
  Agora a proporÃ§Ã£o real do arquivo Ã© aplicada assim que os metadados chegam.
- **"Abrir a cÃ³pia hospedada na fal" aparecia para qualquer provedor**, inclusive
  quando o arquivo estava na Agnes, na kie ou na Kling. O texto passa a nomear o
  provedor real do resultado.

## 1.7.6

### Corrigido
- **O `update` parava pedindo decisÃ£o sobre um arquivo que ele mesmo deveria
  descartar.** A saÃ­da do `git status --porcelain` era aparada inteira, o que
  comia o espaÃ§o inicial da primeira linha: o caminho voltava como
  `erver/providers/kie.models.json` e deixava de casar com a lista de arquivos
  que a mÃ¡quina regrava. O `doctor` tinha o mesmo defeito, exibindo
  `ackage.json`. Agora quem lÃª a saÃ­da Ã© que apara o que precisa.

## 1.7.5

### Novo
- **`npm run doctor` â€” os requisitos conferidos antes de culpar a rede.** Node,
  npm, git, `node_modules`, `.env` (inclusive chaves declaradas mas vazias, que
  falham como "credencial invÃ¡lida" e mandam procurar no lugar errado),
  permissÃ£o de escrita, as duas portas e o estado do repositÃ³rio. Cada item
  responde o que se esperava, o que se achou e o comando que resolve. Sai com
  cÃ³digo 1 quando algo impede o estÃºdio de subir; avisos nÃ£o travam nada. NÃ£o
  escreve nada e nunca imprime valor de chave, sÃ³ presenÃ§a.
- **`npm run update` â€” a atualizaÃ§Ã£o sem os tropeÃ§os conhecidos.** Descarta os
  dois arquivos que a prÃ³pria mÃ¡quina reescreve (`kie.models.json` no boot,
  `package-lock.json` no install), avanÃ§a sÃ³ em fast-forward, reinstala
  dependÃªncias apenas quando `package.json` mudou, roda o `doctor` no fim e diz
  como reiniciar. Qualquer outra alteraÃ§Ã£o local **interrompe** o update e Ã©
  mostrada, em vez de atropelada.

### DocumentaÃ§Ã£o
- **As duas instalaÃ§Ãµes viraram passo a passo numerado, com verificaÃ§Ã£o em cada
  ponto.** A da VPS comeÃ§a no passo 0 (a versÃ£o do Node, com o caminho do
  NodeSource e a alternativa do nvm) e termina com quatro checagens: `remote.sh
  status`, `ss` mostrando `0.0.0.0:5200`, o `/api/health` e a contagem de linhas
  `[server]` no log. O README explica que `authRequired` Ã© o servidor
  funcionando, e que zero linha `[server]` Ã© o servidor que nunca subiu.
- A seÃ§Ã£o de atualizaÃ§Ã£o passa a ser um comando sÃ³, com o equivalente manual ao
  lado para quem quiser ver cada passo.

## 1.6.5

### DocumentaÃ§Ã£o
- **A versÃ£o do Node virou passo 0 da instalaÃ§Ã£o, e ganhou um capÃ­tulo de
  diagnÃ³stico.** O README agora mostra como levar um Ubuntu ao Node 24 pelo
  NodeSource (e a alternativa com nvm, quando Ã© preciso manter versÃµes lado a
  lado), lembra de refazer `node_modules` depois da troca, e traz a seÃ§Ã£o
  "quando a interface abre mas nada carrega" â€” o `ECONNREFUSED` em massa que
  parece rede e Ã© versÃ£o. O runbook de VPS ganhou o mesmo passo 0, com a nota de
  que o Node do nvm nÃ£o Ã© encontrado por um serviÃ§o do systemd sem ajustar o
  `PATH`. A tabela de sintomas cobre ainda o `authRequired` (que Ã© o servidor
  funcionando), o `git pull` travado pelos dois arquivos que a mÃ¡quina regrava
  sozinha, e a porta fechada por falta de regra de firewall.

## 1.6.4

### Corrigido
- **Node antigo agora falha explicando, em vez de matar o servidor calado.** Em
  uma VPS com Node 20 o servidor saÃ­a com cÃ³digo 1 num
  `ERR_UNKNOWN_BUILTIN_MODULE: node:sqlite` â€” o banco usa esse mÃ³dulo interno,
  que sÃ³ existe a partir do Node 22.5. Como sÃ³ o Vite subia, a tela abria e toda
  chamada `/api/` dava `ECONNREFUSED`: o sintoma parecia rede ou proxy, e a
  causa era versÃ£o. Agora `npm run dev` e `npm run server` passam antes por um
  `server/preflight_node.mjs`, que confere a versÃ£o e imprime o que instalar
  (apt ou nvm). A checagem mora num arquivo separado de propÃ³sito: import de ESM
  Ã© resolvido antes de qualquer linha rodar, entÃ£o uma verificaÃ§Ã£o dentro do
  prÃ³prio `server.mjs` nunca chegaria a executar. O `package.json` tambÃ©m passa
  a declarar `engines`.

## 1.6.3

### Mudou
- **A confirmaÃ§Ã£o de troca de raia virou um diÃ¡logo do app.** Na 1.6.2 ela usava
  `window.confirm`, que desenha uma caixa clara do navegador no meio de uma
  interface escura â€” e que o usuÃ¡rio pode suprimir no prÃ³prio navegador, o que
  faria a troca voltar a ser silenciosa. Agora Ã© um `ConfirmDialog` com os
  tokens do app: fecha no Esc, no clique fora e no botÃ£o de cancelar, confirma
  no Enter, e o botÃ£o de confirmar recebe o foco ao abrir.

## 1.6.2

Duas correÃ§Ãµes no caminho da imagem de referÃªncia: uma que impedia usar
referÃªncia sem chave do fal, outra que trocava o modelo sem avisar.

### Corrigido
- **Imagem para imagem funciona sem `FAL_KEY`.** A rota `/api/upload` chamava o
  storage do fal para QUALQUER provider. Texto para imagem passava porque nÃ£o
  sobe arquivo; imagem para imagem morria com "fal rejected the current API
  credentials" â€” a mesma mensagem de chave invÃ¡lida, mesmo quando a chave
  simplesmente nÃ£o existia. O upload remoto virou opcional: sem chave (ou se ele
  falhar) a referÃªncia canÃ´nica Ã© a cÃ³pia local em `/inputs/`, que o
  `resolveAssetForProvider` jÃ¡ entrega no formato de cada provider â€” caminho
  local para o CLI do Kling, base64 para a Agnes.

### Mudou
- **Anexar imagem em modelo texto para X pergunta antes de trocar de raia.** O
  atalho continua: o app oferece o modelo irmÃ£o que aceita referÃªncia. Mas a
  troca era silenciosa â€” o modelo mudava sem o usuÃ¡rio mandar e ele sÃ³ descobria
  depois, no rodapÃ©. Agora confirma. A aprovaÃ§Ã£o vale para o lote inteiro de
  arquivos do mesmo clique e Ã© zerada quando o modelo Ã© escolhido na mÃ£o.

## 1.5.2

Vinte e trÃªs commits desde a 1.4.2. O fio que atravessa quase todos: a interface
declarava menos do que o servidor jÃ¡ sabia, e o que nÃ£o era declarado falhava
tarde â€” no meio da geraÃ§Ã£o, com mensagem genÃ©rica.

### Novo
- **Quadro inicial e final como dois seletores nomeados e numerados.** Modelo que
  aceita primeiro e Ãºltimo quadro para de receber uma lista anÃ´nima onde a ordem
  de anexo decidia o papel de cada imagem. Dez rotas hoje, incluindo as do Kling
  pela rota prÃ³pria.
- **Capacidade de referÃªncia Ã  vista.** Cada modelo anuncia o que aceita antes de
  vocÃª anexar: *1 imagem*, *atÃ© 10*, *quadro inicial + final*. Sai do schema do
  endpoint, nÃ£o de lista escrita Ã  mÃ£o.
- **Filtro por provedor no seletor de modelo**, e a lista abre rolada atÃ© o
  modelo em uso, nÃ£o no topo.
- **Modos de fÃ¡brica editÃ¡veis.** Os sete deixaram de ser vitrine: dÃ¡ para
  editar, esconder e restaurar, submodos inclusive. O original continua no
  cÃ³digo â€” o que vocÃª muda vira uma camada por cima, em `data/modes.json`.
- **Acesso remoto num comando** (`scripts/remote.sh`), com a senha oferecida
  antes de a porta abrir, e `scripts/install-service.sh` para a unit do systemd.
- **Oito modelos novos do kie.ai**, com o catÃ¡logo agora gerado do OpenAPI da
  documentaÃ§Ã£o em vez de escrito Ã  mÃ£o.

### Corrigido
- **A interface ignorava `BENCH_WEB_HOST` do `.env`.** O Vite nÃ£o carrega `.env`
  ao avaliar sua configuraÃ§Ã£o; o servidor lia o arquivo e a interface nÃ£o. Numa
  VPS isso dava `remote.sh` dizendo OPEN, firewall liberado e a porta recusando
  conexÃ£o de fora.
- **Porta ocupada era resolvida em silÃªncio** subindo uma segunda interface em
  5201, que nenhum firewall liberava. Agora falha e diz.
- **A API subia em todas as interfaces.** `BENCH_API_HOST` passa a ser
  `127.0.0.1` por padrÃ£o: publicar a interface nÃ£o publica mais a porta que
  grava arquivo e gasta dinheiro.
- **Dois dos quatro modelos do kie nÃ£o existiam** (`nano-banana-pro/edit`,
  `veo3_fast`) e sÃ³ falhariam na hora de gerar. O gerador valida cada id antes
  de gravar.
- **Unidade de cobranÃ§a desconhecida valia 1.** O Seedance 2.5 Ã© cobrado em
  "1000 tokens" e anunciava US$ 0,0214 fixo, igual para 5s e 30s.
- **CrÃ©dito medido virou dÃ³lar verificado.** O kie publica pares preÃ§o/crÃ©dito em
  nove grupos e a razÃ£o bate em todos: US$ 0,005 por crÃ©dito.
- **ReferÃªncia vinda de `/previews` ou `/projects`** chegava crua no provedor.
- **O stderr do CLI do Kling era descartado**, entÃ£o todo erro dele virava
  "sessÃ£o expirada".
- **`--tailImage` ia para modelo que nÃ£o aceita**, e modelos de atÃ© 7 ou 10
  referÃªncias recebiam sÃ³ a primeira, em silÃªncio.
- **Busca anulava o filtro de saÃ­da** no seletor de modelo.
- **Texto solto na fileira de modos** parecia um modo sem botÃ£o; e os atalhos da
  barra, por serem lista fixa, sobreviviam ao modo escondido e mostravam o nome
  velho do modo renomeado.

### DocumentaÃ§Ã£o
- README dividido: instalar/operar/manter aqui, o que o sistema Ã© em
  `docs/ABOUT.md`. Trilhas separadas para instalaÃ§Ã£o local e em VPS, mais
  seÃ§Ãµes de chaves, senha e manutenÃ§Ã£o.
- `docs/ACESSO-REMOTO.md` e `docs/KIE-MODELOS.md` (levantamento dos 169 modelos
  do kie, com o que estÃ¡ registrado e por quÃª).
- Guia de uso publicado em `guia/`, no GitHub Pages.

## 1.4.2

### Novo
- **Interface bilÃ­ngue (pt-BR / en), com o portuguÃªs como padrÃ£o.** Nenhuma
  frase voltou a ser escrita dentro do JSX: cada texto virou uma chave e as duas
  traduÃ§Ãµes moram em `src/i18n/pt-BR.js` e `src/i18n/en.js`. O merge com o
  upstream (`promptadvisers/bench-studio-public`) segue limpo â€” quando ele mexe
  num componente, o conflito Ã© no cÃ³digo, nunca em cada frase da tela.
  - Ordem de escolha do idioma: `?lang=` na URL â†’ escolha guardada no navegador
    â†’ idioma do navegador â†’ pt-BR. Quem chega de fora cai em inglÃªs sozinho.
  - Seletor **PT/EN** no canto direito da barra do topo (e na tela de senha).
  - O inglÃªs Ã© o Ãºnico fallback de chave faltando: uma chave sem traduÃ§Ã£o
    aparece em inglÃªs, nunca em portuguÃªs no meio da interface em inglÃªs.
- **GlossÃ¡rio embutido** (`<Termo id="seed" />`). O jargÃ£o que a pessoa vai
  reencontrar em qualquer outra ferramenta â€” *prompt*, *seed*, *upscale*,
  *engine*, *provider*, *aspect ratio*, *MCP* â€” continua em inglÃªs, mas com a
  explicaÃ§Ã£o pendurada nele, no idioma da interface e disponÃ­vel ao leitor de
  tela.
- **Erros do servidor agora carregam um `code`** estÃ¡vel junto da frase original.
  A interface traduz pelo cÃ³digo e cai na frase crua quando o cÃ³digo Ã© novo. O
  campo `error` continua idÃªntico, entÃ£o o MCP, a skill e qualquer outro
  consumidor nÃ£o regridem.

### Corrigido
- **A barra do topo nÃ£o cabia mais na tela do celular** â€” e isso jÃ¡ era verdade
  antes desta versÃ£o: em 390px o conteÃºdo do cabeÃ§alho media 498px, com 63px
  sobrando para fora (o seletor de idioma teria levado isso a 108px). Agora os
  controles encolhem juntos abaixo de 660px, a marca perde a versÃ£o e o bloco
  `Usage` sai (o mesmo nÃºmero estÃ¡ no painel de custos). Medido em 360px, 390px
  e 414px: zero de transbordo. O teste `mobile layouts have no horizontal
  overflow`, que reprovava, passa.
- Em 768px o seletor tambÃ©m estourava a linha; abaixo de 980px a marca cede
  espaÃ§o e o botÃ£o de idioma ficou compacto.

### Notas
- Os **valores** enviados aos modelos continuam em inglÃªs de propÃ³sito (Ã© onde
  eles rendem melhor): os submodos de cena, os enums de parÃ¢metro e o prompt
  final saem em inglÃªs mesmo com a interface em portuguÃªs.
- A suÃ­te Playwright fixa `locale: "en-US"` e afirma o texto em inglÃªs; o
  caminho em portuguÃªs tem dois testes prÃ³prios, que forÃ§am `?lang=pt-BR`.

## 1.3.2

### Novo
- **Tela de configuraÃ§Ã£o** (botÃ£o `Config`, no topo Ã  direita, junto de Usage e
  Ledger). Mostra, por variÃ¡vel: se estÃ¡ presente, de onde veio (ambiente
  exportado, `.env` do projeto, `~/.env`), os 4 Ãºltimos caracteres e o que ela
  habilita. **Nenhum valor de segredo Ã© enviado ao navegador** â€” presenÃ§a,
  origem e cauda, nada alÃ©m disso. Grava no `.env` do projeto com escrita
  atÃ´mica e permissÃ£o `600`, preservando comentÃ¡rios e variÃ¡veis desconhecidas.
- **GravaÃ§Ã£o sÃ³ da prÃ³pria mÃ¡quina.** `POST /api/config` responde 403 quando a
  requisiÃ§Ã£o nÃ£o vem de loopback; com `--lan` a tela fica em modo leitura para
  quem estÃ¡ na rede. A checagem Ã© no socket, nÃ£o numa flag: `BENCH_WEB_HOST`
  governa em que interface o Vite escuta, nÃ£o de onde a requisiÃ§Ã£o chegou.
- **Aviso de exposiÃ§Ã£o.** Com o estÃºdio publicado na rede, a tela diz o que isso
  significa: nÃ£o hÃ¡ autenticaÃ§Ã£o nenhuma, e quem alcanÃ§a a porta gera com as
  suas chaves e lÃª o seu histÃ³rico.
- **Teste de provedor pela tela** (`POST /api/config/test/:provider`): pinga de
  verdade e devolve o motivo quando falha.
- **Error boundary por workspace.** Uma exceÃ§Ã£o numa aba vira um cartÃ£o de erro
  naquela aba, com o resto do estÃºdio vivo.

### Corrigido
- **A aba Models derrubava o estÃºdio inteiro.** `creditIds` era usado no botÃ£o
  "Plan credits" e nunca declarado: `ReferenceError` no render, React desmonta a
  Ã¡rvore e a pÃ¡gina fica preta â€” nÃ£o sÃ³ o catÃ¡logo, o app todo. `freeIds` e
  `creditIds` agora saem de `cost_class`, derivado do adapter, em vez da lista
  fixa `["agnes","ARCKHÉimg"]` que tinha ficado para trÃ¡s na interface.
- **O `.env` do projeto nunca era lido.** O servidor sÃ³ carregava `~/.env`,
  embora `.env.example` sempre tenha documentado a precedÃªncia com o arquivo do
  projeto no meio. Quem copiava o exemplo para `.env` nÃ£o via efeito nenhum.
- **`BENCH_DATA_DIR` vindo de arquivo era ignorado em silÃªncio**: o carregamento
  do ambiente rodava depois de `DATA` jÃ¡ ter sido resolvido. O carregamento
  passou para antes de qualquer constante derivada de env.
- **Sem `FAL_KEY`, o estÃºdio nÃ£o subia.** Morria no boot com `exit(1)`,
  contradizendo a regra que vale para todos os outros provedores â€” cada um
  aparece indisponÃ­vel com o motivo. Quem usa sÃ³ Agnes ou os modelos locais nÃ£o
  conseguia nem abrir a interface para descobrir o que faltava. Agora sobe com
  um aviso, e os 37 modelos fal aparecem indisponÃ­veis.
- **A suÃ­te e2e nunca tinha rodado nesta mÃ¡quina** (o Chromium do Playwright nÃ£o
  estava instalado). O teste `primary navigation ... without console errors`
  cobria exatamente o bug do catÃ¡logo.

## 1.2.2

### Novo
- **ReferÃªncia de acabamento configurÃ¡vel pela tela** (Websites e Documents), em
  vez de sÃ³ variÃ¡vel de ambiente. Caminho inexistente Ã© recusado na hora.
- Motores de modelo (Qwen local, OpenRouter) passam a receber a referÃªncia como
  **resumo de design** â€” tokens, fontes, paleta, raios. Injetar o HTML cru
  afogava o pedido: num teste medido, ocupou ~99% do prompt e a saÃ­da ignorou a
  referÃªncia por completo.

### Corrigido
- `stderrReason` ignorava a mensagem de um `throw new Error(...)`: o padrÃ£o
  exigia prefixo antes de "Error", casando com `TypeError` e falhando no `Error:`
  puro. A tela mostrava um quadro do stack no lugar do motivo.

## 1.1.2

### Novo
- Provedor vira chip com filtro e interruptor prÃ³prio no catÃ¡logo.
- Rota (provedor) visÃ­vel ao lado do nome do modelo no seletor do Create.

### Corrigido
- "GrÃ¡tis" era suposiÃ§Ã£o escrita na interface; virou classe de custo derivada do
  orÃ§amento de cada adapter (`no cost`, `plan credits`, `paid`, `priced after run`).

## 1.0.1

### Corrigido
- Clicar num card para ligar um modelo levava para a tela de criaÃ§Ã£o. O modo
  curadoria escondido acabou: cada card tem interruptor prÃ³prio, sempre visÃ­vel.

## 1.0.0

Primeira versÃ£o desta linha: camada de providers (fal, Agnes, KIE, Kling,
ARCKHÉimg), aba de modos, curadoria de catÃ¡logo, construtor com motor escolhÃ­vel
e cadeia de refino de prompt com fallback.
