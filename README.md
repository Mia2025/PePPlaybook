# PepPlaybook - site com pagamento e leitor protegido

Fluxo: landing -> "Get access" -> Stripe Checkout ($17) -> pagou -> cria conta
(email + senha) -> login -> leitor liberado. Sem pagar, /reader manda pro login.

## PASSO A PASSO (uma vez)

### 1. Criar a tabela no Supabase
- Abra o Supabase -> seu projeto -> menu "SQL Editor" -> New query.
- Cole o conteudo do arquivo `supabase.sql` e clique RUN.

### 2. Subir este projeto no GitHub
- Crie um repositorio novo (ex.: pepplaybook-app).
- Suba TODOS os arquivos desta pasta.
- IMPORTANTE: nunca suba o arquivo .env (ele nem existe aqui; os segredos vao na Vercel).

### 3. Importar na Vercel
- Vercel -> Add New -> Project -> importe o repositorio.
- Framework: Next.js (deteccao automatica).
- Antes de "Deploy", abra "Environment Variables" e adicione uma a uma
  (nomes exatamente assim):

  STRIPE_SECRET_KEY          = sua secret do Stripe
  STRIPE_PRICE_ID            = price_1ToB30C04zyKYg7p5F5Dd909
  STRIPE_WEBHOOK_SECRET      = (preencha no passo 4)
  NEXT_PUBLIC_SUPABASE_URL   = https://iyiudzfczagmctlmpvjm.supabase.co
  NEXT_PUBLIC_SUPABASE_ANON_KEY = sua anon public do Supabase
  SUPABASE_SERVICE_ROLE_KEY  = sua service_role do Supabase
  NEXT_PUBLIC_SITE_URL       = https://SEU-PROJETO.vercel.app

- Clique Deploy. Anote a URL final (ex.: https://pepplaybook-app.vercel.app).

### 4. Registrar o webhook no Stripe
- Stripe -> Developers -> Webhooks -> Add endpoint.
- Endpoint URL: https://SEU-PROJETO.vercel.app/api/webhook
- Event: selecione "checkout.session.completed".
- Salve. O Stripe mostra um "Signing secret" (whsec_...). Copie.
- Volte na Vercel -> Settings -> Environment Variables -> preencha
  STRIPE_WEBHOOK_SECRET com esse whsec_... -> Redeploy.

### 5. Testar
- Abra a URL, clique "Get access", pague.
- Volta em /success -> "Create my account" -> defina a senha -> abre o leitor.

## Observacao de seguranca
As chaves secretas ficam SO nas Environment Variables da Vercel, nunca no GitHub.
Como foram digitadas no chat, o ideal e gerar novas (rotacionar) antes do lancamento
real: no Stripe (nova secret key) e no Supabase (Settings -> API -> roll keys).
