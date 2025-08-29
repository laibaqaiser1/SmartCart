# 🌐 API Gateway Setup Guide (Multi-Table Schema)

## Overview

SmartCart uses **AWS API Gateway** to provide a RESTful API interface for the multi-table DynamoDB architecture. The API supports international features, multi-currency operations, and comprehensive filtering capabilities.

## 🏗️ API Architecture

### API Structure
```
SmartCart API v1
├── /categories          # Product categories with translations
├── /stores             # Store information with regional data
├── /products           # Product information and management
├── /products/{id}/prices # Product prices across stores
├── /compare-prices     # Price comparison with currency conversion
├── /halal-status/{id}  # Halal verification and certification
├── /user/{id}/store-preferences # User store preferences
└── /health             # System health check
```

### API Gateway Components
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client        │    │   API Gateway    │    │   Lambda        │
│   (Frontend)    │◄──►│   (REST API)     │◄──►│   Functions     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │   Rate Limiting  │    │   DynamoDB      │
                       │   & Throttling   │    │   (Multi-Table) │
                       └──────────────────┘    └─────────────────┘
```

## 📋 API Endpoints Configuration

### 1. **Categories Endpoint**
```yaml
# GET /categories
GetCategories:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-categories-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

**Query Parameters:**
- `parentCategoryId` - Filter by parent category
- `isActive` - Filter by active status
- `language` - Language for translations (en, ar, es, fr)
- `limit` - Number of items per page (max 100)
- `nextToken` - Pagination token

### 2. **Stores Endpoint**
```yaml
# GET /stores
GetStores:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-stores-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

**Query Parameters:**
- `country` - Filter by country code (US, CA, UK, etc.)
- `region` - Filter by region/state
- `city` - Filter by city
- `storeType` - Filter by store type (Supermarket, Convenience, etc.)
- `halalCertification` - Filter by Halal status
- `currency` - Filter by supported currency
- `isActive` - Filter by active status
- `limit` - Number of items per page (max 100)
- `nextToken` - Pagination token

### 3. **Products Endpoint**
```yaml
# GET /products
GetProducts:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-products-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,POST,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

**Query Parameters:**
- `categoryId` - Filter by category ID
- `halalStatus` - Filter by Halal status (Halal, Haram, Unknown)
- `brand` - Filter by brand name
- `isActive` - Filter by active status
- `language` - Language for translations
- `limit` - Number of items per page (max 100)
- `nextToken` - Pagination token

### 4. **Product Prices Endpoint**
```yaml
# GET /products/{productId}/prices
GetProductPrices:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-product-prices-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,POST,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

**Path Parameters:**
- `productId` - Product identifier

**Query Parameters:**
- `currency` - Target currency for conversion
- `storeIds` - Comma-separated store IDs
- `includeHistory` - Include price history
- `limit` - Number of stores per page (max 50)

### 5. **Price Comparison Endpoint**
```yaml
# GET /compare-prices
ComparePrices:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-compare-prices-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

**Query Parameters:**
- `productId` - Product ID to compare (required)
- `storeIds` - Comma-separated store IDs
- `targetCurrency` - Target currency for comparison
- `includeDetails` - Include product details

### 6. **Halal Status Endpoint**
```yaml
# GET /halal-status/{productId}
HalalStatus:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-halal-status-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

**Path Parameters:**
- `productId` - Product identifier

**Query Parameters:**
- `storeId` - Specific store (optional)
- `language` - Language for response

### 7. **User Store Preferences Endpoint**
```yaml
# GET /user/{userId}/store-preferences
GetUserStorePreferences:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-user-preferences-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,POST,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

**Path Parameters:**
- `userId` - User identifier

**Query Parameters:**
- `includeStoreDetails` - Include full store information

### 8. **Health Check Endpoint**
```yaml
# GET /health
HealthCheck:
  Type: AWS::Serverless::Api
  Properties:
    Name: smartcart-health-api
    StageName: prod
    Cors:
      AllowMethods: "'GET,OPTIONS'"
      AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: NONE
    GatewayResponses:
      DEFAULT_4XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      DEFAULT_5XX:
        ResponseParameters:
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
```

## 🔧 AWS SAM Template Integration

