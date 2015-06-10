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
3. | 

#Controller