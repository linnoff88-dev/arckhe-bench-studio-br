# Changelog

Versionamento `X.XX.YY`: dentro do mesmo major, o `YY` nunca volta a zero ê¢â¬â
correêÂ§êÂ£o incrementa `YY`, mudanêÂ§a de comportamento incrementa `XX` carregando o
`YY`, e sêÂ³ a virada de major zera o resto.

## 1.20.15

### Corrigido
- **O celular mostrava o catêÂ¡logo inteiro, nêÂ£o os modelos que vocêÂª deixou
  ligados.** Ele filtrava sêÂ³ por tipo (imagem/vêÂ­deo) e ignorava os dois estados
  que o desktop respeita: `enabled` (o que vocêÂª escolheu ver na parede de
  modelos) e `available` (a rota tem chave e responde). Resultado: modelo
  desligado no desktop continuava aparecendo no telefone, e modelo sem
  credencial sêÂ³ falhava na hora de gerar. Agora o celular aplica o mesmo filtro
  do `src/PromptBar.jsx`.

## 1.20.14

### Mudou
- **A sessêÂ£o sobrevive ao restart do estêÂºdio.** Antes as sessêÂµes viviam sêÂ³ na
  memêÂ³ria, e todo `./atualizar.sh` ê¢â¬â que reinicia o serviêÂ§o no fim ê¢â¬â expulsava
  quem estava trabalhando. Pior: a tela mostrava "Something stopped this run /
  Authentication required." no meio de uma geraêÂ§êÂ£o, que parece erro do provedor
  de imagem e manda procurar o problema no lugar errado. Agora as sessêÂµes vêÂ£o
  para `data/sessions.json`, e quem estava logado continua logado do outro lado
  do restart.
- O que vai para o disco êÂ© o **SHA-256 do token**, nunca o token: quem ler o
  arquivo tem a impressêÂ£o digital de uma sessêÂ£o, nêÂ£o a sessêÂ£o. Arquivo em 0600,
  gravado por `write`+`rename` (um kill no meio nêÂ£o deixa JSON pela metade), e
  arquivo corrompido nêÂ£o impede o estêÂºdio de subir ê¢â¬â sêÂ³ custa um login.
- **Trocar a senha continua expulsando todo mundo**, inclusive quando a troca
  acontece com o servidor parado (`npm run set-password` numa VPS): o arquivo
  guarda a impressêÂ£o digital da senha vigente e êÂ© descartado quando ela muda.
  SessêÂ£o expirada tambêÂ©m nêÂ£o ressuscita.

## 1.19.14

### Novo
- **`scripts/fix-sandbox.sh` ê¢â¬â o motor Codex volta a construir numa mêÂ¡quina
  nova.** No Ubuntu 24.04 o AppArmor bloqueia o `bwrap`, e a build morre
  dizendo "o ambiente recusou todas as gravaêÂ§êÂµes no diretêÂ³rio do projeto" ê¢â¬â
  com o disco gravêÂ¡vel o tempo todo. A mensagem manda procurar o problema em
  permissêÂ£o de pasta, que êÂ© o lugar errado. O script diagnostica (`--check`),
  grava um perfil AppArmor sêÂ³ para o binêÂ¡rio do bwrap, confere que passou, e
  em VPS de container (LXC/Docker) diz que nêÂ£o hêÂ¡ conserto por dentro em vez
  de mandar rodar comando de root que nêÂ£o muda nada.
- **`npm run doctor` testa o sandbox.** Como o doctor roda dentro do
  `./install.sh` e de todo `./atualizar.sh`, toda mêÂ¡quina passa a avisar
  sozinha ê¢â¬â aviso, nêÂ£o falha: sem bwrap o estêÂºdio sobe e constrêÂ³i pelos
  motores `claude` e `ollama`. Detalhes em `docs/SANDBOX-CODEX.md`.

## 1.13.7

### Mudou
- **`npm run update` agora termina o trabalho: ele reinicia.** Antes ele parava
  imprimindo o que vocêÂª deveria digitar, o que deixava a mêÂ¡quina com o cêÂ³digo
  novo no disco e o antigo na memêÂ³ria ê¢â¬â o jeito mais fêÂ¡cil de concluir que "a
  correêÂ§êÂ£o nêÂ£o funcionou". Se existe um serviêÂ§o systemd ativo, ele reinicia o
  serviêÂ§o; se nêÂ£o, usa `stop.sh` + `start.sh`. E devolve o que estava no ar:
  se a interface estava publicada na rede, volta publicada; se a interface de
  celular estava de pêÂ©, volta tambêÂ©m (`start.sh --mobile`). `--no-restart`
  desliga esse passo.
