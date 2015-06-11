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
1. | lihat data pengiriman | index_shipping | admin | menampilkan data index shipping
2. | detail data pengiriman | show_shipping | admin | menampikan data show shipping

## index_shipping 

mock up :

--on progress--

### labels:

No.| object name | object type | desc
--- | --- | --- | --- | ---
1. | lbl_shipping_id | label | sebagai nomor data : shipping_id
2. | lbl_courier_name | label | nama courier (join couriers)
3. | lbl_shipping_code | label | labelkode pengiriman (no resi pengiriman dari courier)
4. | lbl_shipping_date | label| tanggal pengiriman data


## show_shipping 

mock up :

--on progress--

### labels:

No.| object name | object type | desc
--- | --- | --- | --- | ---
1. | lbl_shipping_id | label | sebagai nomor data : shipping_id
2. | lbl_courier_name | label | nama courier (join couriers)
3. | lbl_shipping_code | label | labelkode pengiriman (no resi pengiriman dari courier)
4. | lbl_shipping_date | label| tanggal pengiriman data
5. | lbl_shipping_phone | label | no telpon penerima barang
6. | lbl_shipping_zip_code | label | kode pos tujuan
7. | lbl_shipping_address | label | alamat pengiriman


# Controller

controller name : shippingController

functions :

No.| name | desc
--- | --- | ---
1. | postStore | memasukkan data. (dari data transaksi)
2. | getIndex | show index shipping
3. | getShow | show shiping detail 

Note :

untuk input shipping dilakukan bersamaan pengisian form check out (pemilihan lokasi pengiriman, jasa kurir yang dipilih)

