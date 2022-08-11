* [Epoch](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-epochs.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) : Membenarkan modul lain diberi isyarat sekali setiap epoch menjalankan fungsi yang diingini
* [GAMM](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-gamm.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp): Menyediakan logik untuk mencipta dan berinteraksi dengan kumpulan kecairan pada Osmosis
* [Insentif](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) : Mencipta tolok untuk memberikan insentif kepada pengguna yang mengunci token tertentu untuk tempoh masa tertentu
* [Mengunci](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-lockup.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) : Perkongsian LP Bon untuk tempoh penguncian yang ditentukan pengguna untuk memperoleh ganjaran
*  [Pudina](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-mint.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) : Mencipta token untuk memberi ganjaran kepada pengesah, memberi insentif kecairan, menyediakan dana untuk governan dan membayar pembangun
* [Kolam Insentif](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-pool-incentives.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) : Mencipta tolok individu untuk setiap tempoh kunci yang wujud dalam kolam
*  [Governan](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-gov.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) :membolehkan pemegang token mengambil bahagian dalam proses membuat keputusan yang diterajui komuniti
* [SuperFluid Stake](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/spec-superfluid.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp) : Stake LP terikat pengguna untuk memperoleh ganjaran dan menyediakan lapisan tambahan keselamatan konsensus

**[#](https://docs-osmosis-zone.translate.goog/developing/osmosis-core/modules/?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#module-accounts) Akaun Modul**

Semua modul mempunyai akaun modul mereka sendiri. Fikirkan ini sebagai dompet yang hanya boleh dikawal oleh modul itu. Berikut adalah beberapa dengan alamat dompet dan kebenaran masing-masing:

<table><thead><tr>
<th><code>Nama</code></th>
<th><code>Alamat</code></th>
<th><code>Kebenaran</code></th></tr></thead> <tbody>
<tr><td>transfer</td>
<td>

[osmo1yl6hdjhmkf37639730gffanpzndzdpmhxy9ep3](https://www.mintscan.io/osmosis/account/osmo1yl6hdjhmkf37639730gffanpzndzdpmhxy9ep3)

</td>
<td>minter, burner</td></tr>
<tr><td>bonded_tokens_pool</td>
<td>

[osmo1fl48vsnmsdzcv85q5d2q4z5ajdha8yu3aq6l09](https://www.mintscan.io/osmosis/account/osmo1fl48vsnmsdzcv85q5d2q4z5ajdha8yu3aq6l09)

</td>
<td>burner, staking</td></tr>

<tr><td>not_bonded_tokens_pool</td>
<td>

[osmo1tygms3xhhs3yv487phx3dw4a95jn7t7lfqxwe3](https://www.mintscan.io/osmosis/account/osmo1tygms3xhhs3yv487phx3dw4a95jn7t7lfqxwe3)

</td>
<td>burner, staking</td></tr>

<tr><td>developer_vesting_unvested</td>
<td>

[osmo1vqy8rqqlydj9wkcyvct9zxl3hc4eqgu3d7hd9k](https://www.mintscan.io/osmosis/account/osmo1vqy8rqqlydj9wkcyvct9zxl3hc4eqgu3d7hd9k)

</td>
<td>minter</td></tr>
<tr><td>gov</td>
<td>

[osmo10d07y265gmmuvt4z0w9aw880jnsr700jjeq4qp](https://www.mintscan.io/osmosis/account/osmo10d07y265gmmuvt4z0w9aw880jnsr700jjeq4qp)

</td>
<td>burner</td></tr>
<tr><td>distribution</td>
<td>

[osmo1jv65s3grqf6v6jl3dp4t6c9t9rk99cd80yhvld](https://www.mintscan.io/osmosis/account/osmo1jv65s3grqf6v6jl3dp4t6c9t9rk99cd80yhvld)

</td>
<td>none</td></tr>
<tr><td>lockup</td>
<td>

[osmo1njty28rqtpw6n59sjj4esw76enp4mg6g7cwrhc](https://www.mintscan.io/osmosis/account/osmo1njty28rqtpw6n59sjj4esw76enp4mg6g7cwrhc)

</td>
<td>minter, burner</td></tr>
<tr><td>incentives</td>
<td>

[osmo1krxwf5e308jmclyhfd9u92kp369l083wequge6](https://www.mintscan.io/osmosis/account/osmo1krxwf5e308jmclyhfd9u92kp369l083wequge6)

</td>
<td>minter, burner</td></tr>
<tr><td>gamm</td>
<td>

[osmo1c9y7crgg6y9pfkq0y8mqzknqz84c3etr0kpcvj](https://www.mintscan.io/osmosis/account/osmo1c9y7crgg6y9pfkq0y8mqzknqz84c3etr0kpcvj)

</td>
<td>minter, burner</td></tr>
<tr><td>mint</td>
<td>

[osmo1m3h30wlvsf8llruxtpukdvsy0km2kum8q25g3j](https://www.mintscan.io/osmosis/account/osmo1m3h30wlvsf8llruxtpukdvsy0km2kum8q25g3j)

</td>
<td>minter, burner</td></tr>
<tr><td>claim</td>
<td>

[osmo1m5dncvfv7lvpvycr23zja93fecun2kcv226glq](https://www.mintscan.io/osmosis/account/osmo1m5dncvfv7lvpvycr23zja93fecun2kcv226glq)

</td>
<td>minter</td></tr>
<tr><td>poolincentives</td>
<td>

[osmo1upfuxznarpja3sywq0tzd2kktg9wv8mcc0rlm9](https://www.mintscan.io/osmosis/account/osmo1upfuxznarpja3sywq0tzd2kktg9wv8mcc0rlm9)

</td>
<td>none</td></tr>
<tr><td>fee_collector</td>
<td>

[osmo17xpfvakm2amg962yls6f84z3kell8c5lczssa0](https://www.mintscan.io/osmosis/account/osmo17xpfvakm2amg962yls6f84z3kell8c5lczssa0)

</td>
<td>none</td></tr>

</tbody></table>

**Aliran Modul**

Walaupun fungsi modul boleh dipanggil dalam banyak pesanan berbeza, berikut ialah aliran asas perintah modul untuk membawa aset ke Osmosis dan kemudian menambah/mengalih keluar kecairan:

1. (IBC-Transfer) IBC Received
2. (GAMM) Swap Exact Amount In
3. (GAMM) Join Pool
4. (lockup) Lock-tokens
5. (superfluid) Calculate and delegate synthetic Osmo
6. (lockup) Begin-unlock-tokens
7. (GAMM) Exit Pool