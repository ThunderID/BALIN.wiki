# model

Model description

name : Product

table : Products

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes |  index id table product price
2. | SKU | varchar(255) | | yes | kode SKu barang
3. | Name | varchar(255) | | yes | nama barang
4. | description | text | | yes |product description
5. | inventory_id | integer(10) | FK : inventory | no | id inventory
6. | product_category_id | integer(10) | FK : product_category | no | id product_category
7. | product_price_id | integer(10) | FK : product_price | no | id product_price
7. | slug | varchar(255) | | yes | product slug
8. | image | varchar(255) | | no | path product's image

# View

View description

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | add product | create_product | admin | entri barang baru
2. | edit product | create_product | admin | edit data barang 
3. | product index | index_product | admin | lihat index data barang 
4. | product show | show_product | admin | lihat detail data barang 

## create_product 

mock up :

--on progress--

Form :

name : form_create_product

### inputs:

No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | input_product_sku | input text | yes | data sku
2. | input_product_name | input text | yes | nama barang
3. | input_description | text arrea | no | item desc

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_courier_submit | button submit | submit form 
2.| button_courier_cancel | button | cancel and back to prev page
3.| button_courier_reset | button | reset all input 

## index_product 

mock up :

--on progress--

### labels :

No.| object name  | desc
--- | --- | --- 
1. | label_product_sku | menampilkan data sku barang
2. | label_product_name | menampiklan nama barang
4. | label_stock | (join table inventory) menampilkan jumlah stock barang
5. | label_price | (join table product_price) menampilkan harga barang

### buttons:

No.| object name  | desc
--- | --- | --- 
1. | detail | lihat detail barang (product show)

## index_product 

mock up :

--on progress--

### labels :

No.| object name  | desc
--- | --- | --- 
1. | label_product_sku | menampilkan data sku barang
2. | label_product_name | menampiklan nama barang
3. | label_product_description | menampilkan deskripsi produk
4. | label_stock | (join table inventory) menampilkan jumlah stock barang
5. | label_price | (join table product_price) menampilkan harga barang
6. | label kategori | (join table category) menampilkan kategori produk
7. | label_sub category | (join table category) menampilkan data kategori (sub kategori)

### buttons:

No.| object name  | desc
--- | --- | --- 
1. | add to cart | [user] tambahkan barang dalam cart
2. | edit | [admin] tombol edit barang 

# Controller

controller name : productController

functions :

No.| name | desc
--- | --- | ---
1. | getCreate | show form_create_product
2. | postStore | update/create product 
3. | getUpdate | show form edit product
4. | getIndex | show index of product
5. | getShow | show detail of product

Note :

Pembedaan antara front end dan backend

using pivot table product_category