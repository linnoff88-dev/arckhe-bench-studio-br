ï»¿# Acesso remoto e instalaêÂ§êÂ£o em VPS

O que ficou decidido, por quêÂª, e o que fazer na prêÂ¡tica. Vale para VPS, para a
mêÂ¡quina do escritêÂ³rio vista de casa, e para qualquer caso em que o estêÂºdio
precise ser alcanêÂ§ado de fora.

VersêÂ£o de referêÂªncia: **1.5.2** (este repositêÂ³rio).

---

## 1. O resumo, se vocêÂª sêÂ³ quer o comando

Numa mêÂ¡quina nova que vai ser alcanêÂ§ada de fora, nesta ordem:

```bash
node -v                     # PRECISA ser 22.5+ ê¢â¬â veja o passo 0 abaixo
git clone git@github.com:linnoff88-dev/bench-studio-br.git
cd bench-studio-br
./instalar.sh               # dependêÂªncias, .env e a conferêÂªncia de requisitos
npm run set-password        # antes de abrir a porta, nêÂ£o depois
./scripts/remote.sh open    # publica a interface + regra de firewall
ufw allow 5300/tcp          # sêÂ³ se quiser a interface de celular alcanêÂ§êÂ¡vel
./start.sh --mobile         # sobe, espera as portas e diz o que respondeu
```

Ao terminar de trabalhar: `./stop.sh` (e `./scripts/remote.sh close` para
fechar a porta).

**Para atualizar, depois, êÂ© um comando sêÂ³: `./atualizar.sh`.** Ele busca o cêÂ³digo
novo ANTES de executar a lêÂ³gica de atualizaêÂ§êÂ£o ê¢â¬â a ordem importa, porque quem
roda a atualizaêÂ§êÂ£o êÂ© a cêÂ³pia que estêÂ¡ no disco, a antiga; sem inverter isso, uma
melhoria no atualizador sêÂ³ valeria da prêÂ³xima vez. Ele tambêÂ©m limpa sozinho o que
a mêÂ¡quina regrava e o `nohup.out`, reinstala dependêÂªncias quando preciso,
reconstrêÂ³i o que existir, confere requisitos e **reinicia devolvendo o que estava
no ar** ê¢â¬â inclusive a interface de celular, se ela estava de pêÂ©.

**Quando algo nêÂ£o estiver funcionando: `./resolver.sh`.** Ele confere na ordem em
que as coisas quebram (Node, dependêÂªncias, API parada, interfaces, firewall) e
termina comparando a versêÂ£o do disco com a do processo em execuêÂ§êÂ£o ê¢â¬â divergêÂªncia
ali êÂ© a causa clêÂ¡ssica de "a correêÂ§êÂ£o nêÂ£o funcionou".

### Passo 0: a versêÂ£o do Node, antes de tudo

Um Ubuntu recêÂ©m-instalado costuma vir com Node 20, e nele **o servidor nêÂ£o sobe**
ê¢â¬â o banco importa `node:sqlite`, que sêÂ³ existe a partir do 22.5. O sintoma êÂ©
cruel: o Vite sobe assim mesmo, a tela abre em `:5200`, e todo `/api/` responde
`ECONNREFUSED`, o que parece firewall ou proxy quando êÂ© versêÂ£o.

