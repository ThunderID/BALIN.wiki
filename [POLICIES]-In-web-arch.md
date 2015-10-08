### Transaction type : 
* Sell : did by user
* Buy : did by BALIN

### Point Log type : 
* Debit : + point for user 
* Credit : - point from user

### Price :
* Promo price displayed as price has been cut off discount. 

### Stock :
* Current stock : describe as displayed stock
* on hold stock : stock added to customer cart and waiting for payment
* reserved stock : stock has been paid and waiting to be ship

### Formulas :
* transaction amount = sum((price - discount) * quantity) - (referral_discount* (sum((price - discount) * quantity))) + shipping cost
* transaction detail discount = current price - current promo price

### Transaction sequence:
* draft : save to cart
* checkout
* get payment : payment method
* validating: validating transaction (payment has been accepted)
* shipping
* delivered

### status
* draft : can be edited (add or remove product / product qty) | expire in 1x24H
* waiting : transaction has been committed | no more edit | expire in 2x24H
* paid : transaction has been paid by customer
* shipped : sending product to customer
* delivered : done

