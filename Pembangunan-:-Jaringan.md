**Titik akhir awam**<br>
Osmosis menyokong protokol RPC berikut:<br>
* URI melalui HTTP
* JSON-RPC 2.0 melalui HTTP
* JSON-RPC 2.0 melalui soket web (mungkin ditamatkan pada masa hadapan).<br>

Sesiapa sahaja boleh menyediakan nod yang mendedahkan titik akhir untuk berkomunikasi dengan rantaian Osmosis. Untuk kemudahan terdapat juga beberapa titik akhir awam yang tersedia untuk menyoal rantaian. Penggunaan titik akhir awam ini disyorkan untuk tujuan pembangunan dan ujian. Untuk kawalan maksimum dan kebolehpercayaan adalah disyorkan untuk menjalankan nod anda sendiri. Ini boleh dicapai dengan mudah dengan menggunakan pemasang get.osmosis.zone.

<h2 id="official-endpoints" style="font-weight: 700; line-height: 1.25; color: var(--primary-color); letter-spacing: -0.6px; font-size: 1.5rem; border-bottom: 2px solid rgb(234, 234, 234); padding-bottom: 0.3rem; margin-top: -5rem; padding-top: 6.5rem; margin-bottom: 1rem;"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Titik akhir rasmi</font></font></h2>

  | Mainnet | Testnet
-- | -- | --
Rangkaian | Mainnet | Testnet
ID rantai | osmosis-1 | osmo-test-4
Titik akhir GRPC | grpc.osmosis.zone | grpc-test.osmosis.zone
Titik akhir RPC | rpc.osmosis.zon | rpc-test.osmosis.zone
Dokumen RPC | [Swagger](https://rpc-docs.osmosis.zone/)  |[Swagger](https://rpc-docs.osmosis.zone/)
Titik akhir LCD | lcd.osmosis.zone | lcd-test.osmosis.zone
Dokumen LCD | [Swagger](https://lcd.osmosis.zone/swagger/)  | [Swagger](https://lcd.osmosis.zone/swagger/)
Keran | Saya harap 🤑 | [faucet.osmosis.zone](https://faucet.osmosis.zone/)

**URI RPC melalui Contoh HTTP**
```sh
curl https://rpc.osmosis.zone/abci_info?
```
atau hanya buka url [url](https://rpc.osmosis.zone/abci_info?)  pada pelayar anda


**#JSON-RPC 2.0 melalui Contoh HTTP**

```sh
curl --header "Content-Type: application/json" --request POST --data '{"method": "block", "params": ["4261881"], "id": 1}' https://rpc.osmosis.zone:443
```

**#URI LCD melalui contoh HTTP**
```
curl -X GET "https://lcd.osmosis.zone/osmosis/gamm/v1beta1/pools" -H "accept: application/json"
```

atau hanya buka [url](https://lcd.osmosis.zone/osmosis/gamm/v1beta1/pools) ini pada pelayar anda.

**[#](https://docs-osmosis-zone.translate.goog/developing/network/public-endpoints.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#json-rpc-2-0-over-http-example)Pendaftaran Rantaian**<br>
Repo ini mengandungi chain.json dan assetlist.json untuk beberapa rantai berasaskan kosmos-sdk. A chain.json mengandungi data yang memudahkan anda untuk mula berinteraksi dengan nod.

[Pendaftaran Rantaian](https://github.com/cosmos/chain-registry) :https://github.com/cosmos/chain-registry

**PETUA**
Adakah anda tahu terdapat juga pakej NPM yang mengambil data pendaftaran rantaian?
Ketahui lebih lanjut : [https://www.npmjs.com/package/chain-registry ](https://www.npmjs.com/package/chain-registry )

