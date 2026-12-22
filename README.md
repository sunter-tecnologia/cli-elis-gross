# Elis · Grupo Gross

A Elis roda no OpenClaw nativo em Linux e atende pelo WhatsApp da instância `Elis` na Evolution dedicada do Grupo Gross. Este guia instala o agente em outra máquina e conecta essa máquina à Evolution existente.

O [patch do OpenClaw](openclaw.patch.json) configura o agente `grupo-gross` com o modelo `openai/gpt-6-luna` e Fast como padrão. As [instruções de atendimento](workspace-grupo-gross/AGENTS.md) ficam no workspace do agente. Para ligar os dois serviços, o exemplo usa um workflow n8n como adaptador do Evolution Bot.

## 1. Instalar o OpenClaw

Use uma conta Linux dedicada ao serviço e tenha `git`, `curl` e `jq` disponíveis. Você também vai precisar de acesso à Evolution do Grupo Gross, de uma conta do ChatGPT autorizada para o modelo e de um n8n autohospedado para o exemplo de integração. [Instalação do n8n](https://docs.n8n.io/hosting/installation/)

```bash
git clone --branch codex/elis-openclaw --single-branch \
  https://github.com/sunter-tecnologia/cli-elis-gross.git
cd cli-elis-gross

curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard
openclaw --version
openclaw onboard --install-daemon
```

No onboarding, escolha o Gateway **local**, mantenha o bind em **loopback** e use autenticação por token. Selecione o login OpenAI pelo ChatGPT/Codex. Se a conta ainda não foi conectada, execute o comando abaixo no usuário que roda o Gateway e conclua a autorização no navegador. [Instalação](https://docs.openclaw.ai/install) · [Login OpenAI](https://docs.openclaw.ai/providers/openai/authentication)

```bash
openclaw models auth login --provider openai --method oauth
openclaw models list --provider openai
```

Confirme que `openai/gpt-6-luna` está disponível para essa conta. Guarde o token do novo Gateway na entrada **Grupo Gross — OpenClaw** do SunterPass. A sessão OAuth fica no estado local do OpenClaw.

## 2. Aplicar a configuração da Elis

Rode os comandos na raiz do clone. O patch muda o caminho do workspace para a máquina nova e mantém o ID `grupo-gross`. Se já houver um `AGENTS.md` nesse destino, preserve a cópia existente antes de aplicar as instruções.

```bash
(
  set -euo pipefail
  umask 077
  elis_workspace="$HOME/.openclaw/workspace-grupo-gross"
  elis_patch="$(mktemp -t elis-openclaw-patch.XXXXXX.json)"
  trap 'rm -f -- "$elis_patch"' EXIT

  jq --arg workspace "$elis_workspace" \
    '.agents.entries["grupo-gross"] |= (.workspace = $workspace | .name = "Elis")' \
    openclaw.patch.json > "$elis_patch"

  openclaw config patch --file "$elis_patch" --dry-run
  install -d -m 700 "$elis_workspace"
  install -m 600 workspace-grupo-gross/AGENTS.md "$elis_workspace/AGENTS.md"
  openclaw config patch --file "$elis_patch"
  openclaw config validate
  openclaw gateway restart
  openclaw gateway status
  openclaw agent --agent grupo-gross --message "Qual é seu nome e de qual empresa você é?"
)
```

Se o teste falhar, confira o login do provedor, a disponibilidade do modelo e o resultado de `openclaw config validate` antes de conectar o WhatsApp. [Configuração do OpenClaw](https://docs.openclaw.ai/cli/config) · [Teste pelo terminal](https://docs.openclaw.ai/cli/agent)

## 3. Acessar a Evolution do Grupo Gross

Use o endereço da Evolution dedicado ao Grupo Gross e a **API Key Global** da entrada **Grupo Gross — Evolution / Elis** no SunterPass. Para abrir o painel a partir de outra máquina quando ele estiver restrito à VPS, deixe este túnel aberto e acesse o [Evolution Manager local](http://127.0.0.1:8088/manager/).

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:8088:127.0.0.1:8088 \
  USUARIO_SSH@HOST_DA_EVOLUTION
```

No painel, use `http://127.0.0.1:8088` como **Server URL** e abra a instância **Elis**. Se estiver **Conectado**, o pareamento vale para a nova instalação do OpenClaw também. Se estiver **Desconectado** e o número da Salvy já estiver ativo, clique em **Gerar QR Code** e escaneie em **WhatsApp → Aparelhos conectados → Conectar um aparelho**. [Pareamento no Evolution Manager](https://railway.com/deploy/evolution-api--self-hosted-evolution-api)

## 4. Ligar o WhatsApp ao agente

O fluxo é **Evolution Bot → adaptador → OpenClaw → resposta em JSON → Evolution Bot → WhatsApp**. O Evolution Bot envia `query` e dados da conversa ao adaptador. O adaptador encaminha apenas o texto e a chave de sessão para o OpenClaw e devolve `{"message":"…"}` para a Evolution enviar ao mesmo contato. [Contrato do Evolution Bot](https://github.com/evolution-foundation/docs-evolution/blob/main/v2/en/integrations/evolution-bot.mdx) · [Formato enviado pela Evolution](https://github.com/evolution-foundation/evolution-api/blob/main/src/api/integrations/chatbot/evolutionBot/services/evolutionBot.service.ts)

Habilite a API de chat no Gateway local. O token usado nessa API permite operar o Gateway. Mantenha a porta `18789` em loopback e use o token apenas no adaptador autorizado. [API de chat do OpenClaw](https://docs.openclaw.ai/gateway/openai-http-api)

```bash
openclaw config set gateway.http.endpoints.chatCompletions.enabled true --strict-json
openclaw gateway restart
```

Teste o endpoint antes de criar o workflow. Cole o token do Gateway do SunterPass quando solicitado.

```bash
(
  set -euo pipefail
  read -rsp 'Token do gateway OpenClaw: ' elis_gateway_token
  printf '\n' >&2
  curl --fail-with-body --silent --show-error --max-time 120 \
    http://127.0.0.1:18789/v1/chat/completions \
    --header @- --header 'Content-Type: application/json' \
    --data '{"model":"openclaw/grupo-gross","messages":[{"role":"user","content":"Qual é seu nome?"}]}' \
    <<< "Authorization: Bearer $elis_gateway_token" |
    jq -er '.choices[0].message.content'
)
```

### Montar o adaptador no n8n

Hospede o n8n de forma que ele alcance o Gateway local e o contêiner da Evolution consiga acessar o webhook por uma rede privada. O túnel do passo 3 atende o navegador do operador. O endereço do webhook precisa funcionar **a partir do contêiner da Evolution**. Se o n8n rodar em contêiner, configure acesso privado ao Gateway no host, pois `127.0.0.1` dentro do contêiner aponta para o próprio contêiner.

1. **Webhook** — método `POST`, caminho `elis` e resposta com **Respond to Webhook**. Use **Header Auth** com o cabeçalho `Authorization` e o valor `Bearer <SEGREDO_DO_ADAPTADOR>`. Crie esse segredo no SunterPass. Ele autentica as chamadas da Evolution ao workflow.
2. **Code** — valide a instância e extraia os campos abaixo. O código mantém sessões distintas por contato e aceita mensagens de texto individuais. Configure o nó em **Run Once for Each Item**.

   ```javascript
   const { inputs = {}, query, files } = $json.body ?? {};
   const { instanceName, remoteJid, sessionId, fromMe } = inputs;
   const individualChat = typeof remoteJid === "string" &&
     /@(?:s\.whatsapp\.net|lid)$/.test(remoteJid);

   if (instanceName !== "Elis" || fromMe === true || !individualChat ||
       !sessionId || files?.length || typeof query !== "string" || !query.trim()) {
     return { json: { ignored: true } };
   }

   return {
     json: {
       model: "openclaw/grupo-gross",
       user: JSON.stringify(["Elis", remoteJid, sessionId]),
       messages: [{ role: "user", content: query.trim() }],
     },
   };
   ```

3. **IF** — em `ignored` verdadeiro, finalize com **Respond to Webhook**, status `200` e corpo `{}`. Os demais itens seguem para **HTTP Request**.
4. **HTTP Request** — faça um `POST` para `http://127.0.0.1:18789/v1/chat/completions` se o n8n estiver no mesmo host e tiver acesso a esse endereço. Envie `{{ $json }}` como corpo JSON. Configure uma credencial **Header Auth** com `Authorization` e `Bearer <TOKEN_DO_GATEWAY>`. Essa credencial vem da entrada do **OpenClaw** no Pass.
5. **Respond to Webhook** — selecione **JSON** e use o corpo como expressão `{{ { message: $json.choices[0].message.content } }}`. Ative o workflow e copie a **Production URL**. Desative a gravação dos dados de execução do workflow. O payload recebido pode incluir credenciais da instância além do texto da conversa. [Webhook no n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/) · [Resposta do webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/)

### Configurar a instância Elis

1. No Evolution Manager, abra **Elis → Integrações → Evolution Bot**. Habilite o Evolution Bot na implantação dedicada se essa opção estiver desativada.
2. Crie o bot com a **Production URL** do workflow em **API URL**. No campo **API Key** da integração, informe o **segredo do adaptador** criado no passo anterior.
3. Use `listeningFromMe: false` e comece com o gatilho de palavra-chave `ELIS-TESTE`. Se já houver uma integração respondendo pela instância, registre a configuração atual e desative-a durante o teste para evitar respostas duplicadas.
4. Salve e mantenha a configuração limitada à instância **Elis**. [Criação e configuração do Evolution Bot](https://github.com/evolution-foundation/docs-evolution/blob/main/v2/en/integrations/evolution-bot.mdx)

## 5. Testar antes de liberar

- Confirme que o agente responde no terminal e no endpoint privado de chat.
- Com a instância **Elis** conectada, envie `ELIS-TESTE` de outro número. Verifique se o workflow recebeu a mensagem e se a resposta voltou pelo WhatsApp da Elis.
- Repita com dois números de teste. Envie uma informação fictícia diferente de cada um e confira se o contexto de um contato fica separado do outro.
- Se a Evolution não chamar o workflow, confira a URL de produção a partir do contêiner, o gatilho e o pareamento. Se o workflow receber `401`, confira o segredo do adaptador na entrada do webhook ou o token do Gateway na chamada ao OpenClaw.
- Após validar o piloto, ajuste o gatilho conforme a operação autorizada. Se precisar voltar, desative a integração **Evolution Bot** da Elis no painel e restaure a configuração anterior da instância.

Ao trocar só a máquina do OpenClaw, mantenha a instância e o banco da Evolution existentes. Os arquivos deste repositório reproduzem a configuração e as instruções da Elis. Para levar conversas e memória já existentes do OpenClaw, use um backup privado do estado, separado do Git. [Backup do OpenClaw](https://docs.openclaw.ai/install/backups)

Guarde as credenciais e a URL privada do adaptador no SunterPass. Mantenha o OAuth, o estado de conversas, o QR Code e arquivos com segredos fora do repositório público.
