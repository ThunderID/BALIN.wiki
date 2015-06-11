# Model
Model description

name : product_category

table : product_category

No.| field name | data type | attribute | required | desc
--- | --- | --- | --- | --- | ---
1. | id | integer(10)| UNSIGNED | yes |  index id table product_category
2. | product_id | integer(10)  |FK : product | | index id product
3. | category_id | integer(10)  |FK : category | | index id category

# View

view dilakukan pada product


# Controller

controller name : productCategoryController

functions :

No.| name | desc
--- | --- | ---
1. | postStore | menyimpan data product category

Note :

product_category diakses pada penambahan product (create_product)

show product_Category dilakukan pada show product