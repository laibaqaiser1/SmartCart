# ⚡ Lambda Configuration Guide (Multi-Table Schema)

## Overview

SmartCart uses **AWS Lambda functions** with Node.js runtime to handle API requests. Each function is designed for specific operations and optimized for the multi-table DynamoDB schema.

## 🏗️ Lambda Functions Architecture

### 1. **GetCategoriesFunction**
Handles category retrieval with hierarchical support and multi-language filtering.

**Purpose:** Retrieve product categories with optional filtering and pagination  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 100

**Environment Variables:**
```bash
CATEGORIES_TABLE_NAME=smartcart-categories
LOG_LEVEL=INFO
```

**IAM Permissions:**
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
        "arn:aws:dynamodb:*:*:table/smartcart-categories",
        "arn:aws:dynamodb:*:*:table/smartcart-categories/index/*"
      ]
    }
  ]
}
```

### 2. **GetStoresFunction**
Handles store retrieval with regional and currency filtering.

**Purpose:** Retrieve stores with location, currency, and Halal certification filtering  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 100

**Environment Variables:**
```bash
STORES_TABLE_NAME=smartcart-stores
LOG_LEVEL=INFO
```

**IAM Permissions:**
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
        "arn:aws:dynamodb:*:*:table/smartcart-stores",
        "arn:aws:dynamodb:*:*:table/smartcart-stores/index/*"
      ]
    }
  ]
}
```

### 3. **GetProductsFunction**
Handles product retrieval with category and Halal status filtering.

**Purpose:** Retrieve products with optional filtering and pagination  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 100

**Environment Variables:**
```bash
PRODUCTS_TABLE_NAME=smartcart-products
LOG_LEVEL=INFO
```

