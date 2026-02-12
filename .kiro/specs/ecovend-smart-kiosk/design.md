# Design Document: EcoVend Smart Kiosk

## Overview

EcoVend is a full-stack Smart Kiosk application that gamifies recycling through AI-powered item recognition, a dual-currency economy, and multiple reward redemption channels. The system architecture follows a modular design with clear separation between the frontend kiosk interface, backend business logic, AI integration, and data persistence layers.

The application operates as a self-contained kiosk system with the following key characteristics:
- Real-time AI vision processing using Gemini AI API
- Dual-currency transaction system (Eco-Coins + real money)
- Multi-channel reward redemption (shop, vouchers, cash-out)
- Persistent user accounts with authentication
- Environmental impact tracking and gamification
- High-performance UI with animations and effects

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Kiosk Frontend (UI)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  Scanner │ │   Shop   │ │  Vault   │ │ Dashboard│      │
│  │   View   │ │   View   │ │   View   │ │   View   │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Application Backend                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │     Auth     │  │   Scanner    │  │    Shop      │     │
│  │   Service    │  │   Service    │  │   Service    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Voucher    │  │   Cash-Out   │  │   Impact     │     │
│  │   Service    │  │   Service    │  │   Service    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
┌──────────────────────────┐  ┌──────────────────────┐
│   Gemini AI API          │  │   Payment Gateway    │
│   (Vision Classification)│  │   (UPI/Bank/Wallet)  │
└──────────────────────────┘  └──────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Persistence Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │    Users     │  │ Transactions │  │    Items     │     │
│  │   Database   │  │   Database   │  │   Database   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack Considerations

The design is presented in pseudocode to remain language-agnostic. Implementation can be done in:
- Frontend: React/Vue/Svelte with TypeScript for type safety
- Backend: Node.js/Python/Go for API services
- Database: PostgreSQL/MongoDB for data persistence
- AI Integration: Gemini AI API via REST/gRPC
- Payment Integration: Standard payment gateway SDKs

## Components and Interfaces

### 1. Authentication Module

Handles user login via QR code and biometric methods.

```
Interface AuthenticationModule:
  Methods:
    authenticateQRCode(qrData: String) -> Result<User, AuthError>
    authenticateBiometric(biometricData: BiometricSignature) -> Result<User, AuthError>
    createSession(user: User) -> Session
    validateSession(sessionId: String) -> Result<Session, AuthError>
    logout(sessionId: String) -> Result<Void, Error>
    
  Types:
    User:
      id: String
      name: String
      ecoCoinBalance: Decimal
      protectorLevel: Integer
      biometricHash: String
      createdAt: Timestamp
      
    Session:
      id: String
      userId: String
      createdAt: Timestamp
      expiresAt: Timestamp
      
    AuthError:
      INVALID_CREDENTIALS
      EXPIRED_SESSION
      BIOMETRIC_MISMATCH
      QR_CODE_INVALID
```

### 2. AI Vision Scanner Service

Integrates with Gemini AI to classify recyclable items and calculate rewards.

```
Interface ScannerService:
  Methods:
    captureImage() -> Image
    classifyItem(image: Image) -> Result<ItemClassification, ClassificationError>
    calculateEcoCoins(classification: ItemClassification) -> Decimal
    processRecycling(userId: String, classification: ItemClassification, ecoCoins: Decimal) -> Result<Transaction, Error>
    
  Types:
    Image:
      data: ByteArray
      format: String
      timestamp: Timestamp
      
    ItemClassification:
      itemType: ItemType
      confidence: Float
      condition: ItemCondition
      size: String
      
    ItemType:
      PLASTIC_BOTTLE
      ALUMINUM_CAN
      GLASS_BOTTLE
      PAPER
      CARDBOARD
      UNKNOWN
      
    ItemCondition:
      EXCELLENT
      GOOD
      FAIR
      POOR
      
    ClassificationError:
      UNRECOGNIZABLE
      LOW_CONFIDENCE
      NOT_RECYCLABLE
      API_ERROR
```

### 3. Dual-Economy Shop Service

Manages product catalog and hybrid payment transactions.

