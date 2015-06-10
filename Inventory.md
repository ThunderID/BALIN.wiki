#Model

Model description

name : Inventory

table : Inventory

No. | field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes | index id
2. | product_id | FK : Products | yes | id dari produk
3. | number_of_stock | integer | yes | jumlah stok


#View

View description

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | add stock | create_inventory | admin | menambahkan stok barang
2. | edit stok | create_inventory | admin | mengedit stok barang
3. | lihat stok | index_inventory | admin | menampilkan stok barang

#Controller

controller name : inventoryController

functions :

No.| name | desc
--- | --- | ---
1. | getIndex | show index coupon credit logs (join with coupon_credit_logs)
2. | getCreate | show form_create_coupon_credit_log
3. | postStore | update/create Customer
4. | getUpdate | show form edit stock


Note : 

pembelian tervalidasi memotong stock sesuai dengan jumlah barang di table transaction_detail

data stock berdasarkan id ditampilkan pada show product