- **`npm install` tambêÂ©m roda quando nêÂ£o hêÂ¡ `node_modules`**, nêÂ£o sêÂ³ quando o
  `package.json` mudou ê¢â¬â clone novo nêÂ£o tinha por que exigir um passo extra.

## 1.12.7

### Corrigido
- **O `stop.sh` se matava sozinho.** Ele procurava qualquer processo cuja linha
  de comando citasse `server/server.mjs`, `vite` ou `concurrently` ê¢â¬â e a linha de
  comando do prêÂ³prio shell que roda o script cita exatamente isso. Ele derrubava
  o terminal e morria antes de encerrar o estêÂºdio, entêÂ£o "o stop nêÂ£o funcionou"
  era literalmente verdade. O filtro por diretêÂ³rio que o comentêÂ¡rio prometia
  tambêÂ©m nunca era aplicado: a variêÂ¡vel ia para o `awk` e nêÂ£o era usada, entêÂ£o
  outro projeto com Vite na mesma mêÂ¡quina estava no alcance. Agora sêÂ£o padrêÂµes
  que casam com o processo (e nêÂ£o com quem fala dele), o diretêÂ³rio de trabalho
  precisa estar dentro deste projeto, e nem o script nem o shell que o chamou
  entram na lista.

## 1.12.6

### Novo
- **A interface de celular passa a funcionar na VPS, em `/m` do mesmo domêÂ­nio.**
  Sem porta nova, sem segundo certificado: ela divide o domêÂ­nio, o TLS e a API
  com o desktop. `production-build.sh` agora constrêÂ³i as duas interfaces (a do
  celular com base `/m/`, senêÂ£o os arquivos apontariam para `/assets/ê¢â¬Â¦`, que
  pertence ao desktop, e a pêÂ¡gina abriria em branco sem erro nenhum no log), e
  `production-nginx.sh` publica as duas.
- **`npm run update` reconstrêÂ³i o celular tambêÂ©m**, quando existe `dist-mobile/`.
  Reconstruir sêÂ³ o desktop deixaria o telefone servindo o pacote antigo ê¢â¬â com o
  service worker ajudando a esconder isso.

### DocumentaêÂ§êÂ£o
- **Como instalar no celular (PWA), e por que hoje nêÂ£o instala.** O manifesto, os
  êÂ­cones e o service worker jêÂ¡ existiam; o que falta êÂ© HTTPS. O Chrome sêÂ³ oferece
  "Instalar" em contexto seguro, e `http://192.168.x.x:5300` nêÂ£o êÂ© ê¢â¬â entêÂ£o o
  worker nem registra. A tabela no README diz o que se obtêÂ©m em cada endereêÂ§o,
  incluindo que o iPhone adiciona êÂ  tela de inêÂ­cio mesmo em HTTP (êÂ­cone e tela
  cheia, sem offline).

### Detalhes que evitam armadilha
- `/m/` usa `alias` e nêÂ£o `root` no nginx: com `root` ele procuraria
  `dist-mobile/m/...` e devolveria 404 em tudo.
- `/m/sw.js` vai com `no-store`: senêÂ£o uma versêÂ£o nova do app fica presa atrêÂ¡s do
  service worker antigo e o telefone continua abrindo o de ontem.
- `/m` sem barra redireciona para `/m/` ê¢â¬â ninguêÂ©m digita a barra no celular.
- O manifesto e os êÂ­cones ficaram com caminho relativo, e o worker calcula o
  escopo a partir de `registration.scope`: o mesmo arquivo serve na raiz (dev) e
  em `/m/` (produêÂ§êÂ£o).

## 1.11.6

### Novo
- **Interface de celular, na porta 5300 (`npm run mobile`).** Duas telas: criar e
  galeria. Fala com a MESMA API, pelas mesmas rotas do desktop ê¢â¬â nada em `src/`
  foi tocado e nenhuma rota nova foi criada no servidor. Criar tem modo (com os
  subcontroles dele), imagem ou vêÂ­deo, provedor, modelo, prompt, refinar, anexo
  pela galeria ou pela cêÂ¢mera, o preêÂ§o antes de decidir, e um botêÂ£o grande.
  Galeria tem 30 por vez com "carregar mais", filtros de tipo, provedor e
  modelo, e toque para ver em tela cheia. êâ° instalêÂ¡vel (manifesto, êÂ­cones e um
  service worker que guarda sêÂ³ o esqueleto ê¢â¬â nunca `/api` nem mêÂ­dia, porque um
  histêÂ³rico velho em cache mostraria uma galeria vencida como se fosse a atual).
  Fica fora, de propêÂ³sito: catêÂ¡logo de modelos, projetos e configuraêÂ§êÂ£o.
