Sejarah Perubahan
Ini ialah sejarah perubahan kepada repositori Osmosis.

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v7-0-2-carbon-feb-28-2022-height-3401000)v7.0.2 (Karbon) - 28 Feb 2022 - Tinggi 3401000**

Kemas kini Carbon ialah kemas kini yang penting kepada Osmosis. Ia memperkenalkan dua modul baharu, [Superfluid](https://github.com/osmosis-labs/osmosis/tree/main/x/superfluid), dan [Permissioned CosmWasm](https://github.com/CosmWasm/wasmd/). Ia juga memperkenalkan sejumlah besar penambahbaikan kepada modul kekunci.

Penerangan ringkas tentang setiap perubahan dan cara ia memberi kesan kepada pengguna:

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#permissioned-cosmwasm)Cosmwasm yang dibenarkan**<br>
Kontrak cosmwasm kini boleh digunakan di Osmosis sekiranya diluluskan oleh governan! Ini merupakan perubahan yang besar, membawa VM yang membolehkan lebih banyak aplikasi digunakan dengan lebih pantas di Osmosis. Lihat [skrip contoh](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) untuk panduan tentang cara membuat transaksi. Kelebihan utama VM juga membawa kepada beberapa kelemahan yang bersifat sementara. Keadaan Penyegerakan untuk nod penuh dan binaan pada seni bina cip ARM tidak akan berfungsi buat sementara waktu, sehingga tampung perisian huluan selanjutnya dimasukkan.

**[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#superfluid-staking)Super Fluid Staking**<br>
Dalam modul superfluid, anda boleh mempertaruhkan perkongsian LP untuk kolam tertentu yang diluluskan oleh governan. Ini merupakan perubahan yang besar kepada bukti-taruhan, membolehkan aset DeFi yang berguna dengan sokongan aset asli untuk membantu melindungi rangkaian. Semua pertanyaan staking sedia ada berfungsi seperti sebelum ini, tetapi pertanyaan ganjaran staking tidak akan memasukkan ganjaran untuk aset superfluid. Pengagihan ganjaran superfluid berfungsi seperti ganjaran LP, di mana ia berlaku pada masa epoch dan dihantar ke akaun secara langsung. Anda perlu menggunakan pertanyaan superfluid.

Lihat di [sini](https://github.com/osmosis-labs/osmosis/tree/main/x/superfluid) untuk contoh cara super fluid staking berfungsi.

**#Penambahbaikan IAVL<br>**
Kemaskini ini meningkatkan kelajuan IAVL yang ketara yang dibangunkan dalam v6.3.0 dan v6.4.0. Semak log perubahan untuk kemaskini tersebut untuk mendapatkan butiran lanjut. Pada paparan tahap tinggi, ia sangat (~8x) mempercepatkan prestasi bacaan keadaan dan lelaran. (Dan oleh itu pertanyaan dan pelaksanaan keadaan) Ia menambah kos yang agak kecil untuk menulis penyataan pada akhir setiap blok.

**#Kemas kini modul kekunci<br>**
Kemaskini ini membawa beberapa penambahbaikan UX untuk x/lockupmodul. Ia membenarkan bukaan kunci separa bagi aset terikat yang tidak disuper fluid stake, dan ia menggabungkan kekunci yang mempunyai tempoh yang sedikit panjang daripada salah satu 'tempoh boleh ganjaran'. (1 hari, 7 hari, 14 hari)

Penyepadu yang menjejak sesuatu mengikut ID kekunci akan melihat perubahan ID kekunci dan alamat kini hanya akan mengekalkan 1 kekunci bagi setiap pasangan (denom, tempoh).

Lihat lebih banyak dalam [log perubahan](https://github.com/osmosis-labs/osmosis/blob/v7.0.2/CHANGELOG.md)

**#v6.0.0 (Boron-11) - 16 Dis 2021 - Tinggi 2464000<br>**
Kemaskini ini membetulkan pepijat dalam app.go kemaskini v5.0.0, yang menghalang saluran IBC baharu daripada dibuat. Semua saluran IBC sedia ada dipercayai berfungsi dengan baik.

binari ini serasi dengan v5.0.0 sehingga ketinggian blok 2464000, dianggarkan pada 4PM UTC Isnin 20 Disember. Semua nod mesti menaik taraf kepada binari ini sebelum ketinggian itu. kemaskini ini bertujuan untuk diundi oleh governan rantaian, tetapi sebaliknya digunakan sebagai ganti v5.0.0 pada setiap masa.

**#Metodologi ujian<br>**
Kemskini ini telah diuji untuk serasi dengan v5.0.0 sehingga ketinggian naik taraf pada testnet. Ini dilakukan dengan mempunyai pengesah v6.0.0 dan nod penuh v5.0.0 mengintip satu sama lain. Sebelum meningkatkan ketinggian, kedua-duanya akan menolak transaksi terbuka saluran. Ketinggian naik taraf yang lalu, pengesah akan menerima saluran dibuka dan nod penuh v5.0.0 akan ranap dengan keadaan hash bercanggah (seperti yang dijangkakan). Nod v6.0.0 kemudiannya boleh menerima hantaran/terima IBC.

**#Garis Log Perubahan <br>**
[Tampalan](https://github.com/osmosis-labs/osmosis/commit/907001b08686ed980e0afa3d97a9c5e2f095b79f#diff-a172cedcae47474b615c54d510a5d84a8dea3032e958587430b413538be3f333) - Kembali ke hantaran dalam penjaga staking yang betul ke dalam pembina penjaga IBC.<br>
[Perubahan pagar ketinggian](https://github.com/osmosis-labs/ibc-go/pull/1) - Ketinggian gerbang perubahan dalam IBC, untuk menjadikan binari v6.0.0 serasi sehingga ketinggian naik taraf.

**#v5.0.0 (Boron) - 10 Dis 2021 - Tinggi 2383300<br>**
Kemaskini ini umumnyaa adalah peningkatan penyelenggaraan kepada Osmosis. Ia mengemas kini banyak perpustakaan, membawa masuk modul [Bech32IBC](https://github.com/osmosis-labs/bech32-ibc), [Authz](https://github.com/cosmos/cosmos-sdk/tree/v0.44.3/x/authz/spec)  , [Txfees], menyediakan rantaian untuk [Cadangan 32](https://www.mintscan.io/osmosis/proposals/32) , dan mempunyai banyak pembetulan pepijat.

Jika anda membina keluaran ini daripada sumber, anda mesti menggunakan go 1.17.

Kemaskini ini menambah ciri seperti:

Tingkatkan Cosmos-SDK kepada [SDK v0.44](https://github.com/cosmos/cosmos-sdk/releases/tag/v0.44.3) daripada SDK v0.42 Untuk senarai penuh kemas kini dalam Cosmos-SDK v0.44.3 sila lihat [log perubahannya.](https://github.com/cosmos/cosmos-sdk/blob/release/v0.44.x/CHANGELOG.md#v0443---2021-10-21)  

Modul baharu:
Authz  (membuka tetingkap baharu)- membenarkan pemberian keistimewaan sewenang-wenangnya daripada satu akaun (pemberi) kepada akaun lain (penerima). Keizinan mesti diberikan untuk kaedah perkhidmatan Msg tertentu satu demi satu menggunakan pelaksanaan antara muka Kebenaran.
Bech32IBC  (membuka tetingkap baharu)- Membenarkan penghalaan automatik menghantar mesej ke alamat pada rantaian lain, setelah dikonfigurasikan oleh tadbir urus. Membolehkan anda melakukan penghantaran bank pada Osmosis ke alamat kosmos1... dan ia secara automatik mendapat IBC di sana.
TxFees  (membuka tetingkap baharu)- Membolehkan pengesah menerima txfees dengan mudah dalam berbilang aset
Melaksanakan Cadangan 32  (membuka tetingkap baharu)- Clawback uosmo dan uion yang tidak dituntut pada tarikh tamat airdrop. (15hb Disember, 5 petang UTC)
Tingkatkan IBC daripada modul kendiri dalam SDK kepada IBC v2  (membuka tetingkap baharu). Ini meningkatkan kegunaan jambatan Ethereum dan jambatan Cosmwasm.
Menyekat alamat ETH larangan OFAC
Banyak pembetulan pepijat, pembaikan gas dan percepatan.
Lihat lebih banyak dalam changelog (membuka tetingkap baharu)

#v5.0.0-rc2 - 10 Dis 20201
Lepaskan calon #2 v5.0.0, untuk digunakan pada testnet awam.

Gambaran keseluruhan tahap tinggi bagi peningkatan yang disertakan dalam ini:

Naik taraf kepada SDK v0.44, sertakan modul authz. Juga naik taraf kepada IBC v2
Tambahkan Bech32IBC, jadi sebaik sahaja tadbir urus meluluskan saluran IBC tertentu, anda hanya boleh menghantar ke alamat rantaian lain seperti cosmos1..., dan rantaian akan mengendalikan IBC untuk anda
Benarkan token yuran tx disenarai putih berdasarkan kadar penukaran kepada OSMO. Ini bermakna yuran min tunggal boleh ditetapkan dalam osmo, dan nod penuh akan menerima bayaran dalam atom, dsb. pada harga spot yang setara yang diperoleh daripada AMM. (Yuran tx tidak ditukar secara automatik)
Kurangkan kadar pertumbuhan masa zaman disebabkan oleh tindakan pengguna biasa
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
Meningkatkan cache IAVL untuk prestasi penyampai yang lebih baik

#v4.2.0 - 29 Okt 2021
Keluaran v4.2.0 termasuk pengurangan ketara dalam masa I/O yang digunakan pada zaman Osmosis, dan penambahbaikan mempool. Keluaran sebelumnya, v4.1.0, meningkatkan masa CPU yang diambil oleh zaman dengan ketara, tetapi tidak mengubah masa I/O yang berkat pemprofilan yang sangat terperinci daripada @blockpane , telah ditentukan untuk menjadi hambatan.

Ini bukan pembetulan kekal untuk masa I/O, sebaliknya peningkatan faktor yang berterusan.

Sebagai headsup, terdapat dua nod penuh yang mencuba versi perisian baharu dan mengalami isu cincang apl. Ini tidak dilihat pada mana-mana nod lain yang menggunakan versi perisian ini. Adalah disyaki bahawa terdapat beberapa rasuah db malang yang tidak berkaitan dengan kemas kini (atau mungkin versi Tendermint baharu), tetapi sila berhati-hati / pelancaran beransur-ansur.

#Apa yang Berubah
Masa I/O zaman rendah dengan jangkaan 2-3x https://github.com/osmosis-labs/osmosis/pull/561
Tambahkan penapis mempool tempatan untuk menyekat tx yang mengambil > 25M gas. (Ini sebahagian besarnya membetulkan isu kesesakan rantaian pada 28/10)
Tambahkan penapis mempool tempatan untuk menyekat geganti IBC yang berlebihan https://github.com/osmosis-labs/osmosis/pull/556
Naik taraf kepada Tendermint v0.34.14 oleh @faddat dalam https://github.com/osmosis-labs/osmosis/pull/529
Tambahkan rollback ke pepohon arahan oleh @jackzampolin dalam https://github.com/osmosis-labs/osmosis/pull/555
Juga terima kasih yang tidak terhingga kepada @blockpane yang memainkan peranan penting dalam mendiagnosis isu masa I/O, dan @jackzampolin @faddat @clemensgg @UnityChaos @imperator-co @wolfcontract untuk kerja menguji pelbagai versi baharu di sini!

#v4.1.0 - 14 Okt 2021
Keluaran ini memberikan kelajuan yang besar kepada masa zaman Osmosis. Ia dilakukan dengan mengurangkan jumlah peristiwa yang dipancarkan, untuk mempunyai kurang data berlebihan. Ia kini hanya mengeluarkan satu acara bagi setiap alamat yang menerima ganjaran LP.

Naik taraf ini serasi keadaan dengan v4.0.0, dan telah diuji serasi dengan banyak pengendali nod yang berbeza sekarang. Nod penuh & pengesah digalakkan untuk menaik taraf, untuk mengurangkan beban mereka dengan ketara setiap zaman.

#v4.0.0 (Berilium) - 19 Sep 2021 - Ketinggian 1314500
Peningkatan ini adalah peningkatan kestabilan yang besar kepada Osmosis. Ia membawa bersamanya zaman yang lebih pantas, dan masa pengiraan yang lebih baik untuk pelbagai operasi dalam rantaian, dan membetulkan jumlah gas yang tinggi yang diperlukan untuk mengikat dan menyahikat tx.

Ciri-ciri peningkatan ini ialah:

Membetulkan isu gas untuk mengikat dan menyahikat token (NOTA: isu pada zaman yang hanya terdapat jumlah aktiviti yang sangat tinggi mungkin masih berterusan, dengan ia mengambil beberapa saat untuk txs masuk ke dalam blok)
Mengeluarkan keperluan untuk pengguna menarik balik token terkunci sebaik sahaja mereka selesai membuka kunci
Menambah parameter tadbir urus dengan bayaran minimum untuk membuat kumpulan.
Melaksanakan prop 12
Lihat lebih banyak dalam changelog (membuka tetingkap baharu)

#v4.0.0-rc1 - 18 Sep 2021
Lepaskan calon #1 untuk osmosis v4

Perubahan ini terutamanya membawa banyak peningkatan kestabilan pada rantaian. Ia membawa bersamanya zaman yang lebih pantas, dan masa pengiraan yang lebih baik untuk pelbagai operasi dalam rantaian, dan membetulkan jumlah gas yang tinggi yang diperlukan untuk mengikat dan menyahikat tx.

Ciri-ciri peningkatan ini ialah:

Membetulkan isu gas untuk mengikat dan menyahikat token (NOTA: isu pada zaman yang hanya terdapat jumlah aktiviti yang sangat tinggi mungkin masih berterusan, dengan ia mengambil beberapa saat untuk txs masuk ke dalam blok)
Mengeluarkan keperluan untuk pengguna menarik balik token terkunci sebaik sahaja mereka selesai membuka kunci
Menambah parameter tadbir urus dengan bayaran minimum untuk membuat kumpulan.
Jika tiada pepijat ditemui, mesin keadaan ini akan menjadi apa yang ada pada Osmosis v4.

Changelog yang lebih teliti [di sini (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis/tree/main/x/superfluid)

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#iavl-improvements)v3.1.0 - 7 Ogos 2021
Naik taraf ini dimaksudkan sebagai tampalan yang mesti bercabang keras, disebabkan pepijat dalam cadangan 16 yang melanggar tadbir urus rantaian Osmosis. Ia menghalang cadangan tadbir urus daripada beralih ke tempoh pengundian. Butiran pepijat ada di bahagian bawah. Ini adalah versi yang sepatutnya digunakan, bukan v2.0.0atau v3.0.0.

Peningkatan ini termasuk:

Kemas kini kepada Cosmos-SDK v0.42.9, yang membetulkan penyegerakan keadaan.
Pada ketinggian blok 712000
Membetulkan isu tadbir urus segera, dengan menukar parameter min_deposit kepada perkara yang dimaksudkan
Membetulkan pepijat dalam min_commission_rate, yang membenarkan pengesah mencipta pengesah dengan kadar yang lebih rendah daripada minimum. Ia juga meningkatkan semua pengesah ke tahap minimum.
[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#lockup-module-updates)Cadangan Proses Naik Taraf
Setiap nod harus menaik taraf versi perisian mereka daripada v1.0.xsebelum v3.1.0ketinggian blok naik taraf 712000. Jika anda menggunakan kosmovisor, cuma tukar binari di genesis/bin menjadi v3.1.0, dan mulakan semula nod.
Selepas menaik taraf persediaan mereka, setiap pengesah harus meletakkan deposit pada cadangan isyarat, untuk menandakan kesediaan untuk naik taraf. (1uosmo sudah memadai)
Setiap nod harus mendaftar masuk antara 10 Ogos 1:00AM UTC dan 2:00PM UTC, dan lihat sama ada 2/3 daripada pengesah telah meletakkan deposit bukan sifar pada cadangan. Jika ya, tiada tindakan lanjut diperlukan (melainkan mereka belum menaik taraf lagi, dalam hal ini mereka perlu). Jika 2/3 daripada pengesah belum menunjukkan kesediaan pada masa ini, maka peningkatan itu dianggap tidak mencapai persetujuan dan semua nod harus menurunkan taraf binari mereka kembali kepada v1.0.xuntuk penyelarasan selanjutnya.
[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v6-0-0-boron-11-dec-16-2021-height-2464000)Pepijat Tadbir Urus
Dalam cadangan 16, nilai 'min_deposit' pada cadangan ditetapkan kepada 500osmo dan bukan 500000000uosmo yang dimaksudkan. Pada rantaian, denominasi "osmo" tidak wujud, hanya ada "uosmo" (Sama seperti bagaimana pada Bitcoin hanya ada sats).

Disebabkan oleh perubahan parameter ini, deposit tadbir urus yang mencukupi untuk memasuki pengundian dalam rantaian mestilah dalam Osmo, yang merupakan denominasi yang tidak wujud pada rantaian. Oleh itu, tiada cadangan tadbir urus baharu boleh memasuki tempoh pengundian dan diputuskan secara berantai.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#testing-methodology)v3.0.0 (Litium) - 6 Ogos 2021
Naik taraf ini dimaksudkan sebagai tampalan yang mesti bercabang keras, disebabkan pepijat dalam cadangan 16 yang melanggar tadbir urus rantaian Osmosis. Ia menghalang cadangan tadbir urus daripada beralih ke tempoh pengundian. Butiran pepijat ada di bahagian bawah. Ini adalah versi yang sepatutnya digunakan, bukan v2.0.0.

Peningkatan ini termasuk:

Kemas kini kepada Cosmos-SDK v0.42.9, yang membetulkan penyegerakan keadaan.
Pada ketinggian blok 712000
Membetulkan isu tadbir urus segera, dengan menukar parameter min_deposit kepada perkara yang dimaksudkan
Membetulkan pepijat dalam min_commission_rate, yang membenarkan pengesah mencipta pengesah dengan kadar yang lebih rendah daripada minimum. Ia juga meningkatkan semua pengesah ke tahap minimum.
[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#changelog-lines)Cadangan Proses Naik Taraf
Setiap nod harus menaik taraf versi perisian mereka daripada v1.0.xsebelum v3.0.xketinggian blok naik taraf 712000. Jika anda menggunakan kosmovisor, cuma tukar binari di genesis/bin menjadi v3.0.0 dan mulakan semula nod.
Selepas menaik taraf persediaan mereka, setiap pengesah harus meletakkan deposit pada cadangan isyarat, untuk menandakan kesediaan untuk naik taraf. (1uosmo sudah memadai)
Setiap nod hendaklah mendaftar masuk antara 10 Ogos 1AM UTC dan 1PM UTC, dan lihat sama ada 2/3 daripada pengesah telah meletakkan deposit bukan sifar pada cadangan. Jika ya, tiada tindakan lanjut diperlukan (melainkan mereka belum menaik taraf lagi, dalam hal ini mereka perlu). Jika 2/3 daripada pengesah belum menunjukkan kesediaan pada masa ini, maka peningkatan itu dianggap tidak mencapai persetujuan dan semua nod harus menurunkan taraf binari mereka kembali kepada v1.0.xuntuk penyelarasan selanjutnya.
[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v5-0-0-boron-dec-10-2021-height-2383300)Pepijat Tadbir Urus
Dalam cadangan 16, nilai 'min_deposit' pada cadangan ditetapkan kepada 500osmo dan bukan 500000000uosmo yang dimaksudkan. Pada rantaian, denominasi "osmo" tidak wujud, hanya ada "uosmo" (Sama seperti bagaimana pada Bitcoin hanya ada sats).

Disebabkan oleh perubahan parameter ini, deposit tadbir urus yang mencukupi untuk memasuki pengundian dalam rantaian mestilah dalam Osmo, yang merupakan denominasi yang tidak wujud pada rantaian. Oleh itu, tiada cadangan tadbir urus baharu boleh memasuki tempoh pengundian dan diputuskan secara berantai.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v5-0-0-rc2-dec-10-20201)v2.0.0 (Helium) - 3 Ogos 2021
Naik taraf ini dimaksudkan sebagai tampalan yang mesti bercabang keras, disebabkan pepijat dalam cadangan 16  (membuka tetingkap baharu)memecahkan tadbir urus rantaian Osmosis. Butiran pepijat ada di bahagian bawah.

KEMASKINI: Versi yang akan digunakan pada rantaian bukan versi ini, disebabkan pepijat dalam versi cosmos-sdk v0.42.7

Peningkatan ini termasuk

Membetulkan isu tadbir urus segera, dengan menukar parameter min_deposit kepada perkara yang dimaksudkan
Membetulkan pepijat dalam min_commission_rate, yang membenarkan pengesah mencipta pengesah dengan kadar yang lebih rendah daripada minimum. Ia juga meningkatkan semua pengesah ke tahap minimum.
Kemas kini kepada Cosmos-SDK v0.42.7, yang membetulkan penyegerakan keadaan.
[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v5-0-0-rc1-dec-8-2021)Pepijat Tadbir Urus
Dalam cadangan 16, nilai 'min_deposit' pada cadangan ditetapkan kepada 500 osmo dan bukan 500000000uosmo yang dimaksudkan. Pada rantaian, denominasi "osmo" tidak wujud, hanya ada "uosmo" (Sama seperti bagaimana pada Bitcoin hanya ada sats).

Disebabkan oleh perubahan parameter ini, deposit tadbir urus yang mencukupi untuk memasuki pengundian dalam rantaian mestilah dalam Osmo, yang merupakan denominasi yang tidak wujud pada rantaian. Oleh itu, tiada cadangan tadbir urus baharu boleh memasuki tempoh pengundian dan diputuskan secara berantai.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-2-0-relayer-dec-3-2021)v2.0.0-rc1 - 9 Jul 2021
Naik taraf kepada SDK versi v0.42.7 yang membetulkan penyegerakan keadaan

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-2-0-oct-29-2021)v2.0.0-rc1 - 28 Jun 2021
Keluaran ini mengandungi calon keluaran untuk naik taraf v2.0.0 untuk Osmosis.

Kami menggunakan ini untuk menguji sama ada muat turun automatik binari kosmovisor berfungsi dengan baik

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#what-s-changed)v1.0.0 (Hidrogen) - 17 Jun 2021
Versi ini ialah versi binari untuk pelancaran Osmosis.

Ia serasi sepenuhnya dengan teg v1.0.0, ia hanya membetulkan pepijat yang osmosisd versiontidak menunjukkan versi yang betul.

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-1-0-oct-14-2021)v1.0.0-rc1 - 16 Jun 2021
Lepaskan calon 0 untuk mainnet Osmosis!

[#](https://docs-osmosis-zone.translate.goog/history-and-changes.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#v4-0-0-berylium-sep-19-2021-height-1314500)