# 🔌 SmartCart API Design Documentation (Multi-Table Schema)

## API Overview

**Base URL:** `https://api.smartcart.com/v1`  
**Content Type:** `application/json`  
**Authentication:** API Key (future: JWT with Cognito)  
**Rate Limiting:** 1000 requests per hour per API key

## 🔑 Authentication & Security

### API Key Authentication
```http
Authorization: Bearer YOUR_API_KEY
X-API-Key: YOUR_API_KEY
```

### Rate Limiting Headers
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1642233600
```

## 📋 API Endpoints

### 1. GET /categories
Retrieves a list of product categories with optional hierarchy support.

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `parentCategoryId` | String | ❌ | Filter by parent category | `parentCategoryId=cat-food` |
| `isActive` | Boolean | ❌ | Filter by active status | `isActive=true` |
| `language` | String | ❌ | Language for translations | `language=ar` |
| `limit` | Number | ❌ | Number of items per page (max 100) | `limit=20` |
| `nextToken` | String | ❌ | Pagination token | `nextToken=abc123` |

#### Request Example
```http
GET /categories?isActive=true&language=ar&limit=20
Authorization: Bearer YOUR_API_KEY
```

#### Response Example
```json
{
  "categories": [
    {
      "categoryId": "cat-001",
      "categoryName": "Dairy",
      "description": "Dairy products including milk, cheese, yogurt",
      "parentCategoryId": null,
      "isActive": true,
      "icon": "milk-icon.svg",
      "sortOrder": 1,
      "translations": {
        "ar": "منتجات الألبان",
        "es": "Productos lácteos",
        "fr": "Produits laitiers"
      },
      "metadata": {
        "color": "#FF6B6B",
        "popular": true
      }
    }
  ],
  "pagination": {
    "nextToken": "eyJjYXRlZ29yeUlkIjoiY2F0LTAwMSJ9",
    "hasMore": true,
    "totalCount": 50
  }
}
```

### 2. GET /stores
Retrieves a list of stores with regional and currency information.

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `country` | String | ❌ | Filter by country code | `country=US` |
| `region` | String | ❌ | Filter by region/state | `region=California` |
| `city` | String | ❌ | Filter by city | `city=Los Angeles` |
| `storeType` | String | ❌ | Filter by store type | `storeType=Supermarket` |
| `halalCertification` | String | ❌ | Filter by Halal status | `halalCertification=Halal Certified` |
| `currency` | String | ❌ | Filter by supported currency | `currency=USD` |
| `isActive` | Boolean | ❌ | Filter by active status | `isActive=true` |
| `limit` | Number | ❌ | Number of items per page (max 100) | `limit=20` |
| `nextToken` | String | ❌ | Pagination token | `nextToken=abc123` |

#### Request Example
```http
GET /stores?country=US&halalCertification=Halal Certified&currency=USD&limit=20
Authorization: Bearer YOUR_API_KEY
```

#### Response Example
```json
{
  "stores": [
    {
      "storeId": "store-001",
      "storeName": "Walmart",
      "storeCode": "WALMART",
      "description": "Walmart Supercenter",
      "address": "123 Main St, City, State",
      "country": "US",
      "region": "California",
      "city": "Los Angeles",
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
      "supportedCurrencies": ["USD", "EUR", "GBP"],
      "defaultCurrency": "USD",
      "supportedLanguages": ["en", "ar", "es", "fr"],
      "defaultLanguage": "en",
      "hours": {
        "monday": "8AM-10PM",
        "tuesday": "8AM-10PM"
      }
    }
  ],
  "pagination": {
    "nextToken": "eyJzdG9yZUlkIjoic3RvcmUtMDAxIn0=",
    "hasMore": true,
    "totalCount": 150
  }
}
```

### 3. GET /products
Retrieves a list of products with optional filtering and pagination.

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `categoryId` | String | ❌ | Filter by category | `categoryId=cat-001` |
| `halalStatus` | String | ❌ | Filter by Halal status | `halalStatus=Halal` |
| `brand` | String | ❌ | Filter by brand | `brand=Horizon Organic` |
| `isActive` | Boolean | ❌ | Filter by active status | `isActive=true` |
| `language` | String | ❌ | Language for translations | `language=ar` |
| `limit` | Number | ❌ | Number of items per page (max 100) | `limit=20` |
| `nextToken` | String | ❌ | Pagination token | `nextToken=abc123` |

#### Request Example
```http
GET /products?categoryId=cat-001&halalStatus=Halal&language=ar&limit=20
Authorization: Bearer YOUR_API_KEY
```

#### Response Example
```json
{
  "products": [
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
        "fat": "5g"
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
        "fr": "Lait biologique"
      }
    }
  ],
  "pagination": {
    "nextToken": "eyJwcm9kdWN0SWQiOiJwcm9kLTAwMSJ9",
    "hasMore": true,
    "totalCount": 200
  }
}
```

### 4. GET /products/{productId}/prices
Retrieves prices for a specific product across all stores with currency conversion.

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `currency` | String | ❌ | Target currency for conversion | `currency=USD` |
| `storeIds` | String | ❌ | Comma-separated store IDs | `storeIds=store-001,store-002` |
| `includeHistory` | Boolean | ❌ | Include price history | `includeHistory=true` |
| `limit` | Number | ❌ | Number of stores per page (max 50) | `limit=20` |

#### Request Example
```http
GET /products/prod-001/prices?currency=USD&storeIds=store-001,store-002&includeHistory=true
Authorization: Bearer YOUR_API_KEY
```

#### Response Example
```json
{
  "productId": "prod-001",
  "productName": "Organic Milk",
  "categoryId": "cat-001",
  "prices": [
    {
      "priceId": "price-001",
      "storeId": "store-001",
      "storeName": "Walmart",
      "price": 2.50,
      "currency": "USD",
      "convertedPrice": 2.50,
      "targetCurrency": "USD",
      "exchangeRate": 1.0,
      "isOnSale": false,
      "salePrice": null,
      "isInStock": true,
      "stockQuantity": 50,
      "lastUpdated": "2024-01-15T10:30:00Z",
      "priceHistory": [
        {
          "price": 2.50,
          "date": "2024-01-15T10:30:00Z",
          "change": 0.20,
          "currency": "USD"
        }
      ]
    }
  ],
  "priceComparison": {
    "cheapestStore": "store-002",
    "cheapestPrice": 2.30,
    "cheapestCurrency": "USD",
    "mostExpensiveStore": "store-003",
    "mostExpensivePrice": 2.80,
    "mostExpensiveCurrency": "USD",
    "priceDifference": 0.50,
    "savingsPercentage": 17.86
  }
}
```

### 5. GET /compare-prices
Compares prices across stores for a specific product with multi-currency support.

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `productId` | String | ✅ | Product ID to compare | `productId=prod-001` |
| `storeIds` | String | ❌ | Comma-separated store IDs | `storeIds=store-001,store-002` |
| `targetCurrency` | String | ❌ | Target currency for comparison | `targetCurrency=USD` |
| `includeDetails` | Boolean | ❌ | Include product details | `includeDetails=true` |

#### Request Example
```http
GET /compare-prices?productId=prod-001&storeIds=store-001,store-002&targetCurrency=USD
Authorization: Bearer YOUR_API_KEY
```

#### Response Example
```json
{
  "productId": "prod-001",
  "productName": "Organic Milk",
  "categoryId": "cat-001",
  "targetCurrency": "USD",
  "totalStores": 2,
  "priceComparison": {
    "cheapestStore": "store-002",
    "cheapestPrice": 2.30,
    "cheapestCurrency": "USD",
    "mostExpensiveStore": "store-001",
    "mostExpensivePrice": 2.50,
    "mostExpensiveCurrency": "USD",
    "priceDifference": 0.20,
    "savingsPercentage": 8.00
  },
  "stores": [
    {
      "storeId": "store-001",
      "storeName": "Walmart",
      "price": 2.50,
      "currency": "USD",
      "convertedPrice": 2.50,
      "rank": 2,
      "color": "red",
      "isInStock": true,
      "lastUpdated": "2024-01-15T10:30:00Z"
    },
    {
      "storeId": "store-002",
      "storeName": "Target",
      "price": 2.30,
      "currency": "USD",
      "convertedPrice": 2.30,
      "rank": 1,
      "color": "green",
      "isInStock": true,
      "lastUpdated": "2024-01-15T10:25:00Z"
    }
  ]
}
```

### 6. GET /halal-status/{productId}
Returns Halal status for a specific product with certification details.

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `storeId` | String | ❌ | Specific store (optional) | `storeId=store-001` |
| `language` | String | ❌ | Language for response | `language=ar` |

#### Request Example
```http
GET /halal-status/prod-001?storeId=store-001&language=ar
Authorization: Bearer YOUR_API_KEY
```

#### Response Example
```json
{
  "productId": "prod-001",
  "productName": "Organic Milk",
  "halalStatus": "Halal",
  "certification": {
    "status": "Halal Certified",
    "authority": "Islamic Food and Nutrition Council of America",
    "certificateNumber": "IFANCA-2024-001",
    "expiryDate": "2024-12-31",
    "verificationSource": "Official certification"
  },
  "lastVerified": "2024-01-15T10:30:00Z",
  "confidence": 0.95,
  "translations": {
    "ar": "حلال معتمد",
    "es": "Halal Certificado",
    "fr": "Halal Certifié"
  }
}
```

### 7. POST /products
Adds a new product to the system.

#### Request Body Schema
```json
{
  "productName": "string (required)",
  "categoryId": "string (required)",
  "brand": "string (optional)",
  "size": "string (optional)",
  "sizeUnit": "string (optional)",
  "sizeValue": "number (optional)",
  "description": "string (optional)",
  "ingredients": "array of strings (optional)",
  "nutritionFacts": "object (optional)",
  "halalStatus": "string (required, enum: ['Halal', 'Haram', 'Unknown'])",
  "halalCertification": "string (optional)",
  "certificationAuthority": "string (optional)",
  "barcode": "string (optional)",
  "imageUrl": "string (optional)",
  "translations": "object (optional)"
}
```

#### Request Example
```http
POST /products
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json

