Pengui Shop

Development specifications

rev. 0

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Penguinable

Davide Alghi

# <span id="anchor"></span>Introduction

Pengui Shop is a TYPO3 extension.

Pengui Shop aims to provide tools for the creation of a real eshop. An
eshop with limited functionality, but which can cover the needs of many
sales activities.

Pengui Shop provides all the most common and used elements and tools for
an online sale: products and related options, taxation, shipping, orders
and invoices management. A full cycle.

# <span id="anchor-1"></span>Overview

Pengui Shop extension provides frontend plugins for customer
registration, categories/products navigation, products list, product
details, cart, checkout and payment (Paypal), customer profile, orders
and invoices.

On the backend side, Pengui Shop provides some modules to set available
taxes to assign to products, to configure shipping cost based on
regions, to manage products and relative options, to manage orders and
invoices for single customer, to manage orders and invoices.
Additionally a system settings area to define general behavior of the
eshop: shop details, taxes and shipping behavior, order and invoice
numbering, customer account deletion (randomizing).

# <span id="anchor-2"></span>Glossary

psd: product / service / downloadable

phypro: physical product

sepro: service product

dopro: downloadable product

\[hidden table\]: table is not directly accessible by BE user – in TCA
“hideTable = 1”

# <span id="anchor-3"></span>References

Exchange rates of Bank of Italy:

<https://www.bancaditalia.it/compiti/operazioni-cambi/Nuove_Istruzioni_tecnico-operative.pdf>

European Central Bank exchange rates:

<https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.it.html>

<https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml>

# <span id="anchor-4"></span>Requirements

## <span id="anchor-5"></span>Domains

### <span id="anchor-6"></span>Shop

The eshop manages multiple shops. This domain contains all shops
details.

Attributes:

  - *name*: the name of the shop
  - *address*: street name and number of the shop
  - *city*: city of the shop
  - *postcode*: postcode of the shop
  - *state*: state/province of the shop
  - *country*: country of the shop
  - *vat number*: the vat number of the shop
  - *tax id number*: the tax identification number of the shop
  - *sdi code*: the electronic invoicing identifier of the shop
  - *base currency*: the base currency of the shop
  - *email sender address*: the email sender address of the shop
  - *email sender name*: the email sender name of the shop
  - *email signature*: the email signature of the shop
  - *terms and conditions page*: the terms and conditions details page
  - *privacy policy page*: the privacy policy details page
  - *default logo*: a medium size logo
  - *small logo*: a small size logo
  - *large logo*: a large size logo

### <span id="anchor-7"></span>Currency

The eshop supports multiple currencies. It requires to set the base
currency; prices in other currencies will be calculated based on the
exchange rate. If the base currency has to be changed, the new base
prices (on base currency) will be calculated on current exchange rate of
the old and new currencies.

In Shop row it is set the base currency. In Currency domain they are set
all currencies available in the shop (Currency row). If currency
exchange conversion rate automatic update is enabled, periodically
(Scheduler) currency exchange rates (EURO-relates) are updated (from
European Central Bank) in “*euro rate”* field. If currency exchange rate
automatic update is disabled, admin can set manually the exchange rates
respect (directly) the shop base currency (not respect the EURO) in
“*base currency rate”* field.

Attributes:

  - *shop*: the shop it belongs to (uid from Shop domain)
  - *currency*: the referenced currency (uid from
    tx\_penguishop\_domain\_model\_currency static table)
  - *euro exchange rate*: EURO exchange rate of the currency – for
    automatic updating
  - *base currency exchange rate*: NOT-EURO exchange rate of the
    currency – used to insert manually the exchange rate respect the
    base currency – for manual settting

To calculate USD to JPY rate:

…

\<Cube currency="USD" rate="1.1578"/\>

\<Cube currency="JPY" rate="132.19"/\>

…

USD to JPY conversion rate = JPYrate / USDrate = 132.19 / 1.1578 =
114.173432372

### <span id="anchor-8"></span>Customer

Includes TYPO3\\CMS\\Extbase\\Domain\\Model\\FrontendUser. This will be
the shop customer, with all profile data. Used to login the shop.

Attributes:

  - *shop*: the shop it belongs to

  - *first name*: the first name of the customer

  - *last name*: the last name of the customer

  - *email*: the email address of the customer

  - *business type*: type of business relative to the customer (B2B,
    B2C, B2G, C2C, C2B, G2G, G2C). If the shop owner is a company,
    business types available will be B2B, B2C, B2G. If the shop owner is
    a private citizen, the business types available will be C2C, C2B,
    lastly if the shop owner is a public authority, the business types
    available will be G2G, G2C

  - *feuser*: the relative frontend user (1:1 IRRE on FrontendUser)
    
      - *username*: the customer username to eshop login
      - *password*: the customer password to eshop login
      - *groups*: groups to which the customer belongs by default after
        account confirmation (set in Settings::Default customer groups)
      - *first name*: the first name of the customer - same as parent
      - *last name*: the last name of the customer - same as parent
      - *email*: the email address of the customer - same as parent

  - *addresses*: invoicing/shipping addresses (1:M IRRE on Address
    domain)

  - *acceptance*: data about privacy and terms acceptance. Plus account
    confirmation and account deletion (data randomizing)
    
      - *privacy policy acceptance date*: the date customer has accepted
        the privacy policy
      - *terms and conditions acceptance date*: the date customer has
        accepted the terms and conditions
      - *confirmation code*: the unique code to confirm registration
      - *confirmed*: flag indicating account confirmation
      - *randomizing*: flag indicating account randomize is in progress
      - *randomized*: flag indicating user account is deleted and
        randomized

