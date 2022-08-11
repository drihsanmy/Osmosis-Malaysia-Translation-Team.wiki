**Abstrak**

Selalunya dalam SDK, kami ingin menjalankan kod tertentu dengan kerap. Tujuan modul `epochs` adalah untuk membenarkan modul lain menetapkan bahawa mereka ingin diberi isyarat sekali setiap epoch. Jadi modul lain boleh menentukan ia mahu melaksanakan kod sekali seminggu, bermula pada UTC-time = x. `epochs` mencipta antara muka epoch umum kepada modul lain supaya mereka boleh diberi isyarat dengan mudah apabila berlaku peristiwa tersebut.

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#contents)Kandungan

[Konsep](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#concepts)<br>
[Keadaan](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#state)<br>
[Peristiwa](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#events)<br>
[Penjaga](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#keeper)<br>
[cangkuk](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#hooks)<br>
[Pertanyaan](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#queries)<br>
[Pemulihan Masa Henti](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#downtime-recovery)<br>

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#concepts)Konsep**

Modul epochs mentakrifkan pemasa pada rantaian, yang dilaksanakan pada selang masa tetap. Modul SDK lain kemudiannya boleh mendaftar logik untuk dilaksanakan pada tanda pemasa. Kami merujuk kepada tempoh di antara dua tanda pemasa sebagai "epoch".

Setiap pemasa mempunyai pengecam unik. Setiap epoch akan mempunyai masa mula, dan masa tamat, di mana `end time = start time + timer interval`. Pada mainnet Osmosis, kami hanya menggunakan satu pengecam, dengan selang masa `one day`.

Pemasa akan menandakan pada blok pertama yang masa sekatannya lebih besar daripada masa tamat pemasa, dan menetapkan permulaan sebagai masa tamat pemasa sebelumnya. (Ini bermakna ia tidak ditetapkan kepada masa blok!) Oleh itu, jika rantai telah terputus untuk seketika, anda akan mendapat satu tanda pemasa setiap blok, sehingga pemasa telah mengejar.

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#state)Keadaan**

Modul Epochs menyimpan satu [EpochInfo](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis/blob/b4befe4f3eb97ebb477323234b910c4afafab9b7/proto/osmosis/epochs/genesis.proto%23L12)  bagi setiap pengecam. Ini mengandungi keadaan semasa pemasa dengan pengecam yang sepadan. Medannya diubah suai pada setiap tanda pemasa. EpochInfos dimulakan sebagai sebahagian daripada permulaan genesis atau logik naik taraf, dan hanya diubah suai pada penyekat permulaan.

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#events)Peristiwa**

Modul ini `epochs` mengeluarkan peristiwa berikut:

[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#beginblocker)

<h3 id="beginblocker" style="font-weight: 700; line-height: 1.25; color: rgb(15, 15, 15); letter-spacing: -0.6px; font-size: 1.25rem; margin-top: -5rem; padding-top: 6.5rem; margin-bottom: 1rem; font-family: &quot;Gotham A&quot;, &quot;Gotham B&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, &quot;Noto Sans KR&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">BeginBlocker</h3>

Type | Attribute Key | Attribute Value
-- | -- | --
epoch_start | epoch_number | {epoch_number}
epoch_start | start_time | {start_time}


[#](https://docs.osmosis.zone/developing/osmosis-core/modules/spec-epochs.html#endblocker)EndBlocker
Type	Attribute Key	Attribute Value
epoch_end	epoch_number	{epoch_number}
[#](https://docs.osmosis.zone/developing/osmosis-core/modules/spec-epochs.html#keepers)

<h3 id="endblocker" style="font-weight: 700; line-height: 1.25; color: rgb(15, 15, 15); letter-spacing: -0.6px; font-size: 1.25rem; margin-top: -5rem; padding-top: 6.5rem; margin-bottom: 1rem; font-family: &quot;Gotham A&quot;, &quot;Gotham B&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, &quot;Noto Sans KR&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">EndBlocker</h3>

Type | Attribute Key | Attribute Value
-- | -- | --
epoch_end | epoch_number | {epoch_number}

**Penjaga**

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#keeper-functions)Fungsi penjaga**

Modul penjaga Epochs menyediakan fungsi utiliti untuk mengurus Epoch.

```bash
// Keeper is the interface for lockup module keeper
type Keeper interface {
  // GetEpochInfo returns epoch info by identifier
  GetEpochInfo(ctx sdk.Context, identifier string) types.EpochInfo
  // SetEpochInfo set epoch info
  SetEpochInfo(ctx sdk.Context, epoch types.EpochInfo) 
  // DeleteEpochInfo delete epoch info
  DeleteEpochInfo(ctx sdk.Context, identifier string)
  // IterateEpochInfo iterate through epochs
  IterateEpochInfo(ctx sdk.Context, fn func(index int64, epochInfo types.EpochInfo) (stop bool))
  // Get all epoch infos
  AllEpochInfos(ctx sdk.Context) []types.EpochInfo
}
```

**cangkuk**
```bash
  // the first block whose timestamp is after the duration is counted as the end of the epoch
  AfterEpochEnd(ctx sdk.Context, epochIdentifier string, epochNumber int64)
  // new epoch is next block of epoch end block
  BeforeEpochStart(ctx sdk.Context, epochIdentifier string, epochNumber int64)
```

**Bagaimana modul menerima cangkuk**
Pada fungsi penerima cangkuk modul lain, mereka perlu menapis `epochIdentifier` dan hanya melakukan pelaksanaan untuk pengecam epoch tertentu sahaja. Penapisan epochIdentifier boleh berada dalam `Params` modul lain supaya ia boleh diubah suai oleh governan.

Ini ialah UX dev standard:


```bash
func (k MyModuleKeeper) AfterEpochEnd(ctx sdk.Context, epochIdentifier string, epochNumber int64) {
    params := k.GetParams(ctx)
    if epochIdentifier == params.DistrEpochIdentifier {
    // my logic
  }
}
```

**Pengasingan panik**

Jika cangkuk Epoch yang diberikan panik, keadaan kemas kininya dibalikkan, tetapi kami akan terus melalui cangkuk yang tinggal. Ini membolehkan logik epoch yang lebih maju digunakan, tanpa kebimbangan mengenai penghentian mesin keadaan, atau penghentian modul berikutnya.

Ini bermakna jika terdapat gelagat yang anda jangkakan daripada epoch zaman dahulu dan cangkuk epoch itu dibalikkan, cangkuk anda juga mungkin menghadapi masalah. Oleh itu, perlu diingat "bagaimana jika cangkuk sebelumnya tidak dilaksanakan" dalam semakan keselamatan yang anda pertimbangkan untuk cangkuk epoch baharu.

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#queries)Pertanyaan**

Modul Epochs menyediakan pertanyaan di bawah untuk menyemak keadaan modul.

```bash
service Query {
  // EpochInfos provide running epochInfos
  rpc EpochInfos(QueryEpochsInfoRequest) returns (QueryEpochsInfoResponse) {}
  // CurrentEpoch provide current epoch of specified identifier
  rpc CurrentEpoch(QueryCurrentEpochRequest) returns (QueryCurrentEpochResponse) {}
}
```

Maklumat Epoch
Tanya epochInfos yang sedang dijalankan

```bash
osmosisd query epochs epoch-infos
```

Contoh output:
```bash
epochs:
- current_epoch: "183"
  current_epoch_start_height: "2438409"
  current_epoch_start_time: "2021-12-18T17:16:09.898160996Z"
  duration: 86400s
  epoch_counting_started: true
  identifier: day
  start_time: "2021-06-18T17:00:00Z"
- current_epoch: "26"
  current_epoch_start_height: "2424854"
  current_epoch_start_time: "2021-12-17T17:02:07.229632445Z"
  duration: 604800s
  epoch_counting_started: true
  identifier: week
  start_time: "2021-06-18T17:00:00Z"
```

Epoch Semasa
Tanya Epoch semasa dengan pengecam yang ditentukan:

Contoh: 

Tanya `day` epoch semasa

```bash
osmosisd query epochs current-epoch day
```

output dalam contoh ini:
```bash
current_epoch: "183"
```