### Complete API Gateway Configuration
```yaml
Resources:
  # Main API Gateway
  SmartCartApi:
    Type: AWS::Serverless::Api
    Properties:
      Name: smartcart-api
      StageName: prod
      Description: SmartCart API for grocery price comparison and Halal categorization
      Cors:
        AllowMethods: "'GET,POST,PUT,DELETE,OPTIONS'"
        AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'"
        AllowOrigin: "'*'"
        MaxAge: "'86400'"
      Auth:
        DefaultAuthorizer: NONE
      GatewayResponses:
        DEFAULT_4XX:
          ResponseParameters:
            gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
            gatewayresponse.header.Access-Control-Allow-Headers: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
            gatewayresponse.header.Access-Control-Allow-Methods: "'GET,POST,PUT,DELETE,OPTIONS'"
        DEFAULT_5XX:
          ResponseParameters:
            gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
            gatewayresponse.header.Access-Control-Allow-Headers: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key'"
            gatewayresponse.header.Access-Control-Allow-Methods: "'GET,POST,PUT,DELETE,OPTIONS'"
        INVALID_API_KEY:
          ResponseParameters:
            gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
        THROTTLED:
          ResponseParameters:
            gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
        UNAUTHORIZED:
          ResponseParameters:
            gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
      MethodSettings:
        - ResourcePath: "/*/*"
          HttpMethod: "*"
          MetricsEnabled: true
          DataTraceEnabled: true
          LoggingLevel: INFO
          ThrottlingBurstLimit: 1000
          ThrottlingRateLimit: 500
      AccessLogSetting:
        DestinationArn: !GetAtt ApiGatewayLogGroup.Arn
        Format: '{ "requestId":"$context.requestId", "ip": "$context.identity.sourceIp", "caller":"$context.identity.caller", "user":"$context.identity.user", "requestTime":"$context.requestTime", "httpMethod":"$context.httpMethod", "resourcePath":"$context.resourcePath", "status":"$context.status", "protocol":"$context.protocol", "responseLength":"$context.responseLength" }'

  # API Gateway Log Group
  ApiGatewayLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/aws/apigateway/${AWS::StackName}"
      RetentionInDays: 30

  # API Gateway Account
  ApiGatewayAccount:
    Type: AWS::ApiGateway::Account
    Properties:
      CloudWatchRoleArn: !GetAtt ApiGatewayCloudWatchRole.Arn

  # API Gateway CloudWatch Role
  ApiGatewayCloudWatchRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: apigateway.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonAPIGatewayPushToCloudWatchLogs
      Policies:
        - PolicyName: CloudWatchLogs
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - logs:CreateLogGroup
                  - logs:CreateLogStream
                  - logs:DescribeLogGroups
                  - logs:DescribeLogStreams
                  - logs:PutLogEvents
                  - logs:GetLogEvents
                  - logs:FilterLogEvents
                Resource: "*"
```

## 🔐 Authentication & Authorization

### 1. **API Key Authentication**
```yaml
# API Key Configuration
ApiKey:
  Type: AWS::ApiGateway::ApiKey
  Properties:
    Name: smartcart-api-key
    Description: API Key for SmartCart API access
    Enabled: true
    GenerateDistinctId: true

UsagePlan:
  Type: AWS::ApiGateway::UsagePlan
  Properties:
    UsagePlanName: smartcart-usage-plan
    Description: Usage plan for SmartCart API
    ApiStages:
      - ApiId: !Ref SmartCartApi
        Stage: prod
    Quota:
      Limit: 10000
      Period: DAY
    Throttle:
      BurstLimit: 1000
      RateLimit: 500

UsagePlanKey:
  Type: AWS::ApiGateway::UsagePlanKey
  Properties:
    KeyId: !Ref ApiKey
    KeyType: API_KEY
    UsagePlanId: !Ref UsagePlan
```

### 2. **CORS Configuration**
```yaml
# CORS Configuration
CorsConfiguration:
  AllowOrigin: "'*'"
  AllowMethods: "'GET,POST,PUT,DELETE,OPTIONS'"
  AllowHeaders: "'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'"
  AllowCredentials: "'false'"
  MaxAge: "'86400'"
```

## 📊 Rate Limiting & Throttling

### 1. **Usage Plan Configuration**
```yaml
# Different Usage Plans
BasicUsagePlan:
  Type: AWS::ApiGateway::UsagePlan
  Properties:
    UsagePlanName: smartcart-basic-plan
    Description: Basic usage plan - 1000 requests per day
    Quota:
      Limit: 1000
      Period: DAY
    Throttle:
      BurstLimit: 100
      RateLimit: 50

PremiumUsagePlan:
  Type: AWS::ApiGateway::UsagePlan
  Properties:
    UsagePlanName: smartcart-premium-plan
    Description: Premium usage plan - 10000 requests per day
    Quota:
      Limit: 10000
      Period: DAY
    Throttle:
      BurstLimit: 1000
      RateLimit: 500

EnterpriseUsagePlan:
  Type: AWS::ApiGateway::UsagePlan
  Properties:
    UsagePlanName: smartcart-enterprise-plan
    Description: Enterprise usage plan - 100000 requests per day
    Quota:
      Limit: 100000
      Period: DAY
    Throttle:
      BurstLimit: 10000
      RateLimit: 5000
```