### <span id="anchor-9"></span>Address

\[hidden table\] Customer invoicing/shipping addresses. Address is only
editable in the user profile.

Attributes:

  - *type*: target of address, invoicing or shipping
  - *default*: is the default address (invoicing or shipping) when user
    will be going to create a new order. Only one default address can be
    set for invoicing and for shipping.
  - *first name*: the first name of address owner
  - *last name*: the last name of address owner
  - *company*: the name of the company that owns the address
  - *address*: street name and number of the address
  - *postcode*: postcode of the address
  - *city*: city of the address
  - state: state/province of the address
  - *country*: country of the address
  - *vat number*: the vat number of the address
  - *tax identification number*: the tax identification number of the
    address
  - *interchange code*: interchange system code for electronic invoicing
    (Austria, Denmark, Sweden, Lithuania, Italy, …) of the address

### <span id="anchor-10"></span>Warehouse

The eshop manages multiple warehouse for every shop. This domain
contains all warehouses details.

Attributes:

  - *shops*: the shop ids it belongs to – a warehouse can be shared
    between shops
  - *name*: the name of warehouse
  - *location*: the address of the warehouse
  - movements: the list of warehouse in/out movement (1:1 IRRE on
    WarehouseLineitem)

### <span id="anchor-11"></span>WarehouseLineitem

\[hidden table\] WarehouseLineitem domain contains all movements from
and to warehouses. There are three types of WarehouseLineitem: supply,
selling and transfer. A supply row is created when the stock (warehouse)
is stocked (supplier =\> eshop). A selling row is created when a
quantity of psd is sold to customer (eshop =\> customer). A transfer row
is created when any psd quantities are moved between warehouses.

To calculate total psd availability, a sum of in/out quantities is
required: supplies sum minus sales sum. To calculate availability of a
single warehouse, supplies sum + transfer in sum - sales sum - transfer
out sum.

Attributes:

  - *product*: the referenced psd
  - *type*: supply, sale, transfer-in, transfer-out
  - *quantity*: the psd quantity based on product supply unit
  - *target name*: supplier name (supply), customer name (sale), source
    warehouse name (transfer-in), destination warehouse name
    (transfer-out) – text field
  - *note*: text for note

### <span id="anchor-12"></span>Category

The products categories. Category can be assigned in the product or in
the category itself.

Attributes:

  - *shop*: the shop it belongs to
  - *name*: the name of category
  - *segment*: the url segment of the category
  - *parent*: the parent category
  - *description*: description of the category
  - *short description*: a short description of the category
  - *thumbnail*: the thumbnail of the category
  - *image*: a large image of the category
  - *small image*: the category image
  - *items*: items list in the category

### <span id="anchor-13"></span>Product

Products/services/downloadables (psd) in the shop.

Attributes:

  - *shop*: the shop it belongs to

  - *type*: physical, service, download

  - *status*: the status of the psd: online, archivied

  - *name*: the name of psd

  - *segment*: the url segment of the psd

  - *options*: the options of the psd - color, size and so on (1:M IRRE
    on ProductOption)

  - *description*: detailed description of the psd

  - *short description*: a short description of the psd

  - *selling unit*: the unit of measure for selling psd – eshop =\>
    customer

  - *selling quantity*: the minimum selling quantity – used as
    incremental quantity

  - *supply unit*: the unit of measure for stock replenishment –
    supplier =\> eshop

  - *supply quantity*: the minimum replenishment quantity

  - *supply to selling conversion coefficient*: the coefficient to
    calculate sales quantity after stock storage

  - *sku*: sku code

  - *ean-gs1*: ean (gs1) code

  - *code*: internal psd code

  - *alternative code*: alternative internal psd code

  - *price*: the psd price

  - *base currency*: the base currency

  - *min quantity*: the minimum quantity in the cart

  - *max quantity*: the maximum quantity in the cart

  - *package width*: the width of the phypro package

  - *package length*: the length of the phypro package

  - *package height*: the height of the phypro package

  - *size unit*: the size unit for the width, length and height of the
    phypro package

  - *package weight*: the weight of the phypro package

  - *weight unit*: the weight unit for the weight of the phypro package

  - *thumbnail*: the thumbnail of the psd

  - *images*: the images of the psd

  - *documents*: the psd documentation (pdf, doc, xls and so on)

  - *downloads*: download files for dopro (digital product)

  - *max downloads*: maximum number of times files can be downloaded (0
    = infinite)

  - *categories*: the categories to which the psd belongs

  - *links*: internal or external url about the psd (at least 3)
    
      - *link label*: the text of the link
      - *link url*: the url of the link

  - *taxes*: taxes applied to psd (Tax list)

  - *options*: the psd options (1:M IRRE on ProductOption)

  - *customer groups*: frontend user groups to assign to the customer
    after purchase

  - *stock*: set stocking behavior for phypro
    
      - *warehouse independent*: (boolean) if set (true) the phypro
        quantity is independent from warehouses
      - *infinite availability*: (boolean) set the phypro with infinite
        quantity in the stock
      - *availability*: phypro quantity availability (decimal)
      - supply order threshold: if the quantity in warehouses are minor
        of this threshold a scheduler task notify it

