# Model
Model description

name : shipping

table : shipping

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10)| UNSIGNED | yes |  index id table shipping
2. | name | varchar (255) | | yes | nama penerima barang
3. | courier_id | integer(10)| FK : courier | yes | id courier
4. | shipping_code | varchar (255) | | no | kode pengiriman barang (dari courier)
5. | shipping_address | text | | yes | alamat pengiriman barang
6. | zip_code | varchar (255) | | Yes | kode pos alamat pengiriman barang
7. | phone | varchar (255) | | yes |nomor telepon penerima barang
8. | shipping_date | date | | no | tanggal pengiriman barang

# View
View description 

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---


# Controller

controller name : shippingController

functions :

No.| name | desc
--- | --- | ---


Note :