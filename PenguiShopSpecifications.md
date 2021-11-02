 

 

 

 

 

 

 

 

 

 

Pengui Shop

 

Development specification[s]{.T1}

rev. 0

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

 

Penguinable

Davide Alghi

 

 

 

Table of contents

[Introduction](#__RefHeading___Toc322_3162574833)

[Overview](#__RefHeading___Toc334_3162574833)

[Glossary](#__RefHeading___Toc450_3162574833)

[References](#__RefHeading___Toc452_3162574833)

[Requirements](#__RefHeading___Toc454_3162574833)

[Domains](#__RefHeading___Toc456_3162574833)

[Plugins](#__RefHeading___Toc458_3162574833)

[Modules](#__RefHeading___Toc460_3162574833)

[Flows](#__RefHeading___Toc462_3162574833)

[Development specifications](#__RefHeading___Toc464_3162574833)

 

[]{#a__Introduction}[]{#__RefHeading___Toc322_3162574833}Introduction {#introduction .P51}
=====================================================================

Pengui Shop is a TYPO3 extension.

Pengui Shop aims to provide tools for the creation of a real eshop. An
eshop with limited functionality, but which can cover the needs of many
sales activities.

Pengui Shop provides all the most common and used elements and tools for
an online sale: products and related options, taxation, delivery, orders
and invoices management. A full cycle.

[]{#a__Overview}[]{#__RefHeading___Toc334_3162574833}Overview {#overview .P51}
=============================================================

Pengui Shop extension provides frontend plugins for customer
registration, categories/products navigation, products list, product
details, cart, checkout [and payment]{.T38} [(Paypal)]{.T37}, customer
profile, orders and invoices.

On the backend side, Pengui Shop provides some modules to [set available
taxes to assign to products, to configure ]{.T36}[delivery]{.T104}[ cost
based on regions, to manage products and relative options, to manage
orders and invoices for single customer, to manage orders and invoices.
Additionally a system settings area to define general behavior of the
eshop: ]{.T36}[shop details, taxes and ]{.T38}[delivery]{.T104}[
behavior, order and invoice numbering, customer account deletion
(randomizing).]{.T38}

 

 

[]{#a__Glossary}[]{#__RefHeading___Toc450_3162574833}Glossary {#glossary .P51}
=============================================================

 

 

[]{#a__References}[]{#__RefHeading___Toc452_3162574833}References {#references .P51}
=================================================================

[Exchange ]{.T93}[rates of]{.T96}[ Banca d'Italia:]{.T93}

<https://www.bancaditalia.it/compiti/operazioni-cambi/Nuove_Istruzioni_tecnico-operative.pdf>

 

European Central Bank exchange rates:

<https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.it.html>

<https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml>

 

[]{#a__Requirements}[]{#__RefHeading___Toc454_3162574833}Requirements {#requirements .P51}
=====================================================================

[]{#a__Domains}[]{#__RefHeading___Toc456_3162574833}Domains {#domains .Heading_20_2}
-----------------------------------------------------------

[Shop]{.T6}: [the eshop]{.T54} manages multiple shops. This domain
contains all shops details.

[A]{.T39}ttributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}: the
    name of the [shop]{.T88}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[address]{.T18}[:
    street name and number of the ]{.T59}[shop]{.T88}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[postcode]{.T9}:
    postcode of the [shop]{.T88}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[city]{.T9}:
    city[ of the ]{.T59}[shop]{.T88}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}state:
    state/province of the [shop]{.T88}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[country]{.T9}:
    country of the [shop]{.T88}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[vat
    number]{.T9}: the vat number of the [shop]{.T88}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[tax id
    number]{.T17}[: the tax identification number of the
    ]{.T89}shop[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[sdi
    code]{.T19}[: the einvoicing identifier of the
    shop]{.T90}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[base
    currency]{.T9}: the base currency of the shop[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[email sender
    address]{.T9}: the email sender address of the shop[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[email sender
    name]{.T9}: the email sender name of the shop[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[email
    sign]{.T9}[ature]{.T20}: the email sign[ature]{.T91} of the
    shop[]{.odfLiEnd} 

 

[Currency]{.T6}: the eshop supports multiple currenc[ies. ]{.T86}[It
requires to set the base currency; prices in other currencies will be
calculated based on the exchange ]{.T87}[rate]{.T94}[. If the base
currency ha]{.T87}[s]{.T92}[ to be changed, the new base prices (on base
currency) will be calculated on current exchange ]{.T87}[rate]{.T95}[ of
the old and new currencies.]{.T87}

[A]{.T39}ttributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}: the
    name of the currency[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[country]{.T9}:
    the country name of the currency[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[iso code]{.T9}:
    iso code of the currency[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[euro
    rate]{.T9}: EURO exchange rate of the currency[]{.odfLiEnd} 

To calculate USD to JPY rate:

...

\<Cube currency=\"USD\" rate=\"1.1578\"/\>

\<Cube currency=\"JPY\" rate=\"132.19\"/\>

...

USD [to ]{.T101}JPY [conversion rate ]{.T101}= 132.19 / 1.1578 =
114.173432372

 

[Customer]{.T6}: includes (IRRE)
TYPO3\\CMS\\Extbase\\Domain\\Model\\FrontendUser. [This will be the shop
customer, with all profile data. Used to login the shop.]{.T5}

[A]{.T39}ttributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[first
    name]{.T9}: the first name of the customer[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[last
    name]{.T9}: the last name of the customer[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[email]{.T9}:
    the email address of the customer[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[business
    type]{.T9}: [type of ]{.T32}business [relative to]{.T32} the
    customer (B2B, B2C, B2G, C2C, C2B, G2G, G2C). [If the shop owner is
    a company, business types available will be ]{.T32}B2B, B2C, B2G.
    [If the shop owner is a private citizen, the business types
    available will be ]{.T32}C2C, C2B, [lastly if the shop owner is a
    public authority, ]{.T32}[the business types available will be
    ]{.T33}G2G, G2C[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[feuser]{.T9}:
    the relative frontend user -- IRRE (max 1)[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}username:
        the customer username to eshop login[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}password:
        the custome password to eshop login[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}groups:
        groups to which the customer belongs by default[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[first
        name]{.T9}: the first name of the customer[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[last
        name]{.T9}: the last name of the customer[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[email]{.T9}:
        the email address of the customer[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[a]{.T10}[ddresses]{.T9}:
    invoicing/[delivery]{.T104} [addresses
    ]{.T35}[(IRRE)]{.T102}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[acceptance]{.T9}:
    data about privacy and terms acceptance. Plus account confirmation
    and account deletion (data randomizing)[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[p]{.T23}[rivacy
        ]{.T9}[p]{.T23}[olicy ]{.T9}[a]{.T23}[cceptance
        ]{.T9}[d]{.T23}[ate]{.T9}: [the date customer has accepted the
        privacy policy]{.T103}[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[t]{.T23}[erms
        and ]{.T9}[c]{.T23}[onditions ]{.T9}[a]{.T23}[cceptance
        ]{.T9}[d]{.T23}[at]{.T9}[e]{.T23}[: the date customer has
        accepted the terms and conditions]{.T103}[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[confirmation
        code]{.T9}: the unique code to confirm
        registration[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[confirmed]{.T9}:
        flag indicating registration confirmation[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[randomizing]{.T9}:
        flag indicating randomize is in progress[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[randomized]{.T9}:
        flag indicating user account is deleted and
        randomized[]{.odfLiEnd} 

 

[Address]{.T6}: [\[hidden table\] ]{.T81}[customer
invoicing/]{.T8}[delivery]{.T104}[ addresses. ]{.T8}[Address is
]{.T58}[only ]{.T79}[editable in the user profile.]{.T58}

Attributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[type]{.T9}:
    target of address, invoicing or [delivery]{.T104}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[default]{.T56}[:
    is the default address (invoicing or ]{.T53}[delivery]{.T57}[) when
    user will be going to create a new order. ]{.T53}[Only one default
    address can be set for ]{.T55}[invoicing ]{.T53}[and for]{.T55}[
    ]{.T53}[delivery]{.T57}[.]{.T53}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[first
    name]{.T9}: the first name of address owner[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[last
    name]{.T9}: the last name of address owner[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[company]{.T9}:
    the name of the company that owns the address[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[address]{.T9}:
    street name and number of the address[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[postcode]{.T9}:
    postcode of the address[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[city]{.T9}:
    city[ of the address]{.T59}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}state:
    state/province of the address[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[country]{.T9}:
    country of the address[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[vat
    number]{.T9}: the vat number of the address[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[tax id
    number]{.T9}: the tax identification number of the
    address[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[interchange
    code]{.T9}: [interchange system cod ]{.T60}for [electronic
    i]{.T60}nvoicing (Austria, Denmark, Sweden, Lithuania, Italy, ...)
    [of]{.T62}[ the address]{.T61}[]{.odfLiEnd} 

 

[Warehouse]{.T6}: [the eshop]{.T52} manages multiple warehouse for every
shop. This domain contains all warehouses details.

Attributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}: the
    name of warehouse[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[location]{.T9}:
    the address of the warehouse[]{.odfLiEnd} 

 

[Category]{.T6}: the products categories. [Category can be assigned from
the product or from the category itself.]{.T46}

Attributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}name: the name
    of category[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}segment: the url
    segment of [the ]{.T45}category[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}parent: the
    parent category[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[description]{.T9}:
    description of [the]{.T45} [category]{.T45}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[short
    description]{.T9}: a short description of the
    [category]{.T45}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}thumbnail: the
    thumbnail of the category[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}image: a large
    image if the category[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}items: items
    list in the category[]{.odfLiEnd} 

 

[Product]{.T6}: product/service/downloadable in the shop.

[A]{.T39}ttributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[type]{.T9}:
    physical, service, download[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}[:
    the name of product]{.T26}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[segment]{.T9}:
    the url segment of the product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[product
    options]{.T9}: color, size and so on[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[description]{.T9}:
    detailed description of [the]{.T45} product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[short
    description]{.T9}: a short description of the product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[unit]{.T9}:
    selling unit[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[sku]{.T9}: sku
    code[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[ean-gs1]{.T9}:
    ean code[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[code]{.T9}:
    [internal]{.T68} product code[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[alternative
    code]{.T9}: alternative internal[ product code]{.T69}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[price]{.T9}:
    the product price[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[base
    currency]{.T9}[: the base currency]{.T26}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[min
    quantity]{.T9}: the minimum quantity in the cart[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[max
    quantity]{.T9}: the maximum quantity in the cart[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[width]{.T13}: the [width]{.T70} of the product
    package[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[length]{.T13}: the [length]{.T70} of the product
    package[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[height]{.T13}: the [height]{.T70} of the product
    package[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[size
    unit]{.T13}: [the size unit for the width, length and height]{.T70}
    of the product package[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[weight]{.T13}: the [weight ]{.T70}of the product
    package[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[weight
    unit]{.T13}: the [weight unit for the weight ]{.T70}of the product
    package[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[thumbnail]{.T9}:
    the thumbnail of the product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[images]{.T9}:
    the images of the product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[documents]{.T14}:
    [the ]{.T71}product documentation (pdf, doc, xls and so
    on)[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[downloads]{.T24}:
    download files for download product ([digital]{.T85}
    product)[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[max
    downloads]{.T9}: maximum number of times files can be downloaded [(0
    = infinite)]{.T72}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[categories]{.T9}:
    shop categories[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[links]{.T9}:
    internal or external url about the product [(at
    least 3)]{.T73}[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[link
        label]{.T9}: the text of the link[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[link
        url]{.T9}: the url of the link[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[taxes]{.T9}:
    taxes applied to product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}options: the
    [product/service/download option]{.T74}s (IRRE)[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[customer
    ]{.T12}[groups]{.T9}: frontend user groups to assign to the customer
    after purchase[]{.odfLiEnd} 

 

[ProductOption]{.T6}:  [\[hidden table\] ]{.T81}product/service/download
option. [ProductOption]{.T80}[ is ]{.T58}[only ]{.T79}[editable in the
]{.T58}[product.]{.T80}

[A]{.T39}ttributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}: the
    option name (e.g. [size]{.T76})[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}option values:
    the available value for the option (IRRE)[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[value]{.T9}:
        the [label]{.T75} of the option ([e.g. ]{.T40}small, medium,
        large)[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[additional
        price]{.T9}: the additional price [of the option
        ]{.T77}[value]{.T78}[]{.odfLiEnd} 

    -   [◦]{.Bullet_20_Symbols
        style="display:block;float:left;min-width:0,635cm;"}[base
        currency]{.T9}[: the base currency]{.T26}[]{.odfLiEnd} 

[Tax]{.T6}: available tax[es]{.T41} for product/service/download. [Taxes
are applied, to cart, only if the user is a customer, i.e. the user is
logged in.]{.T43}

Attributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}: the
    name of the tax[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[rate]{.T11}:
    the applied rate of the tax (decimal value)[]{.odfLiEnd} 

 

[Lineitem]{.T6}: [\[hidden table\] ]{.T81}[it's a reference to ]{.T42}[a
]{.T43}[product. ]{.T42}[When a order/invoice is created, starting from
cart/order, reference to products are created and related to the new
order/invoice. This reference is the lineitem. The lineitem contains the
reference (system id) of the product and, additionally, contains a copy
of all product attributes: type, name, short description and so on.
More, for each copied field, lineitem contains the same value but in the
customer language. All of this is done to maintain all data information
about purchasing and to store useful data for the future.]{.T97}

[A single]{.T43}[ lineitem is ]{.T42}[related to]{.T43}[ ]{.T42}[an
]{.T43}[order ]{.T42}[(Order)]{.T43}[ ]{.T42}[or]{.T43}[ ]{.T42}[an
]{.T43}[invoice ]{.T42}[(Invoice). ]{.T43}[Lineitem (and LineitemOption)
can be create in order or invoice, but it is very complex and it
requires advanced knowledge. ]{.T50}[Lineitem creation is delegated to
the system. ]{.T63}[For each lineitem field there is a
relat]{.T51}[ed]{.T63}[ useroverlay field: it will ]{.T51}[keep
]{.T63}[the name/value in the customer language. The default name/value
is about default language (English).]{.T51}

Attributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[product]{.T9}:
    the referenced product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[quantity]{.T9}:
    the quantity -- set in the cart [(decimal)]{.T83}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[type]{.T9}:
    physical, service, download[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}:
    [the name of product in the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name user
    overlay]{.T9}: the name of product in the customer
    language[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[description]{.T9}:
    the description and details of product in the default
    language[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[description
    ]{.T9}[user overlay]{.T15}: the description and details of product
    in the customer language[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[short
    ]{.T15}[description]{.T9}: the [short ]{.T82}description of product
    in the default language[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[short
    ]{.T15}[description ]{.T9}[user overlay]{.T15}: the [short
    ]{.T82}description of product in the customer language[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[selling
    unit]{.T9}: the selling unit the product quantity in the default
    language[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[selling unit
    user overlay]{.T9}: the selling unit of the product quantity in the
    customer language[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[sku]{.T9}: sku
    code of the product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[ean-gs1]{.T9}:
    ean-gs1 code of the product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[code]{.T9}:
    internal code of the product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[alternative
    code]{.T9}: alternative [internal ]{.T64}code of the
    product[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[price]{.T9}:
    the product price[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[base
    currency]{.T9}[: the base currency on
    purchasing]{.T26}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[purchase]{.T21}[
    currency]{.T22}[: the customer currency ]{.T31}[used
    ]{.T30}[on]{.T29}[ purchasing]{.T31} []{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[min
    quantity]{.T9}: the minimum quantity in the cart
    [(decimal)]{.T83}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[max
    quantity]{.T9}: the maximum quantity in the cart
    [(decimal)]{.T83}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[width]{.T13}: the [width]{.T70} of the product package [in
    the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[width]{.T13}[ user overlay]{.T16}: the [width]{.T70} of the
    product package [in the customer language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[length]{.T13}: the [length]{.T70} of the product package [in
    the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[length]{.T13}[ user overlay]{.T16}: the [length]{.T70} of the
    product package [in the customer language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[height]{.T13}: the [height]{.T70} of the product package [in
    the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[height]{.T13}[ user overlay]{.T16}: the [height]{.T70} of the
    product package [in the customer language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[size
    unit]{.T13}: [the size unit for the width, length and height]{.T70}
    of the product package [in the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[size
    unit]{.T13}[ user overlay]{.T16}: [the size unit for the width,
    length and height]{.T70} of the product package [in the customer
    language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[weight]{.T13}: the [weight ]{.T70}of the product package [in
    the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[package
    ]{.T9}[weight]{.T13}[ user overlay]{.T16}: the [weight ]{.T70}of the
    product package [in the customer language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[weight
    unit]{.T13}: the [weight unit for the weight ]{.T70}of the product
    package [in the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[weight
    unit]{.T13}[ user overlay]{.T16}: the [weight unit for the weight
    ]{.T70}of the product package [in the customer
    language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[thumbnail]{.T9}:
    the thumbnail of the product[ ]{.T84}[in the default
    language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[thumbnail]{.T9}[
    user overlay]{.T16}: the thumbnail of the product[ ]{.T84}[in the
    customer language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[images]{.T9}:
    the images of the product[ ]{.T84}[in the default
    language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[images]{.T9}[
    user overlay]{.T16}: the images of the product[ ]{.T84}[in the
    customer language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[documents]{.T14}:
    [the ]{.T71}product documentation (pdf, doc, xls and so on) [in the
    default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[documents]{.T14}[
    user overlay]{.T16}: [the ]{.T71}product documentation (pdf, doc,
    xls and so on) [in the customer language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[downloads]{.T24}:
    download files for download product ([digital]{.T85} product)[
    ]{.T84}[in the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[downloads]{.T24}[
    user overlay]{.T25}: download files for download product
    ([digital]{.T85} product)[ ]{.T84}[in the customer
    language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[max
    downloads]{.T9}: maximum number of times files can be downloaded [(0
    = infinite)]{.T72}[ ]{.T84}[in the default
    language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[max
    downloads]{.T9}[ user overlay]{.T16}: maximum number of times files
    can be downloaded [(0 = infinite)]{.T72}[ ]{.T84}[in the customer
    language]{.T63}[]{.odfLiEnd} 

 

[LineitemOption]{.T6}: [\[hidden table\] ]{.T81}it's a reference to a
product option (ProductOption). A single lineitem option is related to a
lineitem (Lineitem). [LineitemOption can be create in cart, order or
invoice, but it is very complex and it requires advanced knowledge.
]{.T50}[For each lineitem option field there is a relative user\_overlay
field where it will be saved the name/value in the customer language.
The default name/value is about default language (English).]{.T51}

Attributes:

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[option]{.T9}:
    the referenced [product option ]{.T97}[record]{.T100}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name]{.T9}: the
    name of the option [in the default language]{.T63}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[name
    ]{.T9}[user overlay]{.T16}[: ]{.T27}[the name of the option
    ]{.T28}[in the customer language]{.T27}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[o]{.T27}[ption
    value: the referenced option value record]{.T26}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[value: the
    value of the option value ]{.T26}[in the default
    language]{.T27}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[value
     ]{.T26}[user overlay]{.T16}[: ]{.T27}[the value of the option
    ]{.T26}[in the customer language]{.T27}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[a]{.T16}[dditional
    price]{.T9}[: the additional price of the
    option]{.T26}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[base
    currency]{.T9}[: the base currency on
    purchasing]{.T26}[]{.odfLiEnd} 

-   [•]{.Bullet_20_Symbols
    style="display:block;float:left;min-width:0,635cm;"}[purchase]{.T21}[
    currency]{.T9}[: the customer currency ]{.T26}[used
    ]{.T30}[on]{.T29}[ purchasing]{.T26}[]{.odfLiEnd} 

 

 

[LineitemTax]{.T6}:

 

[Cart]{.T6}: [the ]{.T43}shop cart. Contains [quantities,
]{.T98}references to products and relative [product ]{.T44}options.

 

[Delivery]{.T7}[Rules]{.T6}: the rules [about ]{.T105}[delivery
]{.T104}[products to customer]{.T105}. [This domain defines rules to
calculate ]{.T67}[delivery]{.T104}[ costs.]{.T67}

 

[Order]{.T6}: [the ]{.T43}shop order. Contains references
[(]{.T42}[L]{.T44}[ineitems)]{.T42} to products and relative [product
]{.T44}options [(L]{.T44}[ineitem]{.T42}[Option)]{.T44}. [Order]{.T49}[
record can be create by backend user, but it requires advanced
knowledge.  ]{.T48}[Order]{.T99}[ creation is delegated to the
system.]{.T63}

 

[Invoice]{.T6}: [the ]{.T43}shop invoice. Contains references
[(]{.T42}[L]{.T44}[ineitems)]{.T42} to products and relative [product
]{.T44}options [(L]{.T44}[ineitem]{.T42}[Option)]{.T44}.
[Invoice]{.T49}[ record can be create by backend user, but it requires
advanced knowledge.  ]{.T48}[Invoice]{.T99}[ creation is delegated to
the system.]{.T63}

 

[Payment]{.T6}: the payments details about [order ]{.T47}purchase.
[Payment record can be create by backend user, but it requires advanced
knowledge.]{.T48}

 

Stock

[]{#a__Plugins}[]{#__RefHeading___Toc458_3162574833}Plugins {#plugins .Heading_20_2}
-----------------------------------------------------------

 

[]{#a__Modules}[]{#__RefHeading___Toc460_3162574833}Modules {#modules .Heading_20_2}
-----------------------------------------------------------

 

[]{#a__Flows}[]{#__RefHeading___Toc462_3162574833}Flows {#flows .Heading_20_2}
-------------------------------------------------------

 

 

[]{#a__Development_specifications}[]{#__RefHeading___Toc464_3162574833}Development specifications {#development-specifications .P51}
=================================================================================================