### <span id="anchor-14"></span>ProductOption

\[hidden table\] The psd option. ProductOption is only editable in the
Product record.

Attributes:

  - *name*: the option name (e.g. size)
  - *option values*: the available values for the option (1:M IRRE on
    ProductOptionValue)

### <span id="anchor-15"></span>ProductOptionValue

\[hidden table\] The option values for psd option. ProductOptionValue is
only editable in the Product record.

Attributes:

  - *value*: the label of the option (e.g. small, medium, large)
  - *additional price*: the additional price of the option value
  - *base currency*: the base currency

### <span id="anchor-16"></span>ProductLineitem

\[hidden table\] It’s an exact copy of Product domain. In addition
ProductLineitem record has a relation field to Product record and a
quantity value coming from cart.

When a order/invoice is created, starting from cart/order, references to
psd are created and attached to the new order/invoice. These references
are the product lineitems.

All sold product are in product lineitem domain table. This duplication
method ensures that the contents, of orders and invoices, do not change
in the future, even if the psd (Product domain) are changed.

All sales statistics have to be done on product lineitems.

Attributes:

  - *product*: the referenced product
  - *quantity*: the quantity – from the cart (decimal)
  - \[all Product fields excluding the “options” and “taxes” fields\]
  - options: product option lineitem list (M:M IRRE on
    ProductOptionLineitem)
  - *taxes*: tax lineitem list (M:M IRRE on TaxLineitem)

### <span id="anchor-17"></span>ProductOptionLineitem

\[hidden table\] It’s an exact copy of ProductOption domain. In addition
ProductOptionLineitem record has a relation field to ProductOption
record.

When a order/invoice is created, starting from cart/order, references to
product options are created and attached to the new psd lineitem
(ProductLineitem). These references are the product option lineitems.

Attributes:

  - *product option*: the referenced product option
  - *\[all ProductOption fields excluding the “option values” field\]*
  - *option values*: product option value lineitem list (M:M IRRE on
    ProductOptionValueLineitem)

### <span id="anchor-18"></span>ProductOptionValueLineitem

\[hidden table\] It’s an exact copy of ProductOptionValue domain. In
addition ProductOptionValueLineitem record has a relation field to
ProductOptionValue record.

When a order/invoice is created, starting from cart/order, references to
product option values are created and attached to the new product option
lineitem (ProductOptionLineitem). These references are the product
option value lineitems.

Attributes:

  - *product option value*: the referenced product option value
  - \[*all ProductOptionValue fields*\]

### <span id="anchor-19"></span>Tax

Available taxes for psd. Taxes are applied, to cart, only if the user is
a customer, i.e. the user is logged in. Taxes can be applied to shipping
costs too.

Attributes:

  - *shop*: the shop it belongs to
  - *name*: the name of the tax
  - *rate*: the applied rate of the tax (decimal)

### <span id="anchor-20"></span>TaxLineitem

\[hidden table\] It’s an exact copy of Tax domain. In addition
TaxLineitem record has a relation field to Tax record.

When a order/invoice is created, starting from cart/order, references to
taxes are created and attached to the new product lineitems. These
references are the tax lineitems.

This duplication method ensures that the contents, of orders and
invoices, do not change in the future, even if the taxes (Tax domain)
are changed.

Attributes:

  - *tax*: the referenced to the tax
  - \[*all Tax fields*\]

### <span id="anchor-21"></span>Cart

The shop cart. It contains references to products, product options, and
quantities. Cart content is in JSON format.

Attributes:

  - *customer*: cart owner (1:1 relation on Customer domain)
  - *items*: psd and option list and quantities in JSON format

### <span id="anchor-22"></span>**ShippingRule**

The rules about shipping psd to customer. This domain defines rules to
calculate shipping costs. 

Pengui Shop provides three types of shipping: free, flat or regional.
Regional type uses shipping rules to establish shipping cost. If no
rules are set for a region, the default shipping costs are applied.

So a shipping rule can be a default rule or regional rule. In the
default rule no regions are defined.

Attributes:

  - *shop*: the shop it belongs to

  - *type*: default or regional

  - *name*: the name of the shipping rule

  - countries: countries list belonging to the region

  - image: the image of the rule – usually the carrier logo

  - description: description of the rule

  - thresholds: value (price), weight, volume and volumetric weight
    ranges to apply the rule
    
      - *cart value from*: set the range lower value of the cart to
        apply this rule
      - *cart value to*: set the range upper value of the cart to apply
        this rule
      - *cart weight from*: set the range lower weight of the cart to
        apply this rule
      - *cart weight to*: set the range upper weight of the cart to
        apply this rule
      - *cart volume from*: set the range lower volume of the cart to
        apply this rule
      - *cart volume to*: set the range upper volume of the cart to
        apply this rule
      - *cart volumetric weight from*: set the range lower volumetric
        weight of the cart to apply this rule
      - *cart volumetric weight to*: set the range upper volumetric
        weight of the cart to apply this rule

  - *shipping values*: the prices of the rule. Each rule provides many
    prices that the customer can choose depending on shipping time.
    (IRRE on ShippingValue)

