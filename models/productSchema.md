# 🗄️ SmartCart DynamoDB Schema Documentation (Generic Multi-Table Design)

## Overview

**Design Philosophy:** Generic, international multi-table design for global grocery price comparison  
**Tables:** 5 main tables with proper relationships and indexes  
**Benefits:** Multi-currency, multi-region, multi-language, store management, user preferences

## 🏗️ Table Architecture

### **Table 1: Categories**
**Purpose:** Organize products into logical categories with hierarchy support  
**Primary Key:** `categoryId` (String)  
**Billing Mode:** On-demand

### **Table 2: Stores**
**Purpose:** Manage store information, locations, and regional settings  
**Primary Key:** `storeId` (String)  
**Billing Mode:** On-demand

### **Table 3: Products**
**Purpose:** Store product information and specifications  
**Primary Key:** `productId` (String)  
**Billing Mode:** On-demand

### **Table 4: ProductPrices**
**Purpose:** Link products to stores with pricing and stock information  
**Primary Key:** `priceId` (String)  
**Billing Mode:** On-demand

### **Table 5: UserStorePreferences**
**Purpose:** Manage user preferences for stores  
**Primary Key:** `userId` + `storeId` (Composite)  
**Billing Mode:** On-demand

## 📋 Detailed Table Schemas

### 1. Categories Table

| Attribute | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `categoryId` | String | ✅ | Unique category identifier | "cat-001" |
| `categoryName` | String | ✅ | Category name | "Dairy" |
| `description` | String | ❌ | Category description | "Dairy products" |
| `parentCategoryId` | String | ❌ | Parent category for hierarchy | "cat-food" |
| `isActive` | Boolean | ✅ | Category active status | true |
| `createdAt` | String | ✅ | ISO 8601 timestamp | "2024-01-15T10:00:00Z" |
| `updatedAt` | String | ✅ | Last update timestamp | "2024-01-15T10:00:00Z" |
| `icon` | String | ❌ | Category icon path | "milk-icon.svg" |
| `sortOrder` | Number | ❌ | Display order | 1 |
| `metadata` | Map | ❌ | Additional category data | `{"color": "#FF6B6B"}` |
| `translations` | Map | ❌ | Multi-language support | `{"ar": "منتجات الألبان", "es": "Productos lácteos"}` |

**Sample Data:**
```json
{
  "categoryId": "cat-001",
  "categoryName": "Dairy",
  "description": "Dairy products including milk, cheese, yogurt",
  "parentCategoryId": null,
  "isActive": true,
  "createdAt": "2024-01-15T10:00:00Z",
  "updatedAt": "2024-01-15T10:00:00Z",
  "icon": "milk-icon.svg",
  "sortOrder": 1,
  "metadata": {
    "color": "#FF6B6B",
    "popular": true
  },
  "translations": {
    "ar": "منتجات الألبان",
    "es": "Productos lácteos",
    "fr": "Produits laitiers",
    "de": "Milchprodukte"
  }
}
```

### 2. Stores Table

