## **Kolam Kecairan Bootstrapping**

Osmosis menawarkan reka bentuk yang mudah untuk Liquidity Bootstrapping Pools (LBP), sejenis AMM khas yang direka untuk jualan token. Protokol baharu boleh menggunakan ciri LBP Osmosis untuk mengedarkan token dan mencapai penemuan harga awal.

LBP berbeza daripada kolam kecairan yang lain dari segi nisbah aset dalam kumpulan. Dalam LBP, nisbah dilaraskan dari semasa ke semasa. LBP melibatkan nisbah awal, nisbah sasaran, dan selang masa yang nisbahnya dilaraskan. Pemberat ini boleh disesuaikan sebelum pelancaran. Seseorang boleh membuat LBP dengan nisbah awal 90-10, dengan matlamat untuk mencapai 50-50 selama sebulan. Nisbah terus diselaraskan secara beransur-ansur sehingga pemberat adalah sama dalam kolam. Seperti LP tradisional, harga aset dalam kumpulan adalah berdasarkan nisbah pada masa perdagangan.

Selepas tempoh LBP tamat atau nisbah akhir dicapai, kolam bertukar menjadi kolam LP tradisional.

LBP memudahkan penemuan harga dengan menunjukkan harga pasaran yang boleh diterima sesuatu aset. Idealnya, LBP mempunyai pembeli yang sangat pembeli pada masa pelancaran. Harga akan perlahan-lahan menurun sehingga peniaga bersedia untuk masuk dan membeli aset tersebut. Arbitraj mengekalkan harga ini untuk baki LBP. Proses ini ditunjukkan oleh garis biru di bawah. Harga menurun apabila nisbah disesuaikan. Pembeli melangkah masuk sehingga harga yang boleh diterima dicapai semula.

