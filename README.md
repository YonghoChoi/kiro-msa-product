# Kiro MSA Product Service

## Overview

The Kiro MSA Product Service is a core microservice within the Kiro microservices architecture, responsible for managing the complete product catalog and lifecycle. This service provides comprehensive product management capabilities including product creation, updates, inventory tracking, categorization, and detailed product information retrieval.

As a central component of the e-commerce platform, the Product Service integrates with other microservices:
- **kiro-msa-frontend**: Web interface for product display and management
- **kiro-msa-search**: Product indexing and search functionality
- **kiro-msa-review**: Product reviews and ratings association

## Architecture

### Microservices Context

The Product Service follows domain-driven design principles and serves as the source of truth for all product-related data within the Kiro ecosystem.

```
┌─────────────────────────────────────────┐
│        Kiro MSA Frontend                │
│     (Web Application / Admin)           │
└───────────────┬─────────────────────────┘
                │
        ┌───────┴───────┐
        │  API Gateway  │  (optional)
        └───────┬───────┘
                │
    ┌───────────┼───────────────┐
    │           │               │
┌───▼─────┐ ┌──▼──────┐  ┌────▼─────┐
│ Product │ │ Search  │  │  Review  │
│ Service │◄┤ Service │◄─┤  Service │
└─────────┘ └─────────┘  └──────────┘
     │
┌────▼──────┐
│  Database │
│  (Product │
│   Catalog) │
└───────────┘
```

### Key Features

- **Product Management**: Full CRUD operations for product catalog
- **Category Management**: Hierarchical product categorization
- **Inventory Tracking**: Real-time stock level management
- **Product Variants**: Support for product variations (size, color, etc.)
- **Pricing Management**: Dynamic pricing with discount support
- **Image Management**: Multiple product images with ordering
- **Search Integration**: Automatic indexing for search service
- **Event Publishing**: Publishes product events for other services
- **Caching**: Redis-based caching for improved performance
- **Audit Trail**: Complete product change history

## Technology Stack

### Core Technologies
- **Framework**: [Specify: Spring Boot, Express.js, FastAPI, Go Fiber, etc.]
- **Language**: [Specify: Java, Node.js/TypeScript, Python, Go, etc.]
- **Database**: [Specify: PostgreSQL, MySQL, MongoDB, etc.]
- **Cache**: Redis
- **Message Queue**: [Specify: RabbitMQ, Kafka, AWS SQS, etc.]

### Additional Libraries & Tools
- **ORM/Database Access**: [Specify: JPA/Hibernate, TypeORM, SQLAlchemy, GORM, etc.]
- **Validation**: [Specify: Bean Validation, Joi, Pydantic, etc.]
- **API Documentation**: Swagger/OpenAPI
- **Logging**: [Specify: SLF4J/Logback, Winston, Python logging, etc.]
- **Testing**: [Specify: JUnit, Jest, pytest, Go testing, etc.]
- **Monitoring**: Prometheus metrics, Health checks

## Prerequisites

Before setting up the project, ensure you have the following installed:

- **Runtime**: [Specify: JDK 17+, Node.js 18+, Python 3.10+, Go 1.21+]
- **Database**: PostgreSQL 14+ (or specified database)
- **Redis**: Version 6.x or higher
- **Docker**: For containerized deployment (optional)
- **Git**: For version control

## Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YonghoChoi/kiro-msa-product.git
   cd kiro-msa-product
   ```

2. **Install dependencies**
   
   For Node.js:
   ```bash
   npm install
   # or
   yarn install
   ```
   
   For Java/Maven:
   ```bash
   mvn clean install
   ```
   
   For Python:
   ```bash
   pip install -r requirements.txt
   # or
   poetry install
   ```
   
   For Go:
   ```bash
   go mod download
   ```

3. **Configure environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   # Server Configuration
   PORT=8081
   NODE_ENV=development
   
   # Database Configuration
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=kiro_product
   DB_USER=postgres
   DB_PASSWORD=your_password
   DB_SSL=false
   
   # Redis Configuration
   REDIS_HOST=localhost
   REDIS_PORT=6379
   REDIS_PASSWORD=
   REDIS_DB=0
   
   # Message Queue Configuration
   MQ_HOST=localhost
   MQ_PORT=5672
   MQ_USER=guest
   MQ_PASSWORD=guest
   
   # API Configuration
   API_VERSION=v1
   API_PREFIX=/api
   
   # External Services
   SEARCH_SERVICE_URL=http://localhost:8082
   REVIEW_SERVICE_URL=http://localhost:8083
   
   # Security
   JWT_SECRET=your_jwt_secret_key_here
   API_KEY=your_api_key_here
   
   # Logging
   LOG_LEVEL=debug
   LOG_FORMAT=json
   ```