Para levar o sistema ao Node 24, sem manter vêÂ¡rias versêÂµes lado a lado:

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | bash -
apt install -y nodejs
node -v && npm -v
```

Esse caminho êÂ© o mais simples, mas **substitui** o Node do sistema. Se vocêÂª
precisa de vêÂ¡rias versêÂµes convivendo (outros projetos na mesma VPS), use o nvm:
`nvm install 24 && nvm use 24` ê¢â¬â e leia a nota sobre `PATH` do systemd na seêÂ§êÂ£o
6, porque o Node do nvm nêÂ£o êÂ© encontrado por um serviêÂ§o.

Se as dependêÂªncias jêÂ¡ tinham sido instaladas sob o Node velho, refaêÂ§a:
`rm -rf node_modules && npm install`.

Desde a 1.6.4 o `npm run dev` recusa a subir em Node antigo e diz o que instalar,
em vez de morrer com um stack trace. Feito nesta VPS em 2026-08-18: era Node
20.20.0, foi para 24.19.0 por esse mesmo comando do NodeSource.

Ao terminar:

```bash
./scripts/remote.sh close
```

`./scripts/remote.sh status` responde a qualquer momento: aberto ou fechado, em
que porta, com ou sem senha, firewall ativo ou nêÂ£o.

### Antes de depurar: qual mêÂ¡quina, qual porta

A maior parte do tempo perdido numa VPS nêÂ£o êÂ© gasta com defeito. êâ° gasta
depurando o servidor errado. Duas checagens, sempre primeiro:

```bash
hostname             # êÂ© esta a mêÂ¡quina que serve o estêÂºdio?
curl -s ifconfig.me  # e êÂ© este o IP para onde o seu domêÂ­nio aponta?
```

Com mais de um servidor, êÂ© perfeitamente possêÂ­vel atualizar um, reiniciar,
verificar ê¢â¬â e estar olhando o outro no navegador o tempo inteiro. Confirme a
versêÂ£o pelo **processo que estêÂ¡ rodando**, nunca pelos arquivos:

```bash
curl -s localhost:8787/api/health
```

`authRequired` ali êÂ© o servidor funcionando, pedindo a senha que vocêÂª definiu.

**DomêÂ­nio que resolve para outra mêÂ¡quina nêÂ£o tira certificado.** O Let's Encrypt
valida batendo no IP que o nome resolve. Se `dig +short seu.dominio` nêÂ£o for
igual ao `curl -s ifconfig.me` da mêÂ¡quina do estêÂºdio, o `production-nginx.sh`
falha no certbot, e nêÂ£o hêÂ¡ flag que contorne. Arrume o registro A antes ê¢â¬â ou
aponte um subdomêÂ­nio novo para a mêÂ¡quina certa, o que nêÂ£o mexe em nada que jêÂ¡
funciona.

### A interface de celular nêÂ£o responde

Ela êÂ© um **processo separado** do desktop. Atualizar, reiniciar ou abrir o
desktop nêÂ£o diz nada sobre ela.

```bash
ss -tlnp | grep -E '5200|5300'   # a 5300 aparece? e em 0.0.0.0, nêÂ£o 127.0.0.1?
```

- **Nada na 5300** ê¢â¬â ela nunca foi iniciada. `./start.sh --mobile` sobe as duas;
  o `npm run update` devolve o que jêÂ¡ estava no ar, que nêÂ£o êÂ© a mesma coisa que
  iniciar algo pela primeira vez.
- **Na 5300 mas o celular nêÂ£o alcanêÂ§a** ê¢â¬â firewall: `ufw allow 5300/tcp`.
- **Subiu e morreu** ê¢â¬â o motivo estêÂ¡ no log, e o jeito mais rêÂ¡pido de ler êÂ©
  rodar no primeiro plano, onde nada engole o erro:

```bash
npm run mobile 2>&1 | head -30
```

`Missing script: mobile`, ou pasta `mobile/` inexistente, significam a mesma
coisa: o pull nêÂ£o entrou. Rode `npm run update` e leia a saêÂ­da atêÂ© o fim ê¢â¬â ele
para e nomeia os arquivos quando alguma alteraêÂ§êÂ£o local seria atropelada.

Em produêÂ§êÂ£o atrêÂ¡s do nginx nada disso se aplica: o celular êÂ© servido em `/m` do
mesmo domêÂ­nio e a porta 5300 nêÂ£o êÂ© usada.

---

## 2. Por que a senha vem antes da porta

Esta êÂ© a regra que organiza todo o resto:

> **A senha sêÂ³ pode ser definida na prêÂ³pria mêÂ¡quina.** Pela rede êÂ© 403 ê¢â¬â mesmo
> com sessêÂ£o vêÂ¡lida, mesmo jêÂ¡ logado com a senha certa.

`server/server.mjs` recusa `POST /api/config/password` de qualquer origem que nêÂ£o
seja loopback. O mesmo vale para gravar chave de provedor.

NêÂ£o êÂ© descuido, êÂ© a proteêÂ§êÂ£o principal do modo aberto. O estêÂºdio sobe **sem
senha** de propêÂ³sito. Se a gravaêÂ§êÂ£o fosse liberada pela rede, o primeiro estranho
que achasse a porta aberta poderia **definir uma senha e trancar o dono para
fora** ê¢â¬â sem recuperaêÂ§êÂ£o por e-mail, sem nada a fazer alêÂ©m de voltar ao SSH.
Do jeito atual, quem tem a mêÂ¡quina sempre ganha.

A consequêÂªncia prêÂ¡tica êÂ© a assimetria: **depois que a porta abre, ninguêÂ©m do
outro lado consegue mais fechar essa brecha**. Por isso o momento de pêÂ´r a senha
êÂ© a instalaêÂ§êÂ£o, e por isso o `remote.sh open` pergunta antes de abrir.

### O que o `open` faz com isso

```
!  No password: whoever reaches the address gets in ê¢â¬â that is the default.
   Set a password now? [Y/n]