**IAM Permissions:**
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
        "arn:aws:dynamodb:*:*:table/smartcart-products",
        "arn:aws:dynamodb:*:*:table/smartcart-products/index/*"
      ]
    }
  ]
}
```

### 4. **GetProductPricesFunction**
Handles product price retrieval across stores with currency conversion.

**Purpose:** Retrieve product prices across stores with multi-currency support  
**Runtime:** Node.js 18.x  
**Memory:** 512 MB  
**Timeout:** 30 seconds  
**Concurrency:** 100

**Environment Variables:**
```bash
PRODUCTS_TABLE_NAME=smartcart-products
PRODUCT_PRICES_TABLE_NAME=smartcart-product-prices
STORES_TABLE_NAME=smartcart-stores
EXCHANGE_RATE_API_URL=https://api.exchangerate-api.com/v4/latest
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-products",
        "arn:aws:dynamodb:*:*:table/smartcart-product-prices",
        "arn:aws:dynamodb:*:*:table/smartcart-stores",
        "arn:aws:dynamodb:*:*:table/smartcart-product-prices/index/*"
      ]
    }
  ]
}
```

### 5. **ComparePricesFunction**
Handles price comparison across stores with multi-currency support.

**Purpose:** Compare product prices across multiple stores  
**Runtime:** Node.js 18.x  
**Memory:** 512 MB  
**Timeout:** 30 seconds  
**Concurrency:** 100

**Environment Variables:**
```bash
PRODUCTS_TABLE_NAME=smartcart-products
PRODUCT_PRICES_TABLE_NAME=smartcart-product-prices
STORES_TABLE_NAME=smartcart-stores
EXCHANGE_RATE_API_URL=https://api.exchangerate-api.com/v4/latest
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-products",
        "arn:aws:dynamodb:*:*:table/smartcart-product-prices",
        "arn:aws:dynamodb:*:*:table/smartcart-stores",
        "arn:aws:dynamodb:*:*:table/smartcart-product-prices/index/*"
      ]
    }
  ]
}
```

### 6. **HalalCheckFunction**
Handles Halal status verification for products.

**Purpose:** Verify Halal status and certification details  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 100

**Environment Variables:**
```bash
PRODUCTS_TABLE_NAME=smartcart-products
PRODUCT_PRICES_TABLE_NAME=smartcart-product-prices
STORES_TABLE_NAME=smartcart-stores
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-products",
        "arn:aws:dynamodb:*:*:table/smartcart-product-prices",
        "arn:aws:dynamodb:*:*:table/smartcart-stores"
      ]
    }
  ]
}
```

### 7. **AddProductFunction**
Handles adding new products to the system.

**Purpose:** Add new products with validation and categorization  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 50

**Environment Variables:**
```bash
PRODUCTS_TABLE_NAME=smartcart-products
CATEGORIES_TABLE_NAME=smartcart-categories
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-products",
        "arn:aws:dynamodb:*:*:table/smartcart-categories"
      ]
    }
  ]
}
```

### 8. **AddProductPriceFunction**
Handles adding or updating product prices for stores.

**Purpose:** Add/update product prices with validation  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 50

**Environment Variables:**
```bash
PRODUCTS_TABLE_NAME=smartcart-products
PRODUCT_PRICES_TABLE_NAME=smartcart-product-prices
STORES_TABLE_NAME=smartcart-stores
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-products",
        "arn:aws:dynamodb:*:*:table/smartcart-product-prices",
        "arn:aws:dynamodb:*:*:table/smartcart-stores",
        "arn:aws:dynamodb:*:*:table/smartcart-product-prices/index/*"
      ]
    }
  ]
}
```

### 9. **GetUserStorePreferencesFunction**
Handles user store preferences and enabled stores.

**Purpose:** Retrieve user's store preferences and enabled stores  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 100

**Environment Variables:**
```bash
USER_STORE_PREFERENCES_TABLE_NAME=smartcart-user-store-preferences
STORES_TABLE_NAME=smartcart-stores
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-user-store-preferences",
        "arn:aws:dynamodb:*:*:table/smartcart-stores",
        "arn:aws:dynamodb:*:*:table/smartcart-user-store-preferences/index/*"
      ]
    }
  ]
}
```

### 10. **UpdateUserStorePreferencesFunction**
Handles updating user store preferences.

**Purpose:** Update user's store preferences and enabled stores  
**Runtime:** Node.js 18.x  
**Memory:** 256 MB  
**Timeout:** 30 seconds  
**Concurrency:** 50

**Environment Variables:**
```bash
USER_STORE_PREFERENCES_TABLE_NAME=smartcart-user-store-preferences
STORES_TABLE_NAME=smartcart-stores
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/smartcart-user-store-preferences",
        "arn:aws:dynamodb:*:*:table/smartcart-stores",
        "arn:aws:dynamodb:*:*:table/smartcart-user-store-preferences/index/*"
      ]
    }
  ]
}
```

### 11. **HealthCheckFunction**
Handles API health checks and system status.

**Purpose:** Health check endpoint for monitoring  
**Runtime:** Node.js 18.x  
**Memory:** 128 MB  
**Timeout:** 10 seconds  
**Concurrency:** 1000

**Environment Variables:**
```bash
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

### 12. **CorsFunction**
Handles CORS preflight requests.

**Purpose:** Handle CORS preflight requests for cross-origin access  
**Runtime:** Node.js 18.x  
**Memory:** 128 MB  
**Timeout:** 10 seconds  
**Concurrency:** 1000

**Environment Variables:**
```bash
ALLOWED_ORIGINS=https://smartcart.com,https://www.smartcart.com
LOG_LEVEL=INFO
```

**IAM Permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

## 🔧 AWS SAM Template

