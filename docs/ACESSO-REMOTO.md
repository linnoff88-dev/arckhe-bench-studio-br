# Acesso remoto e instalaÃ§Ã£o em VPS

O que ficou decidido, por quÃª, e o que fazer na prÃ¡tica. Vale para VPS, para a
mÃ¡quina do escritÃ³rio vista de casa, e para qualquer caso em que o estÃºdio
precise ser alcanÃ§ado de fora.

VersÃ£o de referÃªncia: **1.5.2** (este repositÃ³rio).

---

## 1. O resumo, se vocÃª sÃ³ quer o comando

Numa mÃ¡quina nova que vai ser alcanÃ§ada de fora, nesta ordem:

```bash
node -v                     # PRECISA ser 22.5+ â€” veja o passo 0 abaixo
git clone git@github.com:linnoff88-dev/bench-studio-br.git
cd bench-studio-br
./instalar.sh               # dependÃªncias, .env e a conferÃªncia de requisitos
npm run set-password        # antes de abrir a porta, nÃ£o depois
./scripts/remote.sh open    # publica a interface + regra de firewall
ufw allow 5300/tcp          # sÃ³ se quiser a interface de celular alcanÃ§Ã¡vel
./start.sh --mobile         # sobe, espera as portas e diz o que respondeu
```

Ao terminar de trabalhar: `./stop.sh` (e `./scripts/remote.sh close` para
fechar a porta).

**Para atualizar, depois, Ã© um comando sÃ³: `./atualizar.sh`.** Ele busca o cÃ³digo
novo ANTES de executar a lÃ³gica de atualizaÃ§Ã£o â€” a ordem importa, porque quem
roda a atualizaÃ§Ã£o Ã© a cÃ³pia que estÃ¡ no disco, a antiga; sem inverter isso, uma
melhoria no atualizador sÃ³ valeria da prÃ³xima vez. Ele tambÃ©m limpa sozinho o que
a mÃ¡quina regrava e o `nohup.out`, reinstala dependÃªncias quando preciso,
reconstrÃ³i o que existir, confere requisitos e **reinicia devolvendo o que estava
no ar** â€” inclusive a interface de celular, se ela estava de pÃ©.

**Quando algo nÃ£o estiver funcionando: `./resolver.sh`.** Ele confere na ordem em
que as coisas quebram (Node, dependÃªncias, API parada, interfaces, firewall) e
termina comparando a versÃ£o do disco com a do processo em execuÃ§Ã£o â€” divergÃªncia
ali Ã© a causa clÃ¡ssica de "a correÃ§Ã£o nÃ£o funcionou".

### Passo 0: a versÃ£o do Node, antes de tudo

Um Ubuntu recÃ©m-instalado costuma vir com Node 20, e nele **o servidor nÃ£o sobe**
â€” o banco importa `node:sqlite`, que sÃ³ existe a partir do 22.5. O sintoma Ã©
cruel: o Vite sobe assim mesmo, a tela abre em `:5200`, e todo `/api/` responde
`ECONNREFUSED`, o que parece firewall ou proxy quando Ã© versÃ£o.

