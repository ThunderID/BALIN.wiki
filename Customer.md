# Model
Model description

name : customer

table : customers

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10)| UNSIGNED | yes |  index id table customer
2. | name| varchar(255) |  | yes  |  nama customer
3. | email| varchar(255)|  | yes  |  email customer
4. | date_of_birth| date |  | yes  |  tanggal lahir customer
5. | address | text |  | yes  |  alamat customer
6. | gender | varchar(255)|  | yes  |  gender customer
7. | phone| varchar(255)|  | yes  |  phone customer
8. | join_date| date|  | yes  |  join date customer
9. | sso_id | varchar(255)| | no |  sso id 
10. | sso_data | text |  | no |  sso data
11. | sso_type | varchar(255)|  | no |  sso type
12. | password | varchar(255)| | yes |    password customer (hashed)
13. | photo | varchar(255)|  | no |    path dp customer
14. | coupon_code | varchar(255)|  | no |    unique customer's coupon code 
15. | coupon_balance | double |  | no |    customer copun balance
16. | remember_token | varchar(255)|  | no |    remember token
17. | customer_type | integer(1)|  | yes|   admin or user biasa

# View
View description 

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | Sign Up | Create_customer | user,admin | input data pengguna baru ke tabel customer 
2. | Edit profile | Create_customer | user,admin | update data pengguna lama ke tabel customer
3. | Show Profile | Show_customer | user,admin | menampilkan profil pengguna
4. | Customer Data | Index_customer | admin | menampilkan semua data pelanggan

## create_customer

### mock up :
--on progress--

### Form : 
name : form_create_customer

### inputs:
No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | input_customer_name | input text | yes | untuk input nama lengkap customer
2. | input_customer_email | input email | yes | untuk input email customer
3. | input_customer_dob | input text with date mask | yes | untuk input date of birth customer
4. | input_customer_address | input text | yes | untuk input alamat customer (digabung dalam field address)
5. | input_customer_city | input text | yes | untuk input kota customer (digabung dalam field address)
6. | input_customer_province | input text | yes | untuk input provinsi customer (digabung dalam field address)
7. | input_customer_country | input text | yes | untuk input negara customer (digabung dalam field address)
8. | input_customer_zip | input text | yes | untuk input kode pos alamat customer
9. | input_customer_gender | radio | yes | untuk input gender customer
10. | input_customer_phone | input phone| yes | untuk input phone customer
11. | input_customer_password | input password | yes | untuk input password customer
12. | input_customer_confirm_password | input password | yes | untuk input password customer confirm password
13. | input_customer_dp | input image upload| no | untuk input display picture customer
14. | input_customer_type | dropdown | yes (*) | *. admin. untuk edit profil di backend.
### buttons :

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_customer_submit | button submit | submit form 
2.| button_customer_cancel | button | cancel and back to prev page
3.| button_customer_reset | button | reset all input

## show_customer

### mock up :
--on progress--

### Labels: 
No.| object name  | desc
--- | --- | --- 
1. | label_customer_name | menampilkan data nama lengkap customer
2. | label_customer_email | menampilkan data email customer
3. | label_customer_dob | menampilkan data date of birth customer
4. | image_customer_age |menampilkan umur customer
5. | label_customer_address | menampilkan alamat lengkap customer
6. | label_customer_zip | menampilkan data kode pos alamat customer
7. | label_customer_gender | menampilkan data gender customer
8. | label_customer_phone | menampilkan nomer telepon customer
9. | image_customer_dp |menampilkan display picture customer
10. | label_customer_coupon_code | menampilkan coupon code customer
11. | label_customer_coupon_balance | menampilkan balance dalam coupon code customer
12. | label_customer_join_date | menampilkan kapan user mendaftar
13. | label_customer_coupon_balance_reset | menampilkan kapan coupon balance di reset


## index_customer

### mock up :
--on progress--

### Labels: 
No.| object name  | desc
--- | --- | ---
1. | label_customer_name | menampilkan nama customer
2. | label_customer_coupon_code | menampilkan coupon code customer
3. | label_customer_age | menampilkan umur customer
4. | label_customer_coupon_balance | menampilkan customer coupon balance
5. | label_customer_coupon_balance_earned | menampilkan total poin yang didapatkan (join coupon_credit_logs)
6. | label_customer_coupon_balance_spent | menampilkan total poin yang dikeluarkan (join coupon_credit_logs)

# Controller

controller name : customerController

functions :

No.| name | desc
--- | --- | ---
1. | getIndex | show index customer (join with coupon_credit_logs)
2. | getCreate | show create form
3. | postStore| update/create Customer
4. | getShow | show detail customer
5. | getUpdate | show edit customer