| Attribute | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `storeId` | String | ✅ | Unique store identifier | "store-001" |
| `storeName` | String | ✅ | Store name | "Walmart" |
| `storeCode` | String | ✅ | Short store code | "WALMART" |
| `description` | String | ❌ | Store description | "Walmart Supercenter" |
| `address` | String | ✅ | Store address | "123 Main St, City, State" |
| `country` | String | ✅ | Country code (ISO 3166-1) | "US" |
| `region` | String | ❌ | State/Province/Region | "California" |
| `city` | String | ❌ | City name | "Los Angeles" |
| `postalCode` | String | ❌ | Postal/ZIP code | "90210" |
| `coordinates` | Map | ❌ | GPS coordinates | `{"lat": 40.7128, "lng": -74.0060}` |
| `timezone` | String | ❌ | Store timezone | "America/Los_Angeles" |
| `isActive` | Boolean | ✅ | Store active status | true |
| `isVerified` | Boolean | ✅ | Store verification status | true |
| `storeType` | String | ✅ | Type of store | "Supermarket" |
| `halalCertification` | String | ✅ | Halal certification status | "Halal Certified" |
| `certificationAuthority` | String | ❌ | Certifying authority | "Islamic Food Council" |
| `certificationExpiry` | String | ❌ | Certification expiry date | "2024-12-31" |
| `phone` | String | ❌ | Store phone number | "+1-555-0123" |
| `website` | String | ❌ | Store website | "https://walmart.com" |
| `hours` | Map | ❌ | Operating hours | `{"mon": "8AM-10PM", "tue": "8AM-10PM"}` |
| `supportedCurrencies` | List<String> | ✅ | Supported currencies | ["USD", "EUR", "GBP"] |
| `defaultCurrency` | String | ✅ | Default currency | "USD" |
| `supportedLanguages` | List<String> | ❌ | Supported languages | ["en", "ar", "es"] |
| `defaultLanguage` | String | ❌ | Default language | "en" |
| `createdAt` | String | ✅ | Creation timestamp | "2024-01-15T10:00:00Z" |
| `updatedAt` | String | ✅ | Last update timestamp | "2024-01-15T10:00:00Z" |

**Sample Data:**
```json
{
  "storeId": "store-001",
  "storeName": "Walmart",
  "storeCode": "WALMART",
  "description": "Walmart Supercenter",
  "address": "123 Main St, City, State",
  "country": "US",
  "region": "California",
  "city": "Los Angeles",
  "postalCode": "90210",
  "coordinates": {
    "latitude": 40.7128,
    "longitude": -74.0060
  },
  "timezone": "America/Los_Angeles",
  "isActive": true,
  "isVerified": true,
  "storeType": "Supermarket",
  "halalCertification": "Halal Certified",
  "certificationAuthority": "Islamic Food and Nutrition Council",
  "certificationExpiry": "2024-12-31",
  "phone": "+1-555-0123",
  "website": "https://walmart.com",
  "hours": {
    "monday": "8AM-10PM",
    "tuesday": "8AM-10PM",
    "wednesday": "8AM-10PM",
    "thursday": "8AM-10PM",
    "friday": "8AM-11PM",
    "saturday": "8AM-11PM",
    "sunday": "8AM-9PM"
  },
  "supportedCurrencies": ["USD", "EUR", "GBP"],
  "defaultCurrency": "USD",
  "supportedLanguages": ["en", "ar", "es", "fr"],
  "defaultLanguage": "en",
  "createdAt": "2024-01-15T10:00:00Z",
  "updatedAt": "2024-01-15T10:00:00Z"
}
```

### 3. Products Table

| Attribute | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `productId` | String | ✅ | Unique product identifier | "prod-001" |
| `productName` | String | ✅ | Product name | "Organic Milk" |
| `categoryId` | String | ✅ | Category reference | "cat-001" |
| `brand` | String | ❌ | Product brand | "Horizon Organic" |
| `size` | String | ❌ | Product size/weight | "1 Gallon" |
| `sizeUnit` | String | ❌ | Unit of measurement | "gallon" |
| `sizeValue` | Number | ❌ | Numeric size value | 1 |
| `description` | String | ❌ | Product description | "Organic whole milk" |
| `ingredients` | List<String> | ❌ | List of ingredients | ["organic milk", "vitamin d3"] |
| `nutritionFacts` | Map | ❌ | Nutritional information | `{"calories": 120, "protein": "8g"}` |
| `halalStatus` | String | ✅ | Halal status | "Halal" |
| `halalCertification` | String | ❌ | Halal certification details | "Halal Certified" |
| `certificationAuthority` | String | ❌ | Certifying authority | "Islamic Food Council" |
| `barcode` | String | ❌ | Product barcode | "1234567890123" |
| `imageUrl` | String | ❌ | Product image URL | "https://example.com/milk.jpg" |
| `isActive` | Boolean | ✅ | Product active status | true |
| `translations` | Map | ❌ | Multi-language product names | `{"ar": "حليب عضوي", "es": "Leche orgánica"}` |
| `createdAt` | String | ✅ | Creation timestamp | "2024-01-15T10:00:00Z" |
| `updatedAt` | String | ✅ | Last update timestamp | "2024-01-15T10:00:00Z" |

