#Model

Model description

name : Inventory

table : Inventory

No. | field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes | index id
2. | product_id | integer(10) | FK : Products | yes | id dari produk
3. | number_of_stock | integer | integer | yes | jumlah stok


#View

View description

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | add stock | create_inventory | admin | menambahkan stok barang
2. | edit stok | create_inventory | admin | mengedit stok barang

## create_inventory

mock up :

--on progress--

Form :

name : form_create_inventory

### inputs:
No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | input_product_sku | input text | yes | input kode sku barang untuk mencara data barang yang akan ditambahkan data inventorinya
2. | input_number_of_stock | input number | yes | input jumlah stok barang

No.| object name | object type | desc
--- | --- | --- | --- 
1. | label_nama_product | label | menampilkan nama produk (join ke tabel products)
2. | label_current_stock | label | menampilkan stock barang sekarang
3. | picture_image | image | menampiklan product image
4. | label_sku | label | menampilkan nomer sku barang

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_submit | button submit | submit form 
2.| button_cancel | button | cancel and back to prev page

## index_inventory
No.| object name | object type | desc
--- | --- | --- | --- 
1. | label_nama_product | label | menampilkan nama produk (join ke tabel products)
2. | label_current_stock | label | menampilkan stock barang sekarang
3. | label_sku | label | menampilkan nomer sku barang


#Controller

controller name : inventoryController

functions :

No.| name | desc
--- | --- | ---
1. | getCreate | show form_create_coupon_credit_log
2. | postStore | update/create inventory
3. | getUpdate | show form edit stock


Note : 

pembelian tervalidasi memotong stock sesuai dengan jumlah barang di table transaction_detail

data stock berdasarkan id ditampilkan pada show product

input SKu digunakan untuk mendapatkan product id