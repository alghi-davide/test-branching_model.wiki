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
an online sale: products and related options, taxation, delivery, orders
and invoices management. A full cycle.

# <span id="anchor-1"></span>Overview

Pengui Shop extension provides frontend plugins for customer
registration, categories/products navigation, products list, product
details, cart, checkout and payment (Paypal), customer profile, orders
and invoices.

On the backend side, Pengui Shop provides some modules to set available
taxes to assign to products, to configure delivery cost based on
regions, to manage products and relative options, to manage orders and
invoices for single customer, to manage orders and invoices.
Additionally a system settings area to define general behavior of the
eshop: shop details, taxes and delivery behavior, order and invoice
numbering, customer account deletion (randomizing).

# <span id="anchor-2"></span>Glossary

psd: product / service / downloadable

phypro: physical product

sepro: service product

dopro: downloadable product

# <span id="anchor-3"></span>References

Exchange rates of Banca d’Italia:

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
  - *postcode*: postcode of the shop
  - *city*: city of the shop
  - state: state/province of the shop
  - *country*: country of the shop
  - *vat number*: the vat number of the shop
  - *tax id number*: the tax identification number of the shop
  - *sdi code*: the einvoicing identifier of the shop
  - *base currency*: the base currency of the shop
  - *email sender address*: the email sender address of the shop
  - *email sender name*: the email sender name of the shop
  - *email signature*: the email signature of the shop

### <span id="anchor-7"></span>Currency

The eshop supports multiple currencies. It requires to set the base
currency; prices in other currencies will be calculated based on the
exchange rate. If the base currency has to be changed, the new base
prices (on base currency) will be calculated on current exchange rate of
the old and new currencies.

Attributes:

  - *name*: the name of the currency
  - *country*: the country name of the currency
  - *iso code*: iso code of the currency
  - *euro rate*: EURO exchange rate of the currency
  - *base currency rate*: NOT-EURO exchange rate of the currency – used
    to insert manually the exchange rate respect the base currency

To calculate USD to JPY rate:

…

\<Cube currency="USD" rate="1.1578"/\>

\<Cube currency="JPY" rate="132.19"/\>

…

USD to JPY conversion rate = JPYrate / USDrate = 132.19 / 1.1578 =
114.173432372

### <span id="anchor-8"></span>Customer

Includes (IRRE) TYPO3\\CMS\\Extbase\\Domain\\Model\\FrontendUser. This
will be the shop customer, with all profile data. Used to login the
shop.

Attributes:

  - *first name*: the first name of the customer

  - *last name*: the last name of the customer

  - *email*: the email address of the customer

  - *business type*: type of business relative to the customer (B2B,
    B2C, B2G, C2C, C2B, G2G, G2C). If the shop owner is a company,
    business types available will be B2B, B2C, B2G. If the shop owner is
    a private citizen, the business types available will be C2C, C2B,
    lastly if the shop owner is a public authority, the business types
    available will be G2G, G2C

  - *feuser*: the relative frontend user – IRRE (max 1)
    
      - *username*: the customer username to eshop login
      - *password*: the customer password to eshop login
      - *groups*: groups to which the customer belongs by default after
        account confirmation (set in Settings)
      - *first name*: the first name of the customer - same as parent
      - *last name*: the last name of the customer - same as parent
      - *email*: the email address of the customer - same as parent

  - *addresses*: invoicing/delivery addresses (IRRE)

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

\[hidden table\] Customer invoicing/delivery addresses. Address is only
editable in the user profile.

Attributes:

  - *type*: target of address, invoicing or delivery
  - *default*: is the default address (invoicing or delivery) when user
    will be going to create a new order. Only one default address can be
    set for invoicing and for delivery.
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

  - *name*: the name of warehouse
  - *location*: the address of the warehouse

### <span id="anchor-11"></span>Category

The products categories. Category can be assigned in the product or in
the category itself.

Attributes:

  - *name*: the name of category
  - *segment*: the url segment of the category
  - *parent*: the parent category
  - *description*: description of the category
  - *short description*: a short description of the category
  - *thumbnail*: the thumbnail of the category
  - *image*: a large image of the category
  - *small image*: the category image
  - *items*: items list in the category

### <span id="anchor-12"></span>Product

Products/services/downloadables (psd) in the shop.

Attributes:

  - *type*: physical, service, download

  - *name*: the name of psd

  - *segment*: the url segment of the psd

  - *product options*: the options of the psd - color, size and so on

  - *description*: detailed description of the psd

  - *short description*: a short description of the psd

  - *unit*: selling unit

  - *sku*: sku code

  - *ean-gs1*: ean code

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

  - *taxes*: taxes applied to psd

  - *options*: the psd options (IRRE)

  - *customer groups*: frontend user groups to assign to the customer
    after purchase

### <span id="anchor-13"></span>ProductOption

\[hidden table\] The psd option. ProductOption is only editable in the
Product record.

Attributes:

  - *name*: the option name (e.g. size)

  - *option values*: the available values for the option (IRRE)
    
      - *value*: the label of the option (e.g. small, medium, large)
      - *additional price*: the additional price of the option value
      - *base currency*: the base currency

### <span id="anchor-14"></span>Tax

Available taxes for psd. Taxes are applied, to cart, only if the user is
a customer, i.e. the user is logged in.

Attributes:

  - *name*: the name of the tax
  - *rate*: the applied rate of the tax (decimal value)

### <span id="anchor-15"></span>ProductLineitem

