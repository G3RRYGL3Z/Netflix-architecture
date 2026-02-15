# Netflix System Architecture Diagram

A comprehensive, interactive visualization of Netflix's complete streaming infrastructure including microservices, data persistence layers, and content delivery networks.

## 🚀 Features

- **Complete System Architecture** - All layers from client to content delivery
- **Color-coded Components** - Easy visual identification of different services
- **Interactive Diagram** - Built with Mermaid for clarity and interactivity
- **Detailed Legend** - Comprehensive explanations of each component
- **Dark Theme** - Netflix-inspired dark mode design

## 📋 Architecture Layers

1. **Client Layer** - TV, Mobile, Web devices
2. **Edge & Security** - Route 53, Zuul API Gateway, Passport Service
3. **Control Plane** - Eureka, Microservices, API Aggregation
4. **Personalization Engine** - ML Ranking, Video Grid, Artwork
5. **Backend Services** - Billing, History, Search
6. **Data Persistence** - Cassandra, MySQL, EVCache, S3
7. **Content Delivery** - Open Connect (Local & Regional OCAs)

## 🌐 Live Demo

View the diagram online: [Deploy to Netlify](https://app.netlify.com/start/deploy?repository=https://github.com/your-repo)

Or open `index.html` directly in your browser.

## 📖 How to Use

1. Open `index.html` in any modern web browser
2. Interact with the diagram to explore different components
3. Refer to the legend for detailed explanations of each service
4. Use as reference for system design discussions

## 🔧 Technologies

- HTML5
- CSS3 (Flexbox, Grid)
- Mermaid Diagram Library
- Dark Theme Design

## 📝 Key Concepts

- **Solid Arrows**: Control plane and metadata flow
- **Dotted Arrows**: Video streaming (bulk data transfer)
- **Open Connect**: Netflix's proprietary CDN delivering 95% of traffic
- **Steering Service**: Intelligent server selection algorithm
- **Playback Service**: Licensing and entitlements enforcement

## 💡 Notes

This diagram represents Netflix's enterprise-scale streaming architecture with emphasis on:
- High availability and redundancy
- Low-latency content delivery
- Personalization at scale
- ACID compliance for billing
- High-write optimized history tracking
