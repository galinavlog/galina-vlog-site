# Galina Vlog — Site automático (Pix Asaas → Download do PDF)

Este projeto vende **um PDF** com pagamento via Pix (Asaas) e liberação automática do download.

## 1) Supabase
### 1.1 Tabela
SQL Editor → rode:
```sql
create table if not exists orders (
  id uuid primary key default gen_random_uuid(),
  payment_id text unique not null,
  customer_email text,
  customer_name text,
  status text not null default 'PENDING',
  token text unique,
  downloads_left int not null default 3,
  expires_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index if not exists orders_token_idx on orders(token);
```

### 1.2 Storage
Storage → crie bucket **Private**: `galina-downloads`
Suba o arquivo: `planilha-galina-vlog.pdf`

## 2) Variáveis (.env.local)
Crie `.env.local` na raiz:
```env
ASAAS_API_KEY=...
ASAAS_ENV=sandbox
ASAAS_WEBHOOK_TOKEN=...

SUPABASE_URL=...
SUPABASE_SERVICE_ROLE_KEY=...

PRODUCT_NAME=Planilha de Controle Financeiro Galina Vlog
PRODUCT_PRICE=29.90
SUPABASE_BUCKET=galina-downloads
PDF_PATH=planilha-galina-vlog.pdf
DOWNLOADS_LEFT=3
DOWNLOAD_EXPIRES_HOURS=48
```

## 3) Rodar
```bash
npm install
npm run dev
```

## 4) Webhook no Asaas
Depois do deploy na Vercel:
`https://SEU_SITE/api/webhook/asaas`

Eventos recomendados: `PAYMENT_CONFIRMED` e `PAYMENT_RECEIVED`

Boa venda!