**Sample Data:**
```json
{
  "productId": "prod-001",
  "productName": "Organic Milk",
  "categoryId": "cat-001",
  "brand": "Horizon Organic",
  "size": "1 Gallon",
  "sizeUnit": "gallon",
  "sizeValue": 1,
  "description": "Organic whole milk from grass-fed cows",
  "ingredients": ["organic milk", "vitamin d3"],
  "nutritionFacts": {
    "calories": 120,
    "protein": "8g",
    "fat": "5g",
    "carbohydrates": "12g",
    "sugar": "12g",
    "sodium": "100mg"
  },
  "halalStatus": "Halal",
  "halalCertification": "Halal Certified",
  "certificationAuthority": "Islamic Food and Nutrition Council",
  "barcode": "1234567890123",
  "imageUrl": "https://example.com/milk.jpg",
  "isActive": true,
  "translations": {
    "ar": "حليب عضوي",
    "es": "Leche orgánica",
    "fr": "Lait biologique",
    "de": "Bio-Milch"
  },
  "createdAt": "2024-01-15T10:00:00Z",
  "updatedAt": "2024-01-15T10:00:00Z"
}
```

### 4. ProductPrices Table

| Attribute | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `priceId` | String | ✅ | Unique price identifier | "price-001" |
| `productId` | String | ✅ | Product reference | "prod-001" |
| `storeId` | String | ✅ | Store reference | "store-001" |
| `price` | Number | ✅ | Current price | 2.50 |
| `currency` | String | ✅ | Price currency (from store) | "USD" |
| `isOnSale` | Boolean | ✅ | Sale status | false |
| `salePrice` | Number | ❌ | Sale price if applicable | 2.00 |
| `saleEndDate` | String | ❌ | Sale end date | "2024-01-20" |
| `isInStock` | Boolean | ✅ | Stock availability | true |
| `stockQuantity` | Number | ❌ | Available quantity | 50 |
| `stockUnit` | String | ❌ | Stock measurement unit | "units" |
| `lastUpdated` | String | ✅ | Last price update | "2024-01-15T10:30:00Z" |
| `updatedBy` | String | ✅ | Update source | "system" |
| `priceHistory` | List<Map> | ❌ | Price change history | `[{"price": 2.50, "date": "2024-01-15"}]` |
| `exchangeRate` | Number | ❌ | Exchange rate to base currency | 1.0 |
| `baseCurrency` | String | ❌ | Base currency for comparison | "USD" |

**Sample Data:**
```json
{
  "priceId": "price-001",
  "productId": "prod-001",
  "storeId": "store-001",
  "price": 2.50,
  "currency": "USD",
  "isOnSale": false,
  "salePrice": null,
  "saleEndDate": null,
  "isInStock": true,
  "stockQuantity": 50,
  "stockUnit": "units",
  "lastUpdated": "2024-01-15T10:30:00Z",
  "updatedBy": "system",
  "exchangeRate": 1.0,
  "baseCurrency": "USD",
  "priceHistory": [
    {
      "price": 2.50,
      "date": "2024-01-15T10:30:00Z",
      "change": 0.20,
      "currency": "USD"
    },
    {
      "price": 2.30,
      "date": "2024-01-15T09:00:00Z",
      "change": -0.10,
      "currency": "USD"
    }
  ]
}
```

### 5. UserStorePreferences Table

| Attribute | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `userId` | String | ✅ | User identifier | "user-001" |
| `storeId` | String | ✅ | Store identifier | "store-001" |
| `isEnabled` | Boolean | ✅ | Store enabled for user | true |
| `isFavorite` | Boolean | ✅ | Favorite store status | false |
| `notificationEnabled` | Boolean | ✅ | Price alerts enabled | true |
| `notificationTypes` | List<String> | ❌ | Alert types | ["price_drop", "stock_alert"] |
| `preferredCurrency` | String | ❌ | User's preferred currency | "USD" |
| `preferredLanguage` | String | ❌ | User's preferred language | "en" |
| `createdAt` | String | ✅ | Creation timestamp | "2024-01-15T10:00:00Z" |
| `updatedAt` | String | ✅ | Last update timestamp | "2024-01-15T10:00:00Z" |

