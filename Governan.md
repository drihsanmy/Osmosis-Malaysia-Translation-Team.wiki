**[#](https://docs-osmosis-zone.translate.goog/overview/governance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#voting)Mengundi<br>**
Pemegang OSMO yang distake layak mengundi cadangan governan. layari cadangan yang tersedia dan gunakan token yang dipertaruhkan untuk membuang undi.

![](https://docs.osmosis.zone/assets/img/voting.d79d83a8.png)

**[#](https://docs-osmosis-zone.translate.goog/overview/governance.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#creating-a-proposal)Membuat Cadangan<br>**
Cadangan governan boleh ditambah melalui CLI. Pencadang harus menggunakan format berikut apabila mengesyorkan nilai peruntukan untuk tolok baharu:

```bash
osmosisd tx gov submit-proposal update-pool-incentives [gaugeIds] [weights]
```

Sebagai contoh, untuk menetapkan 100 pemberat kepada Tolok ID 2 dan 200 pemberat kepada Tolok ID 3, arahan berikut boleh digunakan:

```
osmosisd tx gov submit-proposal update-pool-incentives 2,3 100,200
```