```
Interface ShopService:
  Methods:
    getProducts() -> List<Product>
    getProductsByCategory(category: String) -> List<Product>
    calculateDiscount(productId: String, availableEcoCoins: Decimal) -> PriceBreakdown
    purchaseProduct(userId: String, productId: String, ecoCoinAmount: Decimal, realMoneyAmount: Decimal) -> Result<Purchase, PurchaseError>
    
  Types:
    Product:
      id: String
      name: String
      category: String
      basePrice: Decimal
      maxEcoCoinDiscount: Decimal
      ecoCoinExchangeRate: Decimal
      inStock: Boolean
      
    PriceBreakdown:
      basePrice: Decimal
      ecoCoinDiscount: Decimal
      finalPrice: Decimal
      ecoCoinsUsed: Decimal
      
    Purchase:
      id: String
      userId: String
      productId: String
      ecoCoinsUsed: Decimal
      realMoneyPaid: Decimal
      timestamp: Timestamp
      
    PurchaseError:
      INSUFFICIENT_FUNDS
      OUT_OF_STOCK
      INVALID_PRODUCT
```

### 4. Voucher Vault Service

Manages voucher redemption and expiry tracking.

```
Interface VoucherService:
  Methods:
    getAvailableVouchers() -> List<VoucherOffer>
    redeemVoucher(userId: String, voucherOfferId: String) -> Result<RedeemedVoucher, RedemptionError>
    getUserVouchers(userId: String) -> List<RedeemedVoucher>
    checkExpiry(voucher: RedeemedVoucher) -> ExpiryStatus
    
  Types:
    VoucherOffer:
      id: String
      provider: VoucherProvider
      denomination: Decimal
      ecoCoinCost: Decimal
      validityDays: Integer
      
    VoucherProvider:
      SWIGGY
      AMAZON
      ZOMATO
      
    RedeemedVoucher:
      id: String
      userId: String
      voucherOfferId: String
      code: String
      redeemedAt: Timestamp
      expiresAt: Timestamp
      isExpired: Boolean
      
    ExpiryStatus:
      daysRemaining: Integer
      isExpired: Boolean
      
    RedemptionError:
      INSUFFICIENT_ECO_COINS
      VOUCHER_UNAVAILABLE
      REDEMPTION_LIMIT_REACHED
```

### 5. Cash-Out Service

Converts Eco-Coins to real money via multiple payment channels.

```
Interface CashOutService:
  Methods:
    getExchangeRate() -> Decimal
    calculateCashOut(ecoCoins: Decimal) -> Decimal
    validateMinimumThreshold(ecoCoins: Decimal) -> Boolean
    processCashOut(userId: String, ecoCoins: Decimal, method: PaymentMethod, details: PaymentDetails) -> Result<CashOutTransaction, CashOutError>
    
  Types:
    PaymentMethod:
      UPI
      BANK_TRANSFER
      DIGITAL_WALLET
      
    PaymentDetails:
      upiId: Optional<String>
      accountNumber: Optional<String>
      ifscCode: Optional<String>
      walletId: Optional<String>
      
    CashOutTransaction:
      id: String
      userId: String
      ecoCoinsConverted: Decimal
      realMoneyAmount: Decimal
      exchangeRate: Decimal
      method: PaymentMethod
      status: TransactionStatus
      timestamp: Timestamp
      
    TransactionStatus:
      PENDING
      COMPLETED
      FAILED
      
    CashOutError:
      BELOW_MINIMUM_THRESHOLD
      INSUFFICIENT_ECO_COINS
      INVALID_PAYMENT_DETAILS
      PAYMENT_GATEWAY_ERROR
```

### 6. Environmental Impact Service

Tracks and calculates environmental metrics and user achievements.

