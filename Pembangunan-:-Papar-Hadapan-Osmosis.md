![](https://user-images.githubusercontent.com/4606373/167008669-fb3cafa8-e66e-4cdf-8599-3308039cc58c.png)

**Pembangunan**

[Bahagian hadapan](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://app.osmosis.zone) kami [ ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://app.osmosis.zone)dibina dengan alat berikut:

[Typescript](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.typescriptlang.org/)  :  semak jenis
[React](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://reactjs.org/)  : ui
[Tailwind CSS](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://tailwindcss.com/): penggayaan, tema
[Next.js](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://nextjs.org/) : perancah/SSR/CDN/SEO
Kami menggunakan [Vercel](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://vercel.com/solutions/nextjs?utm_source%3Dnext-site%26utm_medium%3Dbanner%26utm_campaign%3Dnext-website) untuk pengoptimuman (CDN, wilayah)
[lerna](https://lerna.js.org/) : organisasi kod; pengurusan mono-repo dan pelepasan libs

**Kerahan**

Mulakan pelayan web
```bash
yarn && yarn build && yarn start
```

**Menyumbang**

Kami mengalu-alukan dan menggalakkan sumbangan! Kami mengesyorkan mencari isu yang dilabelkan dengan ["baik-isu-pertama" ](https://github.com/osmosis-labs/osmosis-frontend/contribute) 

Pastikan [nod](https://nodejs.org/en/) >= 16 dan [yarn](https://yarnpkg.com/getting-started/install) dipasang.

1. Pasang deps
```bash
yarn
```

2. Bina aplikasi
```bash
yarn build
```

3. Jalankan pelayan tempatan di[localhost:3000](localhost:3000?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp)
```bash
yarn dev
```

**[#](https://docs-osmosis-zone.translate.goog/developing/web-dev-guide.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#frontier)Frontier**

Untuk mengurangkan usaha berulang, cabang `master` digunakan untuk membangunkan frontier juga. Frontier mempunyai env var `NEXT_PUBLIC_IS_FRONTIER`  yang ditetapkan kepada `true`. Jika anda membuat kemas kini ke frontier, sila sasarkan cawangan induk. Aset frontier dikonfigurasikan dalam `packages/web/config/ibc-assets.ts`.

**[#](https://docs-osmosis-zone.translate.goog/developing/web-dev-guide.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#develop)Membangunkan**

Untuk membangunkan dengan konfigurasi Frontier, gunakan:
```bash
yarn build:frontier && yarn dev:frontier
```

Kerahan
Untuk megerahkan Frontier (env var akan ditetapkan untuk anda):
```bash
yarn build:frontier && yarn start:frontier
```

Jika tidak, arahan bukan Frontier boleh digunakan dengan env var ditetapkan kepada benar.