{
  "productName": "Organic Milk",
  "categoryId": "cat-001",
  "brand": "Horizon Organic",
  "size": "1 Gallon",
  "sizeUnit": "gallon",
  "sizeValue": 1,
  "halalStatus": "Halal",
  "translations": {
    "ar": "حليب عضوي",
    "es": "Leche orgánica"
  }
}
```

#### Response Example
```json
{
  "message": "Product added successfully",
  "productId": "prod-001",
  "product": {
    "productId": "prod-001",
    "productName": "Organic Milk",
    "categoryId": "cat-001",
    "halalStatus": "Halal",
    "isActive": true,
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

### 8. POST /products/{productId}/prices
Adds or updates a product price for a specific store.

#### Request Body Schema
```json
{
  "storeId": "string (required)",
  "price": "number (required, min: 0.01)",
  "currency": "string (required)",
  "isOnSale": "boolean (optional)",
  "salePrice": "number (optional)",
  "saleEndDate": "string (optional, ISO date)",
  "isInStock": "boolean (required)",
  "stockQuantity": "number (optional)",
  "stockUnit": "string (optional)"
}
```

#### Request Example
```http
POST /products/prod-001/prices
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json

{
  "storeId": "store-001",
  "price": 2.50,
  "currency": "USD",
  "isInStock": true,
  "stockQuantity": 50
}
```

#### Response Example
```json
{
  "message": "Product price added successfully",
  "priceId": "price-001",
  "price": {
    "priceId": "price-001",
    "productId": "prod-001",
    "storeId": "store-001",
    "price": 2.50,
    "currency": "USD",
    "isInStock": true,
    "lastUpdated": "2024-01-15T10:30:00Z"
  }
}
```

### 9. GET /user/{userId}/store-preferences
Retrieves user's store preferences and enabled stores.

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `includeStoreDetails` | Boolean | ❌ | Include full store information | `includeStoreDetails=true` |

#### Request Example
```http
GET /user/user-001/store-preferences?includeStoreDetails=true
Authorization: Bearer YOUR_API_KEY
```

#### Response Example
```json
{
  "userId": "user-001",
  "preferences": {
    "preferredCurrency": "USD",
    "preferredLanguage": "en",
    "defaultRegion": "California"
  },
  "enabledStores": [
    {
      "storeId": "store-001",
      "isEnabled": true,
      "isFavorite": false,
      "notificationEnabled": true,
      "notificationTypes": ["price_drop", "stock_alert"],
      "store": {
        "storeName": "Walmart",
        "storeCode": "WALMART",
        "country": "US",
        "region": "California",
        "defaultCurrency": "USD"
      }
    }
  ]
}
```

### 10. POST /user/{userId}/store-preferences
Updates user's store preferences.

#### Request Body Schema
```json
{
  "storePreferences": [
    {
      "storeId": "string (required)",
      "isEnabled": "boolean (required)",
      "isFavorite": "boolean (optional)",
      "notificationEnabled": "boolean (optional)",
      "notificationTypes": "array of strings (optional)"
    }
  ],
  "userPreferences": {
    "preferredCurrency": "string (optional)",
    "preferredLanguage": "string (optional)",
    "defaultRegion": "string (optional)"
  }
}
```

## 🔍 Advanced Filtering Strategies

### 1. Multi-Table Filtering
```http
# Get products in a category with prices in specific stores
GET /products?categoryId=cat-001&storeIds=store-001,store-002

# Get stores in a region with specific Halal certification
GET /stores?country=US&region=California&halalCertification=Halal Certified

# Get products with prices in a specific currency
GET /products/prod-001/prices?currency=USD
```

### 2. Language and Regional Filtering
```http
# Get categories in Arabic
GET /categories?language=ar

# Get stores in California with Spanish support
GET /stores?region=California&supportedLanguages=es

# Get products with Arabic translations
GET /products?language=ar&halalStatus=Halal
```

### 3. Currency and Price Filtering
```http
# Get products with prices under $5 in USD
GET /products/prod-001/prices?maxPrice=5.00&currency=USD

# Compare prices across different currencies
GET /compare-prices?productId=prod-001&targetCurrency=EUR
```

## 📊 Response Format Standards

### Success Response Structure
```json
{
  "success": true,
  "data": { /* response data */ },
  "pagination": { /* pagination info */ },
  "filters": { /* applied filters */ },
  "timestamp": "2024-01-15T10:30:00Z",
  "requestId": "req-123456789"
}
```

### Error Response Structure
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid product data",
    "details": {
      "field": "productName",
      "value": "",
      "constraint": "required"
    }
  },
  "timestamp": "2024-01-15T10:30:00Z",
  "requestId": "req-123456789"
}
```

## ⚠️ Error Handling

### HTTP Status Codes
| Status Code | Description | Use Case |
|-------------|-------------|----------|
| 200 | OK | Successful request |
| 201 | Created | Product/price added successfully |
| 400 | Bad Request | Validation error, invalid parameters |
| 401 | Unauthorized | Missing or invalid API key |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Product, store, or category not found |
| 409 | Conflict | Product already exists in store |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |

### Error Codes
| Error Code | Description | HTTP Status |
|------------|-------------|-------------|
| `VALIDATION_ERROR` | Input validation failed | 400 |
| `PRODUCT_NOT_FOUND` | Product doesn't exist | 404 |
| `STORE_NOT_FOUND` | Store doesn't exist | 404 |
| `CATEGORY_NOT_FOUND` | Category doesn't exist | 404 |
| `DUPLICATE_PRICE` | Price already exists for product-store | 409 |
| `CURRENCY_NOT_SUPPORTED` | Store doesn't support currency | 400 |
| `INSUFFICIENT_PERMISSIONS` | API key lacks required permissions | 403 |
| `RATE_LIMIT_EXCEEDED` | Too many requests | 429 |
| `INTERNAL_ERROR` | Server error | 500 |

## 🔄 Pagination

### Pagination Parameters
- `limit`: Number of items per page (default: 20, max: 100)
- `nextToken`: Token for next page (returned in response)

### Pagination Response
```json
{
  "pagination": {
    "nextToken": "eyJwcm9kdWN0SWQiOiJwcm9kLTAwMSJ9",
    "hasMore": true,
    "totalCount": 150,
    "currentPage": 1,
    "totalPages": 8
  }
}
```

## 📈 Performance Optimization

### 1. Response Caching
```http
# Cache categories for 1 hour
Cache-Control: public, max-age=3600

# Cache store information for 30 minutes
Cache-Control: public, max-age=1800

# Cache product prices for 5 minutes
Cache-Control: public, max-age=300
```

### 2. Partial Responses
```http
# Get only essential product fields
GET /products?fields=productId,productName,halalStatus

# Get products without translations
GET /products?excludeFields=translations,ingredients
```

## 🧪 Testing & Development

### Test Environment
- **Base URL:** `https://dev-api.smartcart.com/v1`
- **Test API Key:** `test-key-12345`
- **Mock Data:** Available for all tables

### Postman Collection
Download the SmartCart API Postman collection for easy testing:
[SmartCart API Collection](https://api.smartcart.com/docs/postman-collection.json)

### API Documentation
Interactive API documentation available at:
[SmartCart API Docs](https://api.smartcart.com/docs)

---

*This API design provides a robust foundation for the SmartCart platform with comprehensive multi-table support, multi-currency capabilities, and international features.*
