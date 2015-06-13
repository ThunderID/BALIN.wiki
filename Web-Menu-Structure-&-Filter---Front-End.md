![menu](https://raw.githubusercontent.com/ThunderID/BALIN/master/Designs/Web%20Menu%20Structure%20-%20frontend.png)


Keterangan:

No.| Page | filters
--- | --- | --- 
1. | home | _
1.1 | login | _
1.1.1 | Profile | 1. (where) ID customer
1.1.2 | Coupon details | 1. (where) coupon_code 
 | | 2. (sort) date
 | | 3. (sort) expired date
1.1.3 | Cart | 1. (where) ID customer
 | | 2. (where) transaction id
 | | 3. (sort) product name
 | | 4. (sort) product price
1.1.4 | checkout | _
1.1.5 | transaction | 1. (where) ID Customer
 | | 2. (sort) date
1.1.6 | transaction detail | 1. (where) ID Customer
 | | 2. (where) transaction id
2. | product | 1. (sort) date
 | | 2. (sort) price
 | | 3. (sort) name
 | | 4. (search) name
 | | 5. (search) category
3. | product detail | _
4. | why join | _
5. | logout | _


### 1.1.2 
name | desc
--- | --- 
search | _
sort | date, expired date
how much / page | 20
current_page | 1


### 1.1.3 
name | desc
--- | --- 
search | _
sort | price, name
how much / page | 10
current_page | 1

### 1.1.5
name | desc
--- | --- 
search | _
sort | date
how much / page | 20
current_page | 1


### 2
name | desc
--- | --- 
search | name, category
sort | date, name, price
how much / page | 9
current_page | 1