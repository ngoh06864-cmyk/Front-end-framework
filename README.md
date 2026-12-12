# Lab 8 - Nuxt.js

Ứng dụng Nuxt.js gồm trang chủ, trang so sánh Nuxt.js/Vue.js và trang lợi ích
của Nuxt.js. Dự án sử dụng Bootstrap để bố trí giao diện và hỗ trợ triển khai
trên Netlify.

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.

## Tạo bản tĩnh

```bash
npm run generate
```

Thư mục kết quả là `dist/`.

## Triển khai Netlify

1. Tạo repository GitHub và đẩy mã nguồn lên nhánh `main`.
2. Trong Netlify chọn **Add new site > Import an existing project**.
3. Chọn repository GitHub vừa tạo.
4. Netlify đọc cấu hình từ `netlify.toml`:
   - Build command: `npm run generate`
   - Publish directory: `dist`
5. Không cần biến môi trường cho dự án này.
