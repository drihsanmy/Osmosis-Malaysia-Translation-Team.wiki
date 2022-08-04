**Panduan Airdrop<br><br>**
[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#overview)
**Gambaran keseluruhan<br>**
Apabila lebih banyak rantaian memasuki ekosistem kosmos, lebih banyak projek mungkin ingin menghantar token mereka ke akaun osmosis.

Dokumen ini membentangkan proses mencipta keadaan eksport untuk memperoleh semua alamat akaun osmosis yang wujud pada ketinggian tertentu. Kami kemudiannya akan menunjukkan cara untuk menapis lagi senarai ini untuk turut memberi airdrop ke akaun yang menyediakan kecairan kepada kumpulan osmosis tertentu.

**[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#prerequisites)Prasyarat<br>**
1. Ketahui ketinggian yang anda mahu ambil gambar
2. Ketahui ID kolam jika ingin menghantar udara ke akaun LP ke kolam tertentu
3. Jalankan nod osmosis dengan sejarah keadaan yang mencukupi untuk menyatakan eksport pada ketinggian yang dikehendaki<br><br>

**[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#choosing-a-block-height)Memilih ketinggian blok<br>**
Ketinggian blok Osmosis semasa boleh didapati di halaman blok [Mintscan.](https://www.mintscan.io/osmosis/blocks). Untuk mencari tarikh/masa ketinggian blok tertentu pada masa lalu, taip ketinggian blok yang dikehendaki dalam bar carian Mintscan dan tekan enter. Berikut ialah halaman ketinggian blok Mintscan untuk blok 2138101:

![](https://docs.osmosis.zone/assets/img/mintscan_height.5c15f85b.png)

Dalam contoh ini, ketinggian blok 2138101 berlaku pada 25 November 2021 pada 12:59:55AM waktu tempatan.

**[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#choosing-pool-ids)Memilih ID kolam<br>**
Jika organisasi anda juga mahu memberi token airdrop kepada penyedia kecairan kolam osmosis tertentu, anda mesti menentukan ID kolam yang dikehendaki terlebih dahulu. Cara paling mudah untuk mencari ID kolam ialah pergi ke halaman kolam [info.osmosis.zone](https://info.osmosis.zone/pools)  dan perhatikan nombor dalam lajur kiri paling jauh untuk semua kolam yang dikehendaki. Anda memerlukan ID kolam ini kemudian.

![](https://docs.osmosis.zone/assets/img/osmosis_pools.5963e9a7.png)

**[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#determine-osmosis-node-type-requirement)Tentukan keperluan jenis nod osmosis<br>**
Mula-mula, tentukan sejauh mana pada masa lalu ketinggian blok yang dikehendaki daripada masa semasa. Jika ketinggian blok yang diingini adalah dalam tempoh tujuh hari yang lalu, anda boleh membuat eksport keadaan dengan nod cekupan gambar lalai. Sekiranya anda inginkan data dari masa yang lebih lampau, anda berkemungkinan perlu menyediakan nod dengan cekupan gambar arkib.

Dalam contoh kami, ketinggian blok 2138101 adalah beberapa bulan yang lalu, jadi kami mesti menggunakan cekupan gambar arkib.

**[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#run-an-osmosis-node)Jalankan nod osmosis<br>**
Untuk menyediakan nod lalai atau arkib, gunakan pemasang bash osmosis yang terdapat di [sini](https://get.osmosis.zone/)  ATAU ikut arahan langkah demi langkah bermula di [sini](https://docs.osmosis.zone/developing/cli/install.html). Pastikan anda mengikut arahan untuk mainnet dan menyediakan sama ada menggunakan arkib atau petikan lalai seperti yang ditentukan di atas. Jangan gunakan penyegerakan keadaan untuk situasi ini.

**[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#install-the-daemon-version-corresponding-to-snapshot-height)Pasang versi daemon yang sepadan dengan ketinggian cekup gambar<br>**
Jika anda ingin mengambil gambar untuk ketinggian blok yang berlaku semasa keluaran utama yang sebelum ini (iaitu v3.x, v4.x, v5.x, dll.), anda mesti memastikan daemon anda menjalankan versi itu sebelum mengambil eksport keadaan. Untuk melihat ketinggian blok bagi semua keluaran utama, pergi ke halaman [sejarah perubahan](https://docs.osmosis.zone/history-and-changes.html) dan semak tajuk semua keluaran utama. Anda akan melihat ketinggian blok semasa kemas kini berlaku dalam tajuk. Dalam contoh kami, kami mengambil eksport keadaan pada ketinggian blok 2138101. Memandangkan v4 dikeluarkan pada ketinggian blok 1314500 dan v5 tidak dikeluarkan sehingga ketinggian blok 2383300, kami mesti memastikan daemon kini menjalankan v4 sebelum kami mengambil eksport keadaan. Untuk menukar versi daemon (dalam contoh ini kepada v4.0.0):

```sh
cd $HOME/osmosis
git checkout v4.0.0
make install
```

Kemudian semak versi

```sh
osmosisd version
```
Yang mana dalam contoh ini harus mengeluarkan 4.0.0

Sebagai ulangan, jika cekupan gambar anda diambil pada ketinggian yang lebih terkini di mana versi daemon masih baharu, langkah ini tidak diperlukan dan anda boleh meneruskan dengan versi daemon semasa.

**#Ambil eksport keadaan (cekupan gambar)<br>**
Pastikan daemon tidak berjalan di latar belakang. Kemudian, untuk mengambil eksport keadaan pada ketinggian tertentu (dalam contoh ini 2138101):

```sh
osmosisd export 2138101 > state_export.json
```

Proses ini mungkin mengambil masa 30 minit atau lebih.

**CATATAN**<rbr>
Sesetengah versi sdk kosmos menulis kepada STDERR dan bukannya STDOUT. Jika arahan di atas tidak berfungsi untuk anda, cuba gantikan > dengan 2> . Pada waktu artikel ini ditulis, v5 dan versi seterusnya akan memerlukan 2> manakala apa-apa versi sebelum v5 hanya akan menggunakan >

**[#](https://docs-osmosis-zone.translate.goog/integrate/airdrops.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#take-the-state-export-snapshot)Eksport akaun dalam format JSON<br>**
Memandangkan anda mempunyai fail eksport keadaan dengan nama `state_export.json`, langkah terakhir yang diperlukan ialah mengeksport akaun dan baki masing-masing daripada eksport keadaan. Untuk mendapatkan semua akaun osmosis sedia ada pada ketinggian eksport keadaan lalu ambil dan tuliskannya ke fail yang dipanggil `balances.json`:

```sh
osmosisd export-derive-balances state_export.json balances.json
```
Jika anda mahu eksport memaparkan ID kolam tertentu bagi setiap alamat yang mengambil bahagian (dalam contoh ini kumpulan 1, 3, 4 dan 560):

```sh
osmosisd export-derive-balances state_export.json balances.json --breakdown-by-pool-ids 1,3,4,560
```
Anda kini akan mempunyai cekupan gambar dalam format json bagi kesemua alamat dan pegangan masing-masing yang boleh anda gunakan untuk membantu anda dalam pengedaran airdrop anda!