# 🛒 SmartCart - Halal Grocery Price Comparison Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![AWS](https://img.shields.io/badge/AWS-Serverless-orange.svg)](https://aws.amazon.com/serverless/)
[![DynamoDB](https://img.shields.io/badge/Database-DynamoDB-blue.svg)](https://aws.amazon.com/dynamodb/)
[![Multi-Table](https://img.shields.io/badge/Architecture-Multi--Table-green.svg)](https://aws.amazon.com/dynamodb/)

> **SmartCart** is a comprehensive API and dashboard platform that compares grocery prices across different stores while categorizing products as Halal or Haram. Built with a **multi-table DynamoDB architecture** for international scalability and multi-currency support.

## 🌟 Key Features

### **🏪 Multi-Store Price Comparison**
- **Real-time price tracking** across multiple stores
- **Multi-currency support** with automatic conversion
- **Store filtering** by location, type, and Halal certification
- **User store preferences** for personalized comparisons

### **🕌 Halal Certification System**
- **Multi-authority verification** (IFANCA, HFSAA, local authorities)
- **Certification tracking** with expiry dates
- **Community verification** with user submissions
- **Multi-language support** (Arabic, English, Spanish, French)

### **🌍 International & Multi-Cultural**
- **Multi-currency operations** (USD, EUR, GBP, SAR, AED, etc.)
- **Regional store support** with location-based filtering
- **Multi-language interfaces** and product translations
- **Cultural shopping preferences** and regional compliance

### **📱 Modern User Experience**
- **Responsive dashboard** with React/Next.js
- **Mobile-first design** with PWA capabilities
- **Real-time notifications** for price drops
- **Personalized recommendations** based on preferences

## 🏗️ Architecture Overview

### **Multi-Table DynamoDB Schema**
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Frontend      │    │   API Gateway    │    │   Lambda        │
│   Dashboard     │◄──►│   (REST API)     │◄──►│   Functions     │
│   (React/Next)  │    │                  │    │   (Node.js)     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │   DynamoDB       │    │   S3 (Future)   │
                       │   (Multi-Table)  │    │   (Images)      │
                       └──────────────────┘    └─────────────────┘
```

### **Database Tables**
1. **`Categories`** - Product categorization with multi-language support
2. **`Stores`** - Store information with regional and currency data
3. **`Products`** - Product details with category relationships
4. **`ProductPrices`** - Price tracking across stores with currency support
5. **`UserStorePreferences`** - User preferences and store selection

## 🚀 Quick Start

### **Prerequisites**
- AWS CLI configured with appropriate permissions
- Node.js 18+ and npm
- AWS SAM CLI installed

### **1. Clone the Repository**
```bash
git clone https://github.com/yourusername/SmartCart.git
cd SmartCart
```

### **2. Install Dependencies**
```bash
npm install
```

### **3. Deploy Infrastructure**
```bash
# Build the application
sam build

# Deploy with guided setup
sam deploy --guided
```

### **4. Test the API**
```bash
# Get product categories
curl -X GET "https://your-api-id.execute-api.region.amazonaws.com/prod/categories" \
  -H "X-API-Key: your-api-key"

# Get stores in a region
curl -X GET "https://your-api-id.execute-api.region.amazonaws.com/prod/stores?country=US" \
  -H "X-API-Key: your-api-key"

# Compare product prices
curl -X GET "https://your-api-id.execute-api.region.amazonaws.com/prod/compare-prices?productId=prod-001" \
  -H "X-API-Key: your-api-key"
```

## 📋 API Endpoints

### **Categories Management**
- `GET /categories` - Retrieve product categories with translations
- `GET /categories?language=ar` - Get categories in Arabic

### **Store Management**
- `GET /stores` - Retrieve stores with regional filtering
- `GET /stores?country=US&halalCertification=Halal Certified` - Filter stores

### **Product Operations**
- `GET /products` - Retrieve products with category filtering
- `GET /products/{productId}/prices` - Get product prices across stores
- `POST /products` - Add new products to the system
- `POST /products/{productId}/prices` - Add/update product prices

### **Price Comparison**
- `GET /compare-prices` - Compare prices across stores with currency conversion
- `GET /compare-prices?productId=prod-001&targetCurrency=EUR` - Multi-currency comparison

### **Halal Verification**
- `GET /halal-status/{productId}` - Check Halal status and certification

### **User Preferences**
- `GET /user/{userId}/store-preferences` - Get user's store preferences
- `POST /user/{userId}/store-preferences` - Update user preferences

### **System Health**
- `GET /health` - API health check and system status

## 🔧 Technology Stack

### **Backend Infrastructure**
- **AWS Lambda** - Serverless compute (Node.js 18.x)
- **AWS DynamoDB** - Multi-table NoSQL database
- **AWS API Gateway** - RESTful API management
- **AWS SAM** - Infrastructure as Code

### **Frontend (Planned)**
- **React 18** - Modern UI framework
- **Next.js 14** - Full-stack React framework
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework

### **Development Tools**
- **Jest** - Unit testing framework
- **ESLint** - Code quality and consistency
- **Prettier** - Code formatting
- **Husky** - Git hooks for quality assurance

## 📊 Data Model

### **Categories Table**
```json
{
  "categoryId": "cat-001",
  "categoryName": "Dairy",
  "description": "Dairy products including milk, cheese, yogurt",
  "translations": {
    "ar": "منتجات الألبان",
    "es": "Productos lácteos",
    "fr": "Produits laitiers"
  },
  "isActive": true,
  "sortOrder": 1
}
```

### **Stores Table**
```json
{
  "storeId": "store-001",
  "storeName": "Walmart",
  "country": "US",
  "region": "California",
  "city": "Los Angeles",
  "supportedCurrencies": ["USD", "EUR", "GBP"],
  "defaultCurrency": "USD",
  "supportedLanguages": ["en", "ar", "es", "fr"],
  "halalCertification": "Halal Certified"
}
```

### **Products Table**
```json
{
  "productId": "prod-001",
  "productName": "Organic Milk",
  "categoryId": "cat-001",
  "brand": "Horizon Organic",
  "halalStatus": "Halal",
  "translations": {
    "ar": "حليب عضوي",
    "es": "Leche orgánica"
  }
}
```

### **Product Prices Table**
```json
{
  "priceId": "price-001",
  "productId": "prod-001",
  "storeId": "store-001",
  "price": 2.50,
  "currency": "USD",
  "isInStock": true,
  "priceHistory": [
    {
      "price": 2.50,
      "date": "2024-01-15T10:30:00Z",
      "currency": "USD"
    }
  ]
}
```

## 🌍 International Features

### **Multi-Currency Support**
- **Store-based currencies** - Each store operates in its local currency
- **Automatic conversion** - Real-time exchange rate conversion
- **User preferences** - Users can set preferred currency for display
- **Price history** - Track price changes in multiple currencies

### **Multi-Language Support**
- **Product translations** - Product names and descriptions in multiple languages
- **Category translations** - Category names and descriptions localized
- **Error messages** - API responses in user's preferred language
- **RTL support** - Right-to-left layout for Arabic language

### **Regional Compliance**
- **GDPR compliance** - European data protection standards
- **Local regulations** - Compliance with regional Halal certification authorities
- **Data localization** - Store data in appropriate regions
- **Cultural preferences** - Regional shopping patterns and preferences

## 🔒 Security Features

### **Authentication & Authorization**
- **API Key Authentication** - Secure access control
- **Rate Limiting** - Prevent abuse and ensure fair usage
- **CORS Configuration** - Secure cross-origin requests
- **Input Validation** - Comprehensive data validation

### **Data Protection**
- **Encryption at Rest** - DynamoDB encryption
- **Encryption in Transit** - HTTPS for all API calls
- **IAM Policies** - Least privilege access control
- **Audit Logging** - Comprehensive access logging

## 📈 Performance & Scalability

### **Database Optimization**
- **Global Secondary Indexes** - Efficient querying across multiple dimensions
- **Partition Key Design** - Optimal data distribution
- **Query Optimization** - Minimize read/write capacity usage
- **Auto-scaling** - Automatic capacity adjustment

### **API Performance**
- **Response Caching** - Cache frequently accessed data
- **Compression** - Gzip compression for large responses
- **Connection Pooling** - Efficient database connections
- **Load Balancing** - Distribute traffic across multiple instances

## 🧪 Testing

### **Unit Tests**
```bash
# Run unit tests
npm run test:unit

# Run with coverage
npm run test:coverage
```

### **Integration Tests**
```bash
# Run integration tests
npm run test:integration

# Test with local DynamoDB
npm run test:integration:local
```

### **Load Testing**
```bash
# Install Artillery
npm install -g artillery

# Run load tests
artillery run load-tests/api-load-test.yml
```

## 📊 Monitoring & Observability

### **CloudWatch Integration**
- **Metrics** - API performance and usage metrics
- **Logs** - Comprehensive logging across all services
- **Alarms** - Automated alerting for critical issues
- **Dashboards** - Visual monitoring and analytics

### **Performance Monitoring**
- **Response Times** - API endpoint performance tracking
- **Error Rates** - Error tracking and alerting
- **Throughput** - Request volume and capacity monitoring
- **User Experience** - Frontend performance metrics

## 🚀 Deployment

### **Environment Management**
```bash
# Deploy to development
sam deploy --config-env dev

# Deploy to staging
sam deploy --config-env staging

# Deploy to production
sam deploy --config-env prod
```

### **Continuous Integration**
- **Automated Testing** - Run tests on every commit
- **Code Quality** - ESLint and Prettier checks
- **Security Scanning** - Vulnerability assessment
- **Automated Deployment** - Deploy to staging on merge

## 📚 Documentation

### **Technical Documentation**
- [**API Design**](docs/api-design.md) - Complete API specification
- [**DynamoDB Setup**](infrastructure/dynamodb-setup.md) - Database configuration
- [**Lambda Configuration**](infrastructure/lambda-config.md) - Function setup
- [**API Gateway Setup**](infrastructure/api-gateway-setup.md) - Gateway configuration

### **Development Guides**
- [**Roadmap**](docs/roadmap.md) - Development phases and milestones
- [**Contributing**](CONTRIBUTING.md) - How to contribute to the project
- [**Architecture**](docs/architecture.md) - System architecture overview

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### **Development Setup**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

### **Code Standards**
- Follow ESLint configuration
- Use Prettier for formatting
- Write comprehensive tests
- Document new features

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **AWS** for providing excellent serverless infrastructure
- **DynamoDB** for scalable NoSQL database solutions
- **Open Source Community** for inspiration and tools
- **Halal Certification Authorities** for guidance and standards

## 📞 Support

- **Documentation**: [docs/](docs/)
- **Issues**: [GitHub Issues](https://github.com/yourusername/SmartCart/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/SmartCart/discussions)
- **Email**: support@smartcart.com

## 🌟 Roadmap

See our [Development Roadmap](docs/roadmap.md) for upcoming features and milestones.

### **Next Milestones**
- [ ] **Phase 2**: Data validation and management systems
- [ ] **Phase 3**: React/Next.js dashboard development
- [ ] **Phase 4**: AI-powered price predictions
- [ ] **Phase 5**: Community features and user engagement

---

**SmartCart** - Making Halal grocery shopping smarter, more affordable, and accessible worldwide! 🌍🛒✨