### <span id="anchor-23"></span>ShippingValue

\[hidden table\] It defines the price of the shipping.

Attributes:

  - *name*: the name of the value
  - *delivery time*: time by which delivery is made
  - *price*: the price for the shipping

### <span id="anchor-24"></span>Payment

\[hidden table\] The payment details about order purchase.

Attributes:

  - *method*: payment method – cash, digital, wire transfer, bank check
  - *date*: the date of the payment
  - *amount*: the paid amount
  - *transaction*: the transaction identifier of the payment
  - *purpose*: the purpose of the payment
  - *note*: the note of the payment

### <span id="anchor-25"></span>Order

The shop order. Contains references (ProductLineitem) to psd and
relative options (ProductOptionLineitem). Order record can be create by
backend user, but it requires advanced knowledge. Order creation is
delegated to the system.

Attributes:

  - *progressive*: the unique string identifier of the order
  - *customer*: the customer who owns the order
  - *status*: the status of the order – created, partially paid, closed,
    canceled
  - *invoicing address*: the invoice for the invoice
  - *shipping status*: the status of the shipping – not required, open,
    in transit, delivered
  - *shipping address*: the destination for the delivery
  - *items*: the psd included in the order (1:1 IRRE on ProductLineitem
    domain)
  - *payments*: the payments related to the order (M:M IRRE on Payment
    domain)
  - *total*: the total amount of the order
  - *total paid*: the total amount paid – usually the sum of related
    payments
  - *total unpaid*: the amount still to be paid

### <span id="anchor-26"></span>Invoice

The shop invoice. Contains references (ProductLineitem) to products and
relative product options (ProductOptionLineitem). Invoice record can be
create by backend user, but it requires advanced knowledge. Invoice
creation is delegated to the system.

Attributes:

  - *progressive*: the unique string identifier of the invoice
  - *customer*: the customer who owns the invoice
  - *order*: the related order of the invoice
  - *type*: sales invoice (+), credit note (-)
  - *status*: the status of the invoice – created, given to customer,
    partially accredited, accredited
  - *invoicing address*: the invoice for the invoice
  - *items*: the psd included in the order (1:1 IRRE on ProductLineitem
    domain)
  - *payments*: the payments related to the invoice (M:M IRRE on Payment
    domain)
  - total: the total amount of the invoice
  - *total paid*: the total amount paid – usually the sum of related
    payments
  - *total unpaid*: the amount still to be paid

### <span id="anchor-27"></span>Review

The review for single psd. the review is issued by a customer who has
purchased the psd. Additionally user can set a “appreciation” by a value
range 1-5 (review stars).

Attributes:

  - *product*: the referenced psd
  - *reviewer*: the customer who wrote the review
  - *review*: text of the review
  - *date*: the date of the review
  - *appreciation*: review stars – 1-5

### <span id="anchor-28"></span>QuestionAnswer

Customers can ask questions about the products and receive answers from
other users of the eshop.

Attributes:

  - *product*: the referenced psd
  - *type*: question or answer
  - *author*: customer who asked the question or gave the answer
  - *content*: the text of the question/answer
  - *date*: the date of the question/answer

### <span id="anchor-29"></span>User

User domain is, substantially, a BE user with additional fields. 

Attributes:

  - *shops*: shop list user allowed to manage

  - *first name*: the first name of the user

  - *last name*: the last name of the user

  - *email*: the email address of the user

  - beuser: the relative backend user (1:1 IRRE on BackendUser)
    
      - enable: …
    
      - admin: …
    
      - username: …
    
      - password: …
    
      - …
    
      - access right
        
          - …
    
      - mounts and workspaces
        
          - …
    
      - options
        
          - …
    
      - access
        
          - …
    
      - notes
        
          - …

  - backend setting filters: custom filters for BE Settings module -
    Taxes, Shipping rules

  - backend filters: custom filters for BE modules - Products,
    Customers, Orders, Invoices, Payments

## <span id="anchor-30"></span>Plugins

All plugin form validations are HTML5 validated.

### <span id="anchor-31"></span>Registration

Registration plugin provides form for registering to the eshop.

Once the user is registered, the user is a customer. Required
information for registering are:

first name, last name, email address password/re-password, customer type
(company, private citizen), acceptance of terms and condition,
acceptance of privacy policy.

After submitting the registration, the plugin sends an email to user’s
email address for confirmation. As soon as the user confirm the
registration, a new customer is created with user’s data.

The FE groups, set in “Settings::Default customer groups”, are assigned
to the new customer.

### <span id="anchor-32"></span>CustomerProfile

CustomerProfile plugin provides features to edit or delete the customer
profile. 

Editable fields are: first name, last name, email address, customer type
(company, private citizen), password.

The plugin also provides a button to delete account: “Delete this
account”.

Deleting customer account means anonymize the account, don’t delete it.
To anonymize the account, a data randomization is required. BE
“Settings::Randomize” module set fields to anonymize.

### <span id="anchor-33"></span>CustomerAddress

