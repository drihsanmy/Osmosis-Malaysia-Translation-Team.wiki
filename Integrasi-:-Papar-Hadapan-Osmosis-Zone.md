# Papar hadapan Osmosis Zone

## Cara Menambah Aset pada Halaman Aset Osmosis

### Tujuan

Tambahkan aset pada cawangan [Frontier](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis-frontend/tree/frontier) daripada repo [papar hadapan](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis-frontend) Osmosis untuk memaparkan Aset pada halaman Aset di [frontier.osmosis.zone](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://frontier.osmosis.zone/assets)  .

Prosedur ini juga akan menentukan butiran sambungan dompet Keplr untuk disambungkan dengan rantai.

Sila ambil maklum bahawa Osmosis akan menggunakan antara muka papar hadapan alternatif buat sementara waktu untuk menyenaraikan aset yang baharu dan belum disahkan di [frontier.osmosis.zone](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://frontier.osmosis.zone) ; sebaik sahaja kolam yang mengandungi aset telah disenaraikan untuk menerima insentif Perlombongan Kecairan Osmosis, Aset tersebut kemudiannya akan ditambahkan pada laman [app.osmosis.zone](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://app.osmosis.zone/) .<br>

![image](https://i.ibb.co/1bhLSx3/Screen-Shot-2022-03-16-at-8-59-21-AM.png)

### Prasyarat

- Rantaian dan Aset yang didaftarkan pada Pendaftar Rantaian Cosmos
    - Lihat: [Cara mendaftar ke Cosmos Chain Registry](https://docs.osmosis.zone/integrate/registration.html#how-to-register-onto-the-cosmos-chain-registry)
- Aset yang didaftarkan pada Pendaftaran Senarai Aset Osmosis
    - Lihat: [Cara mendaftarkan Aset ke Daftar Senarai Aset Osmosis](https://docs-osmosis-zone.translate.goog/integrate/registration.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#how-to-register-an-asset-onto-the-osmosis-assetlists-registry)
- Rantaian yang didaftarkan pada SLIP173
    - Lihat: [Cara Mendaftar ke SLIP173] (https://docs.osmosis.zone/integrate/registration.html#how-to-register-a-bech32-prefix-onto-slip173)
- Pelbagai tetapan penyampai disediakan untuk menyampaikan paket antara rantai
    - Untuk menyediakan penyampai, lihat [Panduan Penyampaian](https://docs.osmosis.zone/developing/relaying/relay.html)
    - Tidak mahu menyediakan Relayer? Lihat: [Beli penyampai-sebagai-perkhidmatan (RAAS) ](https://docs.osmosis.zone/developing/relaying/relayers.html) 
- Pemindahan token IBC telah disahkan
- Rantaian mempunyai penjelajah blok, sama ada:
	- Mintscan (diutamakan), atau
    - Mana-mana penjelajah Blok lain, cth, Big Dipper, Ping atau penjelajah rantai khusus
- Jambatan yang berfungsi antara Rantaian (sekiranya pemindahan IBC biasa tidak dapat dilakukan)
- Aset yang disenaraikan di CoinGecko (pilihan)
    - Lihat: [Cara untuk mendaftar aset ke CoinGecko](https://docs.osmosis.zone/integrate/registration.html#how-to-enlist-an-asset-onto-coingecko)
- Kolam OSMO yang mencukupi ditambah pada halaman Osmosis Trade (syarat bersama)
    - Lihat: [Cara Menambah Kolam pada Halaman Perdagangan Osmosis ](https://docs.osmosis.zone/integrate/frontend.html#how-to-add-a-pool-to-the-osmosis-trade-page)
- Oracle harga aset ditambahkan pada Zon Osmosis (syarat bersama))
    - Lihat: [ Cara Menentukan Oracle Harga Aset pada Zon Osmosis (CoinGecko)](https://docs.osmosis.zone/integrate/frontend.html#how-to-specify-asset-price-oracle-on-osmosis-zone-coingecko)
    - Lihat: [Cara Menentukan Oracle Harga Aset pada Zon Osmosis (Kolam Kecairan)](https://docs.osmosis.zone/integrate/frontend.html#how-to-specify-asset-price-oracle-on-osmosis-zone-liquidity-pool)

### Keperluan

- Data rantaian:
   - RPC dan REST API
   - ID rantai
   - Jenis syiling BIP44 (slip44)
       - contoh,`coinType: 118`,
awalan bech32
Versi SDK Cosmos
Digunakan untuk menentukan 'ciri' yang mesti dinyatakan
Harga gas
Harga gas yang rendah, purata dan tinggi supaya pengguna boleh sama ada menjimatkan yuran atau mempercepatkan transaksi menggunakan dompet Keplr
Mata wang
Mata wang staking (Maklumat tentang token staking rantai)
Mata wang yuran (Senarai token yuran yang diterima oleh pengesah rantaian), dan
Berdagang mata wang (Semua mata wang yang boleh didagangkan pada rantaian)
Data aset:
Fail Imej Logo Token (kedua-dua .png dan .svg disyorkan)
Nota: Pada masa ini, .png diperlukan untuk dapat dipaparkan pada info.osmosis.zone
Nota: fail imej hendaklah diberi tajuk tepat dengan Simbol token dalam huruf kecil. Cth, untuk 'ATOM', tajuk fail atom.pngdanatom.svg
Denominasi
denominasi minimum syiling
Untuk token IBC biasa:
Ia kelihatan seperti 'ibc/...'
Untuk token CW20:
Denominasi minimum ialahcw20:<CONTRACT ADDRESS>
Juga memerlukan alamat kontrak CW20<>ICS20
Untuk aset yang asalnya asing kepada rantaian pendaftaran:
Denominasi minimum ialah denom 'ibc/...' pada rantaian pendaftaran
Juga memerlukan keseluruhan Laluan Pemindahan IBC dengan denominasi asal
Alias ​​Denominasi Minimum Syiling (denominasi untuk unit token yang terkecil dan tidak boleh dibahagikan (cth, 'uatom'))
Denominasi syiling (denominasi untuk token 'keseluruhan' (cth, 'ATOM'))
Tempat perpuluhan syiling (cth, 'ATOM' boleh dibahagikan kepada mikro-ATOM, oleh itu ia mempunyai 6 tempat perpuluhan--1 ATOM == 1,000,000 uatom)
Data Harga Aset, sama ada:
ID CoinGecko (pilihan, tetapi harus disertakan jika dan apabila ada)
Rujuk Senarai Syiling CoinGecko terkini  (membuka tetingkap baharu), atau
pool:<coin minimal denomination>(alternatif lalai, jika tiada ID CoinGecko wujud lagi)
Alternatif hanya boleh digunakan jika terdapat kumpulan yang boleh diterima dengan aset baharu
Lihat: Cara Menentukan Oracle Harga Aset pada Zon Osmosis (Kolam Kecairan) (membuka tetingkap baharu)
Tetapkan butiran Sambungan IBC:
Saluran sumber (saluran Osmosis ke rantai pendaftaran)
Saluran destinasi (Mendaftarkan saluran rantaian kepada Osmosis)
URL jambatan (hanya jika pemindahan IBC biasa tidak boleh dilakukan)
OSMO yang mencukupi untuk yuran penciptaan kolam (100 OSMO) dan kecairan awal kumpulan OSMO (bernilai USD $1000)
Pemahaman asas tentang GitHub, mengetahui cara membuat garpu, membuat cawangan, melakukan perubahan dan menyerahkan Permintaan Tarik
#Langkah-langkah
Semak Repo Osmosis Frontend  (membuka tetingkap baharu)dokumen:
README.md (membuka tetingkap baharu)
Semak Dokumen Keplr untuk ciri Rantaian Cadangan (membuka tetingkap baharu)
Serahkan cawangan permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
public/assets/tokens/:
Tambah imej logo token
src/config.ts:
Tambahkan Aset keIBCAssetInfos
Pastikan anda memasukkan URL jambatan luaran jika tapak luaran diperlukan untuk menyambung kepada aset ke dan dari Osmosis
Lihat contoh di bawah
Tambahkan Rantaian keEmbedChainInfos: ChainInfoWithExplorer
Sertakan RPC dan REST API yang optimum
Pastikan anda memasukkan jenis syiling
Pastikan anda memasukkan awalan bech32
Pastikan anda memasukkan pegangan, yuran dan mata wang lain
Untuk setiap mata wang, pastikan anda memasukkan Oracle Harga Aset sebagaiCoinGeckoID:
pilih ID CoinGecko sebenar, jika ada
jika tidak, gunakanpool:<coin minimal denom>
Sertakan ciri - 'stargate' -- mesti dinyatakan jika menggunakan Cosmos SDK v0.40+
'ibc-transfer' -- mesti dinyatakan jika pemindahan IBC mengikut piawaian ICS20 telah didayakan pada rantaian
'no-legacy-stdTx' -- mesti dinyatakan jika menggunakan Cosmos SDK v0.43+, tetapi masih disyorkan untuk menentukan, tanpa mengira versi Cosmos SDK
'ibc-go' -- mesti dinyatakan jika menggunakan Cosmos SDK v0.43+ dan import repositori ibc-go
Cth,features: ['stargate', 'ibc-transfer', 'no-legacy-stdTx', 'ibc-go'],
Sertakan langkah harga gas
Sertakan laluan penjelajah rantai
Pilih Mintscan, jika ada
Nota: berhati-hati dan alih keluar sebarang tanda dolar ($) dalam URL, yang mungkin disertakan dalam URL Penjelajah dalam Pendaftaran Rantaian Cosmos
Lihat contoh di bawah
Sahkan deposit dan pengeluaran aset daripada pautan pementasan Cloudflare yang dihasilkan
#Contoh
Contoh config.ts::IBCAssetInfos:

ATOM, token asli daripada Cosmos Hub:
    {
        counterpartyChainId: 'cosmoshub-4',
        sourceChannelId: 'channel-0',
        destChannelId: 'channel-141',
        coinMinimalDenom: 'uatom',
    },
NETA, token CW20 daripada Juno:
Nota: saluran-42 ialah saluran Osmosis kepada Juno untuk aset Juno asli, tetapi saluran-169 ialah saluran Osmosis kepada kontrak CW20<>ICS20 pada Juno ini, yang pada masa ini memuatkan NETA, MARBLE, BLOCK, HOPE, RACOON, dan kemungkinan lain Token CW20 pada masa hadapan
    {
        counterpartyChainId: 'juno-1',
        sourceChannelId: 'channel-169',
        destChannelId: 'channel-47',
        coinMinimalDenom: 'cw20:juno168ctmpyppk90d34p3jjy658zf5a5l3w8wk35wht6ccqj4mr0yv8s4j5awr',
        ics20ContractAddress: 'juno1v4887y83d6g28puzvt8cl0f3cdhd3y6y9mpysnsp3k8krdm7l6jqgm0rkn',
    },
PSTAKE, token ICS20 yang berasal daripada rantaian Jambatan Graviti, dipindahkan melalui rantaian Kegigihan, dan akhirnya datang ke Osmosis (iaitu, tidak terus ke Osmosis dari Jambatan Graviti):
Nota: saluran-38 ialah saluran rantaian Kegigihan ke jambatan Graviti
Nota: gravity0xfB5...006 ialah denominasi Gravity Chain bagi PSTAKE (berasal dari Ethereum)
    {
        counterpartyChainId: 'core-1',
        sourceChannelId: 'channel-4',
        destChannelId: 'channel-6',
        coinMinimalDenom: 'ibc/A6E3AF63B3C906416A9AF7A556C59EA4BD50E617EFFE6299B99700CCB780E444',
        ibcTransferPathDenom: 'transfer/channel-38/gravity0xfB5c6815cA3AC72Ce9F5006869AE67f18bF77006',
    },
INJ, token pertaruhan dan yuran untuk rantaian Injektif. Injektif menggunakan tapak luaran untuk merapatkan token antara Rantaian Injektif dan Osmosis, oleh itu kami menentukan deposit tersuai dan menarik balik penggantian URL:
{
	counterpartyChainId: 'injective-1',
	sourceChannelId: 'channel-122',
	destChannelId: 'channel-8',
	coinMinimalDenom: 'inj',
	depositUrlOverride: 'https://hub.injective.network/bridge/?destination=osmosis&origin=injective&token=inj',
	withdrawUrlOverride: 'https://hub.injective.network/bridge/?destination=injective&origin=osmosis&token=inj',
},
Contoh config.ts::EmbedChainInfos: ChainInfoWithExplorer: - Rantaian Juno, dengan aset asli JUNO disenaraikan sebagai pegangan, yuran dan token mata wang. - Nota: Aset CW20 mempunyai simbol aset yang dilampirkan pada alamat kontrak sebagai coinMinimalDenom.

{
	rpc: 'https://rpc-juno.keplr.app',
	rest: 'https://lcd-juno.keplr.app',
	chainId: 'juno-1',
	chainName: 'Juno',
	stakeCurrency: {
		coinDenom: 'JUNO',
		coinMinimalDenom: 'ujuno',
		coinDecimals: 6,
		coinGeckoId: 'juno-network',
		coinImageUrl: window.location.origin + '/public/assets/tokens/juno.svg',
	},
	bip44: {
		coinType: 118,
	},
	bech32Config: Bech32Address.defaultBech32Config('juno'),
	currencies: [
		{
			coinDenom: 'JUNO',
			coinMinimalDenom: 'ujuno',
			coinDecimals: 6,
			coinGeckoId: 'juno-network',
			coinImageUrl: window.location.origin + '/public/assets/tokens/juno.svg',
		},
		{
			type: 'cw20',
			contractAddress: 'juno168ctmpyppk90d34p3jjy658zf5a5l3w8wk35wht6ccqj4mr0yv8s4j5awr',
			coinDenom: 'NETA',
			coinMinimalDenom: 'cw20:juno168ctmpyppk90d34p3jjy658zf5a5l3w8wk35wht6ccqj4mr0yv8s4j5awr:NETA',
			coinDecimals: 6,
			coinGeckoId: 'neta',
			coinImageUrl: window.location.origin + '/public/assets/tokens/neta.svg',
		},
		{
			type: 'cw20',
			contractAddress: 'juno1g2g7ucurum66d42g8k5twk34yegdq8c82858gz0tq2fc75zy7khssgnhjl',
			coinDenom: 'MARBLE',
			coinMinimalDenom: 'cw20:juno1g2g7ucurum66d42g8k5twk34yegdq8c82858gz0tq2fc75zy7khssgnhjl:MARBLE',
			coinDecimals: 3,
			coinGeckoId: 'pool:marble',
			coinImageUrl: window.location.origin + '/public/assets/tokens/marble.svg',
		},
	],
	feeCurrencies: [
		{
			coinDenom: 'JUNO',
			coinMinimalDenom: 'ujuno',
			coinDecimals: 6,
			coinGeckoId: 'juno-network',
			coinImageUrl: window.location.origin + '/public/assets/tokens/juno.svg',
		},
	],
	gasPriceStep: {
			low: 0,
			average: 0,
			high: 0.035,
	},
	features: ['stargate', 'ibc-transfer'],
	explorerUrlToTx: 'https://www.mintscan.io/juno/txs/{txHash}',
},
#Cara Menambah Kolam pada Halaman Perdagangan Osmosis
#Tujuan
Penghala halaman Perdagangan Zon Osmosis melihat set kumpulan terhad untuk memilih kumpulan 'terbaik' berdasarkan kumpulan atau laluan yang menawarkan harga spot terbaik pada nilai dagangan $0. Ia tidak mengubah mengambil kira yuran slip atau swap semasa penghalaan, jadi adalah penting untuk hanya memasukkan kumpulan dengan yuran swap yang agak rendah (biasanya 0.2-0.3%) dan kecairan yang tinggi. Jika kecairan rendah, maka dagangan bernilai tinggi boleh menghadapi gelinciran yang sangat tinggi, walaupun terdapat laluan gelinciran rendah.

Contohnya, Pool 562 LUNA/UST mempunyai kecairan yang tinggi, tetapi juga dikenakan yuran swap sebanyak 0.535%. Sementara itu, laluan multihop alternatif juga wujud; kumpulan 560 OSMO/UST dan 561 OSMO/LUNA juga mempunyai kecairan yang tinggi, dan kedua-duanya hanya mempunyai yuran swap 0.2%. Oleh kerana multihop dengan (0.2% + 0.2%) = 0.4% jumlah yuran swap dikenakan yuran swap yang lebih rendah daripada Pool 562 (pada 0.535%), multihop lebih diutamakan. Hanya dalam kes yang melampau, kegelinciran melalui multihop lebih tinggi, dan dalam hampir setiap kes, multihop akan menawarkan tawaran yang lebih baik kepada peniaga. Oleh itu, kami tidak memasukkan Pool 562 pada halaman Trade.

#Prasyarat
Semua aset dalam kumpulan telah ditambahkan pada halaman Aset Osmosis (atau syarat bersama)
Lihat: Cara Menambah Aset pada Halaman Aset Osmosis (membuka tetingkap baharu)
Kolam telah dibuat
Lihat: Cara membuat Kolam Kecairan (membuka tetingkap baharu)
Kolam renang boleh diterima
Kriteria untuk kolam yang boleh diterima adalah lebih kurang seperti berikut:
Hanya mengandungi 2 token
Mengandungi Aset Asas biasa (iaitu, OSMO, ATOM atau UST)
pemberat 50/50
0% bayaran keluar
Tiada gabenor masa depan (ditetapkan kepada kosong (""))
0.2-0.3% yuran pertukaran
Kecairan yang mencukupi (sekurang-kurangnya bernilai USD $1000)
#Keperluan
Butiran kolam:
Nombor kolam
Aset kolam
Aset denominasi minimum
Laluan pemindahan IBC aset
Pemahaman asas tentang GitHub, mengetahui cara membuat garpu, membuat cawangan, melakukan perubahan dan menyerahkan Permintaan Tarik
#Langkah-langkah
Semak Repo Osmosis Frontend  (membuka tetingkap baharu)dokumen:
README.md (membuka tetingkap baharu)
Serahkan cawangan permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
src/stores/root.ts:
Tambahkan pasangan aset keGammSwapManager
Pesanan tidak penting
Nota: untuk token CW20, denominasi minimum digunakan. IE, kontrak token asal digunakan, bukan kontrak CW20-ICS20
Nota: untuk token mutlihop IBC, semua butiran pemindahan IBC diperlukan
Lihat contoh di bawah
#Contoh
Kolam 1:
Kumpulan ini akan dipertimbangkan oleh penghala apabila berdagang antara OSMO dan ATOM
{
	poolId: '1',
	currencies: [
		{
			coinMinimalDenom: DenomHelper.ibcDenom([{ portId: 'transfer', channelId: 'channel-0' }], 'uatom'),
			coinDenom: 'ATOM',
			coinDecimals: 6,
		},
		{
			coinMinimalDenom: 'uosmo',
			coinDenom: 'OSMO',
			coinDecimals: 6,
		},
	],
},
Kolam 631:
Kumpulan ini akan dipertimbangkan oleh penghala apabila berdagang antara OSMO dan NETA, token CW20 asing
{
	poolId: '631',
	currencies: [
		{
			coinMinimalDenom: DenomHelper.ibcDenom(
				[{ portId: 'transfer', channelId: 'channel-169' }],
				'cw20:juno168ctmpyppk90d34p3jjy658zf5a5l3w8wk35wht6ccqj4mr0yv8s4j5awr'
			),
			coinDenom: 'NETA',
			coinDecimals: 6,
		},
		{
			coinMinimalDenom: 'uosmo',
			coinDenom: 'OSMO',
			coinDecimals: 6,
		},
	],
},
Kolam 648:
Kumpulan ini akan dipertimbangkan oleh penghala apabila berdagang antara OSMO dan PSTAKE, token IBC-multihop
{
	poolId: '648',
	currencies: [
		{
			coinMinimalDenom: DenomHelper.ibcDenom(
				[
					{ portId: 'transfer', channelId: 'channel-4' },
					{ portId: 'transfer', channelId: 'channel-38' },
				],
				'gravity0xfB5c6815cA3AC72Ce9F5006869AE67f18bF77006'
			),
			coinDenom: 'PSTAKE',
			coinDecimals: 18,
		},
		{
			coinMinimalDenom: 'uosmo',
			coinDenom: 'OSMO',
			coinDecimals: 6,
		},
	],
},
#Cara Menentukan Oracle Harga Aset pada Zon Osmosis (Kolam Kecairan)
#Tujuan
Prosedur ini akan menyediakan mekanisme penetapan harga aset lalai untuk aset menunjukkan harganya di seluruh Zon Osmosis. Jika suapan Harga CoinGecko wujud, pilih untuk menggunakannya (Lihat: Cara Menentukan Oracle Harga Aset pada Zon Osmosis (CoinGecko)  (membuka tetingkap baharu)). Mekanisme penetapan harga ini berfungsi dengan mengambil harga spot semasa aset daripada kumpulan dengan Aset pada harga yang diketahui. Sebagai contoh, kita mungkin tidak mengetahui harga syiling Foo secara langsung, tetapi kita boleh mengandaikan ia adalah harga, katakan, $2.00 dengan melihat bahawa ia didagangkan pada 1 FOO setiap 2 UST dalam kumpulan FOO/UST.

#Pra-syarat
Aset berada dalam Kolam
Lihat: Cara membuat Kolam Kecairan (membuka tetingkap baharu)
Kolam yang mengandungi Aset boleh diterima
Kriteria untuk kumpulan 'boleh diterima' adalah kira- kira seperti berikut:
Hanya mengandungi 2 token
Mengandungi Aset Asas biasa (iaitu, OSMO, ATOM atau UST)
pemberat 50/50
0% bayaran keluar
Tiada gabenor masa depan (ditetapkan kepada kosong (""))
0.2-0.3% yuran pertukaran
Kecairan yang mencukupi (sekurang-kurangnya bernilai USD $1000)
#Keperluan
Butiran kolam
Nombor (ID Kolam)
Aset
denominasi minimum syiling
saluran sumber (jika Aset asing)
Pemahaman asas tentang GitHub, mengetahui cara membuat garpu, membuat cawangan, melakukan perubahan dan menyerahkan Permintaan Tarik
#Langkah-langkah
Semak Repo Osmosis Frontend  (membuka tetingkap baharu)dokumen:
README.md (membuka tetingkap baharu)
Serahkan cawangan permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
src/stores/root.ts
Nyatakan kolam di bawahRootStore::constructor::priceStore::queriesStore
alternativeCoinId: 'pool:<minimal coin denom>'
poolID: '<pool number>',
spotPriceSourceDenom: <asset of known price::coin minimal denomination>
spotPriceDestDenom: <asset of unknown price::coin minimal denomination>
destCoinId: 'osmosis'
Lihat contoh di bawah
src/config.ts
Tambahkan Id syiling alternatif di bawah setiap spesifikasi Aset dalamEmbedChainInfos: ChainInfoWithExplorer
Cth,coinGeckoId: 'pool:ugraviton'
Ambil perhatian bahawa banyak aset disenaraikan sebagai mata wang yang dipertaruhkan, mata wang pembayaran yuran dan sebagai mata wang dagangan untuk rantaian; Id syiling hendaklah ditambahkan pada setiap penyenaraian aset
Lihat contoh di bawah
#Contoh
Kolam 1:
{
	alternativeCoinId: 'pool:uosmo',
	poolId: '1',
	spotPriceSourceDenom: 'uosmo',
	spotPriceDestDenom: DenomHelper.ibcDenom([{ portId: 'transfer', channelId: 'channel-0' }], 'uatom'),
	destCoinId: 'cosmos',
},
Kolam 631:
Kolam ini mengandungi token CW20 asing. Perhatikan cara cw20:awalan alamat kontrak.
{
	alternativeCoinId: 'pool:neta',
	poolId: '631',
	spotPriceSourceDenom: DenomHelper.ibcDenom(
		[{ portId: 'transfer', channelId: 'channel-169' }],
		'cw20:juno168ctmpyppk90d34p3jjy658zf5a5l3w8wk35wht6ccqj4mr0yv8s4j5awr'
	),
	spotPriceDestDenom: 'uosmo',
	destCoinId: 'osmosis',
},
Kolam 648:
Kolam ini mengandungi token IBC-multihop. Perhatikan bagaimana semua laluan pemindahan disertakan.
{
	alternativeCoinId: 'pool:pstake',
	poolId: '648',
	spotPriceSourceDenom: DenomHelper.ibcDenom(
		[
			{ portId: 'transfer', channelId: 'channel-4' },
			{ portId: 'transfer', channelId: 'channel-38' },
		],
		'gravity0xfB5c6815cA3AC72Ce9F5006869AE67f18bF77006'
	),
	spotPriceDestDenom: 'uosmo',
	destCoinId: 'osmosis',
},
Contoh config.ts::EmbedChainInfos: ChainInfoWithExplorer:

Maklumat rantaian Umee:
Perhatikan yang coinGeckoId: 'pool:uumee',dinyatakan tiga kali, sekali di bawah setiap penyenaraian mata wang
Nota: sebaik sahaja UMEE mendapat penyenaraian dan suapan harga langsung di CoinGecko, nilai di sini kemudiannya harus digantikan dengan CoinGeckoID, cth,coingGeckoId: 'umee'
{
	rpc: 'https://rpc.aphrodite.main.network.umee.cc',
	rest: 'https://api.aphrodite.main.network.umee.cc',
	chainId: 'umee-1',
	chainName: 'Umee',
	stakeCurrency: {
		coinDenom: 'UMEE',
		coinMinimalDenom: 'uumee',
		coinDecimals: 6,
		coinGeckoId: 'pool:uumee',
		coinImageUrl: window.location.origin + '/public/assets/tokens/umee.png',
	},
	bip44: {
		coinType: 118,
	},
	bech32Config: Bech32Address.defaultBech32Config('umee'),
	currencies: [
		{
			coinDenom: 'UMEE',
			coinMinimalDenom: 'uumee',
			coinDecimals: 6,
			coinGeckoId: 'pool:uumee',
			coinImageUrl: window.location.origin + '/public/assets/tokens/umee.png',
		},
	],
	feeCurrencies: [
		{
			coinDenom: 'UMEE',
			coinMinimalDenom: 'uumee',
			coinDecimals: 6,
			coinGeckoId: 'pool:uumee',
			coinImageUrl: window.location.origin + '/public/assets/tokens/umee.png',
		},
	],
	features: ['stargate', 'ibc-transfer', 'no-legacy-stdTx'],
	explorerUrlToTx: 'https://www.mintscan.io/umee/txs/{txHash}',
},
#Cara Menentukan Oracle Harga Aset pada Zon Osmosis (CoinGecko)
#Tujuan
Prosedur ini akan mengemas kini oracle harga untuk aset itu untuk menggunakan nilai CoinGecko untuk paparan di Zon Osmosis. Ini lebih disukai daripada mekanisme oracle harga lalai. Jika tiada suapan harga CoinGecko untuk aset tersebut, kami masih boleh menggunakan kaedah alternatif (Lihat: Cara Menentukan Harga Aset Oracle pada Zon Osmosis (Kolam Kecairan)  (membuka tetingkap baharu)).

#Pra-syarat
Aset telah ditambahkan pada halaman Aset Osmosis
Lihat: Cara Menambah Aset pada Halaman Aset Osmosis (membuka tetingkap baharu)
Aset yang disenaraikan di CoinGecko (pilihan)
Lihat: Cara untuk mendapatkan aset ke CoinGecko (membuka tetingkap baharu)
Aset mempunyai suapan harga yang berfungsi pada CoinGecko
#Keperluan
ID CoinGecko Aset
Rujuk [Senarai Syiling CoinGecko terkini (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://api.coingecko.com/api/v3/coins/list)
Pemahaman asas tentang GitHub, mengetahui cara membuat garpu, membuat cawangan, melakukan perubahan dan menyerahkan Permintaan Tarik
#Langkah-langkah
Semak Repo Osmosis Frontend  (membuka tetingkap baharu)dokumen:
README.md (membuka tetingkap baharu)
Serahkan cawangan permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
src/config.ts
Tambahkan ID CoinGecko aset di bawah setiap spesifikasi Aset dalamEmbedChainInfos: ChainInfoWithExplorer
Cth,coinGeckoId: 'juno-network'
Ambil perhatian bahawa banyak aset disenaraikan sebagai mata wang yang dipertaruhkan, mata wang pembayaran yuran dan sebagai mata wang dagangan untuk rantaian; Id syiling hendaklah ditambahkan pada setiap penyenaraian aset
Lihat contoh di bawah
#Contoh
{
	rpc: 'https://rpc-juno.keplr.app',
	rest: 'https://lcd-juno.keplr.app',
	chainId: 'juno-1',
	chainName: 'Juno',
	stakeCurrency: {
		coinDenom: 'JUNO',
		coinMinimalDenom: 'ujuno',
		coinDecimals: 6,
		coinGeckoId: 'juno-network',
		coinImageUrl: window.location.origin + '/public/assets/tokens/juno.svg',
	},
	bip44: {
		coinType: 118,
	},
	bech32Config: Bech32Address.defaultBech32Config('juno'),
	currencies: [
		{
			coinDenom: 'JUNO',
			coinMinimalDenom: 'ujuno',
			coinDecimals: 6,
			coinGeckoId: 'juno-network',
			coinImageUrl: window.location.origin + '/public/assets/tokens/juno.svg',
		},
		{
			type: 'cw20',
			contractAddress: 'juno168ctmpyppk90d34p3jjy658zf5a5l3w8wk35wht6ccqj4mr0yv8s4j5awr',
			coinDenom: 'NETA',
			coinMinimalDenom: 'cw20:juno168ctmpyppk90d34p3jjy658zf5a5l3w8wk35wht6ccqj4mr0yv8s4j5awr:NETA',
			coinDecimals: 6,
			coinGeckoId: 'neta',
			coinImageUrl: window.location.origin + '/public/assets/tokens/neta.svg',
		},
		{
			type: 'cw20',
			contractAddress: 'juno1g2g7ucurum66d42g8k5twk34yegdq8c82858gz0tq2fc75zy7khssgnhjl',
			coinDenom: 'MARBLE',
			coinMinimalDenom: 'cw20:juno1g2g7ucurum66d42g8k5twk34yegdq8c82858gz0tq2fc75zy7khssgnhjl:MARBLE',
			coinDecimals: 3,
			coinGeckoId: 'pool:marble',
			coinImageUrl: window.location.origin + '/public/assets/tokens/marble.svg',
		},
	],
	feeCurrencies: [
		{
			coinDenom: 'JUNO',
			coinMinimalDenom: 'ujuno',
			coinDecimals: 6,
			coinGeckoId: 'juno-network',
			coinImageUrl: window.location.origin + '/public/assets/tokens/juno.svg',
		},
	],
	features: ['stargate', 'ibc-transfer'],
	explorerUrlToTx: 'https://www.mintscan.io/juno/txs/{txHash}',
},
#Cara Menambah Tolok Insentif Luaran pada Halaman Kolam Osmosis
#Tujuan
Projek tanpa kebenaran boleh menambah tolok insentif luaran untuk kedudukan LP terikat. Untuk mengetahui lebih lanjut mengenai Insentif Perlombongan Kecairan luaran, lihat Insentif Perlombongan Kecairan: Insentif Luaran  (membuka tetingkap baharu).

Prosedur ini mengarahkan cara untuk memaparkan tolok insentif tersebut pada halaman kolam sebagai ganjaran tambahan. Ditunjukkan di bawah ialah contoh insentif luaran yang ditambahkan pada kumpulan CHEQ / OSMO.

imej

#Pra-syarat
Aset telah ditambahkan pada halaman Aset Zon Osmosis
Lihat: Cara Menambah Aset pada halaman Aset Osmosis (membuka tetingkap baharu)
Kolam telah dibuat
Lihat: Cara Membuat Kolam Kecairan (membuka tetingkap baharu)
Tolok Insentif Luaran telah dibuat
Lihat: Cara Menambah Tolok Insentif Luaran pada Kolam Kecairan (membuka tetingkap baharu)
#Keperluan
Butiran Tolok Insentif Luaran:
ID Tolok
Denominasi Token yang Diedarkan (cth, 'ibc/...')
Nombor Kolam
Pemahaman asas tentang GitHub, mengetahui cara membuat garpu, membuat cawangan, melakukan perubahan dan menyerahkan Permintaan Tarik
[#](https://docs-osmosis-zone.translate.goog/integrate/frontend.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#steps)Langkah-langkah
Semak Repo Osmosis Frontend  (membuka tetingkap baharu)dokumen:
[README.md (membuka tetingkap baharu)](https://translate.google.com/website?sl=auto&tl=ms&hl=en-US&client=webapp&u=https://github.com/osmosis-labs/osmosis-frontend/blob/master/README.md)
Serahkan cawangan permintaan tarik dengan perubahan yang diperlukan kepada yang berikut:
src/config.ts
Tambahkan Nombor Kolam di bawah LockupAbledPoolIdsdengan truenilai
Cth,'602': true,
Langkah ini membenarkan pengguna mengikat GAMM kumpulan ini untuk tempoh ikatan
Tambah bekas untuk kolam di bawahExtraGaugeInPool
Cth,'602': []
Dalam bekas kolam, tambahkan Tolok Insentif Luaran
Bagi setiap Tolok Insentif Luaran, sertakan:
ID Tolok, dan
Denominasi Token yang Diedarkan
(mestilah denominasi 'ibc/...')
Cth,{ gaugeId: '2127', denom: 'ibc/7A08C6F11EF0F59EB841B9F788A87EC9F2361C7D9703157EC13D940DC53031FA', },
Lihat contoh di bawah
[#](https://docs-osmosis-zone.translate.goog/integrate/frontend.html?_x_tr_sl=auto&_x_tr_tl=ms&_x_tr_hl=en-US&_x_tr_pto=wapp#examples)Contoh
Contoh Insentif Luaran Cheq untuk kumpulan #602, di bawah config.ts::ExtraGaugeInPool:

	'602': [
		{
			gaugeId: '2127',
			denom: 'ibc/7A08C6F11EF0F59EB841B9F788A87EC9F2361C7D9703157EC13D940DC53031FA',
		},
		{
			gaugeId: '2128',
			denom: 'ibc/7A08C6F11EF0F59EB841B9F788A87EC9F2361C7D9703157EC13D940DC53031FA',
		},
	],