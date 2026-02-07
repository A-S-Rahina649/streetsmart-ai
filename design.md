# Design Document: Street Vendor AI System

## Overview

The Street Vendor AI System is designed as a Progressive Web Application (PWA) with offline-first architecture, optimized for resource-constrained mobile devices and intermittent connectivity. The system employs lightweight machine learning models for demand forecasting and a local AI assistant to provide business insights in simple language.

The architecture prioritizes simplicity, accessibility, and reliability over advanced features, ensuring that street food vendors with basic smartphones and limited technical skills can effectively use the system to make data-driven business decisions.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Mobile Device (Client)"
        UI[Mobile Interface]
        SW[Service Worker]
        LDB[(Local Database)]
        ML[Local ML Engine]
        CHAT[Chat Assistant]
    end
    
    subgraph "Cloud Services"
        API[REST API Gateway]
        DB[(Cloud Database)]
        SYNC[Sync Service]
        AI[AI Service]
    end
    
    UI --> SW
    SW --> LDB
    UI --> ML
    UI --> CHAT
    SW --> API
    API --> DB
    API --> SYNC
    CHAT --> AI
    
    style UI fill:#e1f5fe
    style LDB fill:#f3e5f5
    style ML fill:#e8f5e8
    style CHAT fill:#fff3e0
```

### Offline-First Architecture

The system follows an offline-first approach where:
- **Local Database**: SQLite/IndexedDB stores all sales data, analytics, and cached forecasts
- **Service Worker**: Handles offline functionality, caching, and background sync
- **Local Processing**: Core analytics and basic forecasting run locally
- **Cloud Sync**: Periodic synchronization when connectivity is available
- **Progressive Enhancement**: Advanced features activate when online

### Technology Stack

**Frontend (PWA)**:
- HTML5, CSS3, JavaScript (ES6+)
- Service Worker for offline capability
- IndexedDB for local data storage
- Chart.js for lightweight data visualization
- Responsive design with mobile-first approach

**Backend (Cloud)**:
- Node.js with Express.js for REST API
- PostgreSQL for cloud data storage
- Redis for caching and session management
- Background job processing for ML model updates

**Machine Learning**:
- TensorFlow.js Lite for client-side inference
- Simple time series models (ARIMA, Exponential Smoothing)
- Lightweight neural networks for pattern recognition
- Cloud-based model training and updates

## Components and Interfaces

### 1. Mobile Interface Component

**Purpose**: Provides the primary user interface optimized for street vendors

**Key Features**:
- Touch-friendly input forms with large buttons
- Visual icons with text labels for low-literacy users
- High contrast colors for outdoor visibility
- Minimal data usage design
- Gesture-based navigation

**Interface Methods**:
```javascript
interface MobileInterface {
  recordSale(item: string, quantity: number, price: number, time: Date): Promise<boolean>
  displayAnalytics(period: DateRange): Promise<AnalyticsData>
  showForecast(date: Date): Promise<ForecastData>
  openChat(): Promise<void>
  syncData(): Promise<SyncStatus>
}
```

### 2. Sales Data Manager

**Purpose**: Handles all sales data operations with offline capability

**Key Features**:
- Local data validation and storage
- Automatic data backup and sync
- Conflict resolution for offline entries
- Data export capabilities

**Interface Methods**:
```javascript
interface SalesDataManager {
  addSalesEntry(entry: SalesEntry): Promise<string>
  getSalesData(filter: DataFilter): Promise<SalesEntry[]>
  validateEntry(entry: SalesEntry): ValidationResult
  syncWithCloud(): Promise<SyncResult>
  exportData(format: ExportFormat): Promise<string>
}
```

### 3. Analytics Engine

**Purpose**: Processes sales data to generate business insights

**Key Features**:
- Best-selling items analysis
- Peak hours identification
- Revenue trend analysis
- Performance comparisons

**Interface Methods**:
```javascript
interface AnalyticsEngine {
  calculateBestSellers(period: DateRange): Promise<ItemRanking[]>
  identifyPeakHours(period: DateRange): Promise<HourlyData[]>
  generateRevenueTrends(period: DateRange): Promise<TrendData>
  comparePerformance(item: string, periods: DateRange[]): Promise<ComparisonData>
}
```

### 4. Forecast Model

**Purpose**: Predicts future demand using lightweight ML algorithms

**Key Features**:
- Next-day demand prediction
- Day-of-week pattern recognition
- Seasonal trend analysis
- Confidence interval calculation

**Interface Methods**:
```javascript
interface ForecastModel {
  predictDemand(item: string, date: Date): Promise<ForecastResult>
  updateModel(newData: SalesEntry[]): Promise<void>
  getModelAccuracy(): Promise<AccuracyMetrics>
  adjustForEvents(event: ExternalEvent): Promise<void>
}
```

### 5. Wastage Tracker

**Purpose**: Monitors and analyzes food waste patterns

**Key Features**:
- Daily waste recording
- Waste percentage calculation
- Financial impact analysis
- Reduction recommendations

**Interface Methods**:
```javascript
interface WastageTracker {
  recordWaste(item: string, quantity: number, reason: string): Promise<void>
  calculateWastePercentage(item: string, period: DateRange): Promise<number>
  getWasteRecommendations(): Promise<Recommendation[]>
  trackImprovements(period: DateRange): Promise<ImprovementData>
}
```

### 6. Chat Assistant

**Purpose**: Provides conversational AI support in local language

**Key Features**:
- Natural language processing in Hindi/English
- Context-aware responses based on vendor data
- Simple business advice and explanations
- Voice input support for low-literacy users

**Interface Methods**:
```javascript
interface ChatAssistant {
  processQuery(query: string, context: VendorContext): Promise<ChatResponse>
  explainAnalytics(data: AnalyticsData): Promise<string>
  provideRecommendations(scenario: BusinessScenario): Promise<string[]>
  translateResponse(text: string, language: string): Promise<string>
}
```

## Data Models

### Core Data Structures

```javascript
// Sales Entry Model
interface SalesEntry {
  id: string
  vendorId: string
  itemName: string
  quantity: number
  pricePerUnit: number
  totalAmount: number
  timestamp: Date
  location?: GeoLocation
  synced: boolean
  createdAt: Date
  updatedAt: Date
}