### 2. **Throttling Configuration**
```yaml
# Method-level throttling
MethodSettings:
  - ResourcePath: "/*/*"
    HttpMethod: "*"
    ThrottlingBurstLimit: 1000
    ThrottlingRateLimit: 500
    MetricsEnabled: true
    DataTraceEnabled: true
    LoggingLevel: INFO
```

## 📈 Monitoring & Analytics

### 1. **CloudWatch Integration**
```yaml
# CloudWatch Alarms
ApiGateway4XXAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: !Sub "${AWS::StackName}-API-4XX-Errors"
    AlarmDescription: "API Gateway 4XX errors"
    MetricName: 4XXError
    Namespace: AWS/ApiGateway
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 10
    ComparisonOperator: GreaterThanThreshold
    Dimensions:
      - Name: ApiName
        Value: !Ref SmartCartApi

ApiGateway5XXAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: !Sub "${AWS::StackName}-API-5XX-Errors"
    AlarmDescription: "API Gateway 5XX errors"
    MetricName: 5XXError
    Namespace: AWS/ApiGateway
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 5
    ComparisonOperator: GreaterThanThreshold
    Dimensions:
      - Name: ApiName
        Value: !Ref SmartCartApi

ApiGatewayLatencyAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: !Sub "${AWS::StackName}-API-Latency"
    AlarmDescription: "API Gateway latency"
    MetricName: Latency
    Namespace: AWS/ApiGateway
    Statistic: Average
    Period: 300
    EvaluationPeriods: 2
    Threshold: 1000
    ComparisonOperator: GreaterThanThreshold
    Dimensions:
      - Name: ApiName
        Value: !Ref SmartCartApi
```

### 2. **X-Ray Tracing**
```yaml
# Enable X-Ray tracing
Globals:
  Api:
    TracingEnabled: true
    MethodSettings:
      - ResourcePath: "/*/*"
        HttpMethod: "*"
        DataTraceEnabled: true
```

## 🔒 Security Features

### 1. **WAF Integration (Optional)**
```yaml
# Web Application Firewall
WAFWebACL:
  Type: AWS::WAFv2::WebACL
  Properties:
    Name: smartcart-waf-webacl
    Description: WAF for SmartCart API
    Scope: REGIONAL
    DefaultAction:
      Allow: {}
    Rules:
      - Name: RateLimitRule
        Priority: 1
        Statement:
          RateBasedStatement:
            Limit: 2000
            AggregateKeyType: IP
        Action:
          Block: {}
        VisibilityConfig:
          SampledRequestsEnabled: true
          CloudWatchMetricsEnabled: true
          MetricName: RateLimitRule
    VisibilityConfig:
      SampledRequestsEnabled: true
      CloudWatchMetricsEnabled: true
      MetricName: SmartCartWAFWebACL

WAFWebACLAssociation:
  Type: AWS::WAFv2::WebACLAssociation
  Properties:
    ResourceArn: !Sub "arn:aws:apigateway:${AWS::Region}::/restapis/${SmartCartApi}"
    WebACLArn: !Ref WAFWebACL
```

### 2. **VPC Endpoints (Optional)**
```yaml
# VPC Endpoint for API Gateway
VPCEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    VpcId: !Ref VPC
    ServiceName: !Sub "com.amazonaws.${AWS::Region}.execute-api"
    VpcEndpointType: Interface
    SubnetIds:
      - !Ref PrivateSubnet1
      - !Ref PrivateSubnet2
    SecurityGroupIds:
      - !Ref VPCEndpointSecurityGroup
    PolicyDocument:
      Version: '2012-10-17'
      Statement:
        - Effect: Allow
          Principal: "*"
          Action:
            - execute-api:Invoke
          Resource: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${SmartCartApi}/*"
```

## 🚀 Deployment

### 1. **SAM Deployment**
```bash
# Build the application
sam build

# Deploy with guided setup
sam deploy --guided

# Deploy updates
sam deploy
```

### 2. **Environment-Specific Deployments**
```bash
# Deploy to development
sam deploy --config-env dev

# Deploy to staging
sam deploy --config-env staging

# Deploy to production
sam deploy --config-env prod
```

