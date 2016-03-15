### Definitions

> Update 1.1

**item/product:**

producers sell it.
members can buy it.

* weight
* size
* quantity
* price
* category
* producer
* producing_Type (organic, free_range etc.)
* unit (pack, box, piece)
* there will be a special unit (by weight) that is required calculating process in order to find out real cost. For example, 'X Peyniri' has price (36 TRY per Kg), customer want to buy a package that is weighed out 560 Gr, then system should calculate the actual cost (20,16 TRY)

**producers:**

can be individual or group.

**producer profiles:**

should be well presented.

**members:**

have profiles, that profiles can be private or public.

**member profiles:**

should has information about volunteering.

**admins:**

this is a user role.

**work:**

* description
* deadline
* status

There will be urgent announcements.
There will be fixed works such as 'selling' that no need for announcement.

**Seller:**

* members can be volunteered to be a Seller in specific timeline.
* only Seller has able to sell products on the Kiosk.

**Stocker:**

* members can be volunteered to be a Stocker in specific timeline.
* Stocker has able to enter stock numbers of a product.

**Kiosk:**

* physical device on the COORP location, a kind of Point Of Sale machine.

**register/cart:**

* quantity & multiplied price
* list of items

system must be able to:

* track sales & stock
* report sales

application must:

* have about us page.
* keep logs especially on POS app.

## Requirements

> Update 1.1

### R1. Deployment

1. There should be two different interface, web app and kiosk app.
1. The App shall based on Tomcat (version number will announced later)
1. The App shall use Java and MySQL (version number will announced later)

### R2. Administration
1. As an admin, I should be able to post announcements.
1. As an admin, I should be able to set product prices.
1. As an admin, I should be able to approve/confirm volunteering applies.

### R3. Member Duties & Abilities
1. As a member, I should be able to volunteer to help identifying producers.
1. As a member, I should be able to volunteer to help selling/packaging/stocking items.
1. As a member who is an approved as 'Seller', I should be able to sell items on the POS app.
1. As a member who is an approved as 'Stocker', I should be able to enter stock numbers of products.

### R4. Web Operations
1. As a member, I should be able to browse works which need a volunteer.
1. As a member, I should be able to volunteer a work/task.
1. As a member, I should be able to browse producers, items and their properties.
1. As a member, I should be able to browse items that I bought.
1. As a member, I should be able to browse announcements.
1. As a member, I should be able to make comment on products.
1. As a member, I should be able to rate product quality which bought by me.

### R5. POS Operations
1. As a 'Seller', I should be able to browse stocked items.
1. As a 'Seller', I should be able to add items to cart with an unit value.
1. As a 'Seller', I should be able to list cart items and see total cost of the cart.

### R6. System Abilities
1. System shall track sales & stock.
1. System shall report sales.
1. System shall keep volunteering and purchase transaction history.
1. System shall allow users to refer other products in comments.