CostomerAddress plugin provides features to add/edit/delete the customer
addresses. There are two types of addresses: for billing and for the
delivery. The plugin also set the default address for both address type.

Editable fields are: type (billing, delivery), company (if the profile
is company type), address (street name and number), postcode, city,
province, region/state, country, VAT number, interchange system code
(for electronic invoicing).

### <span id="anchor-34"></span>CustomerOrder

CustomerOrder plugin lists customer orders in the private area. The
plugin provides an option to select the orders filter layout or the
search result list.

### <span id="anchor-35"></span>CustomerInvoice

CustomerInvoice plugin lists customer orders in the private area. The
plugin provides an option to select the invoices filter layout or the
search result list.

### <span id="anchor-36"></span>Cart

Cart plugin shows cart items, totals, shipping alternatives and total to
pay. At the the end of the page a button to go to checkout.

For each cart item, it’s available the psd thumbnail, the editable
quantity, unit price (with taxes if set in Settings::Tax behavior
section), subtotal (with taxes if set in Settings::Tax behavior
section).

If set in Settings::Tax behavior section, taxes must be calculated based
on taxes behavior: “Only taxes in product”, “Only regional taxes”,
“Product first then regional taxes”, “Regional first then product
taxes”.

At bottom of the cart items, a frame with subtotal and shipping
alternatives. The shipping alternatives show the carriers logos and
selectable shipping values.

The total to pay must be updated with quantities change and shipping
option change.

Every time a cart is showed, the plugin has to check:

  - the psd availablity
  - the psd option availability
  - tax behavior
  - shipping behavior

If a psd or a psd option is no longer available, that psd must be
removed from cart.

### <span id="anchor-37"></span>CategoryList

CategoryList plugin shows the list of all categories. Categories are
grouped in a hierarchical tree structure. Substantially, CategoryList
plugin shows a navigation menu over all available psd categories. On
item menu click, the plugin call itself with the category as parameter
and the menu highlights the current category.

### <span id="anchor-38"></span>CategoryDetails

CategoryDetails shows the details of the selected category: the image of
the category, its description and all psd in the category.

Listed psd have to show the most important info: psd thumbnail, short
description, price, shipping price (if possible), average appreciation
from reviews (Review domain).

### <span id="anchor-39"></span>ProductSearch

This plugin implements search in psd. It provides the option “type” that
defines two functionalities: “search box” and “search results”.

“Search box” type renders a little form to run a search in psd fields:
name, description and short description. “Search results” type renders a
list of results after the search was submitted.

Same as CategoryDetails, listed psd have to show the most important
info: psd thumbnail, short description, price, availability (from
stock), shipping price (if possible), average appreciation from reviews
(Review domain).

### <span id="anchor-40"></span>ProductDetails

ProductDetails plugin shows the psd details: images, name, options,
description, unit, sku, ean, code, alternative code, price (in selected
currency), availability (from stock), package size (width, length,
height), package weight, taxes (if possible), shipping price (if
possible), documents links and information links.

Additionally it provides a button to add psd to the cart.

### <span id="anchor-41"></span>Checkout

This plugin allows the customer to choose the available payment method.
The available payment methods are:

1.  digital: Paypal
2.  cash
3.  wire transfer
4.  bank check

## <span id="anchor-42"></span>Modules

### <span id="anchor-43"></span>Settings

The Settings module provides 6 areas:

1.  General: here it can be found 8 sections 
    
    1.  Shops: manages shops details
    2.  Default customer groups: manages FE user default FE user groups
    3.  Taxes behavior: sets the behavior of the taxes for each shop
    4.  Numbering: manages order/invoice numbering for each shop
    5.  Shipping behavior: sets the behavior of the shipping for each
        shop
    6.  Payment methods: enables disables, configures payment methods
        for each shop
    7.  Stocking: set if the shop get psd from warehouses and when stock
        is updated
    8.  Randomize: sets fields to randomize on user account deletion,
        for each shop

2.  Taxes: lists, creates and edits taxes for each shop

3.  Shipping rules: lists, creates and edits shipping rules for each
    shop

4.  Warehouses manager: lists, creates and edits warehouses for each
    shop

5.  Scheduler manager: enables/disables the Scheduler tasks

#### <span id="anchor-44"></span>General

##### <span id="anchor-45"></span>Shops

This section allows to add or delete a shop. Any shop has many
attributes. The shop details are grouped in Main, Currency, Email, Terms
and Privacy, Logos.

The “Shop details” module provides an action to add a new shop and then
enter all new shop details. Also it provides actions to disable or
delete a existing shop. Deleting an existing shop means to delete all
related information and objects, such as warehouses, psd, customers,
orders and invoices.

Shop details are (shop by shop):

  - Main
    
      - name
      - country
      - address
      - city
      - postal code
      - state / province
      - VAT number
      - tax code
      - SDI code (for electronic invoicing)

  - Currency
    
      - available currencies
      - default currency

  - Email
    
      - email sender address
      - email sender name
      - email sign

  - Terms and Privacy
    
      - terms and conditions page
      - privacy policy page

  - Logos
    
      - default logo
      - small logo
      - large logo

##### <span id="anchor-46"></span>Default customer groups

When a new user registers, a system FE user group has to be assigned.
This section allows to select one or more FE user groups to assign to
new user during registration.

