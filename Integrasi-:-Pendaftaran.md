**Cara Mendaftar ke Cosmos Chain Registry**

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#purpose)Tujuan**<br>
Pendaftaran Rantaian Cosmos digunakan sebagai satu sumber yang benar dan digunakan untuk mencari data rantaian dan aset.

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#prerequisites)Prasyarat<br>**
* Berdaftar dengan [SLIP173 ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/satoshilabs/slips/blob/master/slip-0173.md)<br>
  * Lihat: [Cara mendaftar awalan bech32 pada SLIP173](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-register-a-bech32-prefix-onto-slip173)<br>
* Berdaftar dengan [SLIP44](https://github.com/satoshilabs/slips/blob/master/slip-0044.md) (jika jenis syiling tidak seperti ATOM)
   * Nota: Jenis Syiling 118 mewakili token ATOM Cosmos Hub, yang disenaraikan dalam [SLIP44](https://github.com/satoshilabs/slips/blob/master/slip-0044.md); banyak projek juga menggunakan jenis syiling ini, manakala ada yang telah mendaftar sendiri.
* Rantaian ditambahkan pada Mintscan (pilihan)
* Aset yang disenaraikan di CoinGecko (pilihan)
    * Lihat: [Cara untuk menyenaraikan aset di CoinGecko](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-enlist-an-asset-onto-coingecko)

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#requirements)Keperluan**
* Data rantaian--metadata, lokasi, alamat rangkaian, dsb.
* Data aset--metadata, seperti nama, simbol, denominasi minimum, ketepatan perpuluhan, dsb.
   * ID CoinGecko
     * Rujuk [Senarai Syiling CoinGecko terkini ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://api.coingecko.com/api/v3/coins/list)
* Pemahaman asas tentang GitHub, mengetahui cara memotong repositori, membuat cawangan, melakukan perubahan dan melakukan Permintaan Tarik

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#steps)Langkah-langkah**

1.[Semak](https://github.com/cosmos/chain-registry) Pendaftaran Rantaian Cosmos dokumen:

i. [README.md ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/cosmos/chain-registry/blob/master/README.md)<br>
ii. [chain.schema.json ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/cosmos/chain-registry/blob/master/chain.schema.json)<br>
iii. [assetlist.schema.json ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/cosmos/chain-registry/blob/master/assetlist.schema.json)<br>
* Nota: Adalah disyorkan untuk merujuk kepada pendaftaran lain sebagai contoh, seperti [pendaftaran Osmosis ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/cosmos/chain-registry/blob/master/osmosis/chain.json)

2. Hantar permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
* `chain.json`:
    * Pastikan anda memasukkan `bech32_prefix`
       * contoh,`"bech32_prefix": "cosmos",`
    * Pastikan anda memasukkan `slip44` (jenis syiling)
      * contoh,`"slip44": 118,`
    * Pastikan anda memasukkan sekurang-kurangnya satu RPC dan satu REST di bawah `apis`
   * Untuk penjelajah, pilih Mintscan, jika tersedia
* `assetlists.json`:
   * `name` aset merujuk kepada cara aset itu harus dipanggil dalam komunikasi peribadi, manakala `symbol` berfungsi seperti penanda saham, biasanya dalam HURUF BESAR, dan nilai nya mungkin berbeza.
     * contoh,`"nama": graviton, "paparan": "graviton", "simbol": "GRAV"`
   * Pastikan anda memasukkan ID CoinGecko untuk setiap aset yang wujud
      * contoh,`"coingecko_id": "cosmos"`

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-register-an-asset-onto-the-osmosis-assetlists-registry)Cara Mendaftar Aset ke Pendaftaran Senarai Aset Osmosis**<br>
[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#purpose-2)**Tujuan<br>**
Pendaftaran Senarai Aset Osmosis digunakan sebagai sumber tempatan yang sahih untuk aset yang dipaparkan pada paparan hadapan Osmosis.

* **[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#prerequisites-2)Prasyarat**<br>
    * Berdaftar ke Cosmos Chain Registry<br>

        * Lihat: [Cara mendaftar ke Cosmos Chain Registry](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-register-onto-the-cosmos-chain-registry)<br>
      * Membuka sambungan IBC antara rantai sumber dan Osmosis
           * Memilih sambungan IBC desigate tunggal antara rantaian yang ingin mendaftar dan Osmosis untuk aset ini
              * Semua aset asli daripada rantaian harus melalui satu sambungan, tetapi token CW20 boleh dihantar melalui sambungan lain
     * Terdapat kolam kecairan pada Osmosis dengan kecairan yang mencukupi.<br>
           * Lihat: [Kecairan ](https://docs-osmosis-zone.translate.goog/integrate/liquidity.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp)<br>
           * [Lihat](https://docs.osmosis.zone/developing/modules/spec-gamm.html#create-pool): Modul GAMM: Buat kolam menggunakan arahan CLI untuk mencipta kolam<br>
* Aset yang disenaraikan di CoinGecko (pilihan)
         * Lihat: [Cara untuk mendaftarkan aset di CoinGecko ](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-enlist-an-asset-onto-coingecko)

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#requirements-2)Keperluan**
* Tetapkan butiran Sambungan IBC:
      * Saluran sumber (saluran Osmosis ke rantai pendaftaran)
      * Saluran destinasi (Mendaftarkan saluran rantaian kepada Osmosis)
* Data aset:
     * Denominasi IBC (apabila aset dipindahkan ke Osmosis, denominasi asas kelihatan seperti "ibc/...")
         * Contoh, Untuk ATOM:`"base": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",`
     * Nama, simbol, eksponen, dsb.
* ID CoinGecko (pilihan, tetapi harus disertakan jika ada)
     * Rujuk [Senarai Syiling CoinGecko terkini ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://api.coingecko.com/api/v3/coins/list)
* Fail Imej Logo Token (kedua-dua .png dan .svg disyorkan)
    * Nota: Pada masa ini, .png diperlukan untuk dapat dipaparkan pada [info.osmosis.zone](https://docs-osmosis-zone.translate.goog/integrate/info.osmosis.zone?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp)
* Pemahaman asas tentang GitHub, mengetahui cara memotong repositori, mencipta cawangan, melakukan perubahan dan menghantar Permintaan Tarik

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#steps-2)Langkah-langkah**
1. Semak dokumen Daftar Senarai Aset Osmosis:<br>
 i. [README.md ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/assetlists/blob/main/README.md)<br>
 ii. [assetlist.schema.json ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/assetlists/blob/main/assetlist.schema.json)<br>
2. Serahkan permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
* `osmosis-1/osmosis-frontier.assetlist.json`:
    * Pastikan anda memasukkan ID CoinGecko jika ada
* `images/`
    * Tambah imej logo token

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-register-a-bech32-prefix-onto-slip173)Cara Mendaftar Awalan bech32 pada SLIP173**<br>

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#purpose-3)Tujuan**<br>
Alamat Rantaian CosmosSDK boleh diwakili dengan rentetan khusus rantaian sebelum hash, yang membantu untuk mengenal pasti rantaian bagi alamat tertentu. Mereka didaftarkan pada [SLIP173 ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/satoshilabs/slips/blob/master/slip-0173.md)

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#prerequisites-3)Prasyarat**
* Rantaian dikonfigurasikan untuk menggunakan awalan bech32 dalam alamat dompet
    * Nota: Awalan bech32 mungkin masih didaftarkan, walaupun sebelum rantaian dikonfigurasikan untuk menggunakan awalan, tetapi hanya jika konfigurasi akan berlaku tidak lama lagi.

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#requirements-3)Keperluan**
* Data rantaian:
   * Nama rantai
   * Laman web rantai
   * awalan bech32
      * Mainnet
      * Testnet (pilihan)
      * Ujian semula (pilihan)
      * Nota: Awalan bech32 mestilah unik antara semua awalan berdaftar. Contohnya, awalan mainnet baharu tidak boleh sepadan dengan awalan yang telah didaftarkan sebagai awalan testnet.
* Pemahaman asas tentang GitHub, mengetahui cara membuat garpu, membuat cawangan, melakukan perubahan dan menghantar Permintaan Tarik

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#steps-3)Langkah-langkah**
1. Semak Pendaftaran [SLIP173](https://github.com/satoshilabs/slips/blob/master/slip-0173.md):
2. Hantar permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
    * `slip-0173.md`:
       * Tambahkan nama rantai (sebagai pautan ke tapak web) dan awalan ke dalam jadual bahagian yang boleh dibaca manusia berdaftar

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-enlist-an-asset-onto-coingecko)Cara Mendaftar Aset ke CoinGecko**


**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#purpose-4)Tujuan**

CoinGecko ( [CoinGecko.com](https://docs-osmosis-zone.translate.goog/integrate/coingecko.com?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) ) ialah agregator harga mata wang kripto yang boleh memberikan data harga aset terus ke Osmosis Zon melalui API. Semak Soalan [Lazim](https://www.coingecko.com/en/faq) mereka untuk belajar lebih lanjut.

Osmosis menerima suapan harga CoinGecko dan mengutamakan harga CoinGecko berbanding harga spot pool Osmosis di Zon Osmosis. Jika sesuatu aset belum didaftarkan di CoinGecko, ia harus berusaha untuk berbuat demikian. Prosedur dibawah akan membimbing pentadbir projek untuk mendaftarkan Aset mereka ke CoinGecko.

**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#prerequisites-4)Prasyarat**
* Jaringan mainnet sudah bersiaran langsung

Daripada [coingecko.com/en/methodology](https://www.coingecko.com/en/methodology):

* Laman web berfungsi dan mempunyai maklumat yang mencukupi tentang aset kripto yang sedang disenaraikan. Tapak web tanpa maklumat dengan tujuan, profil pasukan atau media sosial akan dianggap sebagai tidak sah.
* Laman web mesti dimiliki oleh pasukan projek/penyelenggara. Tapak web yang dihoskan pada pembangun laman web (iaitu Wix) tidak akan diterima.
* Penjelajah blok berfungsi
* Disenaraikan pada sekurang-kurangnya satu (1) bursa aktif di mana CoinGecko disepadukan dengannya.
    * Nota: Oleh kerana Osmosis disepadukan dengan CoinGecko, penyenaraian ini akan berlaku secara automatik sebaik sahaja Kolam Kecairan yang mengandungi Aset baharu tersebut dicipta di Osmosis.
    * Lihat: [Cara Menambah Aset pada Halaman Aset Osmosis ](https://docs-osmosis-zone.translate.goog/integrate/frontend.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-add-an-asset-onto-the-osmosis-assets-page)


**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#requirements-4)Keperluan**
* Data aset:
   * Nama (cth, 'Hab Kosmos')
   * ID (cth, 'kosmos')
   * Simbol (cth, 'ATOM')
   * Bekalan Beredar
   * Jumlah Bekalan
   * Alamat Osmosis (iaitu, denom 'ibc/...' pada Osmosis)


**[#](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#steps-4)Langkah-langkah**

i. [Semak halaman Metodologi](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.coingecko.com/en/methodology) CoinGecko[ ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.coingecko.com/en/methodology)
ii. Beri perhatian khusus kepada bahagian berikut:
  * 'Senarai',
  * 'Kriteria Penyenaraian',
  * 'Lakukan dan Larangan untuk Penyerahan Penyenaraian', dan
  * 'Aliran Proses Penyenaraian'
Isikan dan serahkan 'Borang Permintaan CoinGecko' (pautan semasa boleh didapati di halaman 'Metodologi' mereka)