# Model
Model description

name : transaction_detail

table : transaction_details

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10)| UNSIGNED | yes |  index id table transaction_details
2. | transaction_id | integer(10) | FK : transaction | yes | data id transaksi
3. | product_id | integer(10) | FK : Product |  yes | data id produk barang
4. | qty | integer | | yes | jumlah barang yang dibeli
5. | price | double | | yes | harga barang satuan saat pembelian


# View
data ditampilkan pada detail transaksi (show_transaction)


# Controller

controller name : trasactionDetailController

functions :

No.| name | desc
--- | --- | ---
1. | postStore | menyimpan data detail transaksi

Note :

pengisian dilakukan dalam form transaksi.

penampilan data dilakukan pada show detail transaksi (show_transaction)
