**Persediaan IDE Osmosis**

Persediaan IDE yang disyorkan untuk membangunkan Osmosis dalam Go.

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/ide-guide.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#install-go-and-vscode)

**Pasang Go dan VSCode**

Mula-mula, pasang VSCode: [https://code.visualstudio.com/download ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://code.visualstudio.com/download)

Kemudian, pasang Go: [https://go.dev/doc/install ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://go.dev/doc/install)

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/ide-guide.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#clone-osmosis-and-cosmos-sdk)


**Klon  Osmosis dan Cosmos SDK**

Untuk menyediakan persekitaran setempat anda untuk Osmosis, klon repo Osmosis:

```bash
git clone https://github.com/osmosis-labs/osmosis.git
```

Langkah seterusnya tidak perlu, tetapi ia amat berguna untuk dijadikan sebagai rujukan. Untuk klonkan repo SDK Cosmos:
```bash
git clone https://github.com/cosmos/cosmos-sdk.git
```

Sekarang lancarkan VSCode dan buka folder Osmosis melalui `File -> Open`
Akhir sekali, tambahkan SDK Cosmos pada ruang kerja anda dengan memilih `File -> Add Folder to Workspace`
Kedua-dua Osmosis dan Cosmos SDK kini sepatutnya dipaparkan pada halaman VSCode yang sama!


**Tambah Sambungan VSCode Berkaitan**

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/ide-guide.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#add-relevant-vscode-extensions)

Tambahkan sambungan berikut pada VSCode anda:

[Pergi melalui Google ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://marketplace.visualstudio.com/items?itemName%3Dgolang.Go)
[VSCode Proto 3 oleh zxh404 ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://marketplace.visualstudio.com/items?itemName%3Dzxh404.vscode-proto3)
[Git Lens oleh GitKraken )](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://marketplace.visualstudio.com/items?itemName%3Deamodio.gitlens)
[Tabnine AI oleh Tabnine ](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://marketplace.visualstudio.com/items?itemName%3DTabNine.tabnine-vscode)

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/ide-guide.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#vscode-configuration)Konfigurasi Vscode**

Untuk menjadikan persekitaran anda menjalankan ujian secara automatik setiap kali anda menyimpan"

Pergi ke: `VSCode -> Preferences -> settings -> Extensions -> Go`

*  Tetapkan `Go: Lint tool` kepada `golint`. Anda boleh menggunakan `staticcheck` jika anda mahu, tetapi ia akan mengambil banyak sumber perkomputeran.
    * Jika anda ingin menggunakan konfigurasi yang sama seperti kod osmosis, gunakan `golangci-lint`.
    * Anda mungkin akan digesa untuk memasang linter yang anda pilih, klik butang pasang.
* Tetapkan `Go: Format tool` kepada salah satu daripada yang berikut: `goreturnsataugofumports`
     * Anda mungkin akan digesa untuk memasang pemformat yang anda pilih, klik butang pasang.
* Semak `Go: Test on Save`
Pada ketika ini, persekitaran anda sepatutnya bersedia untuk digunakan!

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/ide-guide.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#license)

Lesen
Kerja ini disediakan di bawah dwilesen iaitu di bawah Apache 2.0 dan MIT. Anda boleh memilih antara salah satu daripadanya jika anda menggunakan kerja ini.

`SPDX-License-Identifier: Apache-2.0 OR MIT`
