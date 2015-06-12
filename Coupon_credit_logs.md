# Model
Model description

name : Coupon_credit_log

table : Coupon_credit_logs

No. | field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes | index id
2. | coupon_code | varchar(255) | FK : customers | yes | informasi coupon code 
3. | name | varchar(255) | | yes | nama transaksi coupon
4. | ammount | double |  | yes | besarnya transaksi
5. | date | date | | yes | tanggal transaksi
6. | expired_date | date | | yes | tanggal transaksi berlaku hingga 

# View
View description

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | credit coupon balance | create_coupon_credit_log |  admin | menambahkan credit balance dari credit code
2. | buy with coupon | create_coupon_credit_log | user, admin | mengurangi credit balance untuk pembelian item
3. | coupon credit logs | index_coupon_credit_log |user,admin |  menampilkan semua log transaksi credit code

## create_coupon_credit_log

### mock up :
--on progress--

### Form : 
name : form_create_coupon_credit_log

### inputs:
No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | input_coupon_code | input text | yes | input coupon code 
2. | input_transaction_name | input text | yes | input nama transaksi
3. | amount | input number | yes | input nilai transaksi
4. | date | input text (date mask) | yes | tanggal transaksi

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_courier_submit | button submit | submit form 
2.| button_courier_cancel | button | cancel and back to prev page
3.| button_courier_reset | button | reset all input

## index_coupon_credit_log

### mock up :
--on progress--

### labels : 

No.| object name  | desc
--- | --- | --- 
1. | customer_name | join cutomers (name) : menampilkan nama customer yang bertransaksi
2. | coupon_code | menampilkan copun code yang digunakan bertransaksi
3. | debet | jumlah debet transaksi (bila nilai transaksi -)
4. | kredit | jumlah debet transaksi (bila nilai transaksi +)
5. | balance | join customers (coupon_balance) : menampilkan nilai balance coupon code sekarang
5. | date | tanggal transaksi
6. | expired_date | tanggal transaksi kadaluarsa

# Controller

controller name : CouponLogController

functions :

No.| name | desc
--- | --- | ---
1. | getIndex | show index coupon credit logs (join with coupon_credit_logs)
2. | getCreate | show form_create_coupon_credit_log
3. | postStore| update/create Customer

Note :
expired_date : akumulasi tahun customer's join date (table customer).

perhitungan expired date :

if ( date < join_date + 1 year ){
 expired_date = join_date + 1 year
}else{ 
 expired_date = ( join_date.month + join_date.day + date.year ) + 1 year
}

perhitungan coupon_balance : semua kredit dengan expired_date > now dikurangi semua debet dengan expired_date > now.

ammount : bernilai (+) untuk kredit , (-) untuk debet

Diakses :
transaksi pembelian barang dengan potongan coupon_code.
