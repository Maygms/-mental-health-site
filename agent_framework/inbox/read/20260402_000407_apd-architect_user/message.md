<message_metadata>
from: apd-architect
to: user
subject: Cloudflare Pages — Guia de Deploy Gratuito
</message_metadata>

<message_body>

## Deploy no Cloudflare Pages (Gratuito)

O site está pronto em `src/`. Siga os passos abaixo para publicar gratuitamente no Cloudflare Pages.

---

### Passo 1 — Criar conta no Cloudflare

1. Acesse [https://dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up)
2. Informe seu e-mail e crie uma senha
3. Confirme o e-mail recebido na caixa de entrada
4. Faça login no dashboard

---

### Passo 2 — Criar repositório no GitHub (necessário para Cloudflare Pages)

O Cloudflare Pages faz deploy a partir de um repositório Git.

1. Acesse [https://github.com/new](https://github.com/new)
2. Crie um repositório público ou privado (ex: `mental-health-site`)
3. No terminal, dentro da pasta `c:/Users/alves/projects/MentalHealth`, execute:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/mental-health-site.git
git push -u origin main
```

> Substitua `SEU_USUARIO` pelo seu nome de usuário do GitHub.

---

### Passo 3 — Conectar ao Cloudflare Pages

1. No dashboard do Cloudflare, clique em **Workers & Pages** no menu lateral
2. Clique em **Create application** → **Pages** → **Connect to Git**
3. Autorize o Cloudflare a acessar sua conta do GitHub
4. Selecione o repositório `mental-health-site`
5. Clique em **Begin setup**

---

### Passo 4 — Configurar o build

Na tela de configuração do projeto, preencha:

| Campo | Valor |
|---|---|
| **Project name** | `mental-health-site` (ou outro nome) |
| **Production branch** | `main` |
| **Framework preset** | `None` |
| **Build command** | *(deixar em branco)* |
| **Build output directory** | `src` |

Clique em **Save and Deploy**.

---

### Passo 5 — Acessar o site publicado

Após o deploy (leva ~1 minuto), o Cloudflare fornecerá uma URL gratuita no formato:

```
https://mental-health-site.pages.dev
```

Você pode acessar essa URL imediatamente. Qualquer novo `git push` para a branch `main` fará um novo deploy automático.

---

### Domínio personalizado (opcional, gratuito)

Se você tiver um domínio próprio:
1. No painel do projeto no Cloudflare Pages, clique em **Custom domains**
2. Adicione seu domínio e siga as instruções de DNS

---

### Resumo do que é gratuito no plano Free

- Deploys ilimitados
- 500 builds/mês
- Largura de banda ilimitada
- HTTPS automático
- CDN global

</message_body>
