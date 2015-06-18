![backend](https://raw.githubusercontent.com/ThunderID/BALIN/master/Designs/Web%20Menu%20Structure%20-%20backend.png)


filters :

No.| Page | filters
--- | --- | --- 
1. | login | _
1.1. | Profile | (where) id customer
1.2. | edit profile | (where) id customer
1.2 | dashboard | 1. stok => (where) number_of stock = 0
 | | 2. top_selling => (sort) transaction_detail.qty
 | | 3. Latest_transaction => (sort) date
1.3 | barang | _
1.3.1 |  harga index | (sort) date
 | | (sort)SKU
 | | (search) SKU
1.3.1.1 | harga edit| (where) product id => product_price
1.3.1.2 | pasang harga | (where) product id => product_price
1.3.2 | Inventori | (sort) date
 | | (sort)SKU
 | | (sort)name
 | | (search) SKU
 | | (search) Name
1.3.2.1 | tambah stok | (where) product id => inventory
1.3.2.2 | edit stok | (where) product id => inventory
1.3.3 | Kategori | category
1.3.3.1 | tambah | _
1.3.3.2 | edit | (where) category id
1.3.4 | Produk | (sort) name
 | | (sort) date
 | | (sort) price
 | | (search) name
 | | (search) Sku
 | | (search) categories
1.3.4.1 | baru | _
1.3.4.2 | edit | product id
1.3.4.3 | detail | (where) product id
1.3.4.3.1 | edit category | update product category (where) product id
1.4 | Transaksi | _
1.4.1 | lihat | (sort) date
 | | (sort) status
1.4.1.1 | detail | (where) transaction id
1.4.2 |  pembayaran | _
1.4.2.1 | validasi | create payment (where) transaction id
1.4.2.2 | Lihat data | payment index (sort) date
 | | (search) name
 | | (search) account_number
1.4.3 | Transaksi kupon | (where) coupon_code
 | | (cheack balance) coupon_balance
1.4.4 | kredit kupon | create coupon_creadits
1.5 | Pengiriman | _
1.5.1 | kurir | (sort) name
 | | (sort) status
1.5.1.1 | tambah | _
1.5.1.2 | edit | kurir id
1.5.2 | pengiriman barang | (sort) date
 | | (sort) courier name
 | | (search) name 
 | | (search) address
 | | (search) zip_code
1.5.2.1 | detail | (where) shipping id
1.5.2.2 | kirim barang | update shipping (shiping_code & shiping date) => input data pengiriman
1.6 | Pelanggan | _
1.6.1 | Lihat| (sort) join date
 | | (sort) name
 | | (filter) gender
 | | (search) name
1.6.1.1 | detail | (where) customer id
1.6.1.2 | edit | (where) customer id
1.6.1.3 | create| [optional]
1.7 | logout | _

### 1.3.1

Name| desc
--- | --- 
search | sku
sort | date, sku, product name
how much / page | 20
current_page | 1

### 1.3.2

Name| desc
--- | --- 
search | sku, name
sort | date, sku, name
how much / page | 20
current_page | 1

### 1.3.2

Name| desc
--- | --- 
search | name, sku
sort | name, date, price
how much / page | 20
current_page | 1


### 1.4.1

Name| desc
--- | --- 
search | _
sort | status, date
how much / page | 20
current_page | 1


### 1.4.2.2

Name| desc
--- | --- 
search | name, account number
sort | date
how much / page | 20
current_page | 1


### 1.5.1

Name| desc
--- | --- 
search | _
sort | name, status
how much / page | 10
current_page | 1

### 1.5.2

Name| desc
--- | --- 
search | name, address, zip code
sort | date, courier name
how much / page | 20
current_page | 1


### 1.6.1

Name| desc
--- | --- 
search | name, gender
sort | name, join date
how much / page | 20
current_page | 1