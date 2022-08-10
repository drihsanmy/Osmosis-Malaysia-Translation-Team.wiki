Contoh ini mencipta titisan tunggal dalam Digital ocean yang:

* menjalankan binari osmosisd terkini
* menyegerakkan keadaan secara automatik daripada cekupan skrin yang dipangkas
[#](https://docs-osmosis-zone.translate.goog/infra/do/single-rpc.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#usage)

**Penggunaan**
[#](https://docs-osmosis-zone.translate.goog/infra/do/single-rpc.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#create-digitalocean-api-token)

**Cipta Token API DigitalOcean**
1. Dapatkan token API dari [sini](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://cloud.digitalocean.com/account/api)
2. Eksport token ke pembolehubah persekitaran. Jangan kongsi token ini kerana ia memberikan akses kepada konsol anda.

``bash
export DIGITALOCEAN_TOKEN="your_personal_access_token"
```

**[#](https://docs-osmosis-zone.translate.goog/infra/do/single-rpc.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#create-infrastructure)Cipta infrastruktur**

1.Mulakan terraform:
```bash
make init
```

2. Buat rancangan:
```bash
make plan
```

3. Periksa pelan dan kemudian gunakan infrastruktur:
```bash
make apply
```

4. Dapatkan arahan ssh:
```bash
terraform output --raw  ssh_help 
```

Output yang dijangkakan:

```bash
Get ssh key:
terraform output --raw private_key > droplet.key && chmod 600 droplet.key

Connect to the instancs:

ssh root@<IP> -i droplet.key
```

5. Ikut arahan untuk ssh ke dalam titisan:
```bash
terraform output --raw private_key > droplet.key && chmod 600 droplet.key

ssh root@<IP> -i droplet.key # <IP> will be the actual ip of the droplet
```

Nod dikonfigurasikan untuk menerima trafik ke port `22` dari mana-mana sahaja yang biasanya tidak disyorkan untuk persediaan pengeluaran.

Sila sediakan peraturan firewall mengikut keperluan anda.

6. Tunggu nod dimulakan. Titisan dimulakan melalui [pemasang osmosis](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis-installer) yang memasang pakej yang diperlukan dan statesync nod. Anda boleh mengikuti proses dengan:

```bash
tail -f /var/log/cloud-init-output.log
```

7. Main-main dengan nod osmosis anda!
[#](https://docs-osmosis-zone.translate.goog/infra/do/single-rpc.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#get-started-in-digitalocean)

Dapatkan kredit $100 selama 60 hari melalui pautan [kami](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://www.digitalocean.com/?refcode%3Df6e2bb0e0af7%26utm_campaign%3DReferral_Invite%26utm_medium%3DReferral_Program%26utm_source%3Dbadge) kami