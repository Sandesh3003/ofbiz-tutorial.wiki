# PIES Data Model
The PIES data model consists of various entities and attributes that describe different aspects of a product, such as its identification, attributes, pricing, inventory, and more.
It provides a structured and standardized way to organize and exchange product information, ensuring consistency and compatibility across different systems and organizations.
#
The main entities in the PIES data model include:
- Item: Represents a specific product and contains information such as its part number, description, and dimensions.

- Part Terminology: this entity represents the standardized terms or nomenclature used to describe automotive parts. It ensures consistency in part identification and communication across different systems, suppliers, and retailers.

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
<ProductCategory categoryName="DGGV" description="Lubegard" productCategoryId="BR000001"
    productCategoryTypeId="AAIA_BRAND" />

<Product brandName="Lubegard" internalName="Cooler Flush"
    introductionDate="2021-07-01 00:00:00.0" productId="10000" productTypeId="SUBASSEMBLY" />

<ProductCategoryMember fromDate="2021-07-01 00:00:00.0" productCategoryId="BR000001"
    productId="10000" />

<ProductMaint productId="10000" productMaintSeqId="00001" productMaintTypeId="A" />

<GoodIdentification goodIdentificationTypeId="UP_GTIN_QUALIFIER" idValue="083137190011"
    productId="10000" />
<GoodIdentification goodIdentificationTypeId="PART_NUMBER" idValue="19001" productId="10000" />

<SupplierProduct availableFromDate="1901-01-01 00:00:00.0" currencyUomId="USD"
    minimumOrderQuantity="12.000000" partyId="BR-00001" productId="10000" />
```
- **Part Terminolgy**:In the Ofbiz data model, the **ProductCategory** entity can be used to map part terminology. This is achieved by creating a new **ProductCategory** record with the *productCategoryTypeId="PART_TERMINOLGY"*. This category type signifies that the associated products belong to a specific part terminology.
```xml
<ProductCategory categoryName="Transmission Cooler Flush" productCategoryId="16809"
    productCategoryTypeId="PART_TERMINOLOGY" />
<ProductCategoryMember fromDate="2024-04-12 00:00:00.0" productCategoryId="16809"
    productId="10000" />
```
- **Descriptions**: In Ofbiz, this can be mapped to the __Content__ entity, it can be used to store long descriptions through __DataResource__ -> __ElectronicMessage__ entity.

```xml
<DataResource dataResourceId="DRI10000-1" dataResourceName="ABR"
    dataResourceTypeId="ELECTRONIC_TEXT" isPublic="Y" localeString="EN"
    mimeTypeId="text/richtext" />
<ElectronicText dataResourceId="DRI10000-1" textData="Cooler Flush" />
<Content contentId="DES10000-1" dataResourceId="DRI10000-1" localeString="EN" />
<ProductContent contentId="DES10000-1" fromDate="2024-04-10 00:00:00.0"
    productContentTypeId="DESCRIPTION" productId="10000" />
```
- **Product Attributes**: The Ofbiz data model has a similar entity called **ProductAttribute**. It represents specific attributes or characteristics of a product, such as color, weight, or material. To store the information from the Product Attribute entity of the PIES data model we give *attr_type="PRODUCT_ATTRIBUTE"* in the **ProductAttribute** Entity of the Ofbiz Data model.

```xml
<ProductAttribute attrDescription="Alliance Product ID" attrName="ALLIANCE_PRODUCT_ID"
    attrType="PRODUCT_ATTRIBUTE" attrValue="7910425" productId="10000" />
<ProductAttribute attrDescription="Alliance Brand ID" attrName="ALLIANCE_BRAND_ID"
    attrType="PRODUCT_ATTRIBUTE" attrValue="2501" productId="10000" />
<ProductAttribute attrDescription="Add Date" attrName="ADD_DATE"
    attrType="PRODUCT_ATTRIBUTE" attrValue="2013-05-01" productId="10000" />
```

- __Extended Product Information__: In Ofbiz, this can be mapped to the __ProductAttribute__ entity, which provides additional information about a product.To store the information from the Extended Product Information entity of the PIES data model we give *attr_type="EXTENDED_PRODUCT_INFORMATION"* in the **ProductAttribute** Entity of the Ofbiz Data model.

```xml
<ProductAttribute attrName="CTO" attrType="EXTENDED_PRODUCT_INFORMATION" attrValue="US"
    productId="10000" />
