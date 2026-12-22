# Colocar o site no ar com agendamentos (Render)

Este passo a passo coloca no ar o site, a agenda online e o painel da Dra. Ericka no **Render**.
O Render lê o arquivo `render.yaml` deste projeto e configura quase tudo sozinho.

**Custo:** plano **Starter** (US$ 7/mês) + disco de 1 GB para os agendamentos (US$ 0,25/mês).
O plano gratuito não serve: ele apaga os arquivos a cada atualização, e os agendamentos sumiriam.

**Tempo:** uns 20 minutos, mais a espera do domínio (se for usar um).

---

## Parte 1 — Enviar o projeto atualizado para o GitHub

No seu computador, na pasta do projeto, rode um comando de cada vez:

```bash
git add -A
```

```bash
git commit -m "Prepara o site para o Render"
```

```bash
git push
```

> A pasta `dados/` (agendamentos e senha do seu computador) **não** vai para o GitHub. Isso é proposital.

---

## Parte 2 — Criar a conta no Render

1. Entre em **render.com** e clique em **Get Started** (ou **Sign up**).
2. Entre **com a sua conta do GitHub**. Assim o Render já enxerga o repositório `EL-Estetica`.
3. Cadastre um **cartão** em **Billing** (Cobrança). Ele é exigido para o plano pago.

---

## Parte 3 — Criar o site a partir do `render.yaml`

1. No painel do Render, clique em **New +** → **Blueprint**.
2. Escolha o repositório **EL-Estetica** (se não aparecer, clique em **Configure GitHub** e libere o acesso a ele).
3. O Render lê o `render.yaml` e mostra o serviço **el-saude-estetica** com o disco **dados**.
4. Ele pede o valor de **SENHA_ADMIN**: digite a **senha inicial do painel** da Dra. Ericka.
   - Pelo menos 8 caracteres; de preferência 12 ou mais, misturando letras e números.
   - Anote: é com ela que você entra no painel pela primeira vez.
5. Clique em **Apply** (ou **Deploy Blueprint**).

O Render instala e liga o site. Acompanhe em **Logs**: quando aparecer `Site: http://localhost:...` e o status ficar **Live**, está no ar.

O endereço fica no topo da página do serviço, algo como **https://el-saude-estetica.onrender.com**.

---

## Parte 4 — Testar

1. Abra o endereço do site. Os **próximos horários livres** devem aparecer na seção de agendamento.
2. Abra **/admin** no fim do endereço (ex.: `https://el-saude-estetica.onrender.com/admin`) e entre com a senha da Parte 3. Depois de configurar a Parte 7, o painel muda para o endereço secreto.
3. Em **Configurações**, troque por uma senha só da Dra. Ericka.
4. Em **Horários de atendimento**, ajuste os dias e horários reais da clínica.
5. Faça um agendamento de teste pelo site (link **Testar agendamento no site**), confira se aparece no painel e depois exclua.

---

## Parte 5 — Conferir o IP dos visitantes (uma vez só)

O site limita tentativas de senha e agendamentos por IP. Para isso funcionar direito, precisamos ver como o Render informa o IP:

1. Com o painel aberto (logado), troque no fim do endereço a barra final por **api/diagnostico**
   (ex.: `https://elsaudeestetica.com/admin/api/diagnostico`, ou `.../painel-seu-endereco/api/diagnostico` com o endereço secreto).
2. Copie o que aparecer na tela e mande para o Claude. Ali aparece o IP da sua própria internet.
3. Se for preciso, a correção é só adicionar uma variável **CABECALHO_IP** em **Environment** no Render. Com a Cloudflare na frente (Parte 8), o valor certo é `cf-connecting-ip`.

---

## Parte 6 — Domínio próprio (opcional)

1. No Render, na página do serviço: **Settings** → **Custom Domains** → **Add Custom Domain** → digite o domínio (ex.: `elsaudeestetica.com.br`). O Render adiciona o `www` sozinho.
2. No lugar onde o domínio está registrado (Hostinger, Registro.br, etc.), em **DNS**, crie:

| Tipo  | Nome | Aponta para |
|-------|------|-------------|
| A     | @    | `216.24.57.1` |
| CNAME | www  | o endereço do Render, ex.: `el-saude-estetica.onrender.com` |

   - Apague registros **AAAA** do domínio, se existirem.
   - Apague outros registros **A** de `@` e registros de `www` que já existam.
   - Se o seu DNS tiver registro **ALIAS** ou **ANAME**, pode usar no lugar do **A**, apontando para o endereço do Render.
3. Volte no Render e clique em **Verify**. Pode levar de minutos a algumas horas.