4. **Set up the database**
   
   Create the database:
   ```bash
   createdb kiro_product
   ```
   
   Run migrations:
   ```bash
   # For Node.js (TypeORM example)
   npm run migration:run
   
   # For Java (Flyway/Liquibase)
   mvn flyway:migrate
   
   # For Python (Alembic)
   alembic upgrade head
   
   # For Go (golang-migrate)
   migrate -path ./migrations -database "postgresql://localhost:5432/kiro_product?sslmode=disable" up
   ```

### Development

#### Running the Development Server

For Node.js:
```bash
npm run dev
# or
yarn dev
```

For Java:
```bash
mvn spring-boot:run
```

For Python:
```bash
uvicorn main:app --reload --port 8081
# or
python manage.py runserver 8081
```

For Go:
```bash
go run main.go
# or with air for hot reloading
air
```

The API will be available at `http://localhost:8081`

#### Building for Production

For Node.js:
```bash
npm run build
npm start
```

For Java:
```bash
mvn clean package
java -jar target/kiro-msa-product-1.0.0.jar
```

For Python:
```bash
# Using Gunicorn
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app --bind 0.0.0.0:8081
```

For Go:
```bash
go build -o bin/product-service
./bin/product-service
```

#### Running Tests

```bash
# Run all tests
npm test              # Node.js
mvn test              # Java
pytest                # Python
go test ./...         # Go

# Run with coverage
npm run test:coverage # Node.js
mvn test jacoco:report # Java
pytest --cov=.        # Python
go test -cover ./...  # Go

# Run integration tests
npm run test:integration # Node.js
mvn verify               # Java
pytest tests/integration # Python
go test -tags=integration ./... # Go
```

#### Linting and Code Quality

```bash
# Run linter
npm run lint          # Node.js
mvn checkstyle:check  # Java
pylint src/           # Python
golangci-lint run     # Go

# Fix linting issues
npm run lint:fix      # Node.js
gofmt -w .            # Go

# Format code
npm run format        # Node.js (Prettier)
black .               # Python
gofmt -w .            # Go
```

## Project Structure

```
kiro-msa-product/
├── src/
│   ├── config/              # Configuration files
│   ├── controllers/         # Request handlers
│   │   └── product.controller.ts
│   ├── services/            # Business logic layer
│   │   ├── product.service.ts
│   │   ├── category.service.ts
│   │   └── inventory.service.ts
│   ├── repositories/        # Data access layer
│   │   └── product.repository.ts
│   ├── models/              # Data models/entities
│   │   ├── product.model.ts
│   │   ├── category.model.ts
│   │   └── inventory.model.ts
│   ├── dto/                 # Data transfer objects
│   │   ├── product.dto.ts
│   │   └── category.dto.ts
│   ├── middleware/          # Express/API middleware
│   │   ├── auth.middleware.ts
│   │   ├── validation.middleware.ts
│   │   └── error.middleware.ts
│   ├── utils/               # Utility functions
│   │   ├── logger.ts
│   │   └── cache.ts
│   ├── events/              # Event handlers
│   │   └── product.events.ts
│   ├── routes/              # API routes
│   │   └── product.routes.ts
│   └── index.ts             # Application entry point
├── tests/
│   ├── unit/                # Unit tests
│   ├── integration/         # Integration tests
│   └── fixtures/            # Test data
├── migrations/              # Database migrations
├── docs/                    # Additional documentation
│   ├── api.md              # API documentation
│   └── architecture.md     # Architecture details
├── scripts/                 # Utility scripts
│   ├── seed.ts             # Database seeding
│   └── backup.sh           # Backup scripts
├── .env.example             # Example environment variables
├── .gitignore               # Git ignore rules
├── Dockerfile               # Docker configuration
├── docker-compose.yml       # Docker Compose setup
├── package.json             # Dependencies (Node.js)
├── pom.xml                  # Dependencies (Java)
├── requirements.txt         # Dependencies (Python)
├── go.mod                   # Dependencies (Go)
└── README.md                # This file
```

