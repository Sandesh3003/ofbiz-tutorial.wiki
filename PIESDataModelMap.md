# PIES DATA MODEL
The PIES data model consists of various entities and attributes that describe different aspects of a product, such as its identification, attributes, pricing, inventory, and more.
It provides a structured and standardized way to organize and exchange product information, ensuring consistency and compatibility across different systems and organizations.
#
The main entities in the PIES data model include:
- Item: Represents a specific product and contains information such as its part number, description, and dimensions.

- ProductAttribute: Describes a specific attribute or characteristic of a product, such as color, weight, or material.

- ExtendedProductInformation: Provides additional information about a product, such as technical specifications or compatibility details.

- Pricing: Stores pricing information for a product, including its cost, list price, and discounts.

- DigitalAssets: Stores digital assets associated with a product, such as images, videos, or documents.

- Package: Represents a packaging unit for a product, such as a box or a pallet.

- PartInterchanges: Tracks the interchangeability of parts, allowing for cross-references between different part numbers.
#
By following the PIES data model, organizations can efficiently exchange and manage product information, improving collaboration and streamlining processes in the automotive industry.

# PIES Data Model Mapping with the Ofbiz Data Model

The PIES data model can be mapped to the Ofbiz data model to facilitate the integration and exchange of product information between systems. Here is an overview of the mapping:

- **Item**: In the Ofbiz data model, the equivalent entity is the **Product** entity. It contains attributes such as part number, description, and dimensions.

```xml
<Product brandName="Lubegard" internalName="Cooler Flush"
        introductionDate="2021-07-01 00:00:00.0" productId="10000" productTypeId="SUBASSEMBLY" />
<ProductMaint productId="10000" productMaintSeqId="00001" productMaintTypeId="A" />
<Identifications>
    <GoodIdentification goodIdentificationTypeId="UP_GTIN_QUALIFIER" idValue="083137190011"
        productId="10000" />
    <GoodIdentification goodIdentificationTypeId="PART_NUMBER" idValue="19001" productId="10000" />
</Identifications>
```
- **Product Attribute**: The Ofbiz data model has a similar entity called **ProductAttribute**. It represents specific attributes or characteristics of a product, such as color, weight, or material. To store the information from the Product Attribute entity of the PIES data model we give *attr_type="PRODUCT_ATTRIBUTE"* in the **ProductAttribute** Entity of the Ofbiz Data model.

- __ExtendedProductInformation__: In Ofbiz, this can be mapped to the __ProductAttribute__ entity, which provides additional information about a product.To store the information from the Extended Product Information entity of the PIES data model we give *attr_type="EXTENDED_PRODUCT_INFORMATION"* in the **ProductAttribute** Entity of the Ofbiz Data model

- __Pricing__: Ofbiz has a __ProductPrice__ entity that stores pricing information for a product.

- __DigitalAssets__: The Ofbiz data model includes the __Content__ entity, which can be used to store digital assets associated with a product, such as images, videos, or documents.

- __Package__: To map the Package information with the Ofbiz data model, a new entity called __ProductShipmentBox__ is created. __ProductShipmentBox__ serves as an association entity between Product and ShipmentBoxType, allowing for the representation of packaging units for a product.

- __PartInterchanges__: In the Ofbiz data model, the PartInterchanges data can be mapped using the __ProductAssoc__ entity. The ProductAssoc entity establishes associations between different products, allowing for cross-references and interchangeability of parts. This enables tracking and management of part interchanges within the system.

