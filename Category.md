#Model

Model description

name : Category

table : categories

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10) | UNSIGNED | yes |  index id table product price
2. | Name | Varchar (255) | | yes | nama katagori
3. | path | varchar (255) | | yes | path katagori
4. | parent_id | integer(10) | | yes | parent id

#View

View description

No.| Page name | View name | acl | desc
--- | --- | --- | --- | ---
1. | tambah katagori | create_category | admin | buat kategori baru
2. | edit kategori | create_category | admin | edit kategori
3. | lihat kategori | index_category | admin | lihat kategori

## create_category

mock up :

--on progress--

Form :

name : form_create_category

### inputs:

No.| object name | object type | required| desc
--- | --- | --- | --- | ---
1. | input_parent | input text (multiple tag) | no | cari parent kategori
2. | input_value | input text (multiple tag) | yes | node name 

No.| object name | object type | desc
--- | --- | --- | --- | ---
1.| button_courier_submit | button submit | submit form 
2.| button_courier_cancel | button | cancel and back to prev page

## index_category

mock up :

--on progress--

### labels:

No.| object name | object type | desc
--- | --- | --- | --- | ---
1. | label_category  | label | show nama kategori
2. | label_subCategory | label (tags) | show nama dari sub category

#Controller
controller name : priceController

functions :

No.| name | desc
--- | --- | ---
1. | getCreate | show form_create_category
2. | postStore | update/create product categories
3. | getUpdate | show form edit product categories
4. | getIndex | show index of categories