O **HTTPS (cadeado) é automático**: o Render cria e renova o certificado sozinho.

### Se o domínio é da Hostinger

1. hPanel → **Domínios** → clique no domínio → **DNS / Nameservers** (ou **Gerenciar** → **Zona DNS**).
2. Em **Nameservers**, confira se estão os da Hostinger (algo como `ns1.dns-parking.com`). Se estiverem outros, a mudança tem que ser feita onde eles apontam.
3. Em **Registros DNS** (DNS records):
   - **Apague** o registro **A** de nome `@` e o **CNAME** (ou **A**) de nome `www` que já existirem. Apague também qualquer **AAAA**.
   - **Não apague** registros **MX** e **TXT**: eles são do e-mail do domínio.
   - **Adicione** um registro **A**: Nome `@`, Aponta para `216.24.57.1`, TTL padrão.
   - **Adicione** um registro **CNAME**: Nome `www`, Aponta para `el-saude-estetica.onrender.com`, TTL padrão.
4. Se a Hostinger avisar que o domínio está ligado a um site hospedado nela, tudo bem: a partir daqui quem responde pelo domínio é o Render.

---

## Parte 7 — Proteger o painel (endereço secreto + código por e-mail)

São duas proteções independentes. Faça as duas.

### 7.1 Endereço secreto do painel

Sem configurar nada, o painel fica em `/admin`. Com um endereço secreto, o `/admin` passa a responder "página não encontrada", como qualquer página que não existe.

1. Invente um endereço difícil de adivinhar, com letras, números e `-` (de 4 a 80 caracteres). Para gerar um no Windows, rode no PowerShell:

   ```powershell
   "painel-" + [guid]::NewGuid().ToString('N').Substring(0,12)
   ```

2. No Render, abra o serviço → **Environment** → **Add Environment Variable**:
   - Key: `CAMINHO_PAINEL`
   - Value: o endereço que você gerou (ex.: `painel-3f9a1c7e2b4d`)
3. Clique em **Save Changes**. O Render reinicia o site em cerca de 1 minuto.
4. O painel passa a ficar em `https://elsaudeestetica.com/painel-3f9a1c7e2b4d/` (com o seu endereço). **Salve esse link nos favoritos do celular e do computador da Dra. Ericka.** Ele não aparece em nenhum lugar do site nem nos logs do Render.

> Esqueceu o endereço? Ele está em **Environment**, na variável `CAMINHO_PAINEL`.

### 7.2 Código de acesso por e-mail (verificação em duas etapas)

Depois da senha, o painel pede um código de 6 dígitos enviado para o e-mail da Dra. Ericka. O código vale por 10 minutos e só pode ser usado uma vez. Mesmo que alguém descubra a senha, não entra sem o e-mail dela.

O envio é feito pelo **Resend**, um serviço de e-mail grátis até 3.000 e-mails por mês e 100 por dia.

**a) Criar a conta e a chave**

1. Crie uma conta em [resend.com](https://resend.com).
2. Vá em **API Keys** → **Create API Key** → nome `site-clinica`, permissão **Sending access** → **Add**.
3. Copie a chave (começa com `re_`). Ela só aparece uma vez. Não mande para ninguém.

**b) Liberar o envio com o domínio da clínica (recomendado)**

1. No Resend, vá em **Domains** → **Add Domain** → digite `elsaudeestetica.com`.
2. O Resend mostra alguns registros de DNS (do tipo **MX** e **TXT**, com nomes como `send` e `resend._domainkey`).
3. Na Hostinger: **Domínios** → `elsaudeestetica.com` → **DNS / Nameservers** → adicione **cada** registro exatamente como o Resend mostrou. Esses registros não mexem no site nem no e-mail que já existir no domínio.
4. Volte no Resend e clique em **Verify DNS Records**. Pode levar de alguns minutos a algumas horas até ficar **Verified**.

> Atalho sem domínio: se a conta do Resend for criada **com o próprio e-mail da Dra. Ericka**, dá para pular a etapa b. Nesse caso o Resend só entrega para esse e-mail, e não é preciso a variável `EMAIL_REMETENTE`.

**c) Ligar no Render**

Em **Environment**, adicione:

| Key | Value |
|---|---|
| `RESEND_API_KEY` | a chave `re_...` |
| `EMAIL_CODIGO` | o e-mail da Dra. Ericka (para mais de um, separe por vírgula) |
| `EMAIL_REMETENTE` | `EL Saúde & Estética <painel@elsaudeestetica.com>` (só se fez a etapa b) |

Clique em **Save Changes**. Depois do reinício, entre no painel: em **Configurações**, o bloco **Código de acesso por e-mail** deve dizer **Ligado**.

