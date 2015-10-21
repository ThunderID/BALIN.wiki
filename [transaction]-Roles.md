###transaction Flow
*front end
1. draft | user add barang ke cart | transaksi draft bisa di edit, hapus | update status : waiting
2. waiting | user telah melakukan checkout | transaksi&detail tidak bisa di edit lagi | update status paid, cancel
3. paid | transaksi telah dibayar user dan telah divalidasi |  transaksi&detailtidak bisa di edit, payment tidak bisa edit. | update status shipping
4. shipping | transaksi telah validasi dan telah dilakukan pengiriman (ada nomor resi pengiriman) |   transaksi&detailtidak bisa di edit, shipment tidak bisa di edit | update status delivered
4. delivered | barang telah selesai, transaksi dianggap selesai | transaksi tidak bisa di edit | update status _

*backend
1. create new transaction
- buy
a. save transaction & detail
- sell
a. save as transaction draft
b. cek referral code
c. write transaction date
d. generate transaction number
e. generate transaction uniq number
f. count transaction referral discount
g. count transaction total amount
h. transaction status as waiting

rule: ga boleh edit lagi.
update : paid / cancel.

2. payment
a. insert payment

3. validate transaction
a. sync payment and transaction
b. update status transaction to paid

rule : ga boleh edit lagi
update : shipment.

4. shipment
a. save data shipment
b. update transaction status to shipped

rule : ga boleh edit lagi
update : delivered

5. delivered
a. update status transaction to delivered.

rule : ga boleh edit lagi
update : _