```

- `Y` ê¢â â chama o `npm run set-password` de verdade (pergunta duas vezes, nêÂ£o
  ecoa, nêÂ£o passa por argumento nem pelo histêÂ³rico do shell).
- `n`, Enter, ou **nenhum terminal** (pipe, CI, cron) ê¢â â abre sem senha e avisa em
  vermelho. NêÂ£o bloqueia ê¢â¬â decisêÂ£o consciente.

### Como trocar a senha depois

Sempre na mêÂ¡quina:

```bash
npm run set-password              # define ou substitui; vale na hora, sem restart
npm run set-password -- --remove  # remove
```

Esqueceu? Apague a linha `BENCH_PASSWORD` do `.env` e reinicie. êâ° o caminho de
recuperaêÂ§êÂ£o, de propêÂ³sito: quem tem o arquivo jêÂ¡ tem as chaves dentro dele.

---

## 3. O que o `remote.sh` faz, exatamente

TrêÂªs verbos, um arquivo de estado.

| Comando | O que faz |
|---|---|
| `./scripts/remote.sh open` | oferece a senha, publica a interface, abre a porta no ufw, grava o estado |
| `./scripts/remote.sh close` | lêÂª o estado e desfaz exatamente aquilo |
| `./scripts/remote.sh status` | aberto/fechado, porta, senha, firewall |

Flags:

```bash
./scripts/remote.sh open --ip 203.0.113.7   # sêÂ³ esse endereêÂ§o, nêÂ£o a internet
./scripts/remote.sh open --firewall         # tambêÂ©m liga o ufw (SSH liberado antes)
```

O que ele toca, e nada alêÂ©m disso:

- `.env` ê¢â â `BENCH_WEB_HOST=0.0.0.0` e `BENCH_API_HOST=127.0.0.1`, com `chmod 600`
- `ufw` ê¢â â `allow OpenSSH`, depois `allow <porta>/tcp`
- `data/remote.state` ê¢â â porta, valor anterior de `BENCH_WEB_HOST`, se a regra foi
  criada, restriêÂ§êÂ£o de IP e o horêÂ¡rio

DecisêÂµes dentro do script:

- **O `close` lêÂª o estado, nêÂ£o chuta.** Ele desfaz o que aquele `open` fez, nêÂ£o
  o que um `open` genêÂ©rico costuma fazer.
- **A regra de SSH êÂ© liberada antes de qualquer `ufw enable` e nunca êÂ©
  removida.** Remover essa regra êÂ© como as pessoas se trancam para fora do
  prêÂ³prio servidor.
- **Idempotente.** Rodar duas vezes nêÂ£o quebra.
- **Ele avisa se a porta continua escutando** depois do `close` ê¢â¬â êÂ© o processo
  antigo, que precisa de restart.
- **Ele nêÂ£o liga o firewall sozinho.** Se o ufw estiver instalado e inativo, ele
  diz isso e oferece o `--firewall`, em vez de mudar a polêÂ­tica da mêÂ¡quina por
  conta prêÂ³pria.

---

## 4. A API nunca êÂ© publicada

MudanêÂ§a de comportamento na 1.4.2: `app.listen(PORT)` virou
`app.listen(PORT, BENCH_API_HOST)`, com padrêÂ£o `127.0.0.1`.

Antes, a API escutava em todas as interfaces. Publicar a interface publicava
junto a porta 8787 ê¢â¬â que êÂ© a que grava arquivo, chama provedor e gasta dinheiro ê¢â¬â
sem ninguêÂ©m ter pedido. Agora sêÂ³ a interface (5200) vai para fora; a API atende a
interface, que roda na mesma mêÂ¡quina.

O opt-out consciente existe: `BENCH_API_HOST=0.0.0.0`. Tenha um motivo.

---

## 5. A tela de Config vista da rede

Ela êÂ© a mesma tela para quem estêÂ¡ na mêÂ¡quina e para quem chega de fora ê¢â¬â sêÂ³ que
em modo leitura, porque o servidor recusa a gravaêÂ§êÂ£o de qualquer jeito. O aviso
de exposiêÂ§êÂ£o deixou de mentir quando hêÂ¡ senha; o resto da limpeza abaixo veio do
repositêÂ³rio irmêÂ£o `bench-studio-en` e ainda **nêÂ£o** estêÂ¡ toda aqui:

| Item | Aqui hoje |
|---|---|
| aviso de exposiêÂ§êÂ£o | **corrigido**: sem senha, alerta vermelho; com senha, aviso informativo lembrando que o trêÂ¡fego êÂ© HTTP puro |
| campo de senha desabilitado, sem dizer o que fazer | **pendente** ê¢â¬â falta mostrar o comando que resolve e o motivo da trava |
| campos de chave desabilitados, sem explicaêÂ§êÂ£o | **pendente** ê¢â¬â falta "defina na mêÂ¡quina" + link do provedor |
| caminho absoluto do `.env` visêÂ­vel | **pendente** ê¢â¬â deveria sumir em modo leitura; ele denuncia, entre outras coisas, se o processo roda como root |
| botêÂ£o `Test` ativo pela rede | **pendente** ê¢â¬â testar dispara chamada ao provedor: êÂ© aêÂ§êÂ£o, nêÂ£o leitura |
| botêÂµes de salvar cinzentos | **pendente** ê¢â¬â deveriam sumir |

O que continua visêÂ­vel pela rede sem senha: quais provedores existem, se cada
chave estêÂ¡ presente e seus 4 êÂºltimos caracteres. **Nunca o valor.**

---

## 6. Deixando no ar com seguranêÂ§a

Em ordem do que mais protege:

1. **Senha na instalaêÂ§êÂ£o.** `npm run set-password` antes do `open`. Sem ela, a
   porta êÂ© a êÂºnica barreira entre a internet e seus arquivos gerados.
2. **API em loopback.** êâ° o padrêÂ£o. `BENCH_API_HOST=0.0.0.0` êÂ© opt-out.
3. **Restringir quem alcanêÂ§a.** `remote.sh open --ip <seu-ip>` ganha de porta
   aberta. Tailscale ganha das duas, e nêÂ£o abre porta nenhuma.
4. **Firewall ligado.** `remote.sh open --firewall`. Confira **tambêÂ©m** o painel
   de firewall do provedor da VPS: ele fica na frente do ufw e nêÂ£o obedece a
   ninguêÂ©m dentro da mêÂ¡quina.
5. **HTTPS na frente.** DomêÂ­nio apontado, nginx ou Caddy com Let's Encrypt
   servindo o `dist/` do `npm run build` e encaminhando `/api`, `/media`,
   `/previews`, `/inputs` e `/projects` para `127.0.0.1:8787`. Depois disso,
   feche a 5200 de vez.
6. **UsuêÂ¡rio prêÂ³prio, nêÂ£o root**, sob unidade systemd, com `.env` em `600` ê¢â¬â que
   êÂ© como o estêÂºdio jêÂ¡ grava.
7. **Fechar quando o teste acabar.** `./scripts/remote.sh close`. A exposiêÂ§êÂ£o
   esquecida êÂ© a que custa crêÂ©dito de provedor.

### AtenêÂ§êÂ£o ao montar o nginx

A trava "sêÂ³ grava quem estêÂ¡ na mêÂ¡quina" (`server/config_store.mjs`, `isLoopback`) aceita a
requisiêÂ§êÂ£o quando o socket êÂ© loopback **e** o `X-Forwarded-For` tambêÂ©m êÂ© local ê¢â¬â
ou quando nêÂ£o hêÂ¡ `X-Forwarded-For` nenhum.

AtrêÂ¡s de um proxy, quem abre o socket êÂ© o proxy, em 127.0.0.1. Se o nginx **nêÂ£o**
mandar `X-Forwarded-For`, todo mundo passa a parecer local e a gravaêÂ§êÂ£o de chaves
fica aberta para a internet. O proxy do Vite manda (`xfwd: true` no
`vite.config.js`), por isso hoje funciona.

**Ao colocar nginx na frente, configure `proxy_set_header X-Forwarded-For`.**
Isto estêÂ¡ registrado como pendêÂªncia: o servidor deveria falhar fechado nesse
caso, em vez de depender da configuraêÂ§êÂ£o do proxy estar certa.

---

## 7. VariêÂ¡veis envolvidas

| VariêÂ¡vel | PadrêÂ£o | Para que serve |
|---|---|---|
| `BENCH_WEB_HOST` | `127.0.0.1` | em que interface a UI escuta. O `remote.sh` mexe nela; vocêÂª nêÂ£o precisa |
| `BENCH_API_HOST` | `127.0.0.1` | em que interface a API escuta. Mudar isto êÂ© publicar a API |
| `BENCH_WEB_PORT` | `5200` | porta da interface |
| `PORT` / `BENCH_API_PORT` | `8787` | porta da API |
| `BENCH_PASSWORD` | vazio | hash scrypt da senha. NêÂ£o edite na mêÂ£o: use `npm run set-password` |

Ordem de leitura: exportado no shell > `.env` do projeto > `~/.env`.

---

## 8. O que ficou em aberto

TrêÂªs coisas conhecidas, nenhuma delas bloqueia o uso:

1. **`isLoopback` atrêÂ¡s de proxy reverso** ê¢â¬â descrito na seêÂ§êÂ£o 6. SêÂ³ morde com
   nginx/Caddy na frente. A correêÂ§êÂ£o seria falhar fechado (exigir o cabeêÂ§alho
   explêÂ­cito quando o estêÂºdio estêÂ¡ exposto), em vez de confiar na configuraêÂ§êÂ£o
   do proxy.
2. **A tela de Config em modo leitura ainda estêÂ¡ pela metade** ê¢â¬â ver a tabela da
   seêÂ§êÂ£o 5: campos desabilitados sem explicaêÂ§êÂ£o, caminho do `.env` êÂ  mostra e
   botêÂ£o `Test` ativo pela rede.
3. **O e2e depende de `FAL_KEY`.** Dois testes falham em mêÂ¡quina sem chave:
   `e2e.spec.mjs:71` procura no seletor um modelo da fal que nêÂ£o aparece sem
   chave, e `e2e.spec.mjs:195` compara um snapshot cuja barra de controles mostra
   outro modelo default. SêÂ£o 4 falhas contando desktop e mobile. ConsequêÂªncia:
   `npm run test:release` nêÂ£o passa para quem clona o repo sem chave. A correêÂ§êÂ£o
   de verdade êÂ© fixar um registry de teste, em vez de depender do que estêÂ¡
   disponêÂ­vel na mêÂ¡quina.

---

## HistêÂ³rico

Este repositêÂ³rio recebeu `scripts/remote.sh`, a API em loopback por padrêÂ£o
(`BENCH_API_HOST`), as seêÂ§êÂµes de acesso remoto no README e o aviso de exposiêÂ§êÂ£o
que reconhece a senha. A limpeza completa da tela de Config em modo leitura
(seêÂ§êÂ£o 5) veio depois no `bench-studio-en` e ainda nêÂ£o foi portada.

Detalhe por versêÂ£o no [CHANGELOG.md](../CHANGELOG.md).
