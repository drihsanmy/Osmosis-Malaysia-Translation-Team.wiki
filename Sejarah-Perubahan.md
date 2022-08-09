Sejarah Perubahan
Ini ialah sejarah perubahan kepada repositori Osmosis.

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v7-0-2-carbon-feb-28-2022-height-3401000)v7.0.2 (Karbon) - 28 Feb 2022 - Ketinggian 3401000**

Kemas kini Carbon ialah kemas kini yang penting kepada Osmosis. Ia memperkenalkan dua modul baharu, [Superfluid](https://github.com/osmosis-labs/osmosis/tree/main/x/superfluid), dan [Permissioned CosmWasm](https://github.com/CosmWasm/wasmd/). Ia juga memperkenalkan sejumlah besar penambahbaikan kepada modul kekunci.

Penerangan ringkas tentang setiap perubahan dan cara ia memberi kesan kepada pengguna:

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#permissioned-cosmwasm)Cosmwasm yang dibenarkan**<br>
Kontrak Cosmwasm kini boleh digunakan di Osmosis sekiranya diluluskan oleh governan! Ini merupakan perubahan yang besar, membawa VM yang membolehkan lebih banyak aplikasi digunakan dengan lebih pantas di Osmosis. Lihat [skrip contoh](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) untuk panduan tentang cara membuat transaksi. Walaupun VM banyak kelebihannya, VM juga mempunyai beberapa kelemahan yang bersifat sementara. Antaranya, keadaan Penyegerakan untuk nod penuh dan binaan pada seni bina cip ARM tidak dapat berfungsi buat sementara waktu, sehingga kemas kini perisian huluan selanjutnya dimasukkan.

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#superfluid-staking)Super Fluid Staking**<br>
Dalam modul Superfluid, anda boleh stake perkongsian LP pada kolam tertentu yang diluluskan oleh governan. Ini merupakan perubahan yang besar kepada Proof-of-stake. Ia membolehkan aset DeFi yang berguna yang mengandungi aset asli membantu melindungi rangkaian. Semua pertanyaan staking sedia ada berfungsi seperti sebelum ini, tetapi pertanyaan ganjaran staking tidak akan meliputi ganjaran untuk aset Superfluid. Pengagihan ganjaran Superfluid berfungsi seperti ganjaran LP, di mana ia berlaku pada masa epoch dan dihantar ke akaun secara langsung. Anda perlu menggunakan pertanyaan Superfluid.

Lihat di [sini](https://github.com/osmosis-labs/osmosis/tree/main/x/superfluid) untuk contoh-contoh cara staking Superfluid berfungsi.

**#Penambahbaikan IAVL<br>**
Kemaskini ini meningkatkan kelajuan IAVL yang dibangunkan dalam v6.3.0 dan v6.4.0 dengan ketara . Semak log perubahan untuk mendapatkan butiran lanjut tentang kemaskini tersebut. Pada paparan tahap tinggi, ia mempercepatkan prestasi bacaan keadaan dan lelaran, serta pertanyaan dan pelaksanaan keadaan (~8x). Namun, ia menyebabkan peningkatan kos yang agak kecil untuk menulis penyataan pada akhir setiap blok.

**#Kemas kini modul kekunci<br>**
Kemaskini ini membawa beberapa penambahbaikan UX untuk `x/lockupmodul`. Ia membenarkan bukaan kunci separa bagi aset terikat yang tidak distake Superfluid, dan ia menggabungkan kekunci yang mempunyai tempoh yang sedikit panjang daripada salah satu 'tempoh boleh terima ganjaran'. (1 hari, 7 hari, 14 hari)

Penyepadu yang menjejak sesuatu mengikut ID kekunci akan melihat perubahan ID kekunci dan alamat kini. Selain itu, satu-satu alamat hanya akan mengekalkan 1 kekunci bagi setiap pasangan (denom, tempoh).

Lihat lebih banyak dalam [log perubahan](https://github.com/osmosis-labs/osmosis/blob/v7.0.2/CHANGELOG.md)

**#v6.0.0 (Boron-11) - 16 Dis 2021 - Ketinggian 2464000<br>**
Kemaskini ini membetulkan pepijat dalam kemaskini v5.0.0 app.go. Pepijat ini menghalang saluran IBC baharu daripada dibuat. Semua saluran IBC sedia ada dipercayai berfungsi dengan baik.

Binari ini serasi dengan v5.0.0 sehingga ketinggian blok 2464000, yang dianggarkan berlaku pada 4PM UTC, hari Isnin, 20 Disember. Semua nod mesti menaik taraf kepada binari ini sebelum ketinggian itu dicapai. Kemaskini ini sepatutnya diundi oleh governan rantaian, sebaliknya, ia digunakan sebagai ganti v5.0.0 pada setiap masa.

**#Metodologi ujian<br>**
Kemskini ini telah diuji dan didapati serasi dengan v5.0.0 sehingga ketinggian naik taraf pada testnet. Ini dilakukan dengan mempunyai pengesah v6.0.0 dan nod penuh v5.0.0 mengintip satu sama lain. Sebelum meningkatkan ketinggian, kedua-duanya akan menolak transaksi saluran terbuka. Pada ketinggian naik taraf yang lalu, pengesah akan menerima saluran terbuka dan nod penuh v5.0.0 akan ranap dengan keadaan hash bercanggah (seperti yang dijangkakan). Nod v6.0.0 kemudiannya boleh menerima hantaran/terima IBC.

**#Garis Log Perubahan <br>**
[Tampalan](https://github.com/osmosis-labs/osmosis/commit/907001b08686ed980e0afa3d97a9c5e2f095b79f#diff-a172cedcae47474b615c54d510a5d84a8dea3032e958587430b413538be3f333) - Kembali untuk menghantar penjaga staking yang betul ke dalam pembina penjaga IBC.<br>
[Perubahan gerbang ketinggian](https://github.com/osmosis-labs/ibc-go/pull/1) - perubahan ketinggian gerbang dalam IBC, untuk menjadikan binari v6.0.0 serasi sehingga ketinggian naik taraf.

**#v5.0.0 (Boron) - 10 Dis 2021 - Ketinggian 2383300<br>**
Kemaskini ini umumnya adalah kemaskini penyelenggaraan kepada Osmosis. Ia mengemas kini banyak perpustakaan, membawa masuk modul [Bech32IBC](https://github.com/osmosis-labs/bech32-ibc), [Authz](https://github.com/cosmos/cosmos-sdk/tree/v0.44.3/x/authz/spec)  , [Txfees], menyediakan rantaian untuk [Cadangan 32](https://www.mintscan.io/osmosis/proposals/32) , dan mempunyai banyak pembetulan pepijat.

Jika anda membina keluaran ini daripada sumber, anda mesti menggunakan go 1.17.

Kemaskini ini menambah ciri seperti:

Tingkatkan Cosmos-SDK kepada [SDK v0.44](https://github.com/cosmos/cosmos-sdk/releases/tag/v0.44.3) daripada SDK v0.42. Untuk senarai penuh kemas kini dalam Cosmos-SDK v0.44.3 sila lihat [log perubahannya.](https://github.com/cosmos/cosmos-sdk/blob/release/v0.44.x/CHANGELOG.md#v0443---2021-10-21)  

Modul baharu:
[Authz](https://github.com/cosmos/cosmos-sdk/tree/v0.44.3/x/authz/spec) - membenarkan pemberian keistimewaan secara sewenang-wenangnya daripada satu akaun (pemberi) kepada akaun lain (penerima). Keizinan mesti diberikan untuk kaedah perkhidmatan Msg tertentu, satu demi satu, menggunakan papar muka kebenaran.
[Bech32IBC](https://github.com/osmosis-labs/bech32-ibc) - Membenarkan penghantaran mesej ke alamat pada rantaian lain menggunakan penghalaan automatik, setelah dikonfigurasikan oleh governan. Membolehkan anda melakukan penghantaran dari pada Osmosis ke alamat kosmos1... dan ia secara automatik akan di IBC ke sana.
[TxFees](https://github.com/osmosis-labs/osmosis/tree/main/x/txfees)- Membolehkan pengesah menerima txfees dengan mudah dalam bentuk aset berbilang.
Melaksanakan [Proposal](https://www.mintscan.io/osmosis/proposals/32) - Mengaktifkan Clawback uosmo dan uion yang tidak dituntut pada tarikh tamat airdrop. (15hb Disember, 5 petang UTC)
Tingkatkan IBC daripada modul kendiri dalam SDK kepada [IBC V2](https://github.com/cosmos/ibc-go/releases/tag/v2.0.0). Ini meningkatkan penggunaan jambatan Ethereum dan jambatan Cosmwasm.
Menyekat alamat ETH larangan OFAC
Banyak pembetulan pepijat, pembaikan gas dan percepatan.
Lihat lebih banyak dalam [changelog](https://github.com/osmosis-labs/osmosis/blob/v5.0.0/CHANGELOG.md).

#v5.0.0-rc2 - 10 Dis 20201
Calon pelepasan kemaskini #2 v5.0.0, untuk digunakan pada testnet awam.

Gambaran kemaskini keseluruhan tahap tinggi bagi kemaskini ini:

Naik taraf kepada SDK v0.44, menyertakan modul authz. Juga naik taraf kepada IBC v2
Tambahkan Bech32IBC, jadi sebaik sahaja governan meluluskan saluran IBC tertentu, anda hanya perlu menghantar ke alamat rantaian lain seperti cosmos1..., dan rantaian akan mengendalikan IBC untuk anda
Membolehkan pembayaran yuran transaksi menggunakan token yang telah disenarai putih dan berdasarkan kadar tukaran kepada OSMO. Ini bermakna yuran minima tunggal boleh ditetapkan di dalam osmo, dan nod penuh akan menerima bayaran dalam atom, dsb. pada harga spot yang setara yang diperoleh daripada AMM. (Yuran transaksi tidak akan ditukar secara automatik)
Kurangkan kadar pertumbuhan tempoh epoch disebabkan oleh tindakan biasa pengguna.
{Pembetulan pepijat kecil}

#v5.0.0-rc1 - 8 Dis 2021
rc1 daripada v5.0.0, untuk ujian.

Gambaran keseluruhan tahap tinggi bagi peningkatan yang disertakan dalam ini:

Naik taraf kepada SDK v0.44, sertakan modul authz. Juga naik taraf kepada IBC v2
Tambah Bech32IBC  (membuka tetingkap baharu), jadi sebaik sahaja tadbir urus meluluskan saluran IBC tertentu, anda hanya boleh menghantar ke alamat rantaian lain seperti cosmos1..., dan rantaian akan mengendalikan IBC'ing untuk anda
Benarkan token yuran tx disenarai putih berdasarkan kadar penukaran kepada OSMO. Ini bermakna yuran min tunggal boleh ditetapkan dalam osmo, dan nod penuh akan menerima bayaran dalam atom, dsb. pada harga spot yang setara yang diperoleh daripada AMM. (Yuran tx tidak ditukar secara automatik)
Kurangkan kadar pertumbuhan masa zaman disebabkan oleh tindakan pengguna biasa
{Pembetulan pepijat kecil}

#v4.2.0-relayer - 3 Dis 2021
Meningkatkan cache IAVL untuk prestasi penyampai yang lebih baik.

#v4.2.0 - 29 Okt 2021
v4.2.0 menyebabkan pengurangan ketara dalam tempoh I/O yang digunakan pada epoch Osmosis, dan penambahbaikan mempool. Dalam kemaskini sebelumnya, v4.1.0, masa CPU yang diambil oleh epoch meningkat dengan ketara, namun masa I/O tidak berubah. Terima kasih kepada @blockpane kerana telah membuat pemprofilan yang sangat terperinci dan menjumpai punca kepada masalah ini.

Ini bukan pembetulan kekal untuk tempoh I/O, namun, ia adalah penambah baikan yang berterusan.

Untuk makluman, terdapat dua nod penuh yang telah mencuba perisian versi baharu ini dan mengalami isu App Hash. Namun, masalah ini tidak dilihat pada mana-mana nod lain yang menggunakan versi perisian ini. Adalah disyaki bahawa nod tersebut mengalami masalah kerosakan db yang tidak berkaitan dengan kemas kini (atau mungkin isu dengan Tendermint versi baharu). Jadi, sila berhati-hati / menggunakannya secara beransur-ansur.

#Apa yang Berubah
Tempoh I/O / epoch semakin rendah dengan jangkaan 2-3x lebih baik https://github.com/osmosis-labs/osmosis/pull/561
Menambah penapis mempool tempatan untuk menyekat transaksi yang mengambil > 25M gas. (Ini sebahagian besarnya membetulkan isu kesesakan rantaian pada 28/10)
Menambah penapis mempool tempatan untuk menyekat geganti IBC yang berlebihan https://github.com/osmosis-labs/osmosis/pull/556
Naik taraf kepada Tendermint v0.34.14 oleh @faddat dalam https://github.com/osmosis-labs/osmosis/pull/529
Menambah rollback ke pepohon arahan oleh @jackzampolin dalam https://github.com/osmosis-labs/osmosis/pull/555
Juga terima kasih yang tidak terhingga kepada @blockpane yang memainkan peranan penting dalam mendiagnosis isu tempoh I/O, dan @jackzampolin @faddat @clemensgg @UnityChaos @imperator-co @wolfcontract untuk kerja menguji pelbagai versi baharu di sini!

#v4.1.0 - 14 Okt 2021
Kemaskini ini meningkatkan kelajuan tempoh epoch Osmosis dengan signifikan. Ia dilakukan dengan mengurangkan jumlah peristiwa yang dipancarkan, untuk mengurangkan data bertindan. Ia kini hanya mengeluarkan satu acara bagi setiap alamat yang menerima ganjaran LP.

Naik taraf ini serasi dengan v4.0.0, dan kini didapati serasi dengan banyak pengendali nod yang berbeza. Nod penuh & pengesah digalakkan untuk menaik taraf untuk mengurangkan beban mereka ketika epoch.

#v4.0.0 (Berilium) - 19 Sep 2021 - Ketinggian 1314500
Kemaskini ini adalah peningkatan kestabilan yang besar kepada Osmosis. Ia membawa bersamanya epoch yang lebih pantas dan tempoh perkomputeran yang lebih baik untuk pelbagai operasi dalam rantaian. Ia juga membetulkan jumlah gas yang tinggi yang diperlukan untuk mengikat dan menyahikat transaksi.

Ciri-ciri peningkatan ini ialah:
Membetulkan isu gas untuk mengikat dan menyahikat token (NOTA: Isu jumlah aktiviti yang sangat tinggi mungkin masih berterusan pada epoch. Dalam tempoh itu, ia mungkin mengambil beberapa saat untuk transaksi dimasukkan ke dalam blok)
Menghentikan keperluan pengguna untuk menarik balik token terkunci sebaik sahaja mereka selesai membuka kunci
Menambah parameter governan iaitu bayaran minimum untuk membuat kolam.
Melaksanakan prop 12
Lihat lebih banyak dalam [changelog](https://github.com/osmosis-labs/osmosis/blob/v4.0.0-rc1/CHANGELOG.md) 

#v4.0.0-rc1 - 18 Sep 2021
Lepaskan calon #1 untuk Osmosis v4

Perubahan ini membawa banyak peningkatan kestabilan pada rantaian. Epochnya lebih pantas, dan tempoh perkomputerannya lebih baik untuk pelbagai operasi dalam rantaian. Ia juga membetulkan jumlah gas yang tinggi yang diperlukan untuk mengikat dan menyahikat transaksi.

Ciri-ciri peningkatan ini ialah:

Membetulkan isu gas untuk mengikat dan menyahikat token (NOTA: isu pada zaman yang hanya terdapat jumlah aktiviti yang sangat tinggi mungkin masih berterusan, dengan ia mengambil beberapa saat untuk txs masuk ke dalam blok)
Mengeluarkan keperluan untuk pengguna menarik balik token terkunci sebaik sahaja mereka selesai membuka kunci
Menambah parameter tadbir urus dengan bayaran minimum untuk membuat kumpulan.
Jika tiada pepijat ditemui, mesin keadaan ini akan menjadi apa yang ada pada Osmosis v4.

Changelog yang lebih teliti [di sini](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis/tree/main/x/superfluid)

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#iavl-improvements)v3.1.0 - 7 Ogos 2021
Naik taraf ini adalah cabang keras, disebabkan pepijat dalam Proposal16 yang merosakkan governan rantaian Osmosis. Ia menghalang cadangan governan daripada beralih ke tempoh pengundian. Butiran pepijat ada di bahagian bawah. Ini adalah versi yang sepatutnya digunakan, bukan `v2.0.0` atau `v3.0.0`.

Peningkatan ini termasuk:

Kemas kini kepada Cosmos-SDK v0.42.9, yang membetulkan penyegerakan keadaan.
Pada ketinggian blok 712000
Membetulkan isu governan dengan menukar parameter min_deposit kepada perkara yang dimaksudkan
Membetulkan pepijat dalam min_commission_rate, yang membenarkan pengesah mencipta pengesah dengan kadar yang lebih rendah daripada minimum. Ia juga meningkatkan semua pengesah ke tahap minimum.

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#lockup-module-updates)Cadangan Proses Naik Taraf**

Setiap nod harus menaik taraf versi perisian mereka daripada `v1.0.x` ke `v3.1.0` sebelum ketinggian blok 712000. Jika anda menggunakan Cosmovisor, sila tukar binari di genesis/bin menjadi v3.1.0, dan mulakan semula nod.
Selepas menaik taraf, setiap pengesah harus meletakkan deposit pada cadangan isyarat, untuk menandakan kesediaan untuk naik taraf. (1uosmo sudah memadai)
Setiap nod harus mendaftar masuk antara 10 Ogos 1:00AM UTC dan 2:00PM UTC, dan lihat sama ada 2/3 daripada pengesah telah meletakkan deposit bukan sifar pada cadangan. Jika ya, tiada tindakan lanjut diperlukan (melainkan mereka belum menaik taraf lagi). Jika 2/3 daripada pengesah belum menunjukkan kesediaan pada masa ini, maka peningkatan itu dianggap tidak mencapai persetujuan dan semua nod harus menurunkan taraf binari mereka kembali kepada v1.0.xuntuk penyelarasan selanjutnya.

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v6-0-0-boron-11-dec-16-2021-height-2464000)Pepijat Tadbir Urus**

Dalam Proposal16, nilai 'min_deposit' cadangan ditetapkan kepada 500osmo dan bukan 500000000uosmo yang dimaksudkan. Pada rantaian, denominasi "osmo" tidak wujud, hanya ada "uosmo" (Sama seperti bagaimana pada Bitcoin hanya ada sats).

Disebabkan oleh perubahan parameter ini, deposit governan yang mencukupi untuk memulakan pengundian dalam rantaian mestilah dalam Osmo, yang merupakan denominasi yang tidak wujud pada rantaian. Oleh itu, tiada cadangan governan baharu boleh dimasukkan dalam tempoh pengundian dan diputuskan secara berantai.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#testing-methodology)v3.0.0 (Litium) - 6 Ogos 2021

Naik taraf adalah cabang keras, disebabkan pepijat dalam Proposal16 yang merosakkan governan rantaian Osmosis. Ia menghalang cadangan governan daripada beralih ke tempoh pengundian. Butiran pepijat ada di bahagian bawah. Ini adalah versi yang sepatutnya digunakan, bukan v2.0.0.

Peningkatan ini termasuk:

Kemas kini kepada Cosmos-SDK v0.42.9, yang membetulkan penyegerakan keadaan.
Pada ketinggian blok 712000
Membetulkan isu governan, dengan menukar parameter min_deposit kepada perkara yang dimaksudkan
Membetulkan pepijat dalam min_commission_rate, yang membenarkan pengesah mencipta pengesah dengan kadar yang lebih rendah daripada minimum. Ia juga meningkatkan semua pengesah ke tahap minimum.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#changelog-lines)Cadangan Proses Naik Taraf
Setiap nod harus menaik taraf versi perisian mereka daripada `v1.0.x` ke `v3.0.x` sebelum ketinggian blok 712000. Jika anda menggunakan Cosmovisor, sila tukar binari di genesis/bin menjadi v3.0.0 dan mulakan semula nod.
Selepas menaik taraf persediaan mereka, setiap pengesah harus meletakkan deposit pada cadangan isyarat, untuk menandakan kesediaan untuk naik taraf. (1uosmo sudah memadai)
Setiap nod hendaklah mendaftar masuk antara 10 Ogos 1AM UTC dan 1PM UTC, dan lihat sama ada 2/3 daripada pengesah telah meletakkan deposit bukan sifar pada cadangan. Jika ya, tiada tindakan lanjut diperlukan (melainkan mereka belum menaik taraf lagi, dalam hal ini mereka perlu). Jika 2/3 daripada pengesah belum menunjukkan kesediaan pada masa ini, maka peningkatan itu dianggap tidak mencapai persetujuan dan semua nod harus menurunkan taraf binari mereka kembali kepada v1.0.xuntuk penyelarasan selanjutnya.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v5-0-0-boron-dec-10-2021-height-2383300)Pepijat Governan
Dalam Proposal16, nilai 'min_deposit' cadangan ditetapkan kepada 500osmo dan bukan 500000000uosmo. Pada rantaian, denominasi "osmo" tidak wujud, hanya ada "uosmo" (Sama seperti bagaimana pada Bitcoin hanya ada sats).

Disebabkan oleh perubahan parameter ini, deposit governan yang mencukupi untuk memasuki pengundian dalam rantaian mestilah dalam Osmo, yang merupakan denominasi yang tidak wujud pada rantaian. Oleh itu, tiada cadangan tadbir urus baharu boleh memasuki tempoh pengundian dan diputuskan secara berantai.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v5-0-0-rc2-dec-10-20201)v2.0.0 (Helium) - 3 Ogos 2021
Naik taraf ini adalah cabang keras disebabkan pepijat dalam [Proposal16](https://www.mintscan.io/osmosis/proposals/16)  merosakkan governan rantaian Osmosis. Butiran pepijat ada di bahagian bawah.

KEMASKINI: Versi yang akan digunakan pada rantaian bukan versi ini, disebabkan pepijat dalam versi cosmos-sdk v0.42.7

Peningkatan ini termasuk

Membetulkan isu governan, dengan menukar parameter min_deposit kepada perkara yang dimaksudkan.
Membetulkan pepijat dalam min_commission_rate, yang membenarkan pengesah mencipta pengesah dengan kadar yang lebih rendah daripada minimum. Ia juga meningkatkan semua pengesah ke tahap minimum.
Kemas kini kepada Cosmos-SDK v0.42.7, yang membetulkan penyegerakan keadaan.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v5-0-0-rc1-dec-8-2021)Pepijat Tadbir Urus
Dalam cadangan 16, nilai 'min_deposit' pada cadangan ditetapkan kepada 500 osmo dan bukan 500000000uosmo. Pada rantaian, denominasi "osmo" tidak wujud, hanya ada "uosmo" (Sama seperti bagaimana pada Bitcoin hanya ada sats).

Disebabkan oleh perubahan parameter ini, deposit governan yang mencukupi untuk memasuki pengundian dalam rantaian mestilah dalam Osmo, yang merupakan denominasi yang tidak wujud pada rantaian. Oleh itu, tiada cadangan tadbir urus baharu boleh memasuki tempoh pengundian dan diputuskan secara berantai.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-2-0-relayer-dec-3-2021)v2.0.0-rc1 - 9 Jul 2021
Naik taraf kepada SDK versi v0.42.7 yang membetulkan penyegerakan keadaan

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-2-0-oct-29-2021)v2.0.0-rc1 - 28 Jun 2021
Keluaran ini mengandungi calon kemaskini untuk naik taraf v2.0.0 untuk Osmosis.

Kami menggunakan ini untuk menguji sama ada muat turun automatik binari kosmovisor berfungsi dengan baik

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#what-s-changed)v1.0.0 (Hidrogen) - 17 Jun 2021
Versi ini ialah versi binari untuk pelancaran Osmosis.

Ia serasi sepenuhnya dengan tag v1.0.0, ia hanya membetulkan pepijat yang `osmosisd version` tidak menunjukkan versi yang betul.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-1-0-oct-14-2021)v1.0.0-rc1 - 16 Jun 2021
Pelepasan calon 0 untuk mainnet Osmosis!

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-0-0-berylium-sep-19-2021-height-1314500)