**Insentif Perlombongan Kecairan**<br>
Terdapat banyak cara kolam di Osmosis dapat memberi ganjaran kepada pelombong kecairan. Salah satu cara adalah melalui Perlombongan Kecairan Osmosis (dalaman); Osmosis memperuntukkan 45% daripada inflasinya untuk memberi insentif kepada pengguna untuk mengikat kecairan mereka pada Osmosis. Selain itu, Osmosis membenarkan penciptaan tolok perlombongan kecairan (luaran) tanpa kebenaran, membolehkan projek menambah ganjaran mereka sendiri untuk terus memberi insentif kepada pengguna untuk menyediakan kecairan ke dalam kumpulan. Untuk mengetahui lebih lanjut mengenai modul Liquidity Mining, lihat: [Osmosis Docs: Develop > Modules > Insentif (membuka tetingkap baharu)](https://docs-osmosis-zone.translate.goog/developing/modules/spec-incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp)

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#external-incentives)Insentif Luaran
Insentif Luaran ialah cara yang berkesan untuk memberi insentif kepada pengguna untuk menyediakan kecairan, serta cara terbaik untuk memastikan kumpulan dipertimbangkan untuk masuk ke dalam set kumpulan yang menerima insentif Perlombongan Kecairan Osmosis (dalaman). Mencipta tolok insentif adalah tanpa kebenaran, jadi sesiapa sahaja boleh mendepositkan token ke dalam tolok untuk diedarkan sebagai insentif ikatan. Ciri ini membolehkan pihak luar menambah program insentif kecairan Osmosis sendiri. Untuk mengetahui lebih lanjut, lihat: Insentif Luaran  (membuka tetingkap baharu).

Anda boleh menambah insentif kepada mana-mana gabungan tolok 1 hari, 7 hari dan 14 hari. Insentif yang diperuntukkan kepada tolok 1 hari akan dibahagikan antara ketiga-tiga tolok. Insentif yang diperuntukkan kepada tolok 7 hari akan dibahagikan kepada tolok 7 hari dan 14 hari sahaja, tetapi tidak kepada tolok 1 hari. Insentif yang diperuntukkan kepada tolok 14 hari hanya akan diagihkan kepada tolok 14 hari.

Pada masa ini, satu-satunya cara untuk mencipta tolok insentif luaran adalah dengan menjalankan perintah tolok cipta  (membuka tetingkap baharu)menggunakan CLI.

Setelah insentif luaran telah ditambah, perhatikan nombor Id tolok dan ikuti prosedur untuk Menambah Tolok Insentif Luaran ke halaman Kolam Zon Osmosis  (membuka tetingkap baharu)untuk meminta untuk menunjukkan tolok pada halaman Kolam Zon Osmosis  (membuka tetingkap baharu).

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#external-incentive-matching-program)Program Padanan Insentif Luaran
Untuk memberi insentif kepada projek menambah insentif luaran, tadbir urus Osmosis mengundi untuk menambah program Padanan Insentif Luaran. Jika tadbir urus dalam rantaian meluluskan untuk memadankan insentif luaran untuk kumpulan, proses pelarasan insentif mengukur jumlah nilai dolar bagi insentif luaran yang telah ditambahkan pada kumpulan, memadankan nilai dalam token OSMO dan mengeluarkan OSMO itu sebagai ganjaran perlombongan kecairan tambahan. kepada semua tolok ikatan kolam.

Lihat Cadangan Osmosis #47: Tambahkan Padanan Insentif pada Model Prop 13  (membuka tetingkap baharu)pada Mintscan.
Ini berpotensi untuk menggandakan insentif luaran projek dengan berkesan, walaupun terdapat beberapa sekatan untuk ini:

Terdapat bias OSMO yang boleh menurunkan skala nilai padanan OSMO. Jika kolam itu ialah kolam OSMO, (cth, FOO/OSMO,) maka nilai padanan ialah 100%. Tetapi, jika kumpulan itu ialah kumpulan bukan OSMO, (cth, FOO/ATOM,) maka nilai padanan dikecilkan kepada 50% daripada nilai insentif luaran (tertakluk kepada perubahan jika bias OSMO berubah).
Lihat: [Cadangan Osmosis #128: Tambahkan faktor berat sebelah pada pemadanan insentif luaran (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/128)
Terdapat juga had pada nilai padanan, iaitu tidak lebih daripada dua kali ganda nilai insentif OSMO standard yang kumpulan akan terima daripada Perlombongan Kecairan Osmosis dalaman.
Lihat: [Cadangan Osmosis #133: Berdasarkan Yuran Pemadanan Insentif dan Had 1:1 (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/133)
Pada masa ini, tersirat bahawa jika kumpulan akan menerima padanan Insentif Luaran, maka ia juga akan diberikan untuk menerima insentif Perlombongan Kecairan Osmosis dalaman.

Lihat Cadangan Osmosis #178: Padankan Insentif Luaran untuk SWTH/OSMO  (membuka tetingkap baharu)untuk contoh cadangan yang berjaya untuk memadankan insentif luaran dengan kumpulan baharu. Seperti biasa, jangan lupa untuk mendahului cadangan on-chain dengan siaran forum untuk memberi peluang kepada komuniti memberikan maklum balas. Lihat siaran Komanwel: Cadangan isyarat untuk memadankan ganjaran OSMO dengan kumpulan SWTH/OSMO yang akan datang  (membuka tetingkap baharu).

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#osmosis-liquidity-mining)Perlombongan Kecairan Osmosis
Tolok Kecairan Berikat ialah mekanisme untuk mengagihkan insentif kecairan kepada token LP yang telah terikat untuk tempoh minimum. 45% daripada terbitan harian OSMO digunakan untuk insentif mudah tunai ini. Apabila kumpulan baharu dimasukkan untuk menerima insentif Perlombongan Kecairan Osmosis (dalaman), ia akan diberikan mata peruntukan dan menerima sebahagian daripada 45% daripada terbitan OSMO harian. Lihat Tolok Kecairan Berikat  (membuka tetingkap baharu).

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#distribution-calcultions)Pengiraan Agihan
[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#category-model)Model Kategori
Model ini mengumpulkan kumpulan ke dalam beberapa kategori dengan bahagian insentif tetap, supaya kami boleh mengutamakan kelas mudah tunai tertentu secara langsung.

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#target-share)Bahagian Sasaran
Bahagian insentif yang diperuntukkan kepada setiap kategori kemudiannya dibahagikan mengikut perkadaran yuran swap yang dikutip oleh setiap kumpulan dalam kategori tersebut. Nilai ini dihadkan oleh swap fee cap(3 pada masa ini), supaya kumpulan tidak akan mendapat manfaat dengan mempunyai lebih daripada 3x purata APR yuran kategori tersebut.

Kami kemudiannya mengira semula saham menggunakan yuran (terhad) + insentif luar yang dikutip oleh kumpulan. Untuk mengehadkan peningkatan insentif yang disebabkan oleh padanan berbanding dengan insentif asas, kami mengambil bahagian minimum ini adjusted reveneuedan (1 + matched_multiple_cap) * capped_fee_share. Kami menetapkan matched_multiple_cappada 1, supaya padanan tidak boleh lebih daripada insentif asas kolam.

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#minimum-share)Perkongsian Minimum
Pools juga boleh mempunyai bahagian minimum yang ditetapkan oleh tadbir urus, untuk memberi insentif kecairan mendahului volum dagangan yang diperhatikan. Kami menetapkan minimum 25% insentif pada kumpulan 1 dan 560 sebagai demonstrasi dan untuk menjamin sejumlah besar insentif untuk kecairan osmo/atom dan osmo/ust. Parameter ini akan ditetapkan dan diubah oleh tadbir urus dan harus digunakan untuk mengutamakan pertumbuhan mudah tunai strategik.

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#major)Major
Kelayakan untuk Majorstatus ditentukan oleh tadbir urus berdasarkan gabungan faktor, iaitu:

Adakah topi pasaran token besar berbanding denganOsmo
Adakah majoriti volum perdagangan berlaku di luar Osmosis
Adakah kita mempunyai kepentingan strategik untuk menarik lebih banyak kecairan token ini
Pada masa ini ini bermakna terdapat 3 token Utama: Atom, LunadanCro

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#categories)Kategori
Osmo/Major - 40%
Osmo/Stabil - 30%
Osmo/Minor - 20%
Stabil/Major - 5%
Stabil/Stabil - 0.01%
Lain-lain - 4.99% - Kecairan untuk token Minor berpasangan dengan bukan Osmo
[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#scale-limited-adjustments)Pelarasan Terhad Skala
Untuk mengelakkan turun naik yang berlebihan dalam APR insentif, sasaran insentif ini diselaraskan ke arah beberapa minggu, dengan setiap pelarasan dihadkan kepada tidak lebih daripada +25% atau -25%. Ini agak terganggu akibat daripada penormalan, jadi apabila terdapat perubahan besar dalam kumpulan lain, sesetengah kumpulan mungkin melihat perubahan dalam julat +/- 30%.

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#maturity)Kematangan
Pengehadan skala pelarasan ini, juga dinafikan sebahagiannya dalam tempoh 4 minggu onboarding, di mana kumpulan dijangka berkembang agak cepat, dan oleh itu insentif perlu dapat menyesuaikan dengan cepat juga untuk bersaing. Dalam tempoh ini, tetapan untuk kumpulan dipilih sebagai purata wajaran antara tahap sasaran dan pelarasan dihadkan oleh skala 25%, dengan wajaran antara ini beralih secara linear daripada sasaran sepenuhnya, kepada pelarasan terhad skala sepenuhnya sepanjang tempoh penerimaan. . (iaitu 100% sasaran, 75% sasaran/25% pelarasan, 50/50, 25/75, 100% pelarasan)

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#bond-duration)Tempoh Bon
Pengiraan di atas menentukan bahagian insentif yang diberikan kepada setiap kumpulan, tetapi bahagian ini kemudiannya dibahagikan lagi kepada 3 tolok untuk setiap kumpulan. Di bawah parameter semasa, tolok 1hari menerima 50%, 7hari 30% dan 14hari 20%. Ini bermakna bahawa 100% daripada insentif tersedia untuk 14 hari bonders, 80% tersedia untuk 7 hari bonders, dan hanya 50% tersedia untuk 1 hari bonders. Perbezaan sebenar dalam APR antara panjang ikatan tidak semudah ini, kerana ia sangat bergantung pada peratusan kecairan dalam kumpulan yang terikat pada setiap tempoh, dan oleh itu berapa banyak persaingan yang terdapat dalam setiap tolok.

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#pool-onboarding)Penyertaan Kolam
Walaupun kumpulan mesti diundi untuk menyertai untuk menerima Insentif Perlombongan Kecairan Osmosis, terdapat cara untuk meningkatkan peluang kumpulan diterima.

Cadangkan kolam OSMO. Kumpulan OSMO mempunyai peluang paling tinggi untuk berada di atas kapal. Komuniti kerap menyuarakan kebimbangan terhadap pemberian insentif kepada kumpulan bukan OSMO, jadi hanya menggunakan kumpulan OSMO mempunyai peluang yang lebih baik untuk diterima. Ia masih agak biasa untuk menggunakan kumpulan ATOM atau UST, kerana aset tersebut atau aset asas biasa pada Osmosis, tetapi kumpulan dengan aset asas yang tidak biasa (cth, JUNO) mungkin mempunyai peluang yang rendah untuk dimasukkan.
Tambah insentif Luaran. Kolam yang sudah mempunyai sejumlah besar insentif luaran bermakna insentif akan bertindan, dan juga menunjukkan bahawa projek itu serius tentang kumpulan itu.
Cadangkan kolam yang direka bentuk dengan baik. Kumpulan dengan yuran swap yang tinggi, yuran keluar yang tinggi atau dengan pemberat yang sangat tidak simetri boleh menghalang perdagangan atau menyediakan kecairan. Adalah lebih baik untuk berpegang pada reka bentuk kolam standard (iaitu, pemberat 50/50, 0% yuran keluar dan <= 0.3% yuran pertukaran)
Buat siaran komanwel tentang cadangan sebelum membuat cadangan dalam rantaian untuk memberi peluang kepada komuniti untuk memberikan maklum balas dan mendapatkan kejelasan.
Sebagai contoh, kita dapat melihat cara MARBLE telah dimasukkan ke dalam set kumpulan untuk menerima ganjaran Perlombongan Kecairan Osmosis dalaman:

Lihat: [Catatan Komanwel: Cadangan Isyarat: Tambah Kolam Insentif MARBLE (#649 OSMO) (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://commonwealth.im/osmosis/discussion/3982-signaling-proposal-add-marble-incentivized-pool-649-osmo)
Lihat: [Cadangan Osmosis #180: Cadangan isyarat untuk kumpulan insentif MARBLE/OSMO(#649). (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/180)
[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#superfluid-staking)Pemasukan Cecair Super
Osmosis Superfluid Staking boleh memberi insentif kepada pengguna untuk menyediakan kecairan kepada kumpulan, kerana mereka akan dapat mempertaruhkan token LP mereka untuk ganjaran tambahan. Ganjaran daripada staking superfluid datang daripada OSMO dalam pool yang dipertaruhkan, jadi hanya pool OSMO boleh layak untuk staking superfluid.

Pada masa ini, tiada kriteria ketat yang mana kumpulan mungkin mendayakan staking Superfluid. Ciri ini didayakan untuk kumpulan tertentu melalui tadbir urus rantaian. Sebab Osmosis tidak hanya membenarkan semua kumpulan OSMO untuk mendayakan staking Superfluid adalah kerana sebarang kehilangan nilai yang melampau secara tiba-tiba dalam aset yang dipasangkan dengan OSMO akan menyebabkan bahagian OSMO kolam mengecut dengan ketara, dan ini menimbulkan risiko kepada keselamatan rantai itu. OSMO yang dipertaruhkan superbendalir dimaksudkan untuk dipertaruhkan dengan selamat dan tidak boleh disentuh selama sekurang-kurangnya 14 hari (tempoh pada tempoh tidak terikat), seperti semua OSMO yang dipertaruhkan, tetapi jika jumlah OSMO dalam kumpulan tiba-tiba mengecut, maka ia pada dasarnya mempunyai kesan mengeluarkan OSMO yang dipertaruhkan sebelum 14 hari. Inilah sebabnya mengapa tadbir urus mesti menilai sama ada kumpulan kelihatan stabil sebelum mendayakan staking cecair super untuknya.

Setakat ini belum ada cara yang terbukti untuk mempercepatkan pembolehan staking cecair super untuk kolam, walaupun seseorang sentiasa boleh cuba mengumpul sokongan daripada komuniti dan kemudian mencadangkan pada rantaian untuk mendayakan ciri untuk kolam.

[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#interfluid-staking)Staking Interfluid
Sama seperti cara staking superfluid mempertaruhkan sebahagian daripada OSMO dalam kumpulan, staking Interfluid mempertaruhkan sebahagian daripada aset pasangan (cth, FOO) pada rantai asing yang sepadan (cth, pada Foochain), tetapi ciri ini belum dihidupkan pada Osmosis .