**Cara membuat kolam baharu dengan aset IBC**<br>
Osmosis ialah blockchain pembuat pasaran automatik. Ini bermakna mana-mana zon yang didayakan oleh IBC boleh menambah tokennya sebagai aset untuk didagangkan pada AMM Osmosis sepenuhnya tanpa kebenaran. Oleh kerana Osmosis pada asasnya direka sebagai AMM asli IBC yang memperdagangkan token IBC, dan bukannya token yang dikeluarkan pada zon Osmosis, terdapat nuansa tambahan untuk difahami dan langkah yang perlu diambil untuk memastikan aset anda disokong oleh Osmosis.

Dokumen ini membentangkan prasyarat dan proses yang diperlukan untuk memastikan token anda memenuhi piawaian UX antara rantaian yang ditetapkan oleh Osmosis.

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#prerequisites)Prasyarat**<br>
1. Zon mesti mendayakan pemindahan token IBC (standard ICS20).
2. Aset yang hendak didagangkan hendaklah menjadi aset `sdk.Coins` yang boleh digunakan.
3. Perkhidmatan penyampai altruistik yang sangat boleh dipercayai dan tersedia (seperti dalam bayaran geganti transaksi yang dibayar bagi pihak pengguna).
4. Infrastruktur titik akhir RPC/REST yang sangat boleh dipercayai, sangat tersedia dan berskala.<br>

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#_0-enabling-ibc-transfers)0. Mendayakan pemindahan IBC**<br>
Oleh kerana hanya aset IBC yang telah dipindahkan ke Osmosis yang boleh didagangkan di Osmosis, rantaian asal aset tersebut mesti mendayakan pemindahan IBC. Cosmos mentakrifkan piawaian pemindahan token IBC yang boleh digunakan dalam spesifikasi[ICS20](https://github.com/cosmos/ibc/tree/master/spec/app/ics-020-fungible-token-transfer) .

Pada masa ini, hanya rantaian yang menggunakan Cosmos-SDK v0.40+ (aka Stargate) boleh menyokong pemindahan IBC.

Sila ambil maklum bahawa pemindahan IBC boleh didayakan melalui:

1. sebagai sebahagian daripada kemaskini perisian, atau
2. cadangan `ParameterChange` governan

Untuk memastikan pengalaman pengguna yang lancar, Osmosis menganggap semua token akan dipindahkan melalui satu saluran IBC yang ditetapkan antara Osmosis dan zon rakan niaga sahaja.

Bacaan yang disyorkan:

* [Gambar Keseluruhan IBC](https://docs.cosmos.network/master/ibc/overview.html)  - Untuk memahami klien IBC, sambungan,
* [Cara Meningkatkan Rantaian IBC dan klien mereka ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://docs.cosmos.network/master/ibc/upgrades/quick-guide.html)<br>

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#_1-add-your-chain-to-cosmos-chain-registry-and-slip73)1. Tambahkan rantaian anda pada kosmos/pendaftaran rantai dan SLIP73**<br>

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#cosmos-chain-registry)Pendaftaran Rantaian Cosmos**

Buat PR untuk menambah entri rantaian anda ke [Cosmos Chain Registry](https://github.com/cosmos/chain-registry) . Ini membolehkan papar hadapan Osmosis mencadangkan rantaian anda untuk deposit/pengeluaran aset (pemindahan IBC).

Pastikan anda memasukkan sekurang-kurangnya satu RPC, gRPC, titik akhir REST yang boleh dipercayai di belakang https. Rujuk entri [Osmosis](https://github.com/cosmos/chain-registry/blob/master/osmosis/chain.json) sebagai contoh.

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#_2-setting-up-and-operating-relayer-to-osmosis)2. Menyediakan dan mengendalikan penyampai kepada Osmosis**<br>
Penyampai bertanggungjawab memindahkan paket IBC antara rantai Osmosis dan rantai asli sesuatu aset. Semua 'deposit' dan 'pengeluaran' Osmosis adalah pemindahan IBC yang diproses oleh penyampai khusus.

Untuk memastikan kesesuaian antara aset IBC, papar hadapan akan menganggap konsensus sosial telah dicapai dan menetapkan satu saluran khusus antara Osmosis dan rantaian asli sebagai saluran utama untuk semua pemindahan token IBC. Beberapa penyampai yang aktif boleh beroperasi pada saluran yang sama, dan demi redundansi dan peningkatan daya tahan, kami mengesyorkan agar berbilang penyampai menyampaikan paket secara aktif. Adalah disyorkan untuk memulakan saluran sebagai saluran IBC yang tidak teratur, bukannya saluran IBC yang disusun.

Pada masa ini, terdapat tiga pelaksanaan penyampai IBC Cosmos-SDK utama:

* [Go relayer](https://github.com/cosmos/relayer): Pelaksanaan Penyampai IBC Golang
* [Hermes](https://hermes.informal.systems/) : Pelaksanaan Penyampai IBC Rust.
* [ts-relayer](https://github.com/confio/ts-relayer)  : Pelaksanaan Penyampai IBC TypeScript.

Nota: Kami sedang menyiasat secara aktif isu mengenai penyampai ts tidak berfungsi dengan Osmosis. Sementara itu, kami mengesyorkan anda untuk menggunakan penyampai Hermes/Go.

Semua penyampai adalah serasi dengan pemindahan token IBC pada saluran yang sama. Setiap pelaksanaan penyampai mungkin mempunyai keperluan konfigurasi yang berbeza, dan mempunyai pelbagai kebolehsesuaian konfigurasi.

Pada masa ini, Osmosis memerlukan semua penyampai membayar yuran transaksi untuk urus niaga penyampaian IBC, dan bukan pengguna.

Jika anda memilih untuk tidak menjalankan penyampai rantai anda sendiri kepada Osmosis, terdapat pelbagai entiti ( [Cephalopod Equipment Corp.](https://cephalopod.equipment/),[ Vitwit](https://www.vitwit.com/), dsb) yang menyediakan penyampai-sebagai-perkhidmatan, atau anda boleh menghubungi pelbagai pengesah dalam ekosistem anda yang mungkin boleh mengendalikan penyampai. Pasukan Osmosis tidak menyediakan perkhidmatan penyampai untuk aset IBC.

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#slip73-bech32-prefix)Awalan SLIP73 bech32**<br>
Tambahkan awalan bech32 rantai anda pada repo [SLIP73](https://github.com/satoshilabs/slips/blob/master/slip-0173.md) . Awalan bech32 hendaklah terdiri daripada awalan unix dan hanya awalan mainnet harus disertakan.

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#_3-making-a-pr-to-osmosis-assetlists)3. Membuat PR kepada Osmosis/senarai aset**<br>
Disebabkan sifat protokol IBC adalah tanpa kebenaran, aset asas yang sama yang dipindahkan melalui dua saluran IBC berbeza akan menghasilkan dua denominasi token yang berbeza.

Contoh:

`footoken` dipindahkan ke `barchain` melalui `channel-1:ibc/1b3d5f...`
`footoken` dipindahkan ke `barchain` melalui `channel-2:ibc/a2c4e6...`

Untuk mengurangkan kekeliruan pengguna dan mengelakkan ketidakfungsian token, papar hadapan Osmosis disyorkan untuk menetapkan satu saluran sahaja sebagai saluran utama untuk aset rantaian. Osmosis hanya akan menunjukkan denominasi token IBC bagi saluran yang ditetapkan seperti denominasi asal (iaitu ATOM, AKT, dll).

Oleh itu, Osmosis menggunakan [Senarai Aset](https://github.com/osmosis-labs/assetlists) sebagai cara untuk menetapkan dan mengurus denominasi token token IBC.

Sila buat permintaan tarik dengan maklumat yang diperlukan untuk membolehkan token anda ditunjukkan dalam denominasi asalnya, bukannya sebagai denominasi token IBC.

Jika anda perlu mengesahkan denom asas aset IBC, anda boleh gunakan `{REST Endpoint Address}` `/ibc/applications/transfer/v1beta1/denom_traces` untuk semua denom IBC atau `{REST Endpoint Address}` `/ibc/applications/transfer/v1beta1/denom_traces/{hash}` untuk satu denom IBC tertentu. (Jika anda memerlukan titik akhir RPC/REST untuk Osmosis, [FIgment Datahub](https://datahub.figment.io/) menyediakan perkhidmatan percuma sehingga 100k permintaan/hari.)

**[#](https://docs-osmosis-zone.translate.goog/integrate/token-listings.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#_4-creating-a-pool-on-osmosis)4. Mencipta kolam pada Osmosis**<br>
Sila rujuk contoh transaksi `create-pool` pada [repositori osmosis](https://github.com/osmosis-labs/osmosis/tree/main/x/gamm#create-pool)  tentang cara untuk membuat kolam menggunakan token IBC anda.

Disyorkan ialah:

* Kolam OSMO-Token 50:50 dengan yuran pertukaran 0.2% dan yuran keluar 0%
* Kolam ATOM-Token 50:50 dengan yuran pertukaran 0.3% dan yuran keluar 0%

Panduan dicipta oleh dogemos.