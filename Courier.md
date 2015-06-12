#Model
Model description

name : Courier

table : Couriers

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes |  index id table courier
2. | name | varchar(255) |  | yes  |  nama courier
3. | logo | varchar(255) |  | yes  |  logo courier
4. | status | varchar(255) |  | yes  |  status courier aktif atau tidak

#View
View description 

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | add Courier | create_courier | admin | tambah data courier
2. | edit courier | create_courier | admin | edit data courier
3. | lihat courier | index_courier | admin | index data courier

## create_courier

mock up :

--on progress--

Form :

name : form_create_courier

### inputs:
No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | Input_courier_name | input text | yes | nama kurir
2. | Input_courier_logo | input upload image | no | logo kurir
3. | dropdown_status | dropdown_menu | yes | [hanya pada edit (if has Courierid)]. apakah kurir aktif atau tidak.

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_courier_submit | button submit | submit form 
2.| button_courier_cancel | button | cancel and back to prev page
3.| button_courier_reset | button | reset all input

## index_courier

### mock up :
--on progress--

### Labels: 
No.| object name  | desc
--- | --- | --- 
1. | label_courier_name | menampilkan data nama kurir
2. | courier _image | menampilkan logo kurir
3. | label_status | menampilkan status kurir

#Controller

controller name : courierController

functions :

No.| name | desc
--- | --- | ---
1. | getIndex | show all courier data
2. | getCreate | show form_create_courier form
3. | posStore | store data to Couriers
4. | getUpdate | show edit data courier


Note : 
status : saat create baru => di asign dengan nilai aktif.

enum status (toLower) :
a => active
d => disabled