# Tablas de las alertas

[`SUPABASE_TABLES.sql`](../SUPABASE_TABLES.sql) crea los favoritos y el historial de precios. Las alertas usan además `profiles`, `products` y `alerts`, incluidas aquí.

Si ya has ejecutado `SUPABASE_TABLES.sql`, omite la tabla `price_history`: las dos versiones se llaman igual.

```sql
-- Users profile extension
create table profiles (
  id uuid references auth.users not null primary key,
  email text,
  created_at timestamptz default now()
);

-- Products table
create table products (
  id uuid default gen_random_uuid() primary key,
  source text not null,
  source_id text not null,
  title text not null,
  price numeric not null,
  currency text default 'USD',
  url text not null,
  image_url text,
  created_at timestamptz default now(),
  unique(source, source_id)
);

-- Price history
create table price_history (
  id uuid default gen_random_uuid() primary key,
  product_id uuid references products(id) on delete cascade,
  price numeric not null,
  recorded_at timestamptz default now()
);

-- Alerts
create table alerts (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  product_id uuid references products(id) on delete cascade,
  target_price numeric not null,
  is_active boolean default true,
  created_at timestamptz default now(),
  last_notified_at timestamptz
);

-- Favorites
create table favorites (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  product_id uuid references products(id) on delete cascade,
  created_at timestamptz default now(),
  unique(user_id, product_id)
);

-- Search history
create table search_history (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  query text not null,
  created_at timestamptz default now()
);
```