### 3. **Custom Domain Configuration**
```yaml
# Custom Domain
CustomDomain:
  Type: AWS::ApiGateway::DomainName
  Properties:
    DomainName: api.smartcart.com
    RegionalCertificateArn: !Ref SSLCertificate
    EndpointConfiguration:
      Types:
        - REGIONAL
    SecurityPolicy: TLS_1_2

BasePathMapping:
  Type: AWS::ApiGateway::BasePathMapping
  Properties:
    DomainName: !Ref CustomDomain
    RestApiId: !Ref SmartCartApi
    Stage: prod
```

## 📋 Testing & Validation

### 1. **API Testing**
```bash
# Test API endpoints
curl -X GET "https://your-api-id.execute-api.region.amazonaws.com/prod/categories" \
  -H "X-API-Key: your-api-key"

curl -X GET "https://your-api-id.execute-api.region.amazonaws.com/prod/stores?country=US" \
  -H "X-API-Key: your-api-key"

curl -X GET "https://your-api-id.execute-api.region.amazonaws.com/prod/products?categoryId=cat-001" \
  -H "X-API-Key: your-api-key"
```

### 2. **Load Testing**
```bash
# Install Artillery
npm install -g artillery

# Run load test
artillery run load-tests/api-load-test.yml
```

**Load Test Configuration (api-load-test.yml):**
```yaml
config:
  target: 'https://your-api-id.execute-api.region.amazonaws.com/prod'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up"
    - duration: 300
      arrivalRate: 50
      name: "Sustained load"
  headers:
    X-API-Key: 'your-api-key'

scenarios:
  - name: "Categories API"
    weight: 30
    requests:
      - get:
          url: "/categories"
  - name: "Stores API"
    weight: 30
    requests:
      - get:
          url: "/stores?country=US"
  - name: "Products API"
    weight: 40
    requests:
      - get:
          url: "/products?categoryId=cat-001"
```

## 📊 Performance Optimization

### 1. **Caching Strategy**
```yaml
# API Gateway Caching
CacheConfig:
  Type: AWS::ApiGateway::Cache
  Properties:
    ApiId: !Ref SmartCartApi
    StageName: prod
    TtlInSeconds: 300
    SizeInBytes: 536870912  # 512 MB

# Method-level caching
CachedMethods:
  - ResourcePath: "/categories"
    HttpMethod: "GET"
    CachingEnabled: true
    CacheTtlInSeconds: 3600
  - ResourcePath: "/stores"
    HttpMethod: "GET"
    CachingEnabled: true
    CacheTtlInSeconds: 1800
  - ResourcePath: "/products"
    HttpMethod: "GET"
    CachingEnabled: true
    CacheTtlInSeconds: 300
```

### 2. **Compression**
```yaml
# Enable compression
CompressionConfig:
  Type: AWS::ApiGateway::Method
  Properties:
    RestApiId: !Ref SmartCartApi
    ResourceId: !Ref ApiResource
    HttpMethod: GET
    AuthorizationType: NONE
    RequestParameters:
      method.request.querystring.categoryId: false
    Integration:
      Type: AWS_PROXY
      IntegrationHttpMethod: POST
      Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${GetProductsFunction.Arn}/invocations"
    MethodResponses:
      - StatusCode: "200"
        ResponseParameters:
          method.response.header.Content-Encoding: true
```

## 🔄 API Versioning

### 1. **Version Management**
```yaml
# API Versioning
ApiVersion:
  Type: AWS::ApiGateway::RestApi
  Properties:
    Name: !Sub "smartcart-api-v${ApiVersionNumber}"
    Description: !Sub "SmartCart API Version ${ApiVersionNumber}"
    Version: !Ref ApiVersionNumber
    EndpointConfiguration:
      Types:
        - REGIONAL
```

### 2. **Backward Compatibility**
```yaml
# Maintain backward compatibility
LegacyEndpoints:
  Type: AWS::ApiGateway::Resource
  Properties:
    RestApiId: !Ref SmartCartApi
    ParentId: !GetAtt SmartCartApi.RootResourceId
    PathPart: "v1"
    ResourceMethods:
      GET:
        AuthorizationType: NONE
        Integration:
          Type: HTTP_PROXY
          IntegrationHttpMethod: GET
          Uri: !Sub "https://${SmartCartApi}.execute-api.${AWS::Region}.amazonaws.com/prod/v2"
```

---

*This API Gateway setup provides a robust, scalable foundation for the SmartCart platform with comprehensive multi-table support, international features, and enterprise-grade security.*