**Se o código não chegar:** veja a caixa de spam. Se ainda assim não chegar, abra **Logs** no Render e procure "Falha ao enviar o código". Para entrar mesmo assim, apague a variável `RESEND_API_KEY` em **Environment** e salve: o painel volta a pedir só a senha até você colocar a chave de novo.

---

## Parte 8 — Cloudflare na frente do site (proteção contra DDoS)

Como ficou configurado em `elsaudeestetica.com`:

- **DNS:** `@` e `www` são CNAME para `el-saude-estetica.onrender.com`, **Com proxy** (nuvem laranja). Os registros do Resend (`send`, `rsend`, `resend._domainkey`, `_dmarc`) ficam **Somente DNS** para sempre: com proxy, o código do painel para de chegar.
- **SSL/TLS:** modo **Completo (estrito)** (nunca "Flexível"), **Sempre usar HTTPS** ligado, TLS mínimo **1.2**. Certificado **Universal** (grátis); não precisa do ACM pago.
- **Bots:** Modo de luta contra bots ligado.
- **WAF → Regras de limitação de taxa:** `Limite da API`, caminho contém `/api/`, **20 pedidos a cada 10 segundos por IP** → bloquear por 10 segundos.
  Atenção: essa regra tem de ficar em **limitação de taxa**. Como **regra personalizada** com "Bloquear", ela barra a agenda e o painel de todo mundo.
- **WAF → Regras personalizadas (opcional):** `Painel fora do Brasil`, caminho contém o endereço secreto **E** país diferente de Brasil → **Desafio gerenciado** (nunca "Bloquear").
- **Manter desligado:** Rocket Loader, Ofuscação de e-mail e regras de cache para `/api/`. Eles entram em conflito com a proteção de scripts do site.
- **No Render:** variável `CABECALHO_IP` = `cf-connecting-ip`. Assim os limites do próprio site enxergam o IP verdadeiro de cada visitante, e não o IP da Cloudflare.
- **Em caso de ataque:** ligue **Under Attack Mode** na Visão geral do domínio e desligue quando passar.

---

## Atualizar o site depois

Sempre que mudar algo no site, no computador:

```bash
git add -A
```

```bash
git commit -m "o que mudou"
```

```bash
git push
```

O Render publica sozinho em poucos minutos. Os agendamentos ficam no disco e **não são apagados**.
Durante a troca de versão, o site fica fora do ar por alguns segundos (é normal com disco).

---

## Cópias de segurança

- O Render tira uma **foto diária do disco** e guarda por 7 dias. Para restaurar: página do serviço → **Disks**.
- De tempos em tempos, guarde uma cópia no seu computador: no Render, abra **Shell** e rode `cat /var/data/agenda.json`. Copie o texto para um arquivo `agenda.json` no seu computador.

---

## Problemas comuns

- **O deploy falhou:** abra **Logs** no Render e veja a última mensagem de erro.
- **"Não foi possível carregar a agenda" no site do Render:** confira em **Logs** se o serviço está **Live**.
- **O painel não abre (erro 404):** se você configurou a Parte 7, o painel não fica mais em `/admin`: use o endereço da variável `CAMINHO_PAINEL` (em **Environment**). Se não configurou, a pasta `admin/` pode não ter ido para o GitHub.
- **Esqueci a senha do painel:** no Render, abra **Shell** e rode:

  ```bash
  node -e "const fs=require('fs');const f='/var/data/agenda.json';const d=JSON.parse(fs.readFileSync(f,'utf8'));d.admin=null;fs.writeFileSync(f,JSON.stringify(d,null,2))"
  ```

  Depois clique em **Manual Deploy** → **Restart service** (ou **Deploy latest commit**). A senha volta a ser a da variável **SENHA_ADMIN** (em **Environment**, você pode trocá-la antes de reiniciar). Os agendamentos continuam.
- **O tamanho do disco foi recusado:** se o Render pedir um disco maior que 1 GB, mude `sizeGB` no `render.yaml` para o mínimo que ele indicar.

---

## Depois que estiver no ar

- **GitHub Pages:** a versão do GitHub Pages não tem agenda. Para não ter dois sites diferentes, desligue-a no GitHub: repositório → **Settings** → **Pages** → **Source: None**.
- **Privacidade (LGPD):** o disco guarda nome, telefone e respostas de saúde das pacientes. Não compartilhe o arquivo `agenda.json` nem o acesso à conta do Render.

---

> Os arquivos da pasta `deploy/` são para a alternativa com VPS (servidor próprio). No Render eles não são usados.