**Sample Data:**
```json
{
  "userId": "user-001",
  "storeId": "store-001",
  "isEnabled": true,
  "isFavorite": false,
  "notificationEnabled": true,
  "notificationTypes": ["price_drop", "stock_alert", "new_product"],
  "preferredCurrency": "USD",
  "preferredLanguage": "en",
  "createdAt": "2024-01-15T10:00:00Z",
  "updatedAt": "2024-01-15T10:00:00Z"
}
```

## 🌍 **International Features**

### 1. **Multi-Currency Support**
- Each store can have multiple supported currencies
- Prices stored in store's local currency
- Exchange rates for comparison
- User preference for display currency

### 2. **Multi-Language Support**
- Product names and descriptions in multiple languages
- Store information in local languages
- User language preferences
- Automatic language detection

### 3. **Regional Flexibility**
- Country-specific store information
- Regional pricing and availability
- Local measurement units
- Regional certification requirements

### 4. **Generic Measurement Units**
- Flexible size units (gallon, liter, kg, lb, etc.)
- Automatic unit conversion
- Store-specific measurement preferences
- User measurement unit preferences

## 🔍 Global Secondary Indexes (GSI)

### Categories Table Indexes
```yaml
- IndexName: category-hierarchy-index
  KeySchema:
    - AttributeName: parentCategoryId
      KeyType: HASH
    - AttributeName: sortOrder
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: category-active-index
  KeySchema:
    - AttributeName: isActive
      KeyType: HASH
    - AttributeName: sortOrder
      KeyType: RANGE
  Projection:
    ProjectionType: ALL
```

### Stores Table Indexes
```yaml
- IndexName: store-country-region-index
  KeySchema:
    - AttributeName: country
      KeyType: HASH
    - AttributeName: region
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: store-currency-index
  KeySchema:
    - AttributeName: defaultCurrency
      KeyType: HASH
    - AttributeName: isActive
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: store-halal-status-index
  KeySchema:
    - AttributeName: halalCertification
      KeyType: HASH
    - AttributeName: isVerified
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: store-type-location-index
  KeySchema:
    - AttributeName: storeType
      KeyType: HASH
    - AttributeName: isActive
      KeyType: RANGE
  Projection:
    ProjectionType: ALL
```

### Products Table Indexes
```yaml
- IndexName: product-category-index
  KeySchema:
    - AttributeName: categoryId
      KeyType: HASH
    - AttributeName: productName
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: product-halal-status-index
  KeySchema:
    - AttributeName: halalStatus
      KeyType: HASH
    - AttributeName: isActive
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: product-brand-index
  KeySchema:
    - AttributeName: brand
      KeyType: HASH
    - AttributeName: productName
      KeyType: RANGE
  Projection:
    ProjectionType: ALL
```

### ProductPrices Table Indexes
```yaml
- IndexName: product-store-price-index
  KeySchema:
    - AttributeName: productId
      KeyType: HASH
    - AttributeName: price
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: store-product-price-index
  KeySchema:
    - AttributeName: storeId
      KeyType: HASH
    - AttributeName: price
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: price-currency-index
  KeySchema:
    - AttributeName: currency
      KeyType: HASH
    - AttributeName: lastUpdated
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: price-update-index
  KeySchema:
    - AttributeName: lastUpdated
      KeyType: HASH
    - AttributeName: priceId
      KeyType: RANGE
  Projection:
    ProjectionType: ALL
```

### UserStorePreferences Table Indexes
```yaml
- IndexName: user-preferences-index
  KeySchema:
    - AttributeName: userId
      KeyType: HASH
    - AttributeName: isEnabled
      KeyType: RANGE
  Projection:
    ProjectionType: ALL

- IndexName: store-users-index
  KeySchema:
    - AttributeName: storeId
      KeyType: HASH
    - AttributeName: isEnabled
      KeyType: RANGE
  Projection:
    ProjectionType: ALL
```

