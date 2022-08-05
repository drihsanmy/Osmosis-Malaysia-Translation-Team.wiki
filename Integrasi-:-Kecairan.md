## **Kecairan**

**[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#options-for-intial-liquidity)Pilihan untuk Kecairan Awal**
Apabila menyepadukan aset baharu, Osmosis mengesyorkan penyediaan kecairan bernilai sekurang-kurangnya USD $1000 di dalam kolam sebelum ia disenaraikan di [frontier.osmosis.zone](https://frontier.osmosis.zone/); terdapat beberapa cara untuk menyediakan kecairan minimum.

Harap maklum bahawa Yayasan Osmosis tidak akan mempertimbangkan sebarang pemindahan atau pinjaman token OTC

Tambah kecairan anda sendiri
Hanya beli sekurang-kurangnya USD $500 bernilai OSMO (disyorkan), ATOM dan/atau UST untuk berpasangan dengan aset baharu bernilai USD $500 untuk mencipta kumpulan 50/50
Kriteria yang disyorkan untuk kolam baharu:
Hanya mengandungi 2 token
pemberat 50/50
Mengandungi Aset Asas biasa (iaitu, OSMO, ATOM atau UST)
0.2 untuk kumpulan OSMO, yuran pertukaran 0.3% untuk kumpulan ATOM atau UST
0% bayaran keluar
Tiada gabenor masa depan (ditetapkan kepada kosong (""))
Kecairan yang mencukupi (sekurang-kurangnya bernilai USD $1000)
Sebagai alternatif, cari beberapa rakan kongsi yang bersedia untuk menyediakan bahagian aset asas (cth, OSMO, ATOM, UST, dll.) bahagian kecairan (ini mengandaikan anda boleh menyediakan bahagian aset pasangan (iaitu, aset baharu))
Sebagai alternatif, adalah mungkin untuk mencipta kumpulan kecairan berwajaran tidak simetri untuk mengurangkan keperluan bagi aset asas (cth, 80% FOO::20% OSMO). Walau bagaimanapun, Yayasan Osmosis mengesyorkan hanya membuat kolam 50/50 sahaja
Lihat: Modul GAMM: Buat kumpulan  (membuka tetingkap baharu)untuk arahan CLI untuk mencipta kolam
Jika aset telah ditambahkan pada halaman Aset Sempadan Zon Osmosis  (membuka tetingkap baharu), maka kolam baharu boleh dibuat menggunakan [halaman Kolam Sempadan Zon Osmosis (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://frontier.osmosis.zone/pools)
Lihat: [Buat kolam baharu (membuka tetingkap baharu)](https://docs-osmosis-zone.translate.goog/overview/osmosis-app/?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#create-a-new-pool)
Mulakan Kolam Bootstrapping Kecairan (LBP)
Kolam Bootstrapping Kecairan (LBP) ialah Kolam Kecairan yang dimulakan dengan fasa perubahan berat linear.
Pilih mana-mana berat permulaan (cth, 90:10), berat tamat (cth, 50:50) dan tempoh perubahan berat (cth, 3 hari)
Tujuan utama LBP adalah untuk dapat memulakan kumpulan kecairan dengan jumlah aset asas yang agak rendah (cth, 10% OSMO), dan jumlah tinggi pada aset pasangan baharu (cth, 90% FOO). Sepanjang perubahan berat, apabila aset pasangan baharu menjadi lebih murah, pasaran diberi insentif untuk bootstrap kumpulan dengan lebih banyak aset asas dari semasa ke semasa.
Oleh kerana anda akan menyediakan jumlah aset asas yang rendah (cth, OSMO), ia dijangka dapat menyediakan sejumlah besar aset pasangan (cth, FOO)
Faedah untuk dapat menggunakan kumpulan kecairan dengan lebih banyak aset asas daripada pasaran datang dengan kos kehilangan nilai token GAMM/LP sepanjang perubahan berat
Beberapa contoh (tidak disahkan), tempat kumpulan dibuat pada mulanya dengan harga fiar, dan harga aset tidak berubah sepanjang LBP:
80 FOO/20 OSMO -> 50 FOO/50 OSMO, bermaksud 2x bahagian OSMO, tetapi penurunan 20% dalam nilai token GAMM/LP
90 FOO/10 OSMO -> 50 FOO/50 OSMO, bermaksud 3x bahagian OSMO, tetapi penurunan 40% dalam nilai token GAMM/LP
95 FOO/ 5 OSMO -> 50 FOO/50 OSMO, bermaksud ~4.36x bahagian OSMO, tetapi penurunan ~56.4% dalam nilai token GAMM/LP
Ambil perhatian bahawa jika harga aset pasangan (FOO) meningkat atau menurun sepanjang LBP, itu boleh mengurangkan atau memburukkan lagi kehilangan nilai token GAMM/LP
Tujuan kedua LBP ialah penemuan harga semula jadi untuk aset baharu.
Walaupun ia boleh menjadi cara strategik untuk menetapkan harga untuk token, LBP masih boleh dijalankan dengan harga yang telah ditetapkan, walaupun peluang arbitraj akan wujud. Walau bagaimanapun, token GAMM/LP akan kehilangan nilai tempoh perubahan berat, dan oleh itu secara amnya tidak disyorkan
Untuk mengetahui lebih lanjut tentang LBP, lihat: Ketahui Lebih Lanjut: Kolam Bootstrapping Kecairan  (membuka tetingkap baharu).
Untuk membuat LBP, lihat: [Mencipta LBP (membuka tetingkap baharu)](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#creating-a-liquidity-bootstrapping-pool)
Apabila membuat LBP, pastikan anda meminta perubahan yang sesuai pada Bahagian Hadapan Frontier Zon Osmosis untuk memastikan halaman LBP dipaparkan
Nota: Adalah sangat disyorkan untuk menangguhkan sebarang aridrop sehingga selepas LBP selesai sepenuhnya. Potensi untuk pengguna membuang token airdrop semasa fasa sensitif penemuan harga sedemikian boleh memberi kesan negatif kepada harga akhir aset--lebih lagi daripada airdrop yang dikeluarkan selepas itu.
Nota: LBP 2.0 masih dibangunkan dan berkemungkinan sekurang-kurangnya beberapa bulan lagi sebelum antara muka bahagian hadapan dilaksanakan untuknya
Minta pinjaman daripada Kolam Komuniti Osmosis (OCP)
Osmosis kini telah menyaksikan kejayaan projek baharu yang menyokong pinjaman OSMO daripada OCP, yang kemudiannya akan dibayar balik dalam bentuk token pasangan baharu
OSMO yang dipinjamkan telah dihantar ke dompet multisig, ditambahkan pada LBP, dan kemudian aset pasangan (STARS) dibayar balik kepada OCP oleh dompet multisig yang sama selepas LBP selesai.
Contoh:
Rangkaian Stargaze (dipinjamkan 135,000 OSMO, nilai setara dibayar balik STARS)
Cadangan On-chain: [Mintscan Osmosis Proposal 99 (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/99)
Jawatan Komanwel: 1  (membuka tetingkap baharu), [2 (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://commonwealth.im/osmosis/discussion/2494-signaling-proposal-for-osmo-for-stars-token-swap)
[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#additional-liquidity)Kecairan Tambahan
Memandangkan lebih banyak kecairan tersedia kepada pengguna, sama ada melalui perlombongan, airdrop atau pemberian, adalah strategik untuk memberi insentif lebih banyak kecairan untuk ditambahkan pada kumpulan kecairan Osmosis bagi memastikan terdapat pasaran yang sihat dan konsisten untuk aset baharu itu. Lihat halaman Dokumen Insentif Perlombongan Kecairan  (membuka tetingkap baharu)untuk mengetahui lebih lanjut tentang Ganjaran Perlombongan Kecairan Osmosis, Insentif Tolok Luaran dan Staking Bendalir Lebih.

[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#creating-a-liquidity-bootstrapping-pool)Mencipta Kolam Bootstrapping Kecairan
Di bawah ialah contoh fail pool.json untuk kumpulan bootstrapping kecairan  (membuka tetingkap baharu).

Berat kumpulan bootstrapping kecairan bermula pada berat yang ditetapkan dalam weightsparameter dan mengalihkan pemberat secara linear sehingga target-pool-weightsdicapai dalam tempoh masa yang ditetapkan oleh durationparameter semasa pembuatan kolam.

Biasanya, wajaran bermula pada nisbah tidak seimbang dengan lebih berat diberikan kepada token yang hendak dijual dan beralih kepada berat 1:1 (atau wajaran yang memihak kepada token pihak lawan yang kumpulan itu sasarkan untuk terakru). Perubahan berat mempengaruhi harga pertukaran token walaupun token dalam kumpulan kekal sama. Ambil perhatian bahawa perubahan linear dalam berat tidak bermakna perubahan linear dalam harga (sangat disyorkan untuk bermain-main dengan pelbagai parameter pada simulator LBP asas ini  (membuka tetingkap baharu)untuk memastikan anda memahami cara kumpulan akan bertindak dengan parameter dan permintaan pasaran yang berbeza).

Pencipta kolam boleh menetapkan apabila perubahan berat bermula dengan menetapkan start-time. Walaupun kolam akan disiarkan secara langsung dan tersedia untuk perdagangan pada mulanya weights, anjakan berat kolam tidak akan bermula sehingga start-timetercapai.

[#](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#example-pool-files)Contoh Fail Pool
Berikut ialah contoh kumpulan bootstrapping kecairan. Pemberat berubah secara linear antara pemberat awal yang disediakan dan pemberat sasaran melebihi 72 jam (3 hari) Jika tiada masa mula diberikan, ia lalai kepada masa tx berjaya dilaksanakan pada rantai.

Fail pool.json:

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
Sebaliknya dengan masa mula disertakan:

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
#Contoh CLI TX
osmosisd tx gamm create-pool --pool-file="path/to/lbp-pool.json" --from myKey
Nota: Perintah untuk mencipta kumpulan bootstrapping kecairan adalah sama seperti membuat kumpulan biasa. Walau bagaimanapun, jika kumpulan itu sah lbp-paramsdalam fail kumpulan (json), ia akan dibuat sebagai kumpulan bootstrapping kecairan.