## API Endpoints

### Base URL
```
http://localhost:8081/api/v1
```

### Product Management

#### List Products
```http
GET /products
```

Query Parameters:
- `page` (integer): Page number (default: 1)
- `limit` (integer): Items per page (default: 20, max: 100)
- `category` (string): Filter by category ID
- `status` (string): Filter by status (active, inactive, draft)
- `sort` (string): Sort field (name, price, created_at)
- `order` (string): Sort order (asc, desc)

Response:
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Product Name",
      "description": "Product description",
      "price": 99.99,
      "currency": "USD",
      "sku": "PROD-001",
      "category": {
        "id": "uuid",
        "name": "Category Name"
      },
      "images": ["url1", "url2"],
      "inventory": {
        "quantity": 100,
        "reserved": 5,
        "available": 95
      },
      "status": "active",
      "created_at": "2025-01-01T00:00:00Z",
      "updated_at": "2025-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

#### Get Product by ID
```http
GET /products/:id
```

Response:
```json
{
  "id": "uuid",
  "name": "Product Name",
  "description": "Detailed product description",
  "price": 99.99,
  "currency": "USD",
  "sku": "PROD-001",
  "category": {
    "id": "uuid",
    "name": "Category Name",
    "path": "Electronics > Computers > Laptops"
  },
  "variants": [
    {
      "id": "uuid",
      "name": "Color: Black",
      "sku": "PROD-001-BLK",
      "price": 99.99,
      "inventory": 50
    }
  ],
  "images": [
    {
      "url": "https://example.com/image1.jpg",
      "alt": "Product image 1",
      "order": 1
    }
  ],
  "attributes": {
    "brand": "Brand Name",
    "weight": "1.5kg",
    "dimensions": "30x20x5cm"
  },
  "inventory": {
    "quantity": 100,
    "reserved": 5,
    "available": 95,
    "warehouse": "WH-001"
  },
  "seo": {
    "meta_title": "SEO Title",
    "meta_description": "SEO Description",
    "slug": "product-name"
  },
  "status": "active",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z"
}
```

#### Create Product
```http
POST /products
Authorization: Bearer {token}
Content-Type: application/json
```

Request Body:
```json
{
  "name": "New Product",
  "description": "Product description",
  "price": 99.99,
  "currency": "USD",
  "sku": "PROD-002",
  "category_id": "uuid",
  "images": ["url1", "url2"],
  "attributes": {
    "brand": "Brand Name",
    "weight": "1.5kg"
  },
  "inventory": {
    "quantity": 100,
    "warehouse": "WH-001"
  },
  "status": "active"
}
```

Response: `201 Created` with product object

#### Update Product
```http
PUT /products/:id
Authorization: Bearer {token}
Content-Type: application/json
```

Request Body: Partial product object

Response: `200 OK` with updated product object

#### Delete Product
```http
DELETE /products/:id
Authorization: Bearer {token}
```

Response: `204 No Content`

### Category Management

#### List Categories
```http
GET /categories
```