FE user groups are created via system record with standard FE user
groups edit form.

##### <span id="anchor-47"></span>Tax behavior

It defines taxation behavior shop by shop.

There are 4 type of tax behavior:

1.  *only taxes in product*: taxes defined in product are used for
    taxation. If a product has no taxes, the "Default Product Taxes" are
    used
2.  *only regional taxes*: regional taxes are used for taxation. If a
    region has no taxes, the "Default Regional Taxes" are used
3.  *product first then regional taxes*: taxes defined in product are
    used for taxation. If a product has no taxes, the regional taxes are
    used. If customer region has no taxes, "Default Products Taxes" are
    used
4.  *regional first then product taxes*: taxes defined in region are
    used for taxation. If customer region has no taxes, the product
    taxes are used. If product has no taxes, "Default Regional Taxes"
    are used

These behaviors imply that they must be defined:

  - default products taxes
  - default regional taxes
  - taxes by regions

Taxation is available only if the user is logged in. Tax behavior
section sets where taxation is showed:

  - always
  - starting from ordering phase – the default

Additionally it sets when the invoice is created:

  - on ordering phase
  - on order purchase and successful payment – the default
  - on closed order
  - when shipping status is open
  - when shipping status is in transit
  - when shipping status is delivered
  - manually

##### <span id="anchor-48"></span>Numbering

It defines orders and invoices numbering shop by shop.

Both orders and invoices numbering is formed by pieces of string:

  - free text (optional)
  - progressive number – with variable length leading zeros (mandatory)
  - free text (optional)
  - date (optional)
  - free text (optional)

##### <span id="anchor-49"></span>Shipping behavior

This section defines the shipping behavior shop by shop.

There are 3 types of behaviors:

1.  free: all shipping are with 0 (zero) price. In this case shipping
    cost is included into product price
2.  flat: shipping price is equal for all carts
3.  regional: shipping price is calculated on defined shipping rules,
    country by country. If no shipping rule is defined for some country,
    it's applied the “Default Shipping”

These behaviors imply that it must be defined a default shipping.

Shipping price is available only if the user is logged in: shipping
price is available on ordering phase.

##### <span id="anchor-50"></span>Payment methods

This section sets the payment methods available to the customer on
checkout action.

Each shop will have its payment methods settings.

Payment methods available are:

1.  cash
2.  digital
3.  wire transfer
4.  bank check

The built-in digital method is PayPal. Other methods can be added via
additional extensions.

##### <span id="anchor-51"></span>Stocking

This section sets if stocking is there in a shop. If stocking is
enabled, it will be required to set at least a warehouse to store psd.
Also the Stocking section will set when the stock will be updated: on
order creation, on order purchase, on invoice creation and so on.

##### <span id="anchor-52"></span>Randomize

This section defines the fields to randomize, during customer account
deletion, shop by shop.

For each shop, the module lists all fields of FE user, Customer and
Customer address. It can have a different group of fields to be
randomized for each shop.

#### <span id="anchor-53"></span>Taxes

This area allows to set taxes for each shop. It provides actions to
create, modify and delete taxes. Creating a new tax requires to enter
the shop, tax name and tax rate in percentage. Usually tax is for all
languages.

#### <span id="anchor-54"></span>Shipping rules

This area allows to set shipping rules for each shop. It provides
actions to create, modify and delete shipping rules. A shipping rule can
be a “default rule” or a “regional rule”. A default rule is used in
Settings::Shipping behavior section to set the default shipping rule.

#### <span id="anchor-55"></span>Warehouses

Warehouses area allows, shop by shop, to manage the warehouses of the
shop. The module provides actions to create, modify and delete
warehouses. A warehouse can be shared between shops.

#### <span id="anchor-56"></span>Scheduler

This area allows to configure/enable/disable scheduler tasks for each
shop.

Available scheduler tasks are:

  - supply order threshold notification: it notifies the overcoming of
    the order threshold
  - ...

### <span id="anchor-57"></span>Products

Products module allows to manage psd shop by shop.

By this module, it is possible to create new psd or archive/delete an
existing psd.

Deleting a psd is not possible if the psd is in some order/invoice;
alternatively the psd can be archived. Archived psd are not available in
the eshop.

#### <span id="anchor-58"></span>Available features

  - advanced filter: a named customizable filter on single field; filter
    saved in BE user profile

  - sorting by column: BE user can choose column for result sorting

  - view columns customization: BE user can choose result columns

  - mass edit actions: BE user can modify field value form multiple
    result rows

  - relations: none

  - extra columns:
    
      - total purchased items
      - total available items

### <span id="anchor-59"></span>Customers

This module allows to manage customers shop by shop.

Customers module provides features to list all details of entities owned
by a single customer: orders, invoices and purchased psd.

#### <span id="anchor-60"></span>Available features

  - advanced filter: a named customizable filter on single field; filter
    saved in BE user profile

  - sorting by column: BE user can choose column for result sorting

  - view columns customization: BE user can choose result columns

  - mass edit actions: BE user can modify field value form multiple
    result rows

  - relations: orders, invoices, purchased psd

  - extra columns:
    
      - total purchased
      - orders
      - invoices
      - psd