Para levar o sistema ao Node 24, sem manter vÃ¡rias versÃµes lado a lado:

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | bash -
apt install -y nodejs
node -v && npm -v
```

Esse caminho Ã© o mais simples, mas **substitui** o Node do sistema. Se vocÃª
precisa de vÃ¡rias versÃµes convivendo (outros projetos na mesma VPS), use o nvm:
`nvm install 24 && nvm use 24` â€” e leia a nota sobre `PATH` do systemd na seÃ§Ã£o
6, porque o Node do nvm nÃ£o Ã© encontrado por um serviÃ§o.

Se as dependÃªncias jÃ¡ tinham sido instaladas sob o Node velho, refaÃ§a:
`rm -rf node_modules && npm install`.

Desde a 1.6.4 o `npm run dev` recusa a subir em Node antigo e diz o que instalar,
em vez de morrer com um stack trace. Feito nesta VPS em 2026-08-18: era Node
20.20.0, foi para 24.19.0 por esse mesmo comando do NodeSource.

Ao terminar:

```bash
./scripts/remote.sh close
```

`./scripts/remote.sh status` responde a qualquer momento: aberto ou fechado, em
que porta, com ou sem senha, firewall ativo ou nÃ£o.

### Antes de depurar: qual mÃ¡quina, qual porta

A maior parte do tempo perdido numa VPS nÃ£o Ã© gasta com defeito. Ã‰ gasta
depurando o servidor errado. Duas checagens, sempre primeiro:

```bash
hostname             # Ã© esta a mÃ¡quina que serve o estÃºdio?
curl -s ifconfig.me  # e Ã© este o IP para onde o seu domÃ­nio aponta?
```

Com mais de um servidor, Ã© perfeitamente possÃ­vel atualizar um, reiniciar,
verificar â€” e estar olhando o outro no navegador o tempo inteiro. Confirme a
versÃ£o pelo **processo que estÃ¡ rodando**, nunca pelos arquivos:

```bash
curl -s localhost:8787/api/health
```

`authRequired` ali Ã© o servidor funcionando, pedindo a senha que vocÃª definiu.

**DomÃ­nio que resolve para outra mÃ¡quina nÃ£o tira certificado.** O Let's Encrypt
valida batendo no IP que o nome resolve. Se `dig +short seu.dominio` nÃ£o for
igual ao `curl -s ifconfig.me` da mÃ¡quina do estÃºdio, o `production-nginx.sh`
falha no certbot, e nÃ£o hÃ¡ flag que contorne. Arrume o registro A antes â€” ou
aponte um subdomÃ­nio novo para a mÃ¡quina certa, o que nÃ£o mexe em nada que jÃ¡
funciona.

### A interface de celular nÃ£o responde

Ela Ã© um **processo separado** do desktop. Atualizar, reiniciar ou abrir o
desktop nÃ£o diz nada sobre ela.

```bash
ss -tlnp | grep -E '5200|5300'   # a 5300 aparece? e em 0.0.0.0, nÃ£o 127.0.0.1?
```

- **Nada na 5300** â€” ela nunca foi iniciada. `./start.sh --mobile` sobe as duas;
  o `npm run update` devolve o que jÃ¡ estava no ar, que nÃ£o Ã© a mesma coisa que
  iniciar algo pela primeira vez.
- **Na 5300 mas o celular nÃ£o alcanÃ§a** â€” firewall: `ufw allow 5300/tcp`.
- **Subiu e morreu** â€” o motivo estÃ¡ no log, e o jeito mais rÃ¡pido de ler Ã©
  rodar no primeiro plano, onde nada engole o erro:

```bash
npm run mobile 2>&1 | head -30
```

`Missing script: mobile`, ou pasta `mobile/` inexistente, significam a mesma
coisa: o pull nÃ£o entrou. Rode `npm run update` e leia a saÃ­da atÃ© o fim â€” ele
para e nomeia os arquivos quando alguma alteraÃ§Ã£o local seria atropelada.

Em produÃ§Ã£o atrÃ¡s do nginx nada disso se aplica: o celular Ã© servido em `/m` do
mesmo domÃ­nio e a porta 5300 nÃ£o Ã© usada.

---

## 2. Por que a senha vem antes da porta

Esta Ã© a regra que organiza todo o resto:

> **A senha sÃ³ pode ser definida na prÃ³pria mÃ¡quina.** Pela rede Ã© 403 â€” mesmo
> com sessÃ£o vÃ¡lida, mesmo jÃ¡ logado com a senha certa.

`server/server.mjs` recusa `POST /api/config/password` de qualquer origem que nÃ£o
seja loopback. O mesmo vale para gravar chave de provedor.

NÃ£o Ã© descuido, Ã© a proteÃ§Ã£o principal do modo aberto. O estÃºdio sobe **sem
senha** de propÃ³sito. Se a gravaÃ§Ã£o fosse liberada pela rede, o primeiro estranho
que achasse a porta aberta poderia **definir uma senha e trancar o dono para
fora** â€” sem recuperaÃ§Ã£o por e-mail, sem nada a fazer alÃ©m de voltar ao SSH.
Do jeito atual, quem tem a mÃ¡quina sempre ganha.

A consequÃªncia prÃ¡tica Ã© a assimetria: **depois que a porta abre, ninguÃ©m do
outro lado consegue mais fechar essa brecha**. Por isso o momento de pÃ´r a senha
Ã© a instalaÃ§Ã£o, e por isso o `remote.sh open` pergunta antes de abrir.

### O que o `open` faz com isso

```
!  No password: whoever reaches the address gets in â€” that is the default.
   Set a password now? [Y/n]