- **Modo novo: Reframe (Mudar proporêÂ§êÂ£o).** êâ° o êÂºnico modo que nêÂ£o descreve um
  gêÂªnero de peêÂ§a ê¢â¬â descreve uma operaêÂ§êÂ£o, e por isso vale para qualquer assunto.
  Ele instrui o modelo a mudar a proporêÂ§êÂ£o **estendendo** a imagem, nunca
  cortando, esticando ou pondo faixas: o que jêÂ¡ existe permanece intocado na
  mesma escala, e o que falta em cima e embaixo (ou nas laterais) êÂ© inventado
  como continuaêÂ§êÂ£o natural da cena ê¢â¬â mesma luz, mesmo grêÂ£o, mesma perspectiva.
  Existe porque o caminho ingêÂªnuo, pedir a mesma imagem noutra proporêÂ§êÂ£o, faz o
  modelo cortar: de 16:9 para 9:16 sobra cerca de 32% da largura, quase sempre
  decapitando o personagem.

## 1.10.6

### Novo
- **ProduêÂ§êÂ£o em dois degraus, com os scripts prontos.** O degrau 1 jêÂ¡ existia
  (`install-service.sh`: sobe no boot, volta sozinho se morrer, log no
  `journalctl`). O degrau 2 sêÂ£o dois scripts novos:
  `production-build.sh` constrêÂ³i o `dist/` e troca a unit do systemd para
  `npm run server`; `production-nginx.sh` escreve o site, recarrega o nginx,
  abre 80/443, fecha a 5200 antiga e chama o certbot. Entre um e outro a
  interface fica fora do ar **de propêÂ³sito**: o Express serve `/media`,
  `/inputs`, `/previews` e `/projects`, mas nunca o `dist/`. Dois valores da
  config sêÂ£o deliberados ê¢â¬â upload atêÂ© 128 MB (o padrêÂ£o do nginx, 1 MB, recusaria
  uma referêÂªncia comum com um 413 que parece defeito do estêÂºdio) e espera de 15
  minutos no proxy (os 60s padrêÂ£o cortariam uma geraêÂ§êÂ£o de vêÂ­deo sadia com 504).
  `--print` mostra a config sem gravar nada. O README ganhou a seêÂ§êÂ£o explicando
  o que cada degrau compra e o que cobra.
- **O `update` reconstrêÂ³i sozinho quando existe `dist/`.** Em produêÂ§êÂ£o quem
  responde êÂ© o pacote construêÂ­do: sem isso, dava para atualizar e continuar
  servindo o bundle antigo sem perceber.

### Mudou
- **Refinar e Gerar ficaram um sobre o outro**, os dois sempre clicêÂ¡veis. Lado a
  lado, o Refinar era lido como enfeite do Gerar e passava despercebido.

## 1.9.6

