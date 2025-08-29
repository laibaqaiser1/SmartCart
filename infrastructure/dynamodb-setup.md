# 🗄️ DynamoDB Setup Guide (Multi-Table Schema)

## Overview

SmartCart uses a **multi-table DynamoDB architecture** designed for scalability, performance, and international support. The schema is optimized for:

- **Multi-currency support** (store-based currencies)
- **Multi-language support** (product and category translations)
- **Regional flexibility** (store locations, timezones)
- **User personalization** (store preferences, currency preferences)
- **Efficient querying** across multiple dimensions

## 🏗️ Table Architecture

### 1. **Categories Table**
Stores product categories with hierarchical support and multi-language translations.

```json
{
  "TableName": "smartcart-categories",
  "KeySchema": [
    {
      "AttributeName": "categoryId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "categoryId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "parentCategoryId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "isActive",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "ParentCategoryIndex",
      "KeySchema": [
        {
          "AttributeName": "parentCategoryId",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isActive",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 5,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "ActiveCategoriesIndex",
      "KeySchema": [
        {
          "AttributeName": "isActive",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "sortOrder",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 5,
        "WriteCapacityUnits": 5
      }
    }
  ],
  "ProvisionedThroughput": {
    "ReadCapacityUnits": 10,
    "WriteCapacityUnits": 10
  }
}
```

### 2. **Stores Table**
Stores store information with regional data, currency support, and Halal certification.

```json
{
  "TableName": "smartcart-stores",
  "KeySchema": [
    {
      "AttributeName": "storeId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "storeId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "storeCode",
      "AttributeType": "S"
    },
    {
      "AttributeName": "country",
      "AttributeType": "S"
    },
    {
      "AttributeName": "region",
      "AttributeType": "S"
    },
    {
      "AttributeName": "city",
      "AttributeType": "S"
    },
    {
      "AttributeName": "isActive",
      "AttributeType": "S"
    },
    {
      "AttributeName": "halalCertification",
      "AttributeType": "S"
    },
    {
      "AttributeName": "storeType",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "StoreCodeIndex",
      "KeySchema": [
        {
          "AttributeName": "storeCode",
          "KeyType": "HASH"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 5,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "LocationIndex",
      "KeySchema": [
        {
          "AttributeName": "country",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "region",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "CityIndex",
      "KeySchema": [
        {
          "AttributeName": "city",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isActive",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "HalalCertificationIndex",
      "KeySchema": [
        {
          "AttributeName": "halalCertification",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isActive",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 5,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "StoreTypeIndex",
      "KeySchema": [
        {
          "AttributeName": "storeType",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isActive",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 5,
        "WriteCapacityUnits": 5
      }
    }
  ],
  "ProvisionedThroughput": {
    "ReadCapacityUnits": 20,
    "WriteCapacityUnits": 10
  }
}
```

### 3. **Products Table**
Stores product information with category relationships and multi-language support.

```json
{
  "TableName": "smartcart-products",
  "KeySchema": [
    {
      "AttributeName": "productId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "productId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "categoryId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "barcode",
      "AttributeType": "S"
    },
    {
      "AttributeName": "halalStatus",
      "AttributeType": "S"
    },
    {
      "AttributeName": "brand",
      "AttributeType": "S"
    },
    {
      "AttributeName": "isActive",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "CategoryIndex",
      "KeySchema": [
        {
          "AttributeName": "categoryId",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isActive",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 15,
        "WriteCapacityUnits": 10
      }
    },
    {
      "IndexName": "BarcodeIndex",
      "KeySchema": [
        {
          "AttributeName": "barcode",
          "KeyType": "HASH"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "HalalStatusIndex",
      "KeySchema": [
        {
          "AttributeName": "halalStatus",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isActive",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "BrandIndex",
      "KeySchema": [
        {
          "AttributeName": "brand",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isActive",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    }
  ],
  "ProvisionedThroughput": {
    "ReadCapacityUnits": 25,
    "WriteCapacityUnits": 15
  }
}
```

### 4. **ProductPrices Table**
Stores product prices across stores with currency support and price history.