```
Interface ImpactService:
  Methods:
    calculateWaterSaved(itemType: ItemType, quantity: Integer) -> Decimal
    calculateCO2Reduced(itemType: ItemType, quantity: Integer) -> Decimal
    updateUserImpact(userId: String, waterSaved: Decimal, co2Reduced: Decimal) -> ImpactMetrics
    calculateProtectorLevel(totalImpact: Decimal) -> Integer
    getUserImpact(userId: String) -> ImpactMetrics
    
  Types:
    ImpactMetrics:
      userId: String
      totalWaterSaved: Decimal
      totalCO2Reduced: Decimal
      protectorLevel: Integer
      itemsRecycledByType: Map<ItemType, Integer>
      lastUpdated: Timestamp
      
    ImpactConstants:
      WATER_SAVED_PER_PLASTIC_BOTTLE: 1.5 liters
      WATER_SAVED_PER_ALUMINUM_CAN: 0.8 liters
      CO2_REDUCED_PER_PLASTIC_BOTTLE: 0.05 kg
      CO2_REDUCED_PER_ALUMINUM_CAN: 0.17 kg
```

### 7. User Account Service

Manages user profiles and transaction history.

```
Interface UserAccountService:
  Methods:
    getUser(userId: String) -> Result<User, Error>
    updateEcoCoinBalance(userId: String, amount: Decimal, operation: BalanceOperation) -> Result<Decimal, Error>
    getTransactionHistory(userId: String, filter: TransactionFilter) -> List<Transaction>
    getTotalItemsRecycled(userId: String) -> Map<ItemType, Integer>
    
  Types:
    BalanceOperation:
      ADD
      SUBTRACT
      
    TransactionFilter:
      startDate: Optional<Timestamp>
      endDate: Optional<Timestamp>
      type: Optional<TransactionType>
      
    Transaction:
      id: String
      userId: String
      type: TransactionType
      amount: Decimal
      balanceAfter: Decimal
      timestamp: Timestamp
      metadata: Map<String, String>
      
    TransactionType:
      RECYCLING
      SHOP_PURCHASE
      VOUCHER_REDEMPTION
      CASH_OUT
```

## Data Models

### User Model

```
User:
  id: String (Primary Key, UUID)
  name: String
  email: String (Unique)
  phoneNumber: String
  ecoCoinBalance: Decimal (Default: 0.00)
  protectorLevel: Integer (Default: 1)
  biometricHash: String (Encrypted)
  qrCodeData: String (Encrypted)
  createdAt: Timestamp
  lastLoginAt: Timestamp
  
  Constraints:
    - ecoCoinBalance >= 0
    - protectorLevel >= 1
    - email must be valid format
    - phoneNumber must be valid format
```

### Transaction Model

```
Transaction:
  id: String (Primary Key, UUID)
  userId: String (Foreign Key -> User.id)
  type: TransactionType
  amount: Decimal
  balanceAfter: Decimal
  timestamp: Timestamp
  metadata: JSON
  
  Indexes:
    - userId, timestamp (for efficient history queries)
    - type (for filtering)
    
  Constraints:
    - amount != 0
    - balanceAfter >= 0
```

### Item Classification Model

```
ItemClassification:
  id: String (Primary Key, UUID)
  userId: String (Foreign Key -> User.id)
  imageUrl: String
  itemType: ItemType
  confidence: Float
  condition: ItemCondition
  ecoCoinsAwarded: Decimal
  timestamp: Timestamp
  
  Constraints:
    - confidence between 0.0 and 1.0
    - ecoCoinsAwarded >= 0
```

### Product Model

```
Product:
  id: String (Primary Key, UUID)
  name: String
  category: String
  description: String
  basePrice: Decimal
  maxEcoCoinDiscount: Decimal
  ecoCoinExchangeRate: Decimal
  stockQuantity: Integer
  imageUrl: String
  
  Constraints:
    - basePrice > 0
    - maxEcoCoinDiscount >= 0
    - maxEcoCoinDiscount <= basePrice
    - stockQuantity >= 0
```

### Voucher Model

```
VoucherOffer:
  id: String (Primary Key, UUID)
  provider: VoucherProvider
  denomination: Decimal
  ecoCoinCost: Decimal
  validityDays: Integer
  isActive: Boolean
  
RedeemedVoucher:
  id: String (Primary Key, UUID)
  userId: String (Foreign Key -> User.id)
  voucherOfferId: String (Foreign Key -> VoucherOffer.id)
  code: String (Unique)
  redeemedAt: Timestamp
  expiresAt: Timestamp
  isUsed: Boolean
  
  Indexes:
    - userId, expiresAt (for expiry tracking)
    - code (for lookup)
```