### Complete Lambda Functions Section
```yaml
Resources:
  # Categories Functions
  GetCategoriesFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/get-categories/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          CATEGORIES_TABLE_NAME: !Ref CategoriesTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref CategoriesTable
      Events:
        GetCategories:
          Type: Api
          Properties:
            Path: /categories
            Method: get

  # Stores Functions
  GetStoresFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/get-stores/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          STORES_TABLE_NAME: !Ref StoresTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref StoresTable
      Events:
        GetStores:
          Type: Api
          Properties:
            Path: /stores
            Method: get

  # Products Functions
  GetProductsFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/get-products/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          PRODUCTS_TABLE_NAME: !Ref ProductsTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductsTable
      Events:
        GetProducts:
          Type: Api
          Properties:
            Path: /products
            Method: get

  GetProductPricesFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/get-product-prices/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 512
      Environment:
        Variables:
          PRODUCTS_TABLE_NAME: !Ref ProductsTable
          PRODUCT_PRICES_TABLE_NAME: !Ref ProductPricesTable
          STORES_TABLE_NAME: !Ref StoresTable
          EXCHANGE_RATE_API_URL: https://api.exchangerate-api.com/v4/latest
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductsTable
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductPricesTable
        - DynamoDBCrudPolicy:
            TableName: !Ref StoresTable
      Events:
        GetProductPrices:
          Type: Api
          Properties:
            Path: /products/{productId}/prices
            Method: get

  AddProductFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/add-product/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          PRODUCTS_TABLE_NAME: !Ref ProductsTable
          CATEGORIES_TABLE_NAME: !Ref CategoriesTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductsTable
        - DynamoDBCrudPolicy:
            TableName: !Ref CategoriesTable
      Events:
        AddProduct:
          Type: Api
          Properties:
            Path: /products
            Method: post

  AddProductPriceFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/add-product-price/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          PRODUCTS_TABLE_NAME: !Ref ProductsTable
          PRODUCT_PRICES_TABLE_NAME: !Ref ProductPricesTable
          STORES_TABLE_NAME: !Ref StoresTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductsTable
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductPricesTable
        - DynamoDBCrudPolicy:
            TableName: !Ref StoresTable
      Events:
        AddProductPrice:
          Type: Api
          Properties:
            Path: /products/{productId}/prices
            Method: post

  # Price Comparison Functions
  ComparePricesFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/compare-prices/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 512
      Environment:
        Variables:
          PRODUCTS_TABLE_NAME: !Ref ProductsTable
          PRODUCT_PRICES_TABLE_NAME: !Ref ProductPricesTable
          STORES_TABLE_NAME: !Ref StoresTable
          EXCHANGE_RATE_API_URL: https://api.exchangerate-api.com/v4/latest
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductsTable
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductPricesTable
        - DynamoDBCrudPolicy:
            TableName: !Ref StoresTable
      Events:
        ComparePrices:
          Type: Api
          Properties:
            Path: /compare-prices
            Method: get

  # Halal Functions
  HalalCheckFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/halal-check/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          PRODUCTS_TABLE_NAME: !Ref ProductsTable
          PRODUCT_PRICES_TABLE_NAME: !Ref ProductPricesTable
          STORES_TABLE_NAME: !Ref StoresTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductsTable
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductPricesTable
        - DynamoDBCrudPolicy:
            TableName: !Ref StoresTable
      Events:
        HalalCheck:
          Type: Api
          Properties:
            Path: /halal-status/{productId}
            Method: get

  # User Preferences Functions
  GetUserStorePreferencesFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/get-user-store-preferences/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          USER_STORE_PREFERENCES_TABLE_NAME: !Ref UserStorePreferencesTable
          STORES_TABLE_NAME: !Ref StoresTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref UserStorePreferencesTable
        - DynamoDBCrudPolicy:
            TableName: !Ref StoresTable
      Events:
        GetUserStorePreferences:
          Type: Api
          Properties:
            Path: /user/{userId}/store-preferences
            Method: get

  UpdateUserStorePreferencesFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/update-user-store-preferences/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          USER_STORE_PREFERENCES_TABLE_NAME: !Ref UserStorePreferencesTable
          STORES_TABLE_NAME: !Ref StoresTable
          LOG_LEVEL: INFO
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref UserStorePreferencesTable
        - DynamoDBCrudPolicy:
            TableName: !Ref StoresTable
      Events:
        UpdateUserStorePreferences:
          Type: Api
          Properties:
            Path: /user/{userId}/store-preferences
            Method: post

  # Utility Functions
  HealthCheckFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/health-check/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 10
      MemorySize: 128
      Environment:
        Variables:
          LOG_LEVEL: INFO
      Events:
        HealthCheck:
          Type: Api
          Properties:
            Path: /health
            Method: get

  CorsFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambdas/cors/
      Handler: index.handler
      Runtime: nodejs18.x
      Timeout: 10
      MemorySize: 128
      Environment:
        Variables:
          ALLOWED_ORIGINS: https://smartcart.com,https://www.smartcart.com
          LOG_LEVEL: INFO
      Events:
        Cors:
          Type: Api
          Properties:
            Path: /{proxy+}
            Method: options
```