Response:
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Electronics",
      "slug": "electronics",
      "parent_id": null,
      "children": [
        {
          "id": "uuid",
          "name": "Computers",
          "slug": "computers"
        }
      ],
      "product_count": 150
    }
  ]
}
```

#### Create Category
```http
POST /categories
Authorization: Bearer {token}
```

#### Update Category
```http
PUT /categories/:id
Authorization: Bearer {token}
```

#### Delete Category
```http
DELETE /categories/:id
Authorization: Bearer {token}
```

### Inventory Management

#### Get Product Inventory
```http
GET /products/:id/inventory
```

#### Update Inventory
```http
PUT /products/:id/inventory
Authorization: Bearer {token}
Content-Type: application/json
```

Request Body:
```json
{
  "quantity": 50,
  "operation": "add",  // or "subtract", "set"
  "reason": "Restocking"
}
```

### Health & Monitoring

#### Health Check
```http
GET /health
```

Response:
```json
{
  "status": "healthy",
  "timestamp": "2025-01-01T00:00:00Z",
  "services": {
    "database": "up",
    "redis": "up",
    "message_queue": "up"
  }
}
```

#### Metrics
```http
GET /metrics
```

Returns Prometheus-formatted metrics

## Database Schema

### Products Table
```sql
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    sku VARCHAR(100) UNIQUE NOT NULL,
    category_id UUID REFERENCES categories(id),
    status VARCHAR(20) DEFAULT 'draft',
    attributes JSONB,
    seo JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    deleted_at TIMESTAMP
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_status ON products(status);
CREATE INDEX idx_products_sku ON products(sku);
```

### Categories Table
```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    parent_id UUID REFERENCES categories(id),
    description TEXT,
    image_url VARCHAR(500),
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Inventory Table
```sql
CREATE TABLE inventory (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    warehouse VARCHAR(50),
    quantity INTEGER DEFAULT 0,
    reserved INTEGER DEFAULT 0,
    available INTEGER GENERATED ALWAYS AS (quantity - reserved) STORED,
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_inventory_product_warehouse ON inventory(product_id, warehouse);
```

## Event Publishing

The Product Service publishes events to the message queue for other services to consume:

### Event Types

#### product.created
```json
{
  "event_type": "product.created",
  "timestamp": "2025-01-01T00:00:00Z",
  "product_id": "uuid",
  "data": {
    "name": "Product Name",
    "price": 99.99,
    "category_id": "uuid"
  }
}
```

#### product.updated
```json
{
  "event_type": "product.updated",
  "timestamp": "2025-01-01T00:00:00Z",
  "product_id": "uuid",
  "changes": {
    "price": {"old": 99.99, "new": 89.99}
  }
}
```

#### product.deleted
```json
{
  "event_type": "product.deleted",
  "timestamp": "2025-01-01T00:00:00Z",
  "product_id": "uuid"
}
```

#### inventory.updated
```json
{
  "event_type": "inventory.updated",
  "timestamp": "2025-01-01T00:00:00Z",
  "product_id": "uuid",
  "inventory": {
    "available": 95,
    "reserved": 5
  }
}
```

## Caching Strategy

### Cache Keys
- `product:{id}` - Individual product details (TTL: 1 hour)
- `products:list:{query_hash}` - Product list queries (TTL: 5 minutes)
- `category:{id}` - Category details (TTL: 1 hour)
- `inventory:{product_id}` - Inventory levels (TTL: 1 minute)

### Cache Invalidation
- On product update: Invalidate `product:{id}` and related list caches
- On inventory update: Invalidate `inventory:{product_id}` and `product:{id}`
- On category update: Invalidate all related products and category caches

## Deployment

### Docker

Build and run the service using Docker:

```bash
# Build the Docker image
docker build -t kiro-msa-product:latest .

# Run the container
docker run -d \
  --name kiro-product-service \
  -p 8081:8081 \
  -e DB_HOST=postgres \
  -e REDIS_HOST=redis \
  kiro-msa-product:latest
```

### Docker Compose

For local development with all dependencies:

```bash
docker-compose up -d
```

Example `docker-compose.yml`:
```yaml
version: '3.8'

services:
  product-service:
    build: .
    ports:
      - "8081:8081"
    environment:
      - DB_HOST=postgres
      - REDIS_HOST=redis
      - MQ_HOST=rabbitmq
    depends_on:
      - postgres
      - redis
      - rabbitmq

  postgres:
    image: postgres:14-alpine
    environment:
      - POSTGRES_DB=kiro_product
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"

  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"

volumes:
  postgres_data:
```