## 🔗 Query Patterns & Access Patterns

### 1. Get Products by Category with Prices (Multi-Currency)
```javascript
// Query products in a category
const products = await dynamodb.query({
  TableName: 'Products',
  IndexName: 'product-category-index',
  KeyConditionExpression: 'categoryId = :categoryId',
  ExpressionAttributeValues: { ':categoryId': 'cat-001' }
}).promise();

// Get prices for each product across stores with currency conversion
for (const product of products.Items) {
  const prices = await dynamodb.query({
    TableName: 'ProductPrices',
    IndexName: 'product-store-price-index',
    KeyConditionExpression: 'productId = :productId',
    ExpressionAttributeValues: { ':productId': product.productId }
  }).promise();
  
  // Convert all prices to user's preferred currency
  product.prices = await Promise.all(
    prices.Items.map(async (priceItem) => {
      const store = await dynamodb.get({
        TableName: 'Stores',
        Key: { storeId: priceItem.storeId }
      }).promise();
      
      return {
        ...priceItem,
        store: store.Item,
        convertedPrice: await convertCurrency(
          priceItem.price,
          priceItem.currency,
          userPreferredCurrency
        )
      };
    })
  );
}
```

### 2. Get User's Enabled Stores by Region
```javascript
// Get user's store preferences
const userStores = await dynamodb.query({
  TableName: 'UserStorePreferences',
  IndexName: 'user-preferences-index',
  KeyConditionExpression: 'userId = :userId AND isEnabled = :isEnabled',
  ExpressionAttributeValues: { 
    ':userId': 'user-001',
    ':isEnabled': true
  }
}).promise();

// Get store details with regional information
const storeIds = userStores.Items.map(pref => pref.storeId);
const stores = await Promise.all(
  storeIds.map(storeId => 
    dynamodb.get({
      TableName: 'Stores',
      Key: { storeId }
    }).promise()
  )
);

// Filter by user's region if specified
const userRegion = userProfile.region;
const regionalStores = stores
  .map(store => store.Item)
  .filter(store => !userRegion || store.region === userRegion);
```

### 3. Compare Prices Across Selected Stores (Multi-Currency)
```javascript
// Get product prices for specific stores
const prices = await dynamodb.query({
  TableName: 'ProductPrices',
  IndexName: 'product-store-price-index',
  KeyConditionExpression: 'productId = :productId',
  FilterExpression: 'storeId IN (:store1, :store2)',
  ExpressionAttributeValues: {
    ':productId': 'prod-001',
    ':store1': 'store-001',
    ':store2': 'store-002'
  }
}).promise();

// Convert all prices to a common currency for comparison
const baseCurrency = 'USD';
const convertedPrices = await Promise.all(
  prices.Items.map(async (priceItem) => {
    const convertedPrice = await convertCurrency(
      priceItem.price,
      priceItem.currency,
      baseCurrency
    );
    
    return {
      ...priceItem,
      convertedPrice,
      baseCurrency
    };
  })
);

// Sort by converted price for fair comparison
const sortedPrices = convertedPrices.sort((a, b) => a.convertedPrice - b.convertedPrice);
```

### 4. Get Store's Product Inventory by Currency
```javascript
// Get all products in a store with currency filtering
const storeProducts = await dynamodb.query({
  TableName: 'ProductPrices',
  IndexName: 'store-product-price-index',
  KeyConditionExpression: 'storeId = :storeId',
  FilterExpression: 'isInStock = :isInStock AND currency = :currency',
  ExpressionAttributeValues: {
    ':storeId': 'store-001',
    ':isInStock': true,
    ':currency': 'USD'
  }
}).promise();

// Get product details with translations
for (const priceItem of storeProducts.Items) {
  const product = await dynamodb.get({
    TableName: 'Products',
    Key: { productId: priceItem.productId }
  }).promise();
  
  // Get product name in user's preferred language
  const userLanguage = userProfile.preferredLanguage || 'en';
  const productName = product.Item.translations?.[userLanguage] || product.Item.productName;
  
  priceItem.product = {
    ...product.Item,
    localizedName: productName
  };
}
```