<ProductAttribute attrName="EMS" attrType="EXTENDED_PRODUCT_INFORMATION" attrValue="1"
    productId="10000" />
<ProductAttribute attrName="HAC" attrType="EXTENDED_PRODUCT_INFORMATION"
    attrValue="3811210000" productId="10000" />
```

- __Pricing__: Ofbiz has a __ProductPrice__ entity that stores pricing information for a product.

```xml
<ProductPrice currencyUomId="USD" fromDate="2024-04-12 00:00:00.0" price="338.090"
    productId="10000" productPricePurposeId="JOBBER_RETAILER" productPriceTypeId="JBR"
    productStoreGroupId="_NA_" termUomId="PE" />
<ProductPriceChange currencyUomId="USD" fromDate="2024-04-12 00:00:00.0" productId="10000"
    productPriceChangeId="PC10000-2" productPricePurposeId="JOBBER_RETAILER"
    productPriceTypeId="RET" productStoreGroupId="_NA_" />

<ProductPrice currencyUomId="USD" fromDate="2024-04-12 00:00:00.0" price="422.610"
    productId="10000" productPricePurposeId="JOBBER_RETAILER" productPriceTypeId="RET"
    productStoreGroupId="_NA_" termUomId="PE" />
<ProductPriceChange currencyUomId="USD" fromDate="2024-04-12 00:00:00.0" productId="10000"
    productPriceChangeId="PC10000-2" productPricePurposeId="JOBBER_RETAILER"
    productPriceTypeId="RET" productStoreGroupId="_NA_" />
```

- __DigitalAssets__: The Ofbiz data model includes the __Content__ entity, which can be used to store digital assets associated with a product, such as images, videos, or documents.

```xml
<ProductContentType parentTypeId="DIGITAL_ASSET" productContentTypeId="APG" />
<DataResource dataResourceId="DAR10000-1"
    dataResourceName="8b195e2b-e302-48a0-8360-63558a5c1d72.jpg"
    dataResourceTypeId="IMAGE_OBJECT" mimeTypeId="image/jpeg"
    objectInfo="https://s3.amazonaws.com/aapa.image.store/PRODDIR008/8b195e2b-e302-48a0-8360-63558a5c1d72.jpg" />
<DataResourceAttribute attrDescription="PX" attrName="ASSET_HEIGHT" attrValue="899"
    dataResourceId="DAR10000-1" />
<DataResourceAttribute attrDescription="PX" attrName="ASSET_WIDTH" attrValue="693"
    dataResourceId="DAR10000-1" />
<DataResourceAttribute attrName="FILE_SIZE" attrValue="191130" dataResourceId="DAR10000-1" />
<DataResourceAttribute attrName="FILE_PATH" attrValue="PRODDIR008"
    dataResourceId="DAR10000-1" />
<DataResourceAttribute attrName="Resolution" attrValue="96" dataResourceId="DAR10000-1" />
<Content contentId="APB-13659337" dataResourceId="DAR10000-1" />
<ProductContent contentId="APB-13659337" fromDate="2024-04-12 00:00:00.0"
    productContentTypeId="APG" productId="10000" />
```

- __Package__: To map the Package information with the Ofbiz data model, a new entity called __ProductShipmentBox__ is created. __ProductShipmentBox__ serves as an association entity between Product and ShipmentBoxType, allowing for the representation of packaging units for a product.
```xml
<ShipmentBoxType boxHeight="56.000000" boxLength="48.000000" boxWeight="1.150000" 
    boxWidth="40.000000" dimensionUomId="LEN_in" shipmentBoxTypeId="P1000-01" 
    weightUomId="WT_pg"/> 
<ProductShipmentBox innerQuantity="90" packageBarCodeCharacters="083137190011" 
    packageLevelGTIN="00083137190011" packageUom="PL" productId="10000" 
    quantityOfEaches="1080" shipmentBoxTypeId="P1000-01"/>
```

- __PartInterchanges__: In the Ofbiz data model, the PartInterchanges data can be mapped using the __ProductAssoc__ entity. The ProductAssoc entity establishes associations between different products, allowing for cross-references and interchangeability of parts. This enables tracking and management of part interchanges within the system.

#
For complete mapping of the PIES data model please refer [here](https://github.com/Sandesh3003/ofbiz-tutorial/wiki/PIES-Mapping).