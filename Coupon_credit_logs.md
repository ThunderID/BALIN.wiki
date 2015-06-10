# Model
Model description

name : Coupon_credit_log

table : Coupon_credit_logs

No. | field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes | index id
2. | coupon_code | varchar(255) | FK : customers | yes | informasi coupon code 
3. | name | varchar(255) | | yes | nama transaksi coupon
4. | ammount | | yes | besarnya transaksi
5. | date | date | | yes | tanggal transaksi
6. | expired_date | date | | yes | tanggal transaksi berlaku hingga 

# View
View description
No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | credit coupon balance | create_coupon_credit_log |  admin | menambahkan credit balance dari credit code
2. | buy with coupon | create_coupon_credit_log | user, admin | mengurangi credit balance untuk pembelian item
3. | coupon credit logs | index_coupon_credit_log | menampilkan semua log transaksi credit code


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
4. | date | input text (date mask) | tanggal transaksi

# Controller