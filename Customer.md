# Views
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
9. | input_customer_password | input password | yes | untuk input password customer
9. | input_customer_confirm_password | input password | yes | untuk input password customer confirm password

### buttons :

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_customer_submit | button submit | submit form 
2.| button_customer_cancel | button | cancel and back to prev page
3.| button_customer_reset | button | reset all input