### Kubernetes

Example Kubernetes deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kiro-product-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: kiro-product-service
  template:
    metadata:
      labels:
        app: kiro-product-service
    spec:
      containers:
      - name: product-service
        image: kiro-msa-product:latest
        ports:
        - containerPort: 8081
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: product-config
              key: db_host
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: product-secrets
              key: db_password
        livenessProbe:
          httpGet:
            path: /health
            port: 8081
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 8081
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: kiro-product-service
spec:
  selector:
    app: kiro-product-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8081
  type: LoadBalancer
```

## Configuration

### Environment-Specific Configurations

Create separate environment files for different stages:

- `.env.development` - Development environment
- `.env.staging` - Staging environment
- `.env.production` - Production environment

### Configuration Management

Use configuration management tools for production:
- Kubernetes ConfigMaps and Secrets
- AWS Parameter Store / Secrets Manager
- HashiCorp Vault
- Environment-specific config files

## Testing Strategy

### Unit Tests
- Test individual functions and methods in isolation
- Mock external dependencies (database, cache, message queue)
- Focus on business logic validation
- Target: 80%+ code coverage

### Integration Tests
- Test API endpoints with real database
- Verify database transactions
- Test event publishing and consumption
- Test caching behavior

### Load Testing
- Use tools like Apache JMeter, k6, or Artillery
- Test concurrent product creation
- Test read-heavy scenarios
- Monitor performance metrics

### Test Data
- Use fixtures for consistent test data
- Implement database seeding scripts
- Clean up test data after each test run

## Performance Optimization

### Database Optimization
- Use appropriate indexes on frequently queried columns
- Implement database connection pooling
- Use read replicas for read-heavy operations
- Optimize complex queries with EXPLAIN ANALYZE

### Caching
- Cache frequently accessed products
- Implement cache-aside pattern
- Use Redis for distributed caching
- Set appropriate TTL values

### API Optimization
- Implement pagination for list endpoints
- Use field selection to return only needed data
- Implement ETags for conditional requests
- Enable GZIP compression

### Monitoring
- Track API response times
- Monitor database query performance
- Track cache hit/miss ratios
- Set up alerts for degraded performance

## Security

### Authentication & Authorization
- JWT-based authentication
- Role-based access control (RBAC)
- Admin-only endpoints for product management
- API key authentication for service-to-service communication

### Data Protection
- Encrypt sensitive data at rest
- Use SSL/TLS for data in transit
- Implement input validation and sanitization
- Prevent SQL injection with parameterized queries

### Security Best Practices
- Never commit secrets to version control
- Use environment variables for sensitive configuration
- Implement rate limiting to prevent abuse
- Keep dependencies up to date
- Regular security audits and vulnerability scanning

### Reporting Security Vulnerabilities

If you discover a security vulnerability, please email security@kiro.com instead of using the issue tracker.

## Monitoring and Logging

### Application Monitoring
- Use APM tools (New Relic, DataDog, Elastic APM)
- Track key metrics (requests/sec, response time, error rate)
- Monitor database connection pool
- Track cache performance

### Logging
- Structured logging (JSON format)
- Log levels: ERROR, WARN, INFO, DEBUG
- Include correlation IDs for request tracking
- Avoid logging sensitive information (passwords, tokens)

### Metrics
Expose Prometheus metrics:
- `http_requests_total` - Total HTTP requests
- `http_request_duration_seconds` - Request duration histogram
- `database_queries_total` - Total database queries
- `cache_hits_total` / `cache_misses_total` - Cache performance

### Alerts
Set up alerts for:
- High error rates (> 5%)
- Slow response times (> 1s p95)
- Database connection issues
- Low inventory levels
- Service unavailability

## Troubleshooting

### Common Issues

#### Issue: Service won't start
**Solution**:
- Check database connection: `psql -h localhost -U postgres -d kiro_product`
- Verify environment variables are set correctly
- Check if port 8081 is already in use: `lsof -i :8081`
- Review logs for detailed error messages

#### Issue: Database migration fails
**Solution**:
- Ensure database exists and is accessible
- Check migration scripts for syntax errors
- Verify database user has necessary permissions
- Review migration history table

#### Issue: High response times
**Solution**:
- Check database query performance with EXPLAIN
- Verify cache is working correctly
- Monitor connection pool utilization
- Check for N+1 query problems

#### Issue: Cache inconsistency
**Solution**:
- Verify cache invalidation logic
- Check Redis connectivity
- Review TTL settings
- Consider implementing cache warming

## Contributing

We welcome contributions! Please follow these guidelines:

### Development Workflow

1. **Fork the repository** and create your branch from `main`
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following the code style guidelines

3. **Write or update tests** for your changes

4. **Run the test suite** to ensure everything passes
   ```bash
   npm test
   npm run lint
   ```

5. **Commit your changes** with clear, descriptive messages
   ```bash
   git commit -m "feat: add product variant support"
   ```

### Commit Message Convention

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, etc.)
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks
- `perf:` Performance improvements

### Code Style Guidelines

- Follow the existing code style and patterns
- Use meaningful variable and function names
- Write self-documenting code with minimal comments
- Keep functions small and focused on a single responsibility
- Use type annotations (TypeScript, Python type hints, etc.)
- Handle errors appropriately

### Pull Request Process

1. Update the README.md with details of changes if applicable
2. Ensure all tests pass and code meets quality standards
3. Update API documentation for any endpoint changes
4. Request review from at least one maintainer
5. Address review feedback promptly

### Code Review Checklist

- [ ] Code follows project style guidelines
- [ ] Tests are written and passing
- [ ] Documentation is updated
- [ ] No security vulnerabilities introduced
- [ ] Performance impact is considered
- [ ] Database migrations are included (if needed)
- [ ] Error handling is appropriate

## Support and Communication

### Getting Help

- **Documentation**: Check this README and API documentation
- **Issues**: Report bugs or request features via GitHub Issues
- **Discussions**: Use GitHub Discussions for questions and ideas

### Reporting Bugs

When reporting bugs, please include:
- Description of the issue
- Steps to reproduce
- Expected behavior
- Actual behavior
- Log excerpts (with sensitive data removed)
- Environment details (OS, runtime version, etc.)

### Requesting Features

For feature requests, provide:
- Clear description of the feature
- Use case and business value
- Any relevant examples or references
- Potential implementation approach

## Roadmap

### Current Version (v1.0.0)
- Core product CRUD operations
- Category management
- Basic inventory tracking
- Search service integration

### Upcoming Features
- [ ] Product variant support (size, color, etc.)
- [ ] Advanced inventory management (multiple warehouses)
- [ ] Product recommendations engine
- [ ] Bulk import/export functionality
- [ ] Product comparison API
- [ ] Dynamic pricing rules
- [ ] Product bundles and kits
- [ ] Image optimization and CDN integration
- [ ] Product lifecycle management
- [ ] A/B testing support for product features

## API Documentation

Full API documentation is available via Swagger/OpenAPI:
- Development: `http://localhost:8081/api-docs`
- Production: `https://api.kiro.com/product/api-docs`

## Maintenance

### Dependency Updates
- Regularly update dependencies to patch security vulnerabilities
- Test thoroughly after major version updates
- Keep runtime version updated

### Database Maintenance
- Regular database backups
- Periodic vacuum and analyze (PostgreSQL)
- Monitor table sizes and indexes
- Archive old data as needed

### Performance Audits
- Regular load testing
- Monitor and optimize slow queries
- Review and update indexes
- Cache performance analysis

## Related Services

- **kiro-msa-frontend**: Web interface - [Repository](https://github.com/YonghoChoi/kiro-msa-frontend)
- **kiro-msa-search**: Search functionality - [Repository](https://github.com/YonghoChoi/kiro-msa-search)
- **kiro-msa-review**: Review system - [Repository](https://github.com/YonghoChoi/kiro-msa-review)

---

**Maintained by**: YonghoChoi  
**Last Updated**: December 2025  
**Version**: 1.0.0

For more information about the Kiro microservices architecture, please refer to the main project documentation.
