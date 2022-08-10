**Bina dan Uji Kod Sumber Osmosis**
**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/build.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#install-go-1-18)**

**Pasang Go 1.18**

Pada masa ini, Osmosis menggunakan Go 1.18 untuk menyusun kod.

[Pasang](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://go.dev/doc/install) Go 1.18  dengan mengikuti arahan di sana.

Sahkan pemasangan dengan menaip `go version` di terminal anda.

```bash
$ go version
go version go1.18.1 darwin/amd64
```

**Bina Osmosis**

Untuk membina Flink anda memerlukan kod sumber. [Muat Turun](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis/releases) sumber keluaran atau klon repositori [git](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis) .

Bina Osmosis daripada kod sumber:

``bash
cd osmosis
make build
```

Selepas membina, anda sepatutnya melihat fail boleh lancar yang baharu di  `osmosis/build/osmosisd`.

**Jalankan Ujian**

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/build.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#run-tests)**

Jalankan ujian daripada kod sumber:

```bash
cd osmosis
make test
```