# Amro Pilot AI

A production-grade AI pilot system integrating with Gemini, Perplexity, and Flux KontextPro models.

## 🚀 Features

- **Multi-Model AI Integration**: Seamless integration with Google Gemini, Perplexity, and Flux KontextPro
- **Production-Ready Architecture**: Built with enterprise-grade security, performance, and scalability
- **Real-Time Processing**: Advanced AI model orchestration and response handling
- **Secure API Management**: Comprehensive authentication, authorization, and rate limiting
- **Monitoring & Observability**: Full-stack monitoring with APM, logging, and alerting

## 🛠️ Technology Stack

- **Backend**: Node.js/TypeScript with Express.js
- **AI Models**: Google Gemini, Perplexity, Flux KontextPro
- **Database**: PostgreSQL with connection pooling
- **Caching**: Redis for performance optimization
- **Authentication**: JWT with OAuth2 support
- **Monitoring**: Prometheus, Grafana, ELK Stack
- **Containerization**: Docker with Kubernetes orchestration
- **CI/CD**: GitHub Actions with automated testing

## 📋 Prerequisites

- Node.js 18+ 
- PostgreSQL 14+
- Redis 6+
- Docker & Docker Compose
- Git

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd amro-pilot-ai
```

### 2. Environment Setup

Create a `.env` file in the root directory:

```bash
# Database Configuration
DATABASE_URL=postgresql://username:password@localhost:5432/amro_pilot_ai
DATABASE_POOL_MIN=5
DATABASE_POOL_MAX=20

# Redis Configuration
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=your_redis_password

# AI Model API Keys
GEMINI_API_KEY=your_gemini_api_key
PERPLEXITY_API_KEY=your_perplexity_api_key
FLUX_KONTEXTPRO_API_KEY=your_flux_api_key

# JWT Configuration
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=24h

# Server Configuration
PORT=3000
NODE_ENV=development

# Monitoring
PROMETHEUS_PORT=9090
GRAFANA_PORT=3001
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Database Setup

```bash
# Run database migrations
npm run db:migrate

# Seed initial data (optional)
npm run db:seed
```

### 5. Start the Application

```bash
# Development mode
npm run dev

# Production mode
npm start
```

## 🐳 Docker Deployment

### Using Docker Compose

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Individual Services

```bash
# Build the application
docker build -t amro-pilot-ai .

# Run the container
docker run -p 3000:3000 --env-file .env amro-pilot-ai
```

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

## 📊 Monitoring & Health Checks

- **Health Check**: `GET /health`
- **Metrics**: `GET /metrics` (Prometheus format)
- **Status**: `GET /status`

## 🔒 Security Features

- JWT-based authentication
- Role-based access control (RBAC)
- Rate limiting and DDoS protection
- Input validation and sanitization
- CORS policy configuration
- Security headers middleware
- API key management

## 📈 Performance Optimization

- Database connection pooling
- Redis caching layer
- CDN integration for static assets
- Lazy loading and pagination
- Resource compression and minification
- Load balancing support

## 🚀 Deployment

### Production Deployment

1. **Environment Setup**
   ```bash
   export NODE_ENV=production
   export DATABASE_URL=your_production_db_url
   export REDIS_URL=your_production_redis_url
   ```

2. **Build Application**
   ```bash
   npm run build
   ```

3. **Start Production Server**
   ```bash
   npm start
   ```

### Kubernetes Deployment

```bash
# Apply Kubernetes manifests
kubectl apply -f k8s/

# Check deployment status
kubectl get pods -n amro-pilot-ai
```

## 📚 API Documentation

- **Swagger UI**: `http://localhost:3000/api-docs`
- **OpenAPI Spec**: `http://localhost:3000/api-docs.json`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: [Project Wiki](link-to-wiki)
- **Issues**: [GitHub Issues](link-to-issues)
- **Discussions**: [GitHub Discussions](link-to-discussions)

## 🔄 Changelog

See [CHANGELOG.md](CHANGELOG.md) for a detailed history of changes.

---

**Built with ❤️ by the Amro Pilot AI Team**