### <span id="anchor-61"></span>Orders

This module allows to manage orders shop by shop.

Orders module allows, shop by shop, to manage the orders of the shop.
Usually order is created by system, but some time it can be useful to
change some data in exceptional cases.

#### <span id="anchor-62"></span>Available features

  - advanced filter: a named customizable filter on single field; filter
    saved in BE user profile

  - sorting by column: BE user can choose column for result sorting

  - view columns customization: BE user can choose result columns

  - mass edit actions: BE user can modify field value form multiple
    result rows

  - relations: customer, invoices, psd

  - extra columns:
    
      - order total
      - customer
      - invoices
      - psd

### <span id="anchor-63"></span>Invoices

Invoices module allows, shop by shop, to manage the invoices of the
shop. Usually invoice is created by system, but some time it can be
useful to change some data in exceptional cases.

#### <span id="anchor-64"></span>Available features

  - advanced filter: a named customizable filter on single field; filter
    saved in BE user profile

  - sorting by column: BE user can choose column for result sorting

  - view columns customization: BE user can choose result columns

  - mass edit actions: BE user can modify field value form multiple
    result rows

  - relations: customer, order, psd

  - extra columns:
    
      - invoice total
      - customer
      - orders
      - psd

### <span id="anchor-65"></span>Payments

Payments module allows, shop by shop, to manage the payments of the
shops. Usually payment is created by system, but some time it can be
useful to change some data in exceptional cases.

#### <span id="anchor-66"></span>Available features

  - advanced filter: a named customizable filter on single field; filter
    saved in BE user profile

  - sorting by column: BE user can choose column for result sorting

  - view columns customization: BE user can choose result columns

  - mass edit actions: BE user can modify field value form multiple
    result rows

  - relations: customer, order, invoice

  - extra columns:
    
      - customer
      - orders
      - invoices

## <span id="anchor-67"></span>Flows

![](./media/Pictures/100002010000031A00000634F9B93921CED0CC56.png)

## <span id="anchor-68"></span>Static tables

Some static tables are required.

tx\_penguishop\_domain\_model\_countries and
tx\_penguishop\_domain\_model\_currencies.

Country table data:

  - *iso\_code\_2*: the country ISO code 2 chars
  - *iso\_code\_3*: the country ISO code 3 chars
  - *iso\_number*: the country ISO identification number
  - *name\_en*: the country name in English language
  - *name\_it*: the country name in Italian language
  - *name\_de*: the country name in German language
  - *name\_fr*: the country name in French language
  - *name\_es*: the country name in Spanish language
  - *name\_da: *the country name in Danish language
  - *name\_nl: *the country name in Dutch language
  - *name\_no*: the country name in Norwegian language
  - *name\_sv: *the country name in Swedish language
  - *name\_ua*: the country name in Ukrainian language
  - *name\_ru*: the country name in Russian language
  - *name\_sk*: the country name in Slovak language
  - *name\_cz*: the country name in Czech language
  - *name\_ro*: the country name in Romanian language
  - *name\_tr*: the country name in Turkish language
  - *name\_pl*: the country name in Polish language
  - *name\_zh*: the country name in Chinese language
  - *name\_pt*: the country name in Portuguese language
  - *name\_bg*: the country name in Bulgarian language
  - *name\_hu*: the country name in Hungarian language
  - *name\_hr*: the country name in Croatian language
  - *name\_th*: the country name in Thai language
  - *name\_ar*: the country name in Arabic language
  - *name\_sr*: the country name in Serbian language
  - *name\_id*: the country name in Indonesian language
  - *name\_ko*: the country name in Korean language
  - *name\_ja*: the country name in Japanese language
  - *name\_fa*: the country name in Farsi language
  - *name\_ptbr*: the country name in Brazilian Portuguese language
  - *name\_gl*: the country name in Greenlandic language
  - *name\_ga*: the country name in Galician language

Currency table data:

  - iso\_code\_3: the currency ISO code 3 chars
  - iso\_number: the currency ISO identification number
  - symbol: the currency symbol
  - position: the currency symbol position (l,r)
  - decimal point: char used as decimal separator
  - thousands point: char used as thousands separator
  - *name\_en*: the currency name in English language
  - *name\_it*: the currency name in Italian language
  - *name\_de*: the currency name in German language
  - *name\_fr*: the currency name in French language
  - *name\_es*: the currency name in Spanish language
  - *name\_da: *the currency name in Danish language
  - *name\_nl: *the currency name in Dutch language
  - *name\_no*: the currency name in Norwegian language
  - *name\_sv: *the currency name in Swedish language
  - *name\_ua*: the currency name in Ukrainian language
  - *name\_ru*: the currency name in Russian language
  - *name\_sk*: the currency name in Slovak language
  - *name\_cz*: the currency name in Czech language
  - *name\_ro*: the currency name in Romanian language
  - *name\_tr*: the currency name in Turkish language
  - *name\_pl*: the currency name in Polish language
  - *name\_zh*: the currency name in Chinese language
  - *name\_pt*: the currency name in Portuguese language
  - *name\_bg*: the currency name in Bulgarian language
  - *name\_hu*: the currency name in Hungarian language
  - *name\_hr*: the currency name in Croatian language
  - *name\_th*: the currency name in Thai language
  - *name\_ar*: the currency name in Arabic language
  - *name\_sr*: the currency name in Serbian language
  - *name\_id*: the currency name in Indonesian language
  - *name\_ko*: the currency name in Korean language
  - *name\_ja*: the currency name in Japanese language
  - *name\_fa*: the currency name in Farsi language
  - *name\_ptbr*: the currency name in Brazilian Portuguese language
  - *name\_gl*: the currency name in Greenlandic language
  - *name\_ga*: the currency name in Galician language

