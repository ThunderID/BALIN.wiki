# Model
Model description

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10)| UNSIGNED | yes |  index id table customer
2. | name| varchar(255) |  | yes  |  nama customer
3. | email| varchar(255)|  | yes  |  email customer
4. | date_of_birth| date |  | yes  |  tanggal lahir customer
5. | address | text |  | yes  |  alamat customer
6. | gender | varchar(255)|  | yes  |  gender customer
7. | sso_id | varchar(255)| | no |  sso id 
8. | sso_data | text |  | no |  sso data
9. | sso_type | varchar(255)|  | no |  sso type
10. | password | varchar(255)| | yes |    password customer (hashed)
11. | photo | varchar(255)|  | no |    path dp customer
12. | coupon_code | varchar(255)|  | no |    unique customer's coupon code 
13. | coupon_balance | double |  | no |    customer copun balance
14. | remember_token | varchar(255)|  | no |    remember token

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
8. | input_customer_gender | radio | yes | untuk input gender customer
9. | input_customer_zip | input text | yes | untuk input kode pos alamat customer
10. | input_customer_password | input password | yes | untuk input password customer
11. | input_customer_confirm_password | input password | yes | untuk input password customer confirm password
12. | input_customer_dp | input image upload| no | untuk input display picture customer
### buttons :

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_customer_submit | button submit | submit form 
2.| button_customer_cancel | button | cancel and back to prev page
3.| button_customer_reset | button | reset all input