#Models

Model description

name : Product_price

table : Product_price

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes |  index id table product price
2. | product_id | integer(10) | FK : Products | yes | id product 
3. | price | double | | yes | harga barang
4. | promo_price | double | | no | harga promo
5. | start_date | date | | yes | tanggal mulai berlaku
6. | end_date | date | | yes | tanggal_berakhir

#View

View description

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | tambah harga | create_product_price | admin | membuat harga baru
2. | edit harga | create_product_price | admin | merubah harga

## create_inventory

mock up :

--on progress--

Form :

name : form_create_product_price

### inputs:

No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | Input_sku | input text | yes | input sku barang
2. | Price | input number | yes | harga barang
3. | Promo_price | input number | yes | harga promo barang
4. | start_date| input date| yes | tanggal berlaku
5. | end_date| input date| yes | tanggal berakhir

No.| object name | object type | desc
--- | --- | --- | --- 
1. | label_nama_product | label | menampilkan nama produk (join ke tabel products)
2. | label_current_price | label | menampilkan harga barang sekarang
3. | label_current_promo_price | label | menampilkan harga promo sekarang
4. | picture_image | image | menampiklan product image
5. | label_sku | label | menampilkan nomer sku barang

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_courier_submit | button submit | submit form 
2.| button_courier_cancel | button | cancel and back to prev page


#Controller

controller name : priceController

functions :

No.| name | desc
--- | --- | ---
1. | getCreate | show form_create_product_price
2. | postStore | update/create product price
3. | getUpdate | show form edit product price

Note :

product_price detail detampilkan di product detail.

Input SKU digunakan untuk mendapatkan product_id