## **Kecairan**

**[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#options-for-intial-liquidity)Pilihan untuk Kecairan Awal**
Apabila menyenaraikan aset baharu, Osmosis mengesyorkan penyediaan kecairan bernilai sekurang-kurangnya USD $1000 di dalam kolam sebelum ia disenaraikan di [frontier.osmosis.zone](https://frontier.osmosis.zone/); terdapat beberapa cara untuk menyediakan kecairan minimum.
_Nota: Harap maklum bahawa Yayasan Osmosis tidak akan mempertimbangkan sebarang pemindahan atau pinjaman token OTC_

- Tambah kecairan anda sendiri<br>
   - Beli sekurang-kurangnya OSMO, ATOM dan/atau UST bernilai USD $500 (disyorkan)untuk dipasangkan dengan aset baharu anda yang bernilai USD $500 untuk mencipta kumpulan 50/50 <br>
     * Kriteria yang disyorkan untuk kolam baharu:
       - Hanya mengandungi 2 token
       - pemberat 50/50
       - Mengandungi Aset Asas biasa (iaitu, OSMO, ATOM atau UST)   
       - 0.2 untuk kumpulan OSMO, yuran pertukaran 0.3% untuk kumpulan ATOM atau UST
       - 0% bayaran keluar
       - Tiada governor pada masa depan (ditetapkan kepada kosong (""))
       - Kecairan yang mencukupi (sekurang-kurangnya bernilai USD $1000)

Sebagai alternatif, cari beberapa rakan kongsi yang bersedia untuk menyediakan bahagian aset asas (cth, OSMO, ATOM, UST, dll.) bagi  kecairan ini. Kita membuat andaian bahawa anda boleh menyediakan bahagian aset pasangan (iaitu, aset yang baharu itu).
Anda juga boleh mencipta kolam kecairan berwajaran tidak simetri untuk mengurangkan keperluan bagi aset asas (cth, 80% FOO::20% OSMO). Walau bagaimanapun, Yayasan Osmosis mengesyorkan anda hanya membuat kolam 50/50 sahaja. Lihat: [Modul GAMM](https://docs.osmosis.zone/developing/modules/spec-gamm.html#create-pool): Buat kumpulan  menggunakan arahan CLI untuk mencipta kolam.<br>

Jika aset telah ditambahkan pada halaman Aset [Frontier](https://docs.osmosis.zone/integrate/frontend.html#how-to-add-an-asset-onto-the-osmosis-assets-page) Osmosis, maka kolam baharu boleh dibuat menggunakan [halaman Kolam Frontier Osmosis ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://frontier.osmosis.zone/pools)
Lihat: [Buat kolam baharu (membuka tetingkap baharu)](https://docs-osmosis-zone.translate.goog/overview/osmosis-app/?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#create-a-new-pool)<br>

**Mulakan Kolam Bootstrapping Kecairan (LBP)<br>**
Kolam Bootstrapping Kecairan (LBP) ialah Kolam Kecairan yang dimulakan dengan fasa perubahan berat linear.
Pilih mana-mana berat permulaan (cth, 90:10), berat tamat (cth, 50:50) dan tempoh perubahan berat (cth, 3 hari). Tujuan utama LBP adalah untuk dapat memulakan kolam kecairan dengan jumlah aset asas yang agak rendah (cth, 10% OSMO), dan jumlah tinggi pada aset pasangan baharu (cth, 90% FOO). Sepanjang perubahan berat, apabila aset pasangan baharu menjadi lebih murah, pasaran diberi insentif untuk bootstrap kolam dengan lebih banyak aset asas dari semasa ke semasa. 
- Oleh kerana anda akan menyediakan jumlah aset asas yang rendah (cth, OSMO), ia dijangka dapat menyediakan sejumlah besar aset pasangan (cth, FOO). 
- Faedah untuk dapat menggunakan kolam kecairan dengan lebih banyak aset asas daripada pasaran datang dengan risiko kehilangan nilai token GAMM/LP sepanjang perubahan berat
- Beberapa contoh (tidak disahkan), kolam dibuat pada mulanya dengan harga fiat, dan harga aset tidak berubah sepanjang LBP:
   - 80 FOO/20 OSMO -> 50 FOO/50 OSMO, bermaksud 2x bahagian OSMO, tetapi penurunan 20% dalam nilai token GAMM/LP
   - 90 FOO/10 OSMO -> 50 FOO/50 OSMO, bermaksud 3x bahagian OSMO, tetapi penurunan 40% dalam nilai token GAMM/LP
   - 95 FOO/ 5 OSMO -> 50 FOO/50 OSMO, bermaksud ~4.36x bahagian OSMO, tetapi penurunan ~56.4% dalam nilai token GAMM/LP

Ambil perhatian bahawa jika harga aset pasangan (FOO) meningkat atau menurun sepanjang LBP, ia boleh mengurangkan atau memburukkan lagi kehilangan nilai token GAMM/LP. 

- Tujuan kedua LBP ialah untuk penemuan harga semula jadi bagi aset yang baharu.
     - Walaupun ia adalah cara yang strategik untuk menetapkan harga token, LBP masih boleh dijalankan dengan harga yang telah ditetapkan, namun, peluang arbitraj akan wujud. Walau bagaimanapun, token GAMM/LP akan kehilangan nilai tempoh pada perubahan berat, dan oleh itu secara amnya ia tidak disyorkan bagi kes sebegini.
- Untuk mengetahui lebih lanjut tentang LBP, [lihat](https://docs.osmosis.zone/overview/osmosis-app/learn-more.html#liquidity-bootstrapping-pools): Ketahui Lebih Lanjut: Kolam Bootstrapping Kecairan.
- Untuk membuat LBP, lihat: [Mencipta LBP](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#creating-a-liquidity-bootstrapping-pool)
- Apabila membuat LBP, pastikan anda memohon pindaan pada papar Hadapan Frontier Osmosis untuk memastikan halaman LBP dipaparkan.

Nota: Adalah sangat disyorkan untuk menangguhkan sebarang aridrop sehingga selepas LBP selesai sepenuhnya. Potensi untuk pengguna membuang token airdrop semasa fasa sensitif penemuan harga sedemikian boleh memberi kesan negatif kepada harga akhir aset--lebih lagi daripada airdrop yang dikeluarkan selepas itu.

Nota: LBP 2.0 masih dalam proses pembangunan dan berkemungkinan mengambil masa sekurang-kurangnya beberapa bulan lagi sebelum antara muka bahagian hadapan akan dilaksanakan untuknya

- Memohon pinjaman daripada Kolam Komuniti Osmosis (OCP)
Osmosis telah menyaksikan kejayaan beberapa projek baharu yang menerima pinjaman OSMO daripada OCP, yang kemudiannya akan dibayar balik dalam bentuk token pasangan baharu. OSMO yang dipinjamkan telah dihantar ke dompet multisig, ditambahkan pada LBP, dan kemudian aset pasangan (STARS) dibayar balik kepada OCP oleh dompet multisig yang sama selepas LBP selesai.

    -  Contoh:
          - Rangkaian Stargaze (dipinjamkan 135,000 OSMO, nilai setara dibayar balik STARS)
          - Cadangan Atas jaringan : [Mintscan Osmosis Proposal 99](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/99)
          - Pos Komanwel: [1](https://commonwealth.im/osmosis/discussion/2882-details-and-parameters-of-stargaze-lbp-on-osmosis)  , [2](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://commonwealth.im/osmosis/discussion/2494-signaling-proposal-for-osmo-for-stars-token-swap)

**[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#additional-liquidity)Kecairan Tambahan<br>**
Memandangkan lebih banyak kecairan tersedia kepada pengguna, sama ada melalui perlombongan, airdrop atau pemberian, adalah strategik untuk memberi insentif lebih banyak kecairan untuk ditambahkan pada kumpulan kecairan Osmosis bagi memastikan terdapat pasaran yang sihat dan konsisten untuk aset baharu itu. Lihat halaman [dokumen](https://docs.osmosis.zone/integrate/incentives.html) Insentif Perlombongan Kecairan untuk mengetahui lebih lanjut tentang Ganjaran Perlombongan Kecairan Osmosis, Insentif Tolok Luaran dan Staking Superfluid.

**[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#creating-a-liquidity-bootstrapping-pool)Mencipta Kolam Bootstrapping Kecairan<br>**
Ini ialah contoh [fail](https://docs.osmosis.zone/integrate/incentives.html) pool.json untuk kolam bootstrapping kecairan  (membuka tetingkap baharu). Berat kolam bootstrapping kecairan bermula pada berat yang ditetapkan dalam `weights` dan pemberat akan diubah secara linear sehingga `target-pool-weights` dicapai dalam tempoh masa yang ditetapkan oleh `duration` semasa pembuatan kolam.

Biasanya, wajaran bermula pada nisbah tidak seimbang dengan lebih berat diberikan kepada token yang hendak dijual dan beralih kepada berat 1:1 (atau wajaran yang memihak kepada token pihak lawan yang kolam itu sasarkan). Perubahan berat mempengaruhi harga pertukaran token walaupun jumlah token dalam kolam kekal sama. Ambil perhatian bahawa perubahan linear dalam berat tidak bermakna perubahan linear dalam harga (sangat disyorkan untuk bermain-main dengan pelbagai parameter pada [simulator](https://docs.google.com/spreadsheets/d/1t6VsMJF8lh4xuH_rfPNdT5DM3nY4orF9KFOj2HdMmuY/edit#gid=1392289526) LBP asas ini untuk memastikan anda memahami cara kolam akan bertindak dengan parameter dan permintaan pasaran yang berbeza.

Pencipta kolam boleh menetapkan tempoh permulaan perubahan berat dengan menetapkan `start-time`. Walaupun kolam akan disiarkan secara langsung dan tersedia untuk perdagangan pada permulaan `weights`, anjakan berat kolam tidak akan bermula sehingga `start-time` tercapai.

**[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#example-pool-files)Contoh Fail Pool<br>**
Berikut ialah contoh kolam bootstrapping kecairan. Secara lalai, pemberat berubah secara linear antara pemberat awal yang disediakan dan pemberat sasaran melebihi 72 jam (3 hari) dari masa transaksi dijalankan di atas rantaiana jika tiada masa mula diberikan.

Fail 'pool.json':
```json
{
    "weights": "10akt,1atom",
    "initial-deposit": "1000akt,100atom",
    "swap-fee": "0.001",
    "exit-fee": "0.001",
    "lbp-params": {
        "duration": "72h",
        "target-pool-weights": "1akt,1atom"
    }
}
```

Dengan masa mula disertakan:

```json
{
    "weights": "10akt,1atom",
    "initial-deposit": "1000akt,100atom",
    "swap-fee": "0.001",
    "exit-fee": "0.001",
    "lbp-params": {
        "duration": "72h",
        "target-pool-weights": "1akt,1atom",
        "start-time": "2006-01-02T15:04:05Z"
    }
}
```

#Contoh Transaksi CLI

```
osmosisd tx gamm create-pool --pool-file="path/to/lbp-pool.json" --from myKey
```

Nota: Perintah untuk mencipta kolam bootstrapping kecairan adalah sama seperti membuat kolam biasa. Walau bagaimanapun, jika kolam itu mempunyai `lbp-params` yang sah dalam fail kolam (json), ia akan dicipta sebagai kolam bootstrapping kecairan.