// Analytics Data Model
interface AnalyticsData {
  period: DateRange
  bestSellers: ItemRanking[]
  peakHours: HourlyData[]
  totalRevenue: number
  averageDailyRevenue: number
  itemPerformance: ItemPerformance[]
  trends: TrendData[]
}

// Forecast Result Model
interface ForecastResult {
  item: string
  date: Date
  predictedQuantity: number
  confidenceInterval: {
    lower: number
    upper: number
  }
  confidence: number
  factors: ForecastFactor[]
}

// Vendor Profile Model
interface VendorProfile {
  id: string
  name: string
  location: string
  businessType: string
  preferredLanguage: string
  setupDate: Date
  subscription: SubscriptionTier
}
```

### Database Schema

**Local Database (IndexedDB/SQLite)**:
- `sales_entries`: Primary sales transaction data
- `analytics_cache`: Cached analytics results
- `forecasts_cache`: Cached forecast predictions
- `vendor_settings`: User preferences and configuration
- `sync_queue`: Pending sync operations

**Cloud Database (PostgreSQL)**:
- `vendors`: Vendor profile and subscription data
- `sales_data`: Aggregated and backed-up sales data
- `ml_models`: Trained model parameters and metadata
- `usage_analytics`: System usage patterns for improvements

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties.

### Property 1: Sales Data Validation
*For any* sales entry input, the system should reject entries with missing required fields, negative quantities, or empty item names, and accept only complete, valid entries
**Validates: Requirements 1.2, 1.3**

### Property 2: Sales Data Persistence Round Trip
*For any* valid sales entry, storing it in the local database and then retrieving it should produce an equivalent entry with confirmed storage status
**Validates: Requirements 1.4**

### Property 3: Offline-Online Data Consistency
*For any* sales entries made while offline, they should be stored locally and automatically synced to cloud storage when connectivity is restored, maintaining data integrity
**Validates: Requirements 1.5, 7.1, 7.2**

### Property 4: Analytics Mathematical Correctness
*For any* set of sales data, calculated analytics (best-sellers ranking, average daily revenue, waste percentages, financial impact) should be mathematically accurate and consistent
**Validates: Requirements 2.1, 2.3, 4.1, 4.4**

### Property 5: Peak Hours Identification
*For any* set of timestamped sales transactions, the system should correctly identify and rank selling hours by transaction frequency
**Validates: Requirements 2.2**

### Property 6: Data Sufficiency Handling
*For any* dataset with fewer than the minimum required records (7 days for analytics, 14 days for forecasting), the system should display appropriate insufficient data messages
**Validates: Requirements 2.5, 3.4**

### Property 7: Demand Forecasting Consistency
*For any* historical sales data with sufficient records, the forecast model should generate predictions that include quantity estimates, confidence levels, and consider day-of-week patterns
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 8: Wastage Pattern Recognition
*For any* waste data exceeding configured thresholds, the system should identify high-waste items and provide specific reduction recommendations
**Validates: Requirements 4.2, 4.3**

### Property 9: Waste Improvement Tracking
*For any* time period with waste reduction implementations, the system should accurately track and measure improvement in waste metrics over time
**Validates: Requirements 4.5**

### Property 10: Chat Response Data Relevance
*For any* vendor question about business performance, the chat assistant should base responses on the vendor's actual sales data patterns rather than generic advice
**Validates: Requirements 5.2, 5.3**

### Property 11: Sync Conflict Resolution
*For any* conflicting data during synchronization (duplicates, version conflicts), the system should resolve conflicts without losing information and maintain data consistency
**Validates: Requirements 7.3**

### Property 12: Offline Analytics Availability
*For any* locally cached data, the system should provide analytics and forecasts based on available offline data when internet connectivity is unavailable
**Validates: Requirements 7.4**

### Property 13: Sync Retry and Error Handling
*For any* failed synchronization attempt, the system should implement automatic retry logic and notify vendors of persistent sync issues
**Validates: Requirements 7.5**

### Property 14: Resource Optimization
*For any* system operation, data usage should be minimized and performance should remain acceptable on resource-constrained devices with limited memory and processing power
**Validates: Requirements 6.3, 8.3, 8.4**

### Property 15: Data Security and Privacy
*For any* sensitive vendor data, the system should encrypt information before storage, require authentication for access, and maintain strict data isolation between vendors
**Validates: Requirements 9.1, 9.2, 9.3**

### Property 16: Data Deletion Compliance
*For any* vendor data deletion request, the system should completely remove all associated data within the specified timeframe (30 days)
**Validates: Requirements 9.4**

### Property 17: Forecast Accuracy Validation
*For any* demand prediction, the system should achieve the minimum accuracy threshold (70%) when validated against actual sales data from operating street stalls
**Validates: Requirements 10.1, 10.2**

### Property 18: Recommendation Effectiveness
*For any* waste reduction recommendations implemented in pilot scenarios, the system should demonstrate measurable improvement in waste reduction metrics
**Validates: Requirements 10.3**

### Property 19: AI Response Accuracy
*For any* chat assistant response in real vendor scenarios, the answers should be helpful, accurate, and relevant to the specific business context
**Validates: Requirements 10.5**

## Error Handling

### Input Validation Errors
- **Invalid Sales Data**: Display clear, localized error messages for missing fields, negative values, or invalid formats
- **Network Connectivity**: Gracefully handle offline scenarios with local storage and background sync
- **Data Conflicts**: Implement intelligent conflict resolution with user notification when manual intervention is needed

### System Errors
- **Storage Failures**: Implement retry mechanisms with exponential backoff for database operations
- **ML Model Errors**: Provide fallback forecasting methods when primary models fail
- **Sync Failures**: Queue failed operations for retry and notify users of persistent issues

### User Experience Errors
- **Insufficient Data**: Provide helpful guidance on minimum data requirements with progress indicators
- **Performance Issues**: Implement progressive loading and caching to maintain responsiveness
- **Language Barriers**: Offer multiple language options with clear visual cues for non-literate users

### Recovery Mechanisms
- **Data Backup**: Automatic local and cloud backups with point-in-time recovery
- **Graceful Degradation**: Core functionality remains available even when advanced features fail
- **User Support**: In-app help system with common troubleshooting steps

## Testing Strategy

### Dual Testing Approach

The system will employ both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific sales entry validation scenarios
- UI component behavior with known inputs
- API endpoint responses with sample data
- Error handling with predefined failure conditions
- Integration between components with controlled test data

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random sales data to test analytics calculations
- Test forecasting algorithms with various historical patterns
- Validate sync behavior with different offline scenarios
- Verify security measures across all data types
- Test performance characteristics under various load conditions

### Property-Based Testing Configuration

**Testing Framework**: Use fast-check (JavaScript) for property-based testing
- Minimum 100 iterations per property test to ensure thorough coverage
- Each property test references its corresponding design document property
- Tag format: **Feature: street-vendor-ai-system, Property {number}: {property_text}**

**Test Data Generation**:
- Random sales entries with realistic constraints (positive quantities, valid timestamps)
- Various dataset sizes to test data sufficiency handling
- Different connectivity scenarios for offline testing
- Diverse vendor profiles and business patterns
- Edge cases like extreme values and boundary conditions

**Coverage Requirements**:
- All 19 correctness properties must have corresponding property-based tests
- Unit tests should cover specific examples and error conditions not covered by properties
- Integration tests should verify end-to-end workflows with realistic data
- Performance tests should validate resource optimization properties

### Testing Priorities

1. **Data Integrity**: Highest priority - ensure no sales data is lost or corrupted
2. **Offline Functionality**: Critical for street vendor environments with poor connectivity
3. **Calculation Accuracy**: Essential for business decision-making reliability
4. **Security and Privacy**: Mandatory for vendor trust and regulatory compliance
5. **Performance**: Important for usability on resource-constrained devices
6. **User Experience**: Validate with actual street vendors in pilot programs

The testing strategy ensures that the system meets the unique needs of street food vendors while maintaining reliability, security, and performance standards appropriate for the target environment.