```json
{
  "TableName": "smartcart-product-prices",
  "KeySchema": [
    {
      "AttributeName": "priceId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "priceId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "productId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "storeId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "currency",
      "AttributeType": "S"
    },
    {
      "AttributeName": "isOnSale",
      "AttributeType": "S"
    },
    {
      "AttributeName": "isInStock",
      "AttributeType": "S"
    },
    {
      "AttributeName": "lastUpdated",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "ProductStoreIndex",
      "KeySchema": [
        {
          "AttributeName": "productId",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "storeId",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 20,
        "WriteCapacityUnits": 15
      }
    },
    {
      "IndexName": "StoreProductIndex",
      "KeySchema": [
        {
          "AttributeName": "storeId",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "productId",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 20,
        "WriteCapacityUnits": 15
      }
    },
    {
      "IndexName": "CurrencyIndex",
      "KeySchema": [
        {
          "AttributeName": "currency",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "lastUpdated",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 15,
        "WriteCapacityUnits": 10
      }
    },
    {
      "IndexName": "SaleIndex",
      "KeySchema": [
        {
          "AttributeName": "isOnSale",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "lastUpdated",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "StockIndex",
      "KeySchema": [
        {
          "AttributeName": "isInStock",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "lastUpdated",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    }
  ],
  "ProvisionedThroughput": {
    "ReadCapacityUnits": 50,
    "WriteCapacityUnits": 30
  }
}
```

### 5. **UserStorePreferences Table**
Stores user preferences for stores and personalization settings.

```json
{
  "TableName": "smartcart-user-store-preferences",
  "KeySchema": [
    {
      "AttributeName": "userId",
      "KeyType": "HASH"
    },
    {
      "AttributeName": "storeId",
      "KeyType": "RANGE"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "userId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "storeId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "isEnabled",
      "AttributeType": "S"
    },
    {
      "AttributeName": "isFavorite",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "UserEnabledStoresIndex",
      "KeySchema": [
        {
          "AttributeName": "userId",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isEnabled",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    },
    {
      "IndexName": "UserFavoriteStoresIndex",
      "KeySchema": [
        {
          "AttributeName": "userId",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "isFavorite",
          "KeyType": "RANGE"
        }
      ],
      "Projection": {
        "ProjectionType": "ALL"
      },
      "ProvisionedThroughput": {
        "ReadCapacityUnits": 10,
        "WriteCapacityUnits": 5
      }
    }
  ],
  "ProvisionedThroughput": {
    "ReadCapacityUnits": 15,
    "WriteCapacityUnits": 10
  }
}
```

## 🚀 AWS CLI Commands

