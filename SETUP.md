# Blossom — backend setup

You now have three files that work together:

- `index.html` — the storefront. Shoppers see this.
- `admin.html` — the product manager. Only you should have this URL.
- `config.js` — the shared connection settings both files read.

Right now `config.js` has placeholder values, so `index.html` shows a demo
catalog and `admin.html` shows a setup notice. Follow the steps below to
connect a real, free backend (Supabase) so edits in the admin portal appear
on the storefront immediately.

## 1. Create a Supabase project

1. Go to [supabase.com](https://supabase.com) and sign up (free tier is enough).
2. Create a new project. Pick any name and a strong database password (save it somewhere — you won't need it day-to-day, but keep it).
3. Wait a minute or two for the project to finish provisioning.

## 2. Create the products table

In the Supabase dashboard, open **SQL Editor → New query**, paste the following, and run it:

```sql
create table products (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  price numeric not null,
  category text not null,
  badge text,
  description text,
  image_url text,
  in_stock boolean not null default true,
  created_at timestamptz not null default now()
);

alter table products enable row level security;

create policy "Public can read products"
  on products for select
  using (true);

create policy "Authenticated users can insert products"
  on products for insert
  with check (auth.role() = 'authenticated');

create policy "Authenticated users can update products"
  on products for update
  using (auth.role() = 'authenticated');

create policy "Authenticated users can delete products"
  on products for delete
  using (auth.role() = 'authenticated');
```

This lets anyone (shoppers) read products, but only someone signed in
through the admin portal can add, edit, or delete them.

Optionally, seed it with your current catalog:

```sql
insert into products (name, price, category, badge, description, image_url, in_stock) values
('Blossom Mop Bucket', 12.00, 'cleaning', 'Bestseller', 'Heavy-duty PVC bucket with built-in wringer.', 'https://static.wixstatic.com/media/edc4fe_22c78e2bde9f443b960842e101700273~mv2.jpg', true),
('Double Colored Sweeper', 10.00, 'cleaning', 'Bestseller', 'A dual-tone sweeping brush with a wide bristle head.', 'https://static.wixstatic.com/media/edc4fe_8863e3689f5d403f84085dfc25d20634~mv2.jpg', true),
('Colored Mop', 12.00, 'cleaning', null, 'An absorbent strip mop with a durable handle.', 'https://static.wixstatic.com/media/edc4fe_15516dbe2b9e4402ab397359a41896ed~mv2.png', true),
('Red Sweeping Brush', 10.00, 'cleaning', 'Bestseller', 'A firm-bristle sweeping brush.', 'https://static.wixstatic.com/media/edc4fe_8d081a262df349cc9b2971b81bbbd490~mv2.jpg', true),
('Blue and Red Mop', 12.00, 'cleaning', 'Bestseller', 'Twin-color mop head with a lightweight pole.', 'https://static.wixstatic.com/media/edc4fe_5553b8eced624701bda1c744e58fe055~mv2.jpeg', true);
```

## 3. Create a storage bucket for product photos

1. In the dashboard, go to **Storage → New bucket**.
2. Name it exactly `product-images` and mark it **Public**.
3. Open the bucket's **Policies** tab and add a policy allowing `INSERT` for `authenticated` users (the default "Public read" policy that comes with a public bucket already covers viewing images).

If you'd rather not use file upload, you can skip this — the admin form also accepts a plain image URL.

## 4. Create your admin login

1. Go to **Authentication → Users → Add user**.
2. Enter the email and password you'll use to sign in to `admin.html`.
3. There's no public sign-up screen in the admin portal on purpose — this is the only way to create an admin account, so random visitors can't self-register.

## 5. Get your API keys

1. Go to **Project settings → API**.
2. Copy the **Project URL** and the **anon public** key (not `service_role` — that one is secret and should never go in a browser file).

## 6. Fill in `config.js`

Open `config.js` and replace the placeholders:

```js
window.BLOSSOM_CONFIG = {
  supabaseUrl: "https://xxxxxxxx.supabase.co",
  supabaseAnonKey: "eyJhbGciOi..."
};
```

## 7. Deploy

Upload all three files (`index.html`, `admin.html`, `config.js`) to Netlify or Vercel as a static site — no build step needed, they're plain HTML/JS.

- **Netlify**: drag the folder into the Netlify dashboard's "Deploys" area, or connect it via Git.
- **Vercel**: `vercel deploy` from the folder, or connect it via Git.

Once deployed, visit `yoursite.com/admin.html`, sign in, and add or edit a
product — it will appear on `yoursite.com/` within a second or two, without
a page refresh, thanks to Supabase's real-time updates.

## Keeping `admin.html` private

Anyone who guesses the URL will see the login screen (harmless — they still
need your password), but if you'd rather hide it entirely, most hosts let
you add basic auth or IP restrictions in front of a specific path. Ask your
host's docs for "password protect a route" if you want that extra layer.