```

- `Y` â†’ chama o `npm run set-password` de verdade (pergunta duas vezes, nÃ£o
  ecoa, nÃ£o passa por argumento nem pelo histÃ³rico do shell).
- `n`, Enter, ou **nenhum terminal** (pipe, CI, cron) â†’ abre sem senha e avisa em
  vermelho. NÃ£o bloqueia â€” decisÃ£o consciente.

### Como trocar a senha depois

Sempre na mÃ¡quina:

```bash
npm run set-password              # define ou substitui; vale na hora, sem restart
npm run set-password -- --remove  # remove
```

Esqueceu? Apague a linha `BENCH_PASSWORD` do `.env` e reinicie. Ã‰ o caminho de
recuperaÃ§Ã£o, de propÃ³sito: quem tem o arquivo jÃ¡ tem as chaves dentro dele.

---

## 3. O que o `remote.sh` faz, exatamente

TrÃªs verbos, um arquivo de estado.

| Comando | O que faz |
|---|---|
| `./scripts/remote.sh open` | oferece a senha, publica a interface, abre a porta no ufw, grava o estado |
| `./scripts/remote.sh close` | lÃª o estado e desfaz exatamente aquilo |
| `./scripts/remote.sh status` | aberto/fechado, porta, senha, firewall |

Flags:

```bash
./scripts/remote.sh open --ip 203.0.113.7   # sÃ³ esse endereÃ§o, nÃ£o a internet
./scripts/remote.sh open --firewall         # tambÃ©m liga o ufw (SSH liberado antes)
```

O que ele toca, e nada alÃ©m disso:

- `.env` â†’ `BENCH_WEB_HOST=0.0.0.0` e `BENCH_API_HOST=127.0.0.1`, com `chmod 600`
- `ufw` â†’ `allow OpenSSH`, depois `allow <porta>/tcp`
- `data/remote.state` â†’ porta, valor anterior de `BENCH_WEB_HOST`, se a regra foi
  criada, restriÃ§Ã£o de IP e o horÃ¡rio

DecisÃµes dentro do script:

- **O `close` lÃª o estado, nÃ£o chuta.** Ele desfaz o que aquele `open` fez, nÃ£o
  o que um `open` genÃ©rico costuma fazer.
- **A regra de SSH Ã© liberada antes de qualquer `ufw enable` e nunca Ã©
  removida.** Remover essa regra Ã© como as pessoas se trancam para fora do
  prÃ³prio servidor.
- **Idempotente.** Rodar duas vezes nÃ£o quebra.
- **Ele avisa se a porta continua escutando** depois do `close` â€” Ã© o processo
  antigo, que precisa de restart.
- **Ele nÃ£o liga o firewall sozinho.** Se o ufw estiver instalado e inativo, ele
  diz isso e oferece o `--firewall`, em vez de mudar a polÃ­tica da mÃ¡quina por
  conta prÃ³pria.

---

## 4. A API nunca Ã© publicada

MudanÃ§a de comportamento na 1.4.2: `app.listen(PORT)` virou
`app.listen(PORT, BENCH_API_HOST)`, com padrÃ£o `127.0.0.1`.

Antes, a API escutava em todas as interfaces. Publicar a interface publicava
junto a porta 8787 â€” que Ã© a que grava arquivo, chama provedor e gasta dinheiro â€”
sem ninguÃ©m ter pedido. Agora sÃ³ a interface (5200) vai para fora; a API atende a
interface, que roda na mesma mÃ¡quina.

O opt-out consciente existe: `BENCH_API_HOST=0.0.0.0`. Tenha um motivo.

---

## 5. A tela de Config vista da rede

Ela Ã© a mesma tela para quem estÃ¡ na mÃ¡quina e para quem chega de fora â€” sÃ³ que
em modo leitura, porque o servidor recusa a gravaÃ§Ã£o de qualquer jeito. O aviso
de exposiÃ§Ã£o deixou de mentir quando hÃ¡ senha; o resto da limpeza abaixo veio do
repositÃ³rio irmÃ£o `bench-studio-en` e ainda **nÃ£o** estÃ¡ toda aqui:

| Item | Aqui hoje |
|---|---|
| aviso de exposiÃ§Ã£o | **corrigido**: sem senha, alerta vermelho; com senha, aviso informativo lembrando que o trÃ¡fego Ã© HTTP puro |
| campo de senha desabilitado, sem dizer o que fazer | **pendente** â€” falta mostrar o comando que resolve e o motivo da trava |
| campos de chave desabilitados, sem explicaÃ§Ã£o | **pendente** â€” falta "defina na mÃ¡quina" + link do provedor |
| caminho absoluto do `.env` visÃ­vel | **pendente** â€” deveria sumir em modo leitura; ele denuncia, entre outras coisas, se o processo roda como root |
| botÃ£o `Test` ativo pela rede | **pendente** â€” testar dispara chamada ao provedor: Ã© aÃ§Ã£o, nÃ£o leitura |
| botÃµes de salvar cinzentos | **pendente** â€” deveriam sumir |

O que continua visÃ­vel pela rede sem senha: quais provedores existem, se cada
chave estÃ¡ presente e seus 4 Ãºltimos caracteres. **Nunca o valor.**

---

## 6. Deixando no ar com seguranÃ§a

Em ordem do que mais protege:

1. **Senha na instalaÃ§Ã£o.** `npm run set-password` antes do `open`. Sem ela, a
   porta Ã© a Ãºnica barreira entre a internet e seus arquivos gerados.
2. **API em loopback.** Ã‰ o padrÃ£o. `BENCH_API_HOST=0.0.0.0` Ã© opt-out.
3. **Restringir quem alcanÃ§a.** `remote.sh open --ip <seu-ip>` ganha de porta
   aberta. Tailscale ganha das duas, e nÃ£o abre porta nenhuma.
4. **Firewall ligado.** `remote.sh open --firewall`. Confira **tambÃ©m** o painel
   de firewall do provedor da VPS: ele fica na frente do ufw e nÃ£o obedece a
   ninguÃ©m dentro da mÃ¡quina.
5. **HTTPS na frente.** DomÃ­nio apontado, nginx ou Caddy com Let's Encrypt
   servindo o `dist/` do `npm run build` e encaminhando `/api`, `/media`,
   `/previews`, `/inputs` e `/projects` para `127.0.0.1:8787`. Depois disso,
   feche a 5200 de vez.
6. **UsuÃ¡rio prÃ³prio, nÃ£o root**, sob unidade systemd, com `.env` em `600` â€” que
   Ã© como o estÃºdio jÃ¡ grava.
7. **Fechar quando o teste acabar.** `./scripts/remote.sh close`. A exposiÃ§Ã£o
   esquecida Ã© a que custa crÃ©dito de provedor.

### AtenÃ§Ã£o ao montar o nginx

A trava "sÃ³ grava quem estÃ¡ na mÃ¡quina" (`server/config_store.mjs`, `isLoopback`) aceita a
requisiÃ§Ã£o quando o socket Ã© loopback **e** o `X-Forwarded-For` tambÃ©m Ã© local â€”
ou quando nÃ£o hÃ¡ `X-Forwarded-For` nenhum.

AtrÃ¡s de um proxy, quem abre o socket Ã© o proxy, em 127.0.0.1. Se o nginx **nÃ£o**
mandar `X-Forwarded-For`, todo mundo passa a parecer local e a gravaÃ§Ã£o de chaves
fica aberta para a internet. O proxy do Vite manda (`xfwd: true` no
`vite.config.js`), por isso hoje funciona.

**Ao colocar nginx na frente, configure `proxy_set_header X-Forwarded-For`.**
Isto estÃ¡ registrado como pendÃªncia: o servidor deveria falhar fechado nesse
caso, em vez de depender da configuraÃ§Ã£o do proxy estar certa.

---

## 7. VariÃ¡veis envolvidas

| VariÃ¡vel | PadrÃ£o | Para que serve |
|---|---|---|
| `BENCH_WEB_HOST` | `127.0.0.1` | em que interface a UI escuta. O `remote.sh` mexe nela; vocÃª nÃ£o precisa |
| `BENCH_API_HOST` | `127.0.0.1` | em que interface a API escuta. Mudar isto Ã© publicar a API |
| `BENCH_WEB_PORT` | `5200` | porta da interface |
| `PORT` / `BENCH_API_PORT` | `8787` | porta da API |
| `BENCH_PASSWORD` | vazio | hash scrypt da senha. NÃ£o edite na mÃ£o: use `npm run set-password` |

Ordem de leitura: exportado no shell > `.env` do projeto > `~/.env`.

---

## 8. O que ficou em aberto

TrÃªs coisas conhecidas, nenhuma delas bloqueia o uso:

1. **`isLoopback` atrÃ¡s de proxy reverso** â€” descrito na seÃ§Ã£o 6. SÃ³ morde com
   nginx/Caddy na frente. A correÃ§Ã£o seria falhar fechado (exigir o cabeÃ§alho
   explÃ­cito quando o estÃºdio estÃ¡ exposto), em vez de confiar na configuraÃ§Ã£o
   do proxy.
2. **A tela de Config em modo leitura ainda estÃ¡ pela metade** â€” ver a tabela da
   seÃ§Ã£o 5: campos desabilitados sem explicaÃ§Ã£o, caminho do `.env` Ã  mostra e
   botÃ£o `Test` ativo pela rede.
3. **O e2e depende de `FAL_KEY`.** Dois testes falham em mÃ¡quina sem chave:
   `e2e.spec.mjs:71` procura no seletor um modelo da fal que nÃ£o aparece sem
   chave, e `e2e.spec.mjs:195` compara um snapshot cuja barra de controles mostra
   outro modelo default. SÃ£o 4 falhas contando desktop e mobile. ConsequÃªncia:
   `npm run test:release` nÃ£o passa para quem clona o repo sem chave. A correÃ§Ã£o
   de verdade Ã© fixar um registry de teste, em vez de depender do que estÃ¡
   disponÃ­vel na mÃ¡quina.

---

## HistÃ³rico

Este repositÃ³rio recebeu `scripts/remote.sh`, a API em loopback por padrÃ£o
(`BENCH_API_HOST`), as seÃ§Ãµes de acesso remoto no README e o aviso de exposiÃ§Ã£o
que reconhece a senha. A limpeza completa da tela de Config em modo leitura
(seÃ§Ã£o 5) veio depois no `bench-studio-en` e ainda nÃ£o foi portada.

Detalhe por versÃ£o no [CHANGELOG.md](../CHANGELOG.md).