### Impact Metrics Model

```
ImpactMetrics:
  userId: String (Primary Key, Foreign Key -> User.id)
  totalWaterSaved: Decimal
  totalCO2Reduced: Decimal
  protectorLevel: Integer
  itemsRecycledByType: JSON
  lastUpdated: Timestamp
  
  Constraints:
    - totalWaterSaved >= 0
    - totalCO2Reduced >= 0
    - protectorLevel >= 1
```

### Cash-Out Transaction Model

```
CashOutTransaction:
  id: String (Primary Key, UUID)
  userId: String (Foreign Key -> User.id)
  ecoCoinsConverted: Decimal
  realMoneyAmount: Decimal
  exchangeRate: Decimal
  paymentMethod: PaymentMethod
  paymentDetails: JSON (Encrypted)
  status: TransactionStatus
  timestamp: Timestamp
  completedAt: Optional<Timestamp>
  
  Constraints:
    - ecoCoinsConverted > 0
    - realMoneyAmount > 0
    - exchangeRate > 0
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Eco-Coin Balance Consistency

*For any* user and any sequence of transactions (recycling, purchases, voucher redemptions, cash-outs), the user's eco-coin balance should always equal the initial balance plus all additions minus all deductions, and should never be negative.

**Validates: Requirements 1.5, 2.4, 3.4, 4.4**

### Property 2: AI Classification API Integration

*For any* captured image, when sent to the Gemini AI API, the request should include the image data in the correct format and the response should be properly parsed to extract item type and confidence.

**Validates: Requirements 1.2, 1.3**

### Property 3: Eco-Coin Calculation Consistency

*For any* item type and condition, the eco-coin calculation should return the same value for identical inputs and should follow the pricing rules defined in the classification database.

**Validates: Requirements 1.4, 9.3**

### Property 4: Unrecognizable Item Rejection

*For any* item classification with confidence below the threshold or with item type UNKNOWN, the system should reject the item and not award eco-coins.

**Validates: Requirements 1.6, 9.6**

### Property 5: Price Calculation with Eco-Coin Discount

*For any* product and any eco-coin balance, the final price calculation should correctly apply the maximum available discount (limited by both the product's max discount and the user's balance), and the result should satisfy: finalPrice = basePrice - ecoCoinDiscount.

**Validates: Requirements 2.2, 2.3, 2.6**

### Property 6: Payment Processing Correctness

*For any* completed purchase, the sum of eco-coins used (converted to real money) plus real money paid should equal the product's base price.

**Validates: Requirements 2.5**

### Property 7: Voucher Code Uniqueness

*For any* set of redeemed vouchers, all voucher codes should be unique across the entire system.

**Validates: Requirements 3.5**

### Property 8: Voucher Expiry Calculation

*For any* redeemed voucher with an expiry date, the remaining days calculation should equal the difference between the expiry date and the current date, and vouchers with expiry dates in the past should be marked as expired.

**Validates: Requirements 3.7, 3.8**

### Property 9: Insufficient Balance Rejection

*For any* transaction (voucher redemption or cash-out) where the required eco-coins exceed the user's current balance, the system should reject the transaction and leave the balance unchanged.

**Validates: Requirements 3.3, 3.9, 4.7**

### Property 10: Cash-Out Conversion Accuracy

*For any* cash-out transaction, the real money amount should equal the eco-coins converted multiplied by the current exchange rate, within acceptable rounding precision.

**Validates: Requirements 4.3**

### Property 11: Minimum Cash-Out Threshold Enforcement

*For any* cash-out request with eco-coins below the minimum threshold, the system should reject the request before initiating any payment gateway calls.

**Validates: Requirements 4.6**

### Property 12: Transaction Receipt Generation

*For any* completed cash-out transaction, a receipt should be generated with a unique transaction ID that can be used to look up the transaction details.

**Validates: Requirements 4.8**

### Property 13: Environmental Impact Calculation

*For any* item type and quantity recycled, the water saved and CO2 reduced calculations should use the correct constants for that item type and scale linearly with quantity.

**Validates: Requirements 5.4, 5.5**

### Property 14: Protector Level Advancement

*For any* user whose total environmental impact (water saved + CO2 reduced) crosses a level threshold, the protector level should advance to the next tier.

**Validates: Requirements 5.6**

### Property 15: Cumulative Statistics Accuracy

*For any* user, the cumulative statistics (total water saved, total CO2 reduced, total items recycled) should equal the sum of all individual recycling transactions for that user.

**Validates: Requirements 5.8**

### Property 16: Authentication Success with Valid Credentials

*For any* valid QR code or biometric signature that matches a stored user record, authentication should succeed and load the complete user profile including balance and transaction history.

**Validates: Requirements 6.3, 6.5, 6.6**

### Property 17: Authentication Failure with Invalid Credentials

*For any* QR code or biometric signature that does not match any stored user record, authentication should fail and no user data should be loaded.

**Validates: Requirements 6.7**

### Property 18: Session Timeout Enforcement

*For any* user session that remains inactive for longer than the configured timeout period, the system should automatically terminate the session and require re-authentication.

**Validates: Requirements 6.8**

### Property 19: Touch Interaction Feedback

*For any* touch interaction on an interactive UI element, visual feedback should be triggered immediately (within the same event loop cycle).

**Validates: Requirements 7.8**

### Property 20: Transaction History Completeness

*For any* transaction recorded in the system, it should appear in the user's transaction history with all required fields populated (date, type, amount, resulting balance).

**Validates: Requirements 8.2, 8.3**

### Property 21: Transaction History Filtering

*For any* filter criteria (type and/or date range), all transactions returned should match the filter, and all transactions matching the filter should be returned.

**Validates: Requirements 8.4**

### Property 22: Items Recycled Aggregation

*For any* user, the total items recycled by category should equal the count of all recycling transactions grouped by item type.

**Validates: Requirements 8.5**

### Property 23: Data Persistence Round-Trip

*For any* user data update (balance change, profile update, transaction creation), saving and then reloading the data should produce equivalent values.

**Validates: Requirements 8.6, 8.7**

### Property 24: Item Condition Monotonicity

*For any* item type, the eco-coin value for EXCELLENT condition should be >= GOOD >= FAIR >= POOR.

**Validates: Requirements 9.4**

### Property 25: Classification Audit Logging

*For any* item classification attempt (successful or failed), a log entry should be created with the image, classification result, confidence, and timestamp.

**Validates: Requirements 9.7**

## Error Handling

### Error Categories

1. **Authentication Errors**
   - Invalid QR code format
   - Biometric mismatch
   - Session expired
   - Response: Clear error message, return to login screen

2. **Classification Errors**
   - Unrecognizable item
   - Low confidence classification
   - Gemini AI API failure
   - Response: Reject item, display helpful message, allow retry

3. **Transaction Errors**
   - Insufficient eco-coins
   - Below minimum threshold
   - Payment gateway failure
   - Response: Reject transaction, display specific error, preserve user balance

4. **Data Errors**
   - Database connection failure
   - Data corruption
   - Concurrent modification
   - Response: Retry with exponential backoff, log error, notify user

5. **External Service Errors**
   - Gemini AI API timeout
   - Payment gateway unavailable
   - Network connectivity issues
   - Response: Graceful degradation, queue for retry, inform user

### Error Handling Principles

1. **Atomicity**: All transactions must be atomic - either fully complete or fully rolled back
2. **User Communication**: All errors must provide clear, actionable messages to users
3. **Data Integrity**: Errors must never leave the system in an inconsistent state
4. **Logging**: All errors must be logged with sufficient context for debugging
5. **Recovery**: System should automatically recover from transient errors when possible

### Critical Error Scenarios

**Scenario 1: Payment Gateway Failure During Cash-Out**
- Eco-coins must not be deducted if payment fails
- Transaction must be marked as FAILED
- User must be notified and given option to retry
- Failed transaction must be logged for reconciliation

**Scenario 2: Database Failure During Balance Update**
- Use database transactions to ensure atomicity
- If commit fails, roll back all changes
- Return error to user without modifying balance
- Log failure for investigation

**Scenario 3: Gemini AI API Timeout**
- Implement timeout with reasonable limit (5-10 seconds)
- If timeout occurs, reject item and inform user
- Do not award eco-coins for timed-out classifications
- Log timeout for monitoring API reliability

**Scenario 4: Concurrent Balance Modifications**
- Use optimistic locking or database-level locking
- Detect concurrent modifications
- Retry transaction with updated balance
- Ensure no eco-coins are lost or duplicated

## Testing Strategy

### Dual Testing Approach

The EcoVend system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of calculations (e.g., specific product prices with specific eco-coin balances)
- Edge cases (e.g., zero balance, maximum discount, expiry boundary conditions)
- Error conditions (e.g., invalid payment details, API failures)
- Integration points between components
- Mock external services (Gemini AI, payment gateways)

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs (e.g., balance consistency, calculation correctness)
- Comprehensive input coverage through randomization
- Invariants that must always hold (e.g., balance never negative, voucher codes unique)
- Round-trip properties (e.g., data persistence)

### Property-Based Testing Configuration

**Framework Selection**: Choose a property-based testing library appropriate for the implementation language:
- Python: Hypothesis
- TypeScript/JavaScript: fast-check
- Java: jqwik
- Go: gopter

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: **Feature: ecovend-smart-kiosk, Property {number}: {property_text}**

**Example Property Test Structure**:
```
Test: Property 1 - Eco-Coin Balance Consistency
Tag: Feature: ecovend-smart-kiosk, Property 1: Eco-Coin Balance Consistency
Iterations: 100
Generators:
  - Random user with random initial balance
  - Random sequence of transactions (recycling, purchases, vouchers, cash-outs)
