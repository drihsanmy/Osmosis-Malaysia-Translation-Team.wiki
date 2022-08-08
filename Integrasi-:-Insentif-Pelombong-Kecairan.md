**Insentif Perlombongan Kecairan**<br>
Terdapat banyak cara kolam di Osmosis dapat memberi ganjaran kepada pelombong kecairan. Salah satu cara adalah melalui Perlombongan Kecairan Osmosis (dalaman); Osmosis memperuntukkan 45% daripada inflasinya untuk memberi insentif kepada pengguna untuk mengikat kecairan mereka pada Osmosis. Selain itu, Osmosis membenarkan penciptaan tolok perlombongan kecairan (luaran) tanpa kebenaran, membolehkan projek menambah ganjaran mereka sendiri untuk terus memberi insentif kepada pengguna untuk menyediakan kecairan ke dalam kumpulan. Untuk mengetahui lebih lanjut mengenai modul Liquidity Mining, lihat: [Osmosis Docs: Develop > Modules > Insentif](https://docs-osmosis-zone.translate.goog/developing/modules/spec-incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp)

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#external-incentives)Insentif Luaran**<br>
Insentif Luaran ialah cara yang berkesan untuk memberi insentif kepada pengguna untuk menyediakan kecairan, serta cara terbaik untuk memastikan kolam dipertimbangkan untuk dimasukkan ke dalam set kumpulan yang menerima insentif Perlombongan Kecairan Osmosis (dalaman). Mencipta tolok insentif adalah tanpa kebenaran, jadi sesiapa sahaja boleh mendepositkan token ke dalam tolok untuk diedarkan sebagai insentif ikatan. Ciri ini membolehkan pihak luar menambah program insentif kecairan Osmosis mereka sendiri. Untuk mengetahui lebih lanjut, lihat: [Insentif Luaran](https://docs.osmosis.zone/overview/osmosis-app/learn-more.html#external-incentives) .

Anda boleh menambah insentif kepada mana-mana gabungan sama ada tolok 1 hari, 7 hari atau 14 hari. Insentif yang diperuntukkan kepada tolok 1 hari akan dibahagikan antara ketiga-tiga tolok. Insentif yang diperuntukkan kepada tolok 7 hari akan dibahagikan kepada tolok 7 hari dan 14 hari sahaja, tetapi tidak kepada tolok 1 hari. Insentif yang diperuntukkan kepada tolok 14 hari hanya akan diagihkan kepada tolok 14 hari.

Pada masa ini, satu-satunya cara untuk mencipta tolok insentif luaran adalah dengan menjalankan perintah [tolok cipta](https://docs.osmosis.zone/developing/modules/spec-incentives.html#create-gauge) menggunakan CLI.

Setelah insentif luaran telah ditambah, perhatikan nombor ID tolok dan ikuti prosedur untuk [menambah tolok](https://docs.osmosis.zone/integrate/frontend.html#how-to-add-external-incentive-gauges-onto-the-osmosis-pools-page) Insentif Luaran ke halaman Kolam Zon Osmosis  untuk meminta osmosis memaparkan insentif pada halaman [kolam zon Osmosis](https://app.osmosis.zone/pools) .

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#external-incentive-matching-program)Program Padanan Insentif Luaran**<br>
Untuk memberi insentif kepada projek yang menambah insentif luaran, governan Osmosis akan mengundi untuk menambah insentif sepadan dengan insentif luaran tersebut. Jika governan meluluskan untuk memadankan insentif luaran bagi sesebuah kolam, pelaras insentif akan mengukur jumlah nilai dolar bagi insentif luaran yang telah ditambahkan sesuatu kolam, memadankan nilainya dalam token OSMO dan mengagihkan OSMO itu sebagai ganjaran perlombongan kecairan tambahan kepada semua pihak yang menyertai kolam tersebut.

Lihat Cadangan Osmosis #47: Tambahkan Padanan Insentif pada Model [Prop 13](https://www.mintscan.io/osmosis/proposals/47) pada Mintscan.
Ini berpotensi untuk menggandakan insentif luaran projek dengan berkesan, walaupun terdapat beberapa sekatan untuk ini:

Terdapat beberapa faktor yang boleh menurunkan skala nilai padanan OSMO. Jika kolam itu ialah kolam OSMO, (cth, FOO/OSMO,) maka nilai padanan ialah 100%. Tetapi, jika kumpulan itu ialah kumpulan bukan OSMO, (cth, FOO/ATOM,) maka nilai padanan dikecilkan kepada 50% daripada nilai insentif luaran (tertakluk kepada perubahan).

Lihat: [Cadangan Osmosis #128: Tambahkan faktor berat sebelah pada pemadanan insentif luaran](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/128)
Terdapat juga had pada nilai padanan, iaitu tidak lebih daripada dua kali ganda nilai insentif OSMO standard yang kumpulan akan terima daripada Perlombongan Kecairan Osmosis dalaman.

Lihat: [Cadangan Osmosis #133: Berdasarkan Yuran Pemadanan Insentif dan Had 1:1](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/133)
Secara umumnya, pada masa ini, jika sesuatu kolam menerima padanan insentif luaran, maka ia juga akan diberikan insentif Perlombongan Kecairan Osmosis dalaman.

Lihat Cadangan Osmosis #178: Padankan Insentif Luaran untuk [SWTH/OSMO](https://www.mintscan.io/osmosis/proposals/178) untuk contoh cadangan yang berjaya untuk memadankan insentif luaran dengan kolam yang baharu. Seperti biasa, jangan lupa untuk mendahului cadangan di atas jaringan dengan diskusi di forum untuk memberi peluang kepada komuniti memberikan maklum balas. Lihat siaran [Komanwel](https://commonwealth.im/osmosis/discussion/4025-signalling-proposal-to-match-osmo-rewards-to-upcoming-swthosmo-pool): Cadangan isyarat untuk memadankan ganjaran OSMO dengan kumpulan SWTH/OSMO yang akan datang.

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#osmosis-liquidity-mining)Perlombongan Kecairan Osmosis**<br>
Tolok Kecairan Berikat ialah mekanisme yang mengagihkan insentif kecairan kepada token LP yang telah terikat untuk tempoh minimum. 45% daripada terbitan harian OSMO digunakan untuk insentif ini. Apabila kolam baharu disenaraikan untuk menerima insentif Perlombongan Kecairan Osmosis (dalaman), ia akan diberikan mata peruntukan dan menerima sebahagian daripada 45% daripada terbitan OSMO harian. Lihat [Tolok](https://docs.osmosis.zone/overview/osmosis-app/learn-more.html#bonded-liquidity-gauges) Kecairan Berikat.

## **[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#distribution-calcultions)Pengiraan Agihan<br>**

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#category-model)Model Kategori<br>**
Model ini mengumpulkan kolam ke dalam beberapa kategori dengan agihan insentif tetap, supaya kami boleh mengutamakan kelas kecairan tertentu secara langsung.

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#target-share)Bahagian Sasaran<br>**
Agihan insentif yang diperuntukkan kepada setiap kategori kemudiannya dibahagikan mengikut kadar yuran swap yang dikutip oleh setiap kumpulan dalam kategori tersebut. Nilai ini dihadkan oleh `swap fee cap` ( 3 pada masa ini), supaya kolam tidak akan mendapat manfaat dengan mempunyai lebih daripada 3x purata APR yuran swap bagi kategori tersebut.

Kami kemudiannya mengira semula agihan menggunakan yuran (terhad) + insentif luar yang dikutip oleh kumpulan. Untuk mengehadkan peningkatan insentif yang disebabkan oleh padanan berbanding dengan insentif asas, kami menggunakan fomula `adjusted reveneue` dan `(1 + matched_multiple_cap) * capped_fee_share`. Kami menetapkan `matched_multiple_cap` pada 1, supaya padanan tidak boleh lebih daripada insentif asas kolam.

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#minimum-share)Perkongsian Minimum<br>**
Kolam juga boleh mempunyai bahagian minimum yang ditetapkan oleh governan, untuk memberi insentif kecairan mendahului volum dagangan yang diperhatikan. Kami menetapkan minimum 25% insentif pada kumpulan 1 dan 560 sebagai demonstrasi dan untuk menjamin sejumlah besar insentif untuk kecairan osmo/atom dan osmo/ust. Parameter ini akan ditetapkan dan diubah oleh governan dan harus digunakan untuk mengutamakan pertumbuhan kecairan strategik.

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#major)Major<br>**

**Kelayakan untuk Major<br>**
status ditentukan oleh governan berdasarkan faktor, iaitu:
- Adakah had pasaran token tersebut lebih besar berbanding Osmo
- Adakah majoriti volum perdagangan berlaku di luar Osmosis
- Adakah kita mempunyai kepentingan strategik untuk menarik lebih banyak kecairan token ini
- Pada masa ini ini bermakna terdapat 3 token utama: Atom, Luna dan Cro

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#categories)Kategori<br>**
- Osmo/Major - 40%
- Osmo/Stabil - 30%
- Osmo/Minor - 20%
- Stabil/Major - 5%
- Stabil/Stabil - 0.01%
- Lain-lain - 4.99% - Kecairan untuk token minor bukan pasangan dengan Osmo

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#scale-limited-adjustments)Pelarasan Skala Terhad <br>**
Untuk mengelakkan turun naik yang berlebihan dalam APR insentif, sasaran insentif ini diselaraskan ke arah beberapa minggu, dengan setiap pelarasan dihadkan kepada tidak lebih daripada +25% atau -25%. Strategi ini kadang-kala tidak mencapai sasaran akibat kesan penormalan, jadi apabila terdapat perubahan besar dalam kolam lain, sesetengah kolam mungkin melihat perubahan dalam julat +/- 30%.

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#maturity)Kematangan<br>**
Pelarasan had skala ini tidak diaktifkan dalam tempoh 4 minggu selepas penyenaraian kerana kolam dijangka akan berkembang agak cepat. Oleh itu, insentif juga perlu disesuaikan dengan cepat juga untuk bersaing. Dalam tempoh ini, tetapan untuk kolam dipilih secara purata wajaran antara tahap sasaran dan pelarasan dihadkan pada skala 25%. Wajaran antara ini akan beralih secara linear daripada sasaran sepenuhnya kepada pelarasan skala terhad sepenuhnya sepanjang tempoh penerimaan. . (iaitu 100% sasaran, 75% sasaran/25% pelarasan, 50/50, 25/75, 100% pelarasan)

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#bond-duration)Tempoh Bon<br>**
Pengiraan di atas menentukan bahagian insentif yang diberikan kepada setiap kolam, tetapi bahagian ini kemudiannya dibahagikan lagi kepada 3 tolok untuk setiap kumpulan. Di bawah parameter semasa, tolok 1 hari menerima 50%, 7 hari 30% dan 14 hari 20%. Ini bermakna bahawa 100% daripada insentif tersedia untuk 14 hari bonders, 80% tersedia untuk 7 hari bonders, dan hanya 50% tersedia untuk 1 hari bonders. Perbezaan sebenar dalam APR antara panjang ikatan tidak semudah ini, kerana ia sangat bergantung pada peratusan kecairan dalam kumpulan yang terikat pada setiap tempoh, dan oleh itu berapa banyak persaingan yang terdapat dalam setiap tolok.

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#pool-onboarding)Penyertaan Kolam<br>**
Walaupun kolam mesti diundi untuk menyertai untuk menerima Insentif Perlombongan Kecairan Osmosis, terdapat beberapa cara untuk meningkatkan peluang kolam disenaraikan untuk menerima insentif.

- Cadangkan kolam OSMO. Kumpulan OSMO mempunyai peluang paling tinggi untuk disenaraikan. Komuniti kerap menyuarakan kebimbangan terhadap pemberian insentif kepada kumpulan bukan OSMO, jadi dengan menggunakan kolam OSMO, peluang untuk diterima adalah lebih cerah. Anda juga boleh menggunakan kumpulan ATOM atau UST kerana aset tersebut adalah aset asas yang biasa di Osmosis. Namun, kolam dengan aset asas yang tidak biasa (cth, JUNO) mungkin mempunyai peluang yang rendah untuk dimasukkan.
- Tambah insentif Luaran. Kolam yang sudah mempunyai sejumlah besar insentif luaran akan mempunyai insentif yang bertindan. Ia juga menunjukkan bahawa projek itu serius tentang kolam itu.
- Cadangkan kolam yang direka bentuk dengan baik. Kolam dengan yuran swap yang tinggi, yuran keluar yang tinggi atau dengan pemberat yang sangat tidak simetri boleh menghalang perdagangan dan mengurangkan penyedia kecairan. Adalah lebih baik untuk berpegang pada reka bentuk kolam standard (iaitu, pemberat 50/50, 0% yuran keluar dan <= 0.3% yuran pertukaran)
- Buat siaran komanwel tentang cadangan sebelum membuat cadangan dalam rantaian untuk memberi peluang kepada komuniti untuk memberikan maklum balas dan mendapatkan kejelasan.
Sebagai contoh, kita dapat melihat cara MARBLE telah dimasukkan ke dalam set kolam untuk menerima ganjaran Perlombongan Kecairan Osmosis dalaman:

Lihat: [Catatan Komanwel: Cadangan Isyarat: Tambah Kolam Insentif MARBLE (#649 OSMO)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://commonwealth.im/osmosis/discussion/3982-signaling-proposal-add-marble-incentivized-pool-649-osmo)<br>
Lihat: [Cadangan Osmosis #180: Cadangan isyarat untuk kumpulan insentif MARBLE/OSMO(#649).](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.mintscan.io/osmosis/proposals/180)<br>

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#superfluid-staking)Penyenaraian Superfluid Stake<br>**
Superfluid Staking Osmosis boleh menggalakkan pengguna untuk menyediakan kecairan kepada kolam kerana mereka dapat mempertaruhkan token LP mereka untuk mendapat ganjaran tambahan. Ganjaran daripada staking superfluid datang daripada OSMO dalam pool yang dipertaruhkan, jadi hanya pool dengan OSMO yang layak untuk staking superfluid.

Pada masa ini, tiada kriteria ketat bagi kolam untuk mengaktifkan staking Superfluid. Ciri ini didayakan untuk kolam tertentu melalui governan rantaian. Osmosis tidak membenarkan semua kumpulan OSMO untuk mendayakan staking Superfluid kerana sebarang kehilangan nilai yang melampau secara tiba-tiba dalam aset yang dipasangkan dengan OSMO akan menyebabkan bahagian OSMO di dalam kolam tersebut mengecut dengan ketara, dan ini akan menimbulkan risiko keselamatan kepada rantai Osmo. OSMO yang dipertaruhkan secara Superfluid Stake tidak boleh disentuh selama sekurang-kurangnya 14 hari, sama seperti staking OSMO. Akan tetapi, jika jumlah OSMO di dalam satu-satu kolam tiba-tiba mengecut, maka ia mempunyai kesan seperti mengeluarkan OSMO sebelum 14 hari. Inilah sebabnya mengapa governan mesti menilai sama ada kolam kelihatan stabil atau tidak sebelum mendayakan staking superfluid.

Setakat ini belum ada cara untuk mempercepatkan pengaktifan staking SuperFluid bagi sesebuah kolam, walaupun seseorang boleh cuba untuk mengumpul sokongan daripada komuniti dan kemudian mencadangkan pada rantaian untuk mendayakan ciri tersebut.

**[#](https://docs-osmosis-zone.translate.goog/integrate/incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#interfluid-staking)Staking Interfluid<br>**
Sama seperti cara staking superfluid mempertaruhkan sebahagian daripada OSMO dalam kolam, staking Interfluid mempertaruhkan sebahagian daripada aset pasangan (cth, FOO) pada rantai asing yang sepadan (cth, pada Foochain), tetapi ciri ini belum dihidupkan lagi pada Osmosis .