### Create All Tables
```bash
# Create Categories Table
aws dynamodb create-table \
  --table-name smartcart-categories \
  --attribute-definitions \
    AttributeName=categoryId,AttributeType=S \
    AttributeName=parentCategoryId,AttributeType=S \
    AttributeName=isActive,AttributeType=S \
  --key-schema AttributeName=categoryId,KeyType=HASH \
  --global-secondary-indexes \
    IndexName=ParentCategoryIndex,KeySchema=[{AttributeName=parentCategoryId,KeyType=HASH},{AttributeName=isActive,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5} \
    IndexName=ActiveCategoriesIndex,KeySchema=[{AttributeName=isActive,KeyType=HASH},{AttributeName=sortOrder,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5} \
  --provisioned-throughput ReadCapacityUnits=10,WriteCapacityUnits=10

# Create Stores Table
aws dynamodb create-table \
  --table-name smartcart-stores \
  --attribute-definitions \
    AttributeName=storeId,AttributeType=S \
    AttributeName=storeCode,AttributeType=S \
    AttributeName=country,AttributeType=S \
    AttributeName=region,AttributeType=S \
    AttributeName=city,AttributeType=S \
    AttributeName=isActive,AttributeType=S \
    AttributeName=halalCertification,AttributeType=S \
    AttributeName=storeType,AttributeType=S \
  --key-schema AttributeName=storeId,KeyType=HASH \
  --global-secondary-indexes \
    IndexName=StoreCodeIndex,KeySchema=[{AttributeName=storeCode,KeyType=HASH}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5} \
    IndexName=LocationIndex,KeySchema=[{AttributeName=country,KeyType=HASH},{AttributeName=region,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
    IndexName=CityIndex,KeySchema=[{AttributeName=city,KeyType=HASH},{AttributeName=isActive,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
    IndexName=HalalCertificationIndex,KeySchema=[{AttributeName=halalCertification,KeyType=HASH},{AttributeName=isActive,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5} \
    IndexName=StoreTypeIndex,KeySchema=[{AttributeName=storeType,KeyType=HASH},{AttributeName=isActive,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5} \
  --provisioned-throughput ReadCapacityUnits=20,WriteCapacityUnits=10

# Create Products Table
aws dynamodb create-table \
  --table-name smartcart-products \
  --attribute-definitions \
    AttributeName=productId,AttributeType=S \
    AttributeName=categoryId,AttributeType=S \
    AttributeName=barcode,AttributeType=S \
    AttributeName=halalStatus,AttributeType=S \
    AttributeName=brand,AttributeType=S \
    AttributeName=isActive,AttributeType=S \
  --key-schema AttributeName=productId,KeyType=HASH \
  --global-secondary-indexes \
    IndexName=CategoryIndex,KeySchema=[{AttributeName=categoryId,KeyType=HASH},{AttributeName=isActive,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=15,WriteCapacityUnits=10} \
    IndexName=BarcodeIndex,KeySchema=[{AttributeName=barcode,KeyType=HASH}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
    IndexName=HalalStatusIndex,KeySchema=[{AttributeName=halalStatus,KeyType=HASH},{AttributeName=isActive,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
    IndexName=BrandIndex,KeySchema=[{AttributeName=brand,KeyType=HASH},{AttributeName=isActive,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
  --provisioned-throughput ReadCapacityUnits=25,WriteCapacityUnits=15

# Create ProductPrices Table
aws dynamodb create-table \
  --table-name smartcart-product-prices \
  --attribute-definitions \
    AttributeName=priceId,AttributeType=S \
    AttributeName=productId,AttributeType=S \
    AttributeName=storeId,AttributeType=S \
    AttributeName=currency,AttributeType=S \
    AttributeName=isOnSale,AttributeType=S \
    AttributeName=isInStock,AttributeType=S \
    AttributeName=lastUpdated,AttributeType=S \
  --key-schema AttributeName=priceId,KeyType=HASH \
  --global-secondary-indexes \
    IndexName=ProductStoreIndex,KeySchema=[{AttributeName=productId,KeyType=HASH},{AttributeName=storeId,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=20,WriteCapacityUnits=15} \
    IndexName=StoreProductIndex,KeySchema=[{AttributeName=storeId,KeyType=HASH},{AttributeName=productId,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=20,WriteCapacityUnits=15} \
    IndexName=CurrencyIndex,KeySchema=[{AttributeName=currency,KeyType=HASH},{AttributeName=lastUpdated,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=15,WriteCapacityUnits=10} \
    IndexName=SaleIndex,KeySchema=[{AttributeName=isOnSale,KeyType=HASH},{AttributeName=lastUpdated,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
    IndexName=StockIndex,KeySchema=[{AttributeName=isInStock,KeyType=HASH},{AttributeName=lastUpdated,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
  --provisioned-throughput ReadCapacityUnits=50,WriteCapacityUnits=30

# Create UserStorePreferences Table
aws dynamodb create-table \
  --table-name smartcart-user-store-preferences \
  --attribute-definitions \
    AttributeName=userId,AttributeType=S \
    AttributeName=storeId,AttributeType=S \
    AttributeName=isEnabled,AttributeType=S \
    AttributeName=isFavorite,AttributeType=S \
  --key-schema AttributeName=userId,KeyType=HASH,AttributeName=storeId,KeyType=RANGE \
  --global-secondary-indexes \
    IndexName=UserEnabledStoresIndex,KeySchema=[{AttributeName=userId,KeyType=HASH},{AttributeName=isEnabled,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
    IndexName=UserFavoriteStoresIndex,KeySchema=[{AttributeName=userId,KeyType=HASH},{AttributeName=isFavorite,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=10,WriteCapacityUnits=5} \
  --provisioned-throughput ReadCapacityUnits=15,WriteCapacityUnits=10
```

## 📊 Data Seeding

### Sample Categories Data
```json
[
  {
    "categoryId": "cat-001",
    "categoryName": "Dairy",
    "description": "Dairy products including milk, cheese, yogurt",
    "parentCategoryId": null,
    "isActive": "true",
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
  },
  {
    "categoryId": "cat-002",
    "categoryName": "Meat",
    "description": "Fresh and frozen meat products",
    "parentCategoryId": null,
    "isActive": "true",
    "icon": "meat-icon.svg",
    "sortOrder": 2,
    "translations": {
      "ar": "اللحوم",
      "es": "Carnes",
      "fr": "Viandes"
    },
    "metadata": {
      "color": "#FF8E8E",
      "popular": true
    }
  }
]
```

### Sample Stores Data
```json
[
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
    "isActive": "true",
    "isVerified": "true",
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
]
```