![](https://docs.osmosis.zone/assets/img/lbp.a7971717.png)

Memilih parameter yang betul adalah sangat penting untuk penemuan harga bagi LBP. Jika harga awal terlalu rendah, aset akan dibeli sebaik sahaja kolam itu dilancarkan. Mungkin juga harga akhir yang disasarkan akan menjadi terlalu tinggi. Kesannya, hanya sedikit permintaan akan wujud untuk aset tersebut. Garis hijau di atas menunjukkan senario ini. Pembeli membuat pesanan yang besar, tetapi selepas itu harga terus menurun kerana tiada pembeli tambahan yang sanggup membeli.

Osmosis berazam untuk menyediakan reka bentuk LBP yang intuitif dan mudah digunakan untuk memberi protokol peluang yang terbaik untuk melakukan jualan yang berjaya. Ciri LBP memudahkan penemuan harga awal untuk token dan membenarkan protokol untuk mengedarkan token secara adil kepada pihak berkepentingan projek.


## **Tolok Kecairan Berikat**
Tolok Kecairan Berikat ialah mekanisme untuk pengagihan insentif kecairan kepada token LP yang telah terikat untuk tempoh minimum. 45% daripada terbitan harian OSMO digunakan untuk insentif mudah tunai ini.

Sebagai contoh, bagi LP Pool 1, tolok 1 minggu akan mengedarkan ganjaran kepada pengguna yang telah mengikat LP token Pool1 selama seminggu atau lebih lama. Amaun yang setiap pengguna terima adalah berkadaran dengan bilangan token terikat mereka.

LP terikat layak menerima ganjaran untuk berbilang tolok. Kelayakan untuk tolok hanya melibatkan masa ikatan minimum.
![](https://docs.osmosis.zone/assets/img/gauges.7b963447.png)

Ganjaran yang diperoleh daripada perlombongan kecairan tidak tertakluk kepada proses nyahikatan. Ganjaran adalah cair dan boleh dipindah milik serta-merta. Hanya modal utama yang tertakluk kepada tempoh tidak terikat.


## **Mata Peruntukan**

Tidak semua kolam mempunyai tolok insentif. Dalam Osmosis, pemegang OSMO yang distake memilih kolam mana yang akan diberi insentif melalui cadangan governan rantaian. Untuk memberi insentif kepada kolam, governa boleh menetapkan "mata peruntukan" kepada tolok tertentu. Pada penghujung setiap epoch harian, 45% daripada OSMO yang baru dikeluarkan (bahagian yang ditetapkan untuk insentif kecairan) diagihkan secara berkadar dengan mata peruntukan yang ada pada setiap tolok. Peratusan ganjaran kecairan OSMO yang diterima oleh setiap tolok dikira sebagai bilangan mata dibahagikan dengan jumlah mata peruntukan.

Ambil, sebagai contoh, senario di mana tiga tolok diberi insentif:

- Tolok #3 – 10 mata peruntukan
- Tolok #4 – 5 mata peruntukan
- Tolok #7 – 5 mata peruntukan

20 jumlah mata peruntukan diperuntukkan dalam senario ini. Pada penghujung epoch harian, Gauge #3 akan menerima 50% (10 daripada 20) daripada insentif kecairan yang dihasilkan. Tolok #4 dan #7 akan menerima 25% setiap satu.

Governan boleh meluluskan cadangan UpdatePoolIncentives untuk mengedit mata peruntukan sedia ada bagi sebarang tolok. Dengan menetapkan peruntukan tolok kepada sifar, ia boleh mengeluarkannya daripada senarai tolok insentif sepenuhnya. Cadangan juga boleh menetapkan mata peruntukan bagi tolok baharu. Apabila tolok baharu ditambah, jumlah mata peruntukan meningkat, sekali gus mencairkan semua tolok insentif sedia ada. Tolok #0 ialah tolok khas yang menghantar insentifnya terus ke kumpulan komuniti rantaian. Menetapkan mata peruntukan kepada #0 membolehkan governan menjimatkan beberapa insentif perlombongan kecairan semasa untuk dibelanjakan pada masa akan datang.

Pada asalnya, satu-satunya tolok yang akan diberi insentif ialah Tolok #0, (tolok kolam komuniti). Walau bagaimanapun, cadangan governan boleh dilakukan serta-merta selepas pelancaran untuk memilih tolok/kumpulan mana yang hendak diberi insentif. Tempoh pengundian tadbir urus semasa pelancaran hanya 3 hari semasa pelancaran, jadi insentif kecairan boleh diaktifkan sejurus 3 hari selepas genesis.


## **Insentif Luaran**
Selain membenarkan komuniti menambah insentif kepada pengukur, sesiapa sahaja boleh mendepositkan token ke dalam tolok untuk diedarkan. Ciri ini membolehkan pihak luar menambah program insentif kecairan Osmosis sendiri.

Sebagai contoh, mungkin terdapat kumpulan ATOM<>FOOCOIN yang mempunyai tolok sehari yang diberi insentif oleh governan OSMO. Walau bagaimanapun, Yayasan Foo juga boleh memilih untuk menambah insentif tambahan pada tolok satu hari atau malah menambah insentif pada tolok baharu (seperti tolok satu minggu).

Penyedia insentif luar ini juga boleh menyediakan program insentif tahan lama yang mengagihkan ganjaran dalam tempoh masa yang panjang. Sebagai contoh, Yayasan Foo boleh mendepositkan 30,000 Foocoin untuk diedarkan dalam program kecairan sebulan. Program ini secara automatik akan mengedarkan 1000 Foocoin setiap hari kepada pengukur.

## **Yuran**
Selain perlombongan kecairan, Osmosis menyediakan tiga sumber hasil: yuran transaksi, yuran swap dan yuran keluar.

## **Yuran Transaksi**
Yuran transaksi dibayar oleh mana-mana pengguna untuk melakukan transaksi pada rantaian. Jumlah yuran ditentukan oleh pengiraan dan kos penyimpanan transaksi. Kos gas minimum ditentukan oleh pencadang blok di mana transaksi itu disertakan. Yuran transaksi ini diagihkan kepada staker OSMO di rangkaian. Pengesah boleh memilih aset yang akan diterima untuk bayaran dalam blok yang mereka cadangkan. Pilihan ini adalah ciri unik Osmosis.


## **Yuran Pertukaran**
Yuran pertukaran ialah bayaran yang dikenakan untuk membuat swap melalui LP. Yuran dibayar oleh pengguna dalam bentuk aset input. Pencipta kolam menentukan yuran pertukaran apabila menubuhkan kolam. Jumlah yuran untuk perdagangan tertentu dikira sebagai peratusan saiz swap. Yuran ditambah pada kolam. Ini menyebabkan pengagihan pro-rata kepada LP berkadar dengan bahagian mereka daripada jumlah kolam.


## **Yuran Keluar**
LP Osmosis membayar sedikit bayaran apabila menarik diri dari kolam. Sama seperti yuran pertukaran, yuran keluar bagi setiap kolam ditetapkan oleh pencipta kolam. Yuran keluar dibayar dalam token LP. Pengguna mengeluarkan token mereka, sambil ditolak peratus untuk bayaran keluar. Saham LP ini dibakar, mengakibatkan pengagihan pro-rata kepada baki LP.