### Novo
- **CêÂ³digo da raia no chip do modelo, com `K` quando hêÂ¡ quadro inicial/final.**
  `t2i`, `i2i`, `t2v`, `i2v`, `r2v` ê¢â¬â e **`i2vK`** quando o modelo trabalha por
  keyframe. Antes essa informaêÂ§êÂ£o sêÂ³ existia como frase ("vêÂ¡rias imagens de
  referêÂªncia"), que ocupava o chip inteiro, nêÂ£o dizia se havia keyframe, e sumia
  assim que o modelo era escolhido. Agora aparece na lista e continua no chip
  depois de selecionado.

### Corrigido
- **O nome do modelo sumia do chip.** Ele era o êÂºnico filho encolhêÂ­vel: faltando
  espaêÂ§o, ia a zero e o chip exibia provedor, capacidade e tipo ê¢â¬â tudo menos
  qual modelo estava escolhido. Quem cede espaêÂ§o primeiro passa a ser a frase de
  capacidade, e o nome ganhou um piso.
- **O botêÂ£o de ampliar do vêÂ­deo cobria a etiqueta de custo.** Os dois moravam no
  canto superior direito; o de ampliar desceu para a coluna da esquerda.
- **A tela cheia abria presa dentro da coluna de resultados.** Um ancestral com
  filtro vira bloco de contenêÂ§êÂ£o e o `position: fixed` passa a se medir por ele.
  Agora ela vai para o `body` por portal, como o seletor de modelos jêÂ¡ fazia.

## 1.8.6

### Novo
- **`install.sh`, `start.sh` e `stop.sh` na raiz.** O caminho comum em trêÂªs
  verbos. O install para no requisito que falta em vez de deixar vocêÂª com uma
  interface que abre e nêÂ£o responde; o start sobe destacado, espera a porta e
  mostra o `/api/health` (avisando que `authRequired` êÂ© o servidor funcionando);
  o stop encerra servidor e interface pelo padrêÂ£o do comando, filtrando pelo
  diretêÂ³rio do projeto para nêÂ£o derrubar outro Node da mêÂ¡quina. README ganhou a
  seêÂ§êÂ£o **Quick install**.

### Mudou
- **Gerar e Refinar agora sêÂ£o dois botêÂµes.** Era um sêÂ³, que dizia "Refinar
  prompt" e virava "Gerar" depois de refinar ê¢â¬â entêÂ£o o êÂºnico caminho visêÂ­vel
  para gerar passava pelo refinamento. Gerar direto jêÂ¡ existia, mas sêÂ³ pelo
  Ctrl+Enter, que ninguêÂ©m adivinha. Gerar êÂ© o primêÂ¡rio; refinar virou escolha.
  A tecla Enter continua refinando, de propêÂ³sito: transformar um hêÂ¡bito em
  gasto de crêÂ©dito seria uma armadilha cara.
- **Clicar no resultado abre em tela cheia.** Antes o clique nêÂ£o fazia nada e a
  êÂºnica forma de ver grande era baixar o arquivo ou abrir a cêÂ³pia do provedor.
  VêÂ­deo ganhou um botêÂ£o de ampliar, porque o clique no quadro cai nos controles
  nativos. Fecha no Esc ou clicando fora.

### Corrigido
- **O card de vêÂ­deo saêÂ­a torto no mural.** O elemento nêÂ£o declara proporêÂ§êÂ£o
  nenhuma atêÂ© o navegador ler os metadados: desenhava na caixa padrêÂ£o 300x150,
  o `object-fit: cover` cortava o quadro e o `min-height` deixava faixa preta.
  Agora a proporêÂ§êÂ£o real do arquivo êÂ© aplicada assim que os metadados chegam.
- **"Abrir a cêÂ³pia hospedada na fal" aparecia para qualquer provedor**, inclusive
  quando o arquivo estava na Agnes, na kie ou na Kling. O texto passa a nomear o
  provedor real do resultado.

## 1.7.6

### Corrigido
- **O `update` parava pedindo decisêÂ£o sobre um arquivo que ele mesmo deveria
  descartar.** A saêÂ­da do `git status --porcelain` era aparada inteira, o que
  comia o espaêÂ§o inicial da primeira linha: o caminho voltava como
  `erver/providers/kie.models.json` e deixava de casar com a lista de arquivos
  que a mêÂ¡quina regrava. O `doctor` tinha o mesmo defeito, exibindo
  `ackage.json`. Agora quem lêÂª a saêÂ­da êÂ© que apara o que precisa.

## 1.7.5

### Novo
- **`npm run doctor` ê¢â¬â os requisitos conferidos antes de culpar a rede.** Node,
  npm, git, `node_modules`, `.env` (inclusive chaves declaradas mas vazias, que
  falham como "credencial invêÂ¡lida" e mandam procurar no lugar errado),
  permissêÂ£o de escrita, as duas portas e o estado do repositêÂ³rio. Cada item
  responde o que se esperava, o que se achou e o comando que resolve. Sai com
  cêÂ³digo 1 quando algo impede o estêÂºdio de subir; avisos nêÂ£o travam nada. NêÂ£o
  escreve nada e nunca imprime valor de chave, sêÂ³ presenêÂ§a.
- **`npm run update` ê¢â¬â a atualizaêÂ§êÂ£o sem os tropeêÂ§os conhecidos.** Descarta os
  dois arquivos que a prêÂ³pria mêÂ¡quina reescreve (`kie.models.json` no boot,
  `package-lock.json` no install), avanêÂ§a sêÂ³ em fast-forward, reinstala
  dependêÂªncias apenas quando `package.json` mudou, roda o `doctor` no fim e diz
  como reiniciar. Qualquer outra alteraêÂ§êÂ£o local **interrompe** o update e êÂ©
  mostrada, em vez de atropelada.

### DocumentaêÂ§êÂ£o
- **As duas instalaêÂ§êÂµes viraram passo a passo numerado, com verificaêÂ§êÂ£o em cada
  ponto.** A da VPS comeêÂ§a no passo 0 (a versêÂ£o do Node, com o caminho do
  NodeSource e a alternativa do nvm) e termina com quatro checagens: `remote.sh
  status`, `ss` mostrando `0.0.0.0:5200`, o `/api/health` e a contagem de linhas
  `[server]` no log. O README explica que `authRequired` êÂ© o servidor
  funcionando, e que zero linha `[server]` êÂ© o servidor que nunca subiu.
- A seêÂ§êÂ£o de atualizaêÂ§êÂ£o passa a ser um comando sêÂ³, com o equivalente manual ao
  lado para quem quiser ver cada passo.

## 1.6.5

### DocumentaêÂ§êÂ£o
- **A versêÂ£o do Node virou passo 0 da instalaêÂ§êÂ£o, e ganhou um capêÂ­tulo de
  diagnêÂ³stico.** O README agora mostra como levar um Ubuntu ao Node 24 pelo
  NodeSource (e a alternativa com nvm, quando êÂ© preciso manter versêÂµes lado a
  lado), lembra de refazer `node_modules` depois da troca, e traz a seêÂ§êÂ£o
  "quando a interface abre mas nada carrega" ê¢â¬â o `ECONNREFUSED` em massa que
  parece rede e êÂ© versêÂ£o. O runbook de VPS ganhou o mesmo passo 0, com a nota de
  que o Node do nvm nêÂ£o êÂ© encontrado por um serviêÂ§o do systemd sem ajustar o
  `PATH`. A tabela de sintomas cobre ainda o `authRequired` (que êÂ© o servidor
  funcionando), o `git pull` travado pelos dois arquivos que a mêÂ¡quina regrava
  sozinha, e a porta fechada por falta de regra de firewall.

## 1.6.4

### Corrigido
- **Node antigo agora falha explicando, em vez de matar o servidor calado.** Em
  uma VPS com Node 20 o servidor saêÂ­a com cêÂ³digo 1 num
  `ERR_UNKNOWN_BUILTIN_MODULE: node:sqlite` ê¢â¬â o banco usa esse mêÂ³dulo interno,
  que sêÂ³ existe a partir do Node 22.5. Como sêÂ³ o Vite subia, a tela abria e toda
  chamada `/api/` dava `ECONNREFUSED`: o sintoma parecia rede ou proxy, e a
  causa era versêÂ£o. Agora `npm run dev` e `npm run server` passam antes por um
  `server/preflight_node.mjs`, que confere a versêÂ£o e imprime o que instalar
  (apt ou nvm). A checagem mora num arquivo separado de propêÂ³sito: import de ESM
  êÂ© resolvido antes de qualquer linha rodar, entêÂ£o uma verificaêÂ§êÂ£o dentro do
  prêÂ³prio `server.mjs` nunca chegaria a executar. O `package.json` tambêÂ©m passa
  a declarar `engines`.

## 1.6.3

### Mudou
- **A confirmaêÂ§êÂ£o de troca de raia virou um diêÂ¡logo do app.** Na 1.6.2 ela usava
  `window.confirm`, que desenha uma caixa clara do navegador no meio de uma
  interface escura ê¢â¬â e que o usuêÂ¡rio pode suprimir no prêÂ³prio navegador, o que
  faria a troca voltar a ser silenciosa. Agora êÂ© um `ConfirmDialog` com os
  tokens do app: fecha no Esc, no clique fora e no botêÂ£o de cancelar, confirma
  no Enter, e o botêÂ£o de confirmar recebe o foco ao abrir.

## 1.6.2

Duas correêÂ§êÂµes no caminho da imagem de referêÂªncia: uma que impedia usar
referêÂªncia sem chave do fal, outra que trocava o modelo sem avisar.

### Corrigido
- **Imagem para imagem funciona sem `FAL_KEY`.** A rota `/api/upload` chamava o
  storage do fal para QUALQUER provider. Texto para imagem passava porque nêÂ£o
  sobe arquivo; imagem para imagem morria com "fal rejected the current API
  credentials" ê¢â¬â a mesma mensagem de chave invêÂ¡lida, mesmo quando a chave
  simplesmente nêÂ£o existia. O upload remoto virou opcional: sem chave (ou se ele
  falhar) a referêÂªncia canêÂ´nica êÂ© a cêÂ³pia local em `/inputs/`, que o
  `resolveAssetForProvider` jêÂ¡ entrega no formato de cada provider ê¢â¬â caminho
  local para o CLI do Kling, base64 para a Agnes.

### Mudou
- **Anexar imagem em modelo texto para X pergunta antes de trocar de raia.** O
  atalho continua: o app oferece o modelo irmêÂ£o que aceita referêÂªncia. Mas a
  troca era silenciosa ê¢â¬â o modelo mudava sem o usuêÂ¡rio mandar e ele sêÂ³ descobria
  depois, no rodapêÂ©. Agora confirma. A aprovaêÂ§êÂ£o vale para o lote inteiro de
  arquivos do mesmo clique e êÂ© zerada quando o modelo êÂ© escolhido na mêÂ£o.

## 1.5.2

Vinte e trêÂªs commits desde a 1.4.2. O fio que atravessa quase todos: a interface
declarava menos do que o servidor jêÂ¡ sabia, e o que nêÂ£o era declarado falhava
tarde ê¢â¬â no meio da geraêÂ§êÂ£o, com mensagem genêÂ©rica.

### Novo
- **Quadro inicial e final como dois seletores nomeados e numerados.** Modelo que
  aceita primeiro e êÂºltimo quadro para de receber uma lista anêÂ´nima onde a ordem
  de anexo decidia o papel de cada imagem. Dez rotas hoje, incluindo as do Kling
  pela rota prêÂ³pria.
- **Capacidade de referêÂªncia êÂ  vista.** Cada modelo anuncia o que aceita antes de
  vocêÂª anexar: *1 imagem*, *atêÂ© 10*, *quadro inicial + final*. Sai do schema do
  endpoint, nêÂ£o de lista escrita êÂ  mêÂ£o.
- **Filtro por provedor no seletor de modelo**, e a lista abre rolada atêÂ© o
  modelo em uso, nêÂ£o no topo.
- **Modos de fêÂ¡brica editêÂ¡veis.** Os sete deixaram de ser vitrine: dêÂ¡ para
  editar, esconder e restaurar, submodos inclusive. O original continua no
  cêÂ³digo ê¢â¬â o que vocêÂª muda vira uma camada por cima, em `data/modes.json`.
- **Acesso remoto num comando** (`scripts/remote.sh`), com a senha oferecida
  antes de a porta abrir, e `scripts/install-service.sh` para a unit do systemd.
- **Oito modelos novos do kie.ai**, com o catêÂ¡logo agora gerado do OpenAPI da
  documentaêÂ§êÂ£o em vez de escrito êÂ  mêÂ£o.

### Corrigido
- **A interface ignorava `BENCH_WEB_HOST` do `.env`.** O Vite nêÂ£o carrega `.env`
  ao avaliar sua configuraêÂ§êÂ£o; o servidor lia o arquivo e a interface nêÂ£o. Numa
  VPS isso dava `remote.sh` dizendo OPEN, firewall liberado e a porta recusando
  conexêÂ£o de fora.
- **Porta ocupada era resolvida em silêÂªncio** subindo uma segunda interface em
  5201, que nenhum firewall liberava. Agora falha e diz.
- **A API subia em todas as interfaces.** `BENCH_API_HOST` passa a ser
  `127.0.0.1` por padrêÂ£o: publicar a interface nêÂ£o publica mais a porta que
  grava arquivo e gasta dinheiro.
- **Dois dos quatro modelos do kie nêÂ£o existiam** (`nano-banana-pro/edit`,
  `veo3_fast`) e sêÂ³ falhariam na hora de gerar. O gerador valida cada id antes
  de gravar.
- **Unidade de cobranêÂ§a desconhecida valia 1.** O Seedance 2.5 êÂ© cobrado em
  "1000 tokens" e anunciava US$ 0,0214 fixo, igual para 5s e 30s.
- **CrêÂ©dito medido virou dêÂ³lar verificado.** O kie publica pares preêÂ§o/crêÂ©dito em
  nove grupos e a razêÂ£o bate em todos: US$ 0,005 por crêÂ©dito.
- **ReferêÂªncia vinda de `/previews` ou `/projects`** chegava crua no provedor.
- **O stderr do CLI do Kling era descartado**, entêÂ£o todo erro dele virava
  "sessêÂ£o expirada".
- **`--tailImage` ia para modelo que nêÂ£o aceita**, e modelos de atêÂ© 7 ou 10
  referêÂªncias recebiam sêÂ³ a primeira, em silêÂªncio.
- **Busca anulava o filtro de saêÂ­da** no seletor de modelo.
- **Texto solto na fileira de modos** parecia um modo sem botêÂ£o; e os atalhos da
  barra, por serem lista fixa, sobreviviam ao modo escondido e mostravam o nome
  velho do modo renomeado.

### DocumentaêÂ§êÂ£o
- README dividido: instalar/operar/manter aqui, o que o sistema êÂ© em
  `docs/ABOUT.md`. Trilhas separadas para instalaêÂ§êÂ£o local e em VPS, mais
  seêÂ§êÂµes de chaves, senha e manutenêÂ§êÂ£o.
- `docs/ACESSO-REMOTO.md` e `docs/KIE-MODELOS.md` (levantamento dos 169 modelos
  do kie, com o que estêÂ¡ registrado e por quêÂª).
- Guia de uso publicado em `guia/`, no GitHub Pages.

## 1.4.2

### Novo
- **Interface bilêÂ­ngue (pt-BR / en), com o portuguêÂªs como padrêÂ£o.** Nenhuma
  frase voltou a ser escrita dentro do JSX: cada texto virou uma chave e as duas
  traduêÂ§êÂµes moram em `src/i18n/pt-BR.js` e `src/i18n/en.js`. O merge com o
  upstream (`promptadvisers/bench-studio-public`) segue limpo ê¢â¬â quando ele mexe
  num componente, o conflito êÂ© no cêÂ³digo, nunca em cada frase da tela.
  - Ordem de escolha do idioma: `?lang=` na URL ê¢â â escolha guardada no navegador
    ê¢â â idioma do navegador ê¢â â pt-BR. Quem chega de fora cai em inglêÂªs sozinho.
  - Seletor **PT/EN** no canto direito da barra do topo (e na tela de senha).
  - O inglêÂªs êÂ© o êÂºnico fallback de chave faltando: uma chave sem traduêÂ§êÂ£o
    aparece em inglêÂªs, nunca em portuguêÂªs no meio da interface em inglêÂªs.
- **GlossêÂ¡rio embutido** (`<Termo id="seed" />`). O jargêÂ£o que a pessoa vai
  reencontrar em qualquer outra ferramenta ê¢â¬â *prompt*, *seed*, *upscale*,
  *engine*, *provider*, *aspect ratio*, *MCP* ê¢â¬â continua em inglêÂªs, mas com a
  explicaêÂ§êÂ£o pendurada nele, no idioma da interface e disponêÂ­vel ao leitor de
  tela.
- **Erros do servidor agora carregam um `code`** estêÂ¡vel junto da frase original.
  A interface traduz pelo cêÂ³digo e cai na frase crua quando o cêÂ³digo êÂ© novo. O
  campo `error` continua idêÂªntico, entêÂ£o o MCP, a skill e qualquer outro
  consumidor nêÂ£o regridem.

### Corrigido
- **A barra do topo nêÂ£o cabia mais na tela do celular** ê¢â¬â e isso jêÂ¡ era verdade
  antes desta versêÂ£o: em 390px o conteêÂºdo do cabeêÂ§alho media 498px, com 63px
  sobrando para fora (o seletor de idioma teria levado isso a 108px). Agora os
  controles encolhem juntos abaixo de 660px, a marca perde a versêÂ£o e o bloco
  `Usage` sai (o mesmo nêÂºmero estêÂ¡ no painel de custos). Medido em 360px, 390px
  e 414px: zero de transbordo. O teste `mobile layouts have no horizontal
  overflow`, que reprovava, passa.
- Em 768px o seletor tambêÂ©m estourava a linha; abaixo de 980px a marca cede
  espaêÂ§o e o botêÂ£o de idioma ficou compacto.

### Notas
- Os **valores** enviados aos modelos continuam em inglêÂªs de propêÂ³sito (êÂ© onde
  eles rendem melhor): os submodos de cena, os enums de parêÂ¢metro e o prompt
  final saem em inglêÂªs mesmo com a interface em portuguêÂªs.
- A suêÂ­te Playwright fixa `locale: "en-US"` e afirma o texto em inglêÂªs; o
  caminho em portuguêÂªs tem dois testes prêÂ³prios, que forêÂ§am `?lang=pt-BR`.

## 1.3.2

### Novo
- **Tela de configuraêÂ§êÂ£o** (botêÂ£o `Config`, no topo êÂ  direita, junto de Usage e
  Ledger). Mostra, por variêÂ¡vel: se estêÂ¡ presente, de onde veio (ambiente
  exportado, `.env` do projeto, `~/.env`), os 4 êÂºltimos caracteres e o que ela
  habilita. **Nenhum valor de segredo êÂ© enviado ao navegador** ê¢â¬â presenêÂ§a,
  origem e cauda, nada alêÂ©m disso. Grava no `.env` do projeto com escrita
  atêÂ´mica e permissêÂ£o `600`, preservando comentêÂ¡rios e variêÂ¡veis desconhecidas.
- **GravaêÂ§êÂ£o sêÂ³ da prêÂ³pria mêÂ¡quina.** `POST /api/config` responde 403 quando a
  requisiêÂ§êÂ£o nêÂ£o vem de loopback; com `--lan` a tela fica em modo leitura para
  quem estêÂ¡ na rede. A checagem êÂ© no socket, nêÂ£o numa flag: `BENCH_WEB_HOST`
  governa em que interface o Vite escuta, nêÂ£o de onde a requisiêÂ§êÂ£o chegou.
- **Aviso de exposiêÂ§êÂ£o.** Com o estêÂºdio publicado na rede, a tela diz o que isso
  significa: nêÂ£o hêÂ¡ autenticaêÂ§êÂ£o nenhuma, e quem alcanêÂ§a a porta gera com as
  suas chaves e lêÂª o seu histêÂ³rico.
- **Teste de provedor pela tela** (`POST /api/config/test/:provider`): pinga de
  verdade e devolve o motivo quando falha.
- **Error boundary por workspace.** Uma exceêÂ§êÂ£o numa aba vira um cartêÂ£o de erro
  naquela aba, com o resto do estêÂºdio vivo.

### Corrigido
- **A aba Models derrubava o estêÂºdio inteiro.** `creditIds` era usado no botêÂ£o
  "Plan credits" e nunca declarado: `ReferenceError` no render, React desmonta a
  êÂ¡rvore e a pêÂ¡gina fica preta ê¢â¬â nêÂ£o sêÂ³ o catêÂ¡logo, o app todo. `freeIds` e
  `creditIds` agora saem de `cost_class`, derivado do adapter, em vez da lista
  fixa `["agnes","ARCKHêimg"]` que tinha ficado para trêÂ¡s na interface.
- **O `.env` do projeto nunca era lido.** O servidor sêÂ³ carregava `~/.env`,
  embora `.env.example` sempre tenha documentado a precedêÂªncia com o arquivo do
  projeto no meio. Quem copiava o exemplo para `.env` nêÂ£o via efeito nenhum.
- **`BENCH_DATA_DIR` vindo de arquivo era ignorado em silêÂªncio**: o carregamento
  do ambiente rodava depois de `DATA` jêÂ¡ ter sido resolvido. O carregamento
  passou para antes de qualquer constante derivada de env.
- **Sem `FAL_KEY`, o estêÂºdio nêÂ£o subia.** Morria no boot com `exit(1)`,
  contradizendo a regra que vale para todos os outros provedores ê¢â¬â cada um
  aparece indisponêÂ­vel com o motivo. Quem usa sêÂ³ Agnes ou os modelos locais nêÂ£o
  conseguia nem abrir a interface para descobrir o que faltava. Agora sobe com
  um aviso, e os 37 modelos fal aparecem indisponêÂ­veis.
- **A suêÂ­te e2e nunca tinha rodado nesta mêÂ¡quina** (o Chromium do Playwright nêÂ£o
  estava instalado). O teste `primary navigation ... without console errors`
  cobria exatamente o bug do catêÂ¡logo.

## 1.2.2

### Novo
- **ReferêÂªncia de acabamento configurêÂ¡vel pela tela** (Websites e Documents), em
  vez de sêÂ³ variêÂ¡vel de ambiente. Caminho inexistente êÂ© recusado na hora.
- Motores de modelo (Qwen local, OpenRouter) passam a receber a referêÂªncia como
  **resumo de design** ê¢â¬â tokens, fontes, paleta, raios. Injetar o HTML cru
  afogava o pedido: num teste medido, ocupou ~99% do prompt e a saêÂ­da ignorou a
  referêÂªncia por completo.

### Corrigido
- `stderrReason` ignorava a mensagem de um `throw new Error(...)`: o padrêÂ£o
  exigia prefixo antes de "Error", casando com `TypeError` e falhando no `Error:`
  puro. A tela mostrava um quadro do stack no lugar do motivo.

## 1.1.2

### Novo
- Provedor vira chip com filtro e interruptor prêÂ³prio no catêÂ¡logo.
- Rota (provedor) visêÂ­vel ao lado do nome do modelo no seletor do Create.

### Corrigido
- "GrêÂ¡tis" era suposiêÂ§êÂ£o escrita na interface; virou classe de custo derivada do
  orêÂ§amento de cada adapter (`no cost`, `plan credits`, `paid`, `priced after run`).

## 1.0.1

### Corrigido
- Clicar num card para ligar um modelo levava para a tela de criaêÂ§êÂ£o. O modo
  curadoria escondido acabou: cada card tem interruptor prêÂ³prio, sempre visêÂ­vel.

## 1.0.0

Primeira versêÂ£o desta linha: camada de providers (fal, Agnes, KIE, Kling,
ARCKHêimg), aba de modos, curadoria de catêÂ¡logo, construtor com motor escolhêÂ­vel
e cadeia de refino de prompt com fallback.