\[hidden table\] It’s a reference to a psd. When a order/invoice is
created, starting from cart/order, references to psd are created and
attached to the new order/invoice. These references are the
psd-lineitems.

The psd-lineitem contains the reference (system id) of the psd and,
additionally, contains a copy of all psd attributes: type, name, short
description and so on. For each attribute-copy, psd-lineitem contains
the same value but in the customer language:
attribute-copy-user-overlay.

All of this is done to maintain all data information about purchasing
and to store useful data for the future: default language data is for
backend management, whilst user-overlay data is for customer browsing.

A single psd-lineitem is related to an order (Order) or an invoice
(Invoice). Psd-lineitem can be create, manually, into order or invoice,
but it is very complex and it requires advanced knowledge. Psd-lineitem
creation is delegated to the system.

For each psd-lineitem field, there is a related user-overlay field: it
will keep the name/value in the customer language. The default
name/value is about the site default language.

Attributes:

  - *product*: the referenced product
  - *quantity*: the quantity – from the cart (decimal)
  - *type*: physical, service, download
  - *name*: the name of the psd in the default language
  - *name user overlay*: the name of the psd in the customer language
  - *description*: the description and details of the psd in the default
    language
  - *description user overlay*: the description and details of the psd
    in the customer language
  - *short description*: the short description of the psd in the default
    language
  - *short description user overlay*: the short description of the psd
    in the customer language
  - *selling unit*: the selling unit of the psd quantity in the default
    language
  - *selling unit user overlay*: the selling unit of the psd quantity in
    the customer language
  - *sku*: sku code of the psd
  - *ean-gs1*: ean-gs1 code of the psd
  - *code*: internal code of the psd
  - *alternative code*: alternative internal code of the psd
  - *price*: the psd price
  - *base currency*: the base currency on purchasing
  - *purchase currency*: the customer currency used on purchasing 
  - *min quantity*: the minimum quantity in the cart (decimal)
  - *max quantity*: the maximum quantity in the cart (decimal)
  - *package width*: the width of the phypro package in the default
    language
  - *package width user overlay*: the width of the phypro package in the
    customer language
  - *package length*: the length of the phypro package in the default
    language
  - *package length user overlay*: the length of the phypro package in
    the customer language
  - *package height*: the height of the phypro package in the default
    language
  - *package height user overlay*: the height of the phypro package in
    the customer language
  - *size unit*: the size unit for the width, length and height of the
    phypro package in the default language
  - *size unit user overlay*: the size unit for the width, length and
    height of the phypro package in the customer language
  - *package weight*: the weight of the phypro package in the default
    language
  - *package weight user overlay*: the weight of the phypro package in
    the customer language
  - *weight unit*: the weight unit for the weight of the phypro package
    in the default language
  - *weight unit user overlay*: the weight unit for the weight of the
    phypro package in the customer language
  - *thumbnail*: the thumbnail of the psd in the default language
  - *thumbnail user overlay*: the thumbnail of the psd in the customer
    language
  - *images*: the images of the psd in the default language
  - *images user overlay*: the images of the psd in the customer
    language
  - *documents*: the psd documentation (pdf, doc, xls and so on) in the
    default language
  - *documents user overlay*: the psd documentation (pdf, doc, xls and
    so on) in the customer language
  - *downloads*: download files for dopro in the default language
  - *downloads user overlay*: download files for dopro in the customer
    language
  - *max downloads*: maximum number of times, dopro files can be
    downloaded (0 = infinite) in the default language
  - *max downloads user overlay*: maximum number of times, dopro files
    can be downloaded (0 = infinite) in the customer language

### <span id="anchor-16"></span>ProductOptionLineitem

\[hidden table\] It’s a reference to a psd option (ProductOption). A
single psd-option-lineitem is related to a lineitem (ProductLineitem).
The ProductOptionLineitem can be create in the cart, order or invoice
record, but it is very complex and it requires advanced knowledge.

Psd-option-lineitem creation is delegated to the system

For each psd-option-lineitem field there is a relative user-overlay
field where it will be saved the name/value in the customer language.
The default name/value is about the site default language.

Attributes:

  - *option*: the referenced product option record
  - *name*: the name of the option in the default language
  - *name user overlay*: the name of the option in the customer language
  - option value: the referenced option value record
  - value: the value of the option value in the default language
  - value *user overlay*: the value of the option in the customer
    language
  - *additional price*: the additional price of the option
  - *base currency*: the base currency on purchasing
  - *purchase currency*: the customer currency used on purchasing

### <span id="anchor-17"></span>LineitemTax

….

### <span id="anchor-18"></span>Cart

The shop cart. Contains quantities, references to products and relative
product options.

### <span id="anchor-19"></span>**DeliveryRules**

The rules about delivery products to customer. This domain defines rules
to calculate delivery costs.

### <span id="anchor-20"></span>Order

The shop order. Contains references (Lineitems) to products and relative
product options (LineitemOption). Order record can be create by backend
user, but it requires advanced knowledge. Order creation is delegated to
the system.

### <span id="anchor-21"></span>Invoice

The shop invoice. Contains references (Lineitems) to products and
relative product options (LineitemOption). Invoice record can be create
by backend user, but it requires advanced knowledge. Invoice creation is
delegated to the system.

### <span id="anchor-22"></span>Payment

The payments details about order purchase. Payment record can be create
by backend user, but it requires advanced knowledge.

## <span id="anchor-23"></span>Plugins

## <span id="anchor-24"></span>Modules

## <span id="anchor-25"></span>Flows

# <span id="anchor-26"></span>Development specifications
