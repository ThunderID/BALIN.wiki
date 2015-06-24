# Model
Model description

name : transaction

table : transactions

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10)| UNSIGNED | yes |  index id table transactions
2. | customer_id | integer(10) | FK : customers | yes | id customer
3. | trasaction_date | date | | yes | tanggal transaksi
4. | coupon_code | varchar(255) |  | no | data dari tabel customer
5. | unique_number | integer (4) | | yes | nomor unik untuk kode transaksi
6. | shipping_cost | double |  | yes | biaya pengiriman
7. | total_payment | double | | yes | total biaya transaksi 
8. | shipping_id | integer(10) | FK : shipping | yes | id pengiriman barang (tabel shipping)
9. | payment_id | integer(10) | FK : payment | yes | id pembayaran (table payment)
10. | transaction_detail_id | integer(10) | FK : transaction_detail | yes | id detail transaksi (table transaction_detail)
11. | customer_name | varchar(255) |  | yes | data nama customer (from table customer)

# View
View description 

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | checkout page | create_trasaction | user | halaman pembelian barang (checkout)
2. | lihat transaksi | index_transaction | admin | halaman index transaction
3. | detail transaksi | show_transaction | admin | halaman show transaction

## create_trasaction 

mock up :

--on progress--

Form :

name : form_create_transaction

### inputs:

No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | input_voucher | radio | no | radio utk memilih "use coupon code" atau "use point reward". 
2. | input_voucher_value | input number | yes | inputan jumlah balance coupon_code yang dipakai
3. | input_shipping_courier | radio | yes | radio untuk memilih jasa courier yg dipilih
4. | input_shipping_name | input text | yes | nama penerima barang
5. | input_shipping_address | input text | yes | alamat barang dikirim
6. | input_shipping_city | input text | yes | kota barang dikirim
7. | input_shipping_province | input text | yes | provinsi barang dikirim
8. | input_shipping_country | input text | yes | negara barang dikirm
9. | input_shipping_phone | input phone | yes | nomer telepon tujuan


### labels:

No.| object name | object type |  desc
--- | --- | --- | --- | ---
1. | label_transaction_date | label | menampilkan tanggal transaksi (now)
2. | label_shipping_address | label | menampilkan shipping address
3. | label_total_payment | label | menampilkan jumlah total yg harus dibayar
4. | label_detail_payment | label | menampilkan data detail biaya transaksi
5. | label_item | label |menampilkan daftar barang yang dibeli 
6. | label_item_qty | label | menampilkan jumlah item yang dibeli
7. | label_reward_point | label | menampilkan balance coupon_code dari customer
8. | label_shipping_cost | label | menampilkan data biaya pengirman (Connect API)

### buttons:

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_place_order| button submit | submit form 
2.| button_cancel | button | cancel and back to prev page



## index_trasaction 

mock up :

--on progress--

### labels:

No.| object name | object type |  desc
--- | --- | --- | --- | ---
1. | label_date | label | tanggal transaksi
2. | label_nomor_transaksi | label | transaction_id 
3. | label_nama_customer | label | nama customer
4. | label_total_payment | label | jumlah payment
5. | label_status | label | status transaksi

### buttons:

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_detail| button | show transaction detail

## show_trasaction 

mock up :

--on progress--

### labels:

No.| object name | object type |  desc
--- | --- | --- | --- | ---
1. | label_date | label | tanggal transaksi
2. | label_nomor_transaksi | label | transaction_id 
3. | label_nama_customer | label | nama customer
4. | label_total_payment | label | jumlah payment
5. | label_status | label | status transaksi
6. | label_transaction_detail |label (collection) | menampilkan data transaction_detail
7. | label_payment_detail |label (collection) | menampilkan data payment (if any)
8. | label_shipping_detail |label (collection) | menampilkan data shipping


### buttons:

No.| object name | object type | desc
--- | --- | --- | --- | ---
1. | buton_validate_transaction | button | memvalidasi transaksi => isi table payment


# Controller

controller name : trasactionController

functions :

No.| name | desc
--- | --- | ---
1. | getIndex | show all transaction data
2. | getCreate | show form_create_transactionr form
3. | posStore | store data to transaction 

Note :

status enumerator :

[0] cancel
[1] pending => masih di cart
[2] waiting for payment => sudah di checkout
[3] processing => pembayaran telah divalidasi dan akan dikirm
[4] shipping => pengiriman => punya kode dan tanggal pengiriman
[5] delivered
