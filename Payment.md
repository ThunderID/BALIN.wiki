# Model
Model description

name : payment

table : payments

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10)| UNSIGNED | yes |  index id table payments
2. | bank | varchar (255) | | yes | nama bank
3. | account_number | varchar (255) | | yes | nomor rekening
4. | date | date | | yes | tanggal transfer

# View
View description 

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | validasi pembayaran | payment_create | admin | memasukkan data pembayaran/transfer dan merubah status transaksi
1. | lihat data transfer | payment_index | admin | menampilkan index_payment
2. | detail data transfer | payment_show | admin | menampilkan data show_payment

## create_payment

mock up :

--on progress--

Form :

name : form_create_payment

### inputs:

No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | input_transaction_id | input text | yes | input nomor transaksi
2. | bank | input text | yes | nama bank
3. | name | input text| yes | nama pemilik rekening
4. | account_number | input text | nomor rekening

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_courier_submit | button submit | submit form 


## payment_index 

mock up :

--on progress--

### labels:

No.| object name | object type | desc
--- | --- | --- | --- | ---
1. | lbl_nomer_transaksi | label | nomor transaksi (join table transaksi)
2. | lbl_nama | label | nama poemilik rekening
3. | lbl_bank | label | nama bank
4. | lbl_account_number | label | label nomor rekening
5. | lbl_date | label | tanggal setor

# Controller

controller name : paymentController

functions :

No.| name | desc
--- | --- | ---
1. | getCreate | menampilkan form_create_payment
2. | postStore | store payment data
3. | getIndex | show payment_index
4. | getShow | show payment_show

Note :