## 🌱 Data Seeding Strategy

### 1. Seed Categories with Translations
```javascript
const categories = [
  {
    categoryId: 'cat-001',
    categoryName: 'Dairy',
    translations: {
      'ar': 'منتجات الألبان',
      'es': 'Productos lácteos',
      'fr': 'Produits laitiers',
      'de': 'Milchprodukte'
    }
  },
  {
    categoryId: 'cat-002',
    categoryName: 'Meat',
    translations: {
      'ar': 'اللحوم',
      'es': 'Carnes',
      'fr': 'Viandes',
      'de': 'Fleisch'
    }
  }
];

for (const category of categories) {
  await dynamodb.put({
    TableName: 'Categories',
    Item: {
      ...category,
      isActive: true,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    }
  }).promise();
}
```

### 2. Seed Stores with Regional Settings
```javascript
const stores = [
  {
    storeId: 'store-001',
    storeName: 'Walmart',
    country: 'US',
    region: 'California',
    defaultCurrency: 'USD',
    supportedCurrencies: ['USD', 'EUR'],
    supportedLanguages: ['en', 'ar', 'es']
  },
  {
    storeId: 'store-002',
    storeName: 'Carrefour',
    country: 'FR',
    region: 'Île-de-France',
    defaultCurrency: 'EUR',
    supportedCurrencies: ['EUR', 'USD'],
    supportedLanguages: ['fr', 'en', 'ar']
  }
];

for (const store of stores) {
  await dynamodb.put({
    TableName: 'Stores',
    Item: {
      ...store,
      isActive: true,
      isVerified: true,
      halalCertification: 'Halal Certified',
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    }
  }).promise();
}
```

### 3. Seed Products with Translations
```javascript
const products = [
  {
    productId: 'prod-001',
    productName: 'Organic Milk',
    translations: {
      'ar': 'حليب عضوي',
      'es': 'Leche orgánica',
      'fr': 'Lait biologique'
    },
    sizeUnit: 'gallon',
    sizeValue: 1
  }
];

for (const product of products) {
  await dynamodb.put({
    TableName: 'Products',
    Item: {
      ...product,
      categoryId: 'cat-001',
      halalStatus: 'Halal',
      isActive: true,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    }
  }).promise();
}
```

### 4. Seed Product Prices with Currency
```javascript
const prices = [
  {
    priceId: 'price-001',
    productId: 'prod-001',
    storeId: 'store-001',
    price: 2.50,
    currency: 'USD'
  },
  {
    priceId: 'price-002',
    productId: 'prod-001',
    storeId: 'store-002',
    price: 2.20,
    currency: 'EUR'
  }
];

for (const price of prices) {
  await dynamodb.put({
    TableName: 'ProductPrices',
    Item: {
      ...price,
      isInStock: true,
      lastUpdated: new Date().toISOString(),
      updatedBy: 'system'
    }
  }).promise();
}
```

## 📊 Performance Considerations

### 1. Efficient Querying
- Use GSI for complex queries
- Implement pagination for large result sets
- Cache frequently accessed data
- Use batch operations for multiple items

### 2. Multi-Currency Optimization
- Store exchange rates in cache
- Pre-calculate converted prices
- Use batch currency conversion
- Implement currency fallbacks

### 3. International Features
- Language detection and fallbacks
- Regional content caching
- Timezone-aware operations
- Localized search indexing

## 🔒 Security & Compliance

### 1. Data Protection
- Encrypt sensitive data at rest and in transit
- Implement proper IAM roles and policies
- Regular security audits and updates
- Compliance with international data protection regulations

### 2. Access Control
- User-specific store access
- Role-based permissions
- Audit logging for all operations
- Secure API endpoints

### 3. Regional Compliance
- GDPR compliance for EU users
- CCPA compliance for California users
- Local data residency requirements
- Regional certification standards

---

*This generic, international multi-table schema provides a robust, scalable, and flexible foundation for the SmartCart platform, enabling global grocery price comparison with multi-currency support, multi-language capabilities, and regional flexibility.*