# <span id="anchor-69"></span>Development specifications

A backend function (viewHelper) is required to list records as filter
result – a new class extending
TYPO3\\CMS\\Recordlist\\RecordList\\DatabaseRecordList class.

The new backend function accepts advanced filtering.

## <span id="anchor-70"></span>Domains

Below it will be described TCA details field by field. Domain model
class must contain relative get/set functions.

### <span id="anchor-71"></span>Shop

#### <span id="anchor-72"></span>ctrl

title: “Shop”

label: name

tstamp: tstamp,

crdate: crdate,

cruser\_id: cruser\_id,

sortby: sorting,

delete: deleted,

enablecolumns:

  - disabled: hidden,
  - starttime: starttime,
  - endtime: endtime,

searchFields:

  - name
  - address
  - postcode
  - city
  - state
  - vat number
  - tax id number
  - sdi code

iconfile: tx\_penguishop\_domain\_model\_shop.gif
![](./media/Pictures/10000200000000400000004066702C1A564BF15D.gif)

#### <span id="anchor-73"></span>types

1.  

<!-- end list -->

  -   - \--div--;”General”
        
          - name
          - address
          - city
          - postcode
          - state
          - country
    
      - \--div--;”Accounting”
        
          - vat number
          - tax id number
          - sdi code
          - base currency
    
      - \--div--;”Email”
        
          - email sender address
          - email sender name
          - email signature
    
      - \--div--;”Terms and Privacy”
        
          - terms and conditions
          - privacy policy
    
      - \--div--;”Logos”
        
          - default logo
          - small logo
          - large logo

#### <span id="anchor-74"></span>columns

  - hidden

  - startime

  - endtime

  - name
    
      - label: “Name”
      - type: input
      - eval: trim

  - address
    
      - label: “Address”
      - type: input
      - eval: trim

  - city
    
      - label: “City”
      - type: input
      - eval: trim

  - postcode
    
      - label: “Postal Code”
      - type: input
      - eval: trim

  - state
    
      - label: “State / Region”
      - type: input
      - eval: trim

  - country
    
      - label: “Country”
      - type: select / selectSingle
      - foreign\_table: tx\_penguishop\_domain\_model\_countries

  - vat\_number
    
      - label: “VAT Numbet”
      - type: input
      - eval: trim

  - tax\_id\_number
    
      - label: “Tax Identification Number”
      - type: input
      - eval: trim

  - sdi\_code
    
      - label: “SDI Code”
      - type: input
      - eval: trim

  - base\_currency
    
      - label: “Currency”
      - type: select / selectSingle
      - foreign\_table: tx\_penguishop\_domain\_model\_currencies

  - email\_sender\_address
    
      - label: “Email Sender Address”
      - type: input
      - eval: trim

  - email\_sender\_name
    
      - label: “Email Sender Name”
      - type: input
      - eval: trim

  - email\_signature
    
      - label: “Email Signature”
      - type: text
      - enableRichtext: true
      - eval: trim

  - terms\_conditions
    
      - label: “Terms and Conditions Page”
      - type: group / db
      - allowed: pages
      - maxitem: 1

  - privacy\_policy
    
      - label: “Privacy Policy Page”
      - type: group / db
      - allowed: pages
      - maxitem: 1

  - default\_logo
    
      - label: “Default Logo”
    
      - config: ExtensionManagementUtility::getFileFieldTCAConfig()
        
          - maxitem: 1
          - allowed extensions: gif,jpg,jpeg,tif,tiff,bmp,png,svg

  - small\_logo
    
      - label: “Small Logo”
    
      - config: ExtensionManagementUtility::getFileFieldTCAConfig()
        
          - maxitem: 1
          - allowed extensions: gif,jpg,jpeg,tif,tiff,bmp,png,svg

  - large\_logo
    
      - label: “Large Logo”
    
      - config: ExtensionManagementUtility::getFileFieldTCAConfig()
        
          - maxitem: 1
          - allowed extensions: gif,jpg,jpeg,tif,tiff,bmp,png,svg

### Currency

#### ctrl

title: “Currency”

label: shop

label\_alt: currency

tstamp: tstamp,

crdate: crdate,

cruser\_id: cruser\_id,

sortby: sorting,

delete: deleted,

enablecolumns:

  - disabled: hidden,
  - starttime: starttime,
  - endtime: endtime,

searchFields:

  - name
  - address
  - postcode
  - city
  - state
  - vat number
  - tax id number
  - sdi code

iconfile: tx\_penguishop\_domain\_model\_currency.gif
![](./media/Pictures/100002000000004000000040075416A4847E544B.gif)

## <span id="anchor-75"></span>Plugins

## <span id="anchor-76"></span>Modules

## <span id="anchor-77"></span>Static tables