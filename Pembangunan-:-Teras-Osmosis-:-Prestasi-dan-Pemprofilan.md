**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#profiling-with-pprof)Pemprofilan dengan pprof**

1. Tanya titik akhir cpu pprof pada hos nod:
   * CPU : `curl -X GET localhost:6060/debug/pprof/profile?seconds=<number> > <filename>`
   * Timbunan :`curl -X GET localhost:6060/debug/pprof/heap?seconds=<number> > <filename>`
   * Anda boleh membuat pertanyaan dari mesin tempatan anda dengan menggantikan localhost dengan IP nod, bergantung pada persediaan rangkaian anda. Dengan melakukan ini, anda boleh melangkau langkah 2.
2. Jika bertanya pada hos nod, fail SCP diset kepada diri sendiri: `scp <filename> <user>@<host>:<path>`
  * Contoh `scp <filename> root@143.182.133.71:/home/roman/osmosis/pprof`
  * pastikan ISP atau tembok api anda tidak menyekat pemindahan fail
3. Jalankan pelayan web dan buka penyemak imbas `go tool pprof -http=localhost:8080 <filename>
graphviz` mesti dipasang

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#memory)Ingatan**

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#causes)Punca**

Perkara berikut menyebabkan masalah ingatan dalam Go:
 – Mencipta subrentetan dan subslices. 
– Penggunaan kenyataan penangguhan yang salah. 
– Badan tindak balas HTTP tidak tertutup (atau sumber tidak tertutup secara umum). 
– Rutin gantung pergi yatim piatu. 
– Pembolehubah global.

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#interpreting-output)Mentafsir Output**

* `inuse_space`: Bermaksud pprof menunjukkan jumlah memori yang diperuntukkan dan belum dikeluarkan. 
* `inuse_objects`: Bermaksud pprof menunjukkan jumlah objek yang diperuntukkan dan belum dikeluarkan. 
* `alloc_space`: Bermaksud pprof menunjukkan jumlah memori yang diperuntukkan, tidak kira sama ada ia dikeluarkan atau tidak. 
* `alloc_objects`: Bermaksud pprof menunjukkan jumlah objek yang diperuntukkan, tidak kira sama ada ia dikeluarkan atau tidak.
* `flat`: Mewakili memori yang diperuntukkan oleh fungsi dan masih dipegang oleh fungsi itu. 
* `cum`: Mewakili memori yang diperuntukkan oleh fungsi atau mana-mana fungsi lain yang dipanggil ke bawah timbunan.

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#useful-links)Pautan berguna**

[Pprof Doc ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://pkg.go.dev/net/http/pprof)<br>
[Muat turun Graphviz ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://graphviz.org/download/)<br>
[Menggunakan SCP ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/)<br>
[Ceramah Pemprofilan Lanjutan Go (YouTube) ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.youtube.com/watch?v%3DxxDZuPEgbBU)<br>
[Nota daripada ceramah di atas ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/bradfitz/talk-yapc-asia-2015/blob/master/talk.md)<br>
[Senario Kebocoran Memori ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://go101.org/article/memory-leaking.html)<br>
[Siaran blog hebat tentang timbunan profil ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://jvns.ca/blog/2017/09/24/profiling-go-with-pprof/)<br>

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#benchmarking)Penandaarasan<br>

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#best-practices)Amalan terbaik<br>

* Menjalankan penanda aras pada mesin terbiar yang tidak berjalan menggunakan bateri
* Gunakan `-benchmem` untuk mendapatkan juga statistik pada objek dan ruang yang diperuntukkan
* Gunakan `benchstat` untuk membandingkan prestasi merentas cawangan git yang berbeza* * 
* Menambah -run='$^' atau -run=- pada setiap arahan go test untuk mengelak menjalankan ujian juga

```bash
name                old time/op    new time/op    delta
Decode-4               2.20s ± 0%     1.54s ± 0%   ~     (p=1.000 n=1+1)
```

Untuk benchstat khususnya:

* Menggunakan nilai kiraan lebih tinggi jika nombor penanda aras tidak stabil
* jika anda tidak melakukannya, saiz sampel anda akan terlalu kecil dan `delta` mungkin tidak dilaporkan (seperti contoh di atas) kerana ia tidak cukup ketara.
* jika anda melakukannya, mungkin mengambil masa yang lebih lama kerana anda memerlukan beberapa larian untuk mendapatkan saiz sampel yang baik
* Kami mengesyorkan 5 sebagai saiz sampel yang cukup baik
* Menambah -run='$^' atau -run=- pada setiap arahan go test untuk mengelak menjalankan ujian juga

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#example)Contoh**

Output sampel Benchstat untuk ilustrasi:
Mari kita anggap bahawa kita sedang mengusahakan cawangan `osmosis/string` dan menambah beberapa peningkatan prestasi pada `tree.String().`

Akibatnya, kami ingin membuat ujian bangku seperti [berikut](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/iavl/blob/141d98dba805ca1960160b1ec98c6f243792e25c/nodedb_test.go%23L33-L46) dalam iavl.

Untuk mendapatkan ringkasan bangku yang bagus, kami akan mengikuti langkah berikut:

1. Semak cawangan `master` dan dapatkan output penanda aras:
```bash
git checkout master

go test -benchmem -run=^$ -bench ^BenchmarkTreeString$ -benchmem -count 5 github.com/cosmos/iavl > bench_string_old.txt
```

2. Semak cawangan kami `osmosis/string` dan dapatkan output penanda aras:
```bash
git checkout master

go test -benchmem -run=^$ -bench ^BenchmarkTreeString$ -benchmem -count 5 github.com/cosmos/iavl > bench_string_new.txt
```

3. Bandingkan kedua-dua keluaran dengan `benchstat`:
```bash
benchstat bench_string_old.txt bench_string_new.txt
```

4. Nilaikan output dan lampirkan pada PR anda, jika perlu
[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/performance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#useful-links-2)

Pautan berguna:
[Benchstat Doc ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)
[Petua untuk Pendatang Baru ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/golang/go/issues/23471)