### Sample Products Data
```json
[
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
    "isActive": "true",
    "translations": {
      "ar": "حليب عضوي",
      "es": "Leche orgánica",
      "fr": "Lait biologique"
    }
  }
]
```

### Sample Product Prices Data
```json
[
  {
    "priceId": "price-001",
    "productId": "prod-001",
    "storeId": "store-001",
    "price": 2.50,
    "currency": "USD",
    "isOnSale": "false",
    "salePrice": null,
    "saleEndDate": null,
    "isInStock": "true",
    "stockQuantity": 50,
    "stockUnit": "units",
    "lastUpdated": "2024-01-15T10:30:00Z",
    "updatedBy": "system",
    "priceHistory": [
      {
        "price": 2.50,
        "date": "2024-01-15T10:30:00Z",
        "change": 0.20,
        "currency": "USD"
      }
    ],
    "exchangeRate": 1.0,
    "baseCurrency": "USD"
  }
]
```

### Sample User Store Preferences Data
```json
[
  {
    "userId": "user-001",
    "storeId": "store-001",
    "isEnabled": "true",
    "isFavorite": "false",
    "notificationEnabled": "true",
    "notificationTypes": ["price_drop", "stock_alert"],
    "preferredCurrency": "USD",
    "preferredLanguage": "en",
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
]
```

## 🔧 AWS SAM Template Integration

The DynamoDB tables are automatically created when deploying with AWS SAM:

```yaml
# In template.yaml
Resources:
  CategoriesTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-categories"
      # ... table definition

  StoresTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-stores"
      # ... table definition

  ProductsTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-products"
      # ... table definition

  ProductPricesTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-product-prices"
      # ... table definition

  UserStorePreferencesTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-user-store-preferences"
      # ... table definition
```

## 📈 Performance Optimization

### 1. **GSI Design Principles**
- **Hot Partition Prevention**: Use composite keys to distribute load
- **Query Efficiency**: Design GSIs for common access patterns
- **Projection Optimization**: Use ALL projection for frequently accessed data

### 2. **Capacity Planning**
- **Read Capacity**: Based on expected queries per second
- **Write Capacity**: Based on data update frequency
- **Auto Scaling**: Enable for production tables

### 3. **Caching Strategy**
- **Redis Integration**: Cache frequently accessed data
- **CDN**: Cache static content (images, icons)
- **Application Cache**: Cache query results

## 🔒 Security Best Practices

### 1. **IAM Policies**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:Scan"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-*",
        "arn:aws:dynamodb:*:*:table/smartcart-*/index/*"
      ]
    }
  ]
}
```

### 2. **Encryption**
- **At Rest**: Enable server-side encryption
- **In Transit**: Use HTTPS for all API calls
- **Client-Side**: Encrypt sensitive data before storage

### 3. **Access Control**
- **API Gateway**: Rate limiting and authentication
- **Lambda Functions**: IAM roles with minimal permissions
- **VPC Endpoints**: Secure access from private subnets

## 📊 Monitoring & Alerting

### 1. **CloudWatch Metrics**
- **Throttled Requests**: Monitor capacity limits
- **Consumed Capacity**: Track usage patterns
- **Error Rates**: Monitor failed operations

### 2. **Alarms**
```bash
# Create alarm for throttled requests
aws cloudwatch put-metric-alarm \
  --alarm-name "DynamoDB-ThrottledRequests" \
  --alarm-description "Alarm when DynamoDB requests are throttled" \
  --metric-name ThrottledRequests \
  --namespace AWS/DynamoDB \
  --statistic Sum \
  --period 300 \
  --threshold 10 \
  --comparison-operator GreaterThanThreshold
```

### 3. **Dashboards**
- **Performance Metrics**: Response times, throughput
- **Capacity Utilization**: Read/Write capacity usage
- **Error Tracking**: Failed operations, throttling

## 🚀 Deployment Checklist

### Pre-Deployment
- [ ] Review table schemas and GSI designs
- [ ] Estimate capacity requirements
- [ ] Plan data migration strategy
- [ ] Test table creation scripts

### Deployment
- [ ] Create tables in development environment
- [ ] Seed sample data
- [ ] Test all GSI queries
- [ ] Validate performance metrics

### Post-Deployment
- [ ] Monitor table performance
- [ ] Adjust capacity as needed
- [ ] Set up monitoring and alerting
- [ ] Document operational procedures

---

*This multi-table DynamoDB setup provides a scalable, performant foundation for the SmartCart platform with comprehensive support for international features, multi-currency operations, and user personalization.*