Assertion:
  - Final balance = initial balance + sum(additions) - sum(deductions)
  - Final balance >= 0
```

### Testing Priorities

**Priority 1 (Critical - Must Test)**:
- Balance consistency (Property 1)
- Payment processing correctness (Property 6)
- Cash-out conversion accuracy (Property 10)
- Data persistence round-trip (Property 23)
- Authentication with valid/invalid credentials (Properties 16, 17)

**Priority 2 (High - Should Test)**:
- Eco-coin calculation consistency (Property 3)
- Price calculation with discounts (Property 5)
- Voucher expiry calculation (Property 8)
- Environmental impact calculation (Property 13)
- Transaction history completeness (Property 20)

**Priority 3 (Medium - Nice to Test)**:
- Voucher code uniqueness (Property 7)
- Protector level advancement (Property 14)
- Item condition monotonicity (Property 24)
- Classification audit logging (Property 25)

### Integration Testing

Beyond unit and property tests, integration tests should verify:
- End-to-end recycling flow (scan → classify → award coins → update impact)
- End-to-end purchase flow (select product → apply discount → process payment)
- End-to-end cash-out flow (initiate → convert → transfer → receipt)
- Authentication flow with actual QR codes and biometric data
- Database persistence across application restarts
- External API integration (Gemini AI, payment gateways)

### Test Data Management

**Generators for Property Tests**:
- User generator: random balances, levels, transaction histories
- Item generator: random types, conditions, sizes
- Product generator: random prices, discounts, categories
- Transaction generator: random types, amounts, timestamps
- Voucher generator: random providers, denominations, expiry dates

**Edge Cases to Include**:
- Zero eco-coin balance
- Maximum eco-coin balance
- Minimum cash-out threshold boundary
- Voucher expiry boundary (today, tomorrow, yesterday)
- Maximum discount scenarios
- Empty transaction history
- First-time user (no recycling history)

### Mocking Strategy

**External Services to Mock**:
- Gemini AI API: Mock with predefined classifications and confidence scores
- Payment Gateway: Mock with success/failure scenarios
- Biometric Sensor: Mock with valid/invalid signatures
- QR Code Scanner: Mock with valid/invalid QR data

**Database Mocking**:
- Use in-memory database for unit tests
- Use test database instance for integration tests
- Reset database state between tests
- Use transactions for test isolation