## 📊 Performance Optimization

### 1. **Memory Allocation**
- **Read Operations:** 256 MB (sufficient for most queries)
- **Write Operations:** 256 MB (adequate for data processing)
- **Complex Operations:** 512 MB (price comparison, multi-table queries)

### 2. **Timeout Configuration**
- **Simple Queries:** 10-15 seconds
- **Complex Operations:** 30 seconds
- **Health Checks:** 10 seconds

### 3. **Concurrency Settings**
- **Read Functions:** 100-200 concurrent executions
- **Write Functions:** 50-100 concurrent executions
- **Utility Functions:** 1000+ concurrent executions

## 🔒 Security Configuration

### 1. **IAM Roles**
- **Least Privilege:** Each function has minimal required permissions
- **Table-Specific Access:** Functions only access relevant tables
- **Index Access:** Functions can query necessary GSIs

### 2. **Environment Variables**
- **Sensitive Data:** Never hardcode in function code
- **Configuration:** Use environment variables for flexibility
- **Secrets:** Use AWS Secrets Manager for sensitive data

### 3. **Network Security**
- **VPC Configuration:** Functions can run in private subnets
- **Security Groups:** Restrict network access as needed
- **API Gateway:** Centralized authentication and rate limiting

## 📈 Monitoring & Logging

### 1. **CloudWatch Logs**
```bash
# View function logs
aws logs describe-log-groups --log-group-name-prefix "/aws/lambda/GetProductsFunction"

# Get recent log events
aws logs filter-log-events \
  --log-group-name "/aws/lambda/GetProductsFunction" \
  --start-time $(date -d '1 hour ago' +%s)000
```

### 2. **Metrics to Monitor**
- **Duration:** Function execution time
- **Errors:** Error count and types
- **Throttles:** Concurrent execution limits
- **Memory:** Memory utilization

### 3. **Alarms**
```bash
# Create error rate alarm
aws cloudwatch put-metric-alarm \
  --alarm-name "Lambda-ErrorRate" \
  --alarm-description "High Lambda error rate" \
  --metric-name Errors \
  --namespace AWS/Lambda \
  --statistic Sum \
  --period 300 \
  --threshold 5 \
  --comparison-operator GreaterThanThreshold
```

## 🚀 Deployment

### 1. **SAM Build & Deploy**
```bash
# Build the application
sam build

# Deploy to AWS
sam deploy --guided

# Deploy updates
sam deploy
```

### 2. **Environment-Specific Deployments**
```bash
# Deploy to development
sam deploy --config-env dev

# Deploy to production
sam deploy --config-env prod
```

### 3. **Rollback Strategy**
```bash
# List deployments
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE

# Rollback to previous version
aws cloudformation rollback-stack --stack-name smartcart-stack
```

---

*This Lambda configuration provides a robust, scalable foundation for the SmartCart platform with comprehensive multi-table support and international features.*
