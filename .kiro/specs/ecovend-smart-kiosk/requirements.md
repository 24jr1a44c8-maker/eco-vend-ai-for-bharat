# Requirements Document

## Introduction

EcoVend is a premium, AI-powered Smart Kiosk application that transforms recycling into a rewarding digital experience. The system bridges environmental sustainability with financial incentives by allowing users to scan recyclable items, earn Eco-Coins, and redeem rewards through multiple channels including discounted products, vouchers, and cash withdrawals.

## Glossary

- **EcoVend_System**: The complete Smart Kiosk application including all modules
- **AI_Vision_Scanner**: The Gemini AI-powered component that classifies recyclable items
- **Eco-Coin**: Virtual currency earned by recycling items
- **Dual-Economy_Shop**: The marketplace where users can purchase items using both Eco-Coins and real money
- **Voucher_Vault**: Storage system for digital vouchers with expiry tracking
- **Cash-Out_System**: Module that converts Eco-Coins to real money
- **Impact_Dashboard**: Display showing environmental metrics and user achievements
- **Protector_Level**: User achievement tier based on environmental impact
- **Authentication_Module**: System handling user login via QR code and biometric methods
- **UPI**: Unified Payments Interface for digital money transfers
- **Recyclable_Item**: Physical item that can be processed for recycling (plastic bottles, cans, paper, etc.)

## Requirements

### Requirement 1: AI Vision Scanner

**User Story:** As a user, I want to scan recyclable items using AI vision, so that the system can automatically classify them and calculate my Eco-Coin rewards.

#### Acceptance Criteria

1. WHEN a user places a recyclable item in the scanner area, THE AI_Vision_Scanner SHALL capture an image of the item
2. WHEN an image is captured, THE AI_Vision_Scanner SHALL send the image to Gemini AI for classification
3. WHEN Gemini AI returns a classification, THE AI_Vision_Scanner SHALL determine the item type (plastic bottle, aluminum can, paper, glass, etc.)
4. WHEN an item type is determined, THE EcoVend_System SHALL calculate the Eco-Coin value based on the item type and condition
5. WHEN Eco-Coins are calculated, THE EcoVend_System SHALL add the coins to the user's account balance
6. IF an item cannot be classified as recyclable, THEN THE AI_Vision_Scanner SHALL reject the item and display an error message
7. WHEN scanning is in progress, THE EcoVend_System SHALL display a laser scan animation effect
8. WHEN an item is successfully scanned, THE EcoVend_System SHALL display a flying item animation showing the item moving to the collection area

### Requirement 2: Dual-Economy Shop

**User Story:** As a user, I want to purchase snacks and drinks using my Eco-Coins for discounts, so that I can get immediate value from my recycling efforts.

#### Acceptance Criteria

1. WHEN a user browses the shop, THE Dual-Economy_Shop SHALL display available products with both real money prices and Eco-Coin discount values
2. WHEN a user selects a product, THE Dual-Economy_Shop SHALL show the final price after applying available Eco-Coin discounts
3. WHEN a user has sufficient Eco-Coins, THE Dual-Economy_Shop SHALL allow applying coins to reduce the real money cost
4. WHEN a purchase is completed, THE EcoVend_System SHALL deduct the used Eco-Coins from the user's balance
5. WHEN a purchase is completed, THE EcoVend_System SHALL process the remaining real money payment
6. WHEN a user has insufficient Eco-Coins for maximum discount, THE Dual-Economy_Shop SHALL apply partial discount based on available coins
7. THE Dual-Economy_Shop SHALL display product categories including snacks and drinks

### Requirement 3: Rewards and Voucher Vault

**User Story:** As a user, I want to redeem my Eco-Coins for vouchers from popular services, so that I can use my rewards across different platforms.

#### Acceptance Criteria

1. WHEN a user accesses the Voucher Vault, THE EcoVend_System SHALL display available vouchers from Swiggy, Amazon, and Zomato
2. WHEN displaying vouchers, THE Voucher_Vault SHALL show the Eco-Coin cost for each voucher denomination
3. WHEN a user redeems a voucher, THE EcoVend_System SHALL verify the user has sufficient Eco-Coins
4. WHEN a voucher is redeemed, THE EcoVend_System SHALL deduct the Eco-Coin cost from the user's balance
5. WHEN a voucher is redeemed, THE Voucher_Vault SHALL generate a unique voucher code and store it in the user's vault
6. WHEN storing vouchers, THE Voucher_Vault SHALL record the expiry date for each voucher
7. WHEN displaying stored vouchers, THE Voucher_Vault SHALL show remaining days until expiry
8. WHEN a voucher expires, THE Voucher_Vault SHALL mark it as expired and prevent its use
9. IF a user attempts to redeem a voucher with insufficient Eco-Coins, THEN THE EcoVend_System SHALL reject the transaction and display the required amount

### Requirement 4: Cash-Out System

**User Story:** As a user, I want to convert my Eco-Coins to real money, so that I can receive direct financial benefits from recycling.

#### Acceptance Criteria

1. WHEN a user initiates cash-out, THE Cash-Out_System SHALL display available withdrawal methods (UPI, bank transfer, digital wallets)
2. WHEN a user selects a withdrawal method, THE Cash-Out_System SHALL prompt for the required payment details
3. WHEN processing a cash-out request, THE Cash-Out_System SHALL convert Eco-Coins to real money using the current exchange rate
4. WHEN a cash-out is confirmed, THE EcoVend_System SHALL deduct the converted Eco-Coins from the user's balance
5. WHEN a cash-out is confirmed, THE Cash-Out_System SHALL initiate the money transfer to the specified account
6. THE Cash-Out_System SHALL enforce a minimum cash-out threshold of Eco-Coins
7. IF a user has insufficient Eco-Coins for minimum cash-out, THEN THE Cash-Out_System SHALL reject the request and display the minimum requirement
8. WHEN a cash-out transaction completes, THE EcoVend_System SHALL generate a transaction receipt with a unique transaction ID

### Requirement 5: Environmental Impact Dashboard

**User Story:** As a user, I want to see my environmental impact metrics, so that I can understand the positive difference my recycling makes.

#### Acceptance Criteria

1. WHEN a user views the Impact Dashboard, THE Impact_Dashboard SHALL display total water saved in liters
2. WHEN a user views the Impact Dashboard, THE Impact_Dashboard SHALL display total CO2 emissions reduced in kilograms
3. WHEN a user views the Impact Dashboard, THE Impact_Dashboard SHALL display the user's current Protector Level
4. WHEN a user recycles items, THE EcoVend_System SHALL update water saved metrics based on item type and quantity
5. WHEN a user recycles items, THE EcoVend_System SHALL update CO2 reduction metrics based on item type and quantity
6. WHEN environmental impact reaches specific thresholds, THE EcoVend_System SHALL advance the user's Protector Level
7. WHEN displaying metrics, THE Impact_Dashboard SHALL show visual progress indicators for each metric
8. THE Impact_Dashboard SHALL display cumulative statistics since account creation

### Requirement 6: High-Tech Authentication

**User Story:** As a user, I want to securely log in using modern authentication methods, so that my account and rewards are protected.

#### Acceptance Criteria

1. WHEN a user approaches the kiosk, THE Authentication_Module SHALL display login options (QR code scan and biometric)
2. WHEN a user selects QR code login, THE Authentication_Module SHALL activate the camera for QR code scanning
3. WHEN a valid QR code is scanned, THE Authentication_Module SHALL authenticate the user and load their account
4. WHEN a user selects biometric login, THE Authentication_Module SHALL activate the biometric sensor
5. WHEN biometric data is captured, THE Authentication_Module SHALL verify the biometric signature against stored records
6. WHEN authentication succeeds, THE EcoVend_System SHALL load the user's profile including Eco-Coin balance and transaction history
7. IF authentication fails, THEN THE Authentication_Module SHALL reject the login attempt and display an error message
8. WHEN a user session is inactive for a specified timeout period, THE EcoVend_System SHALL automatically log out the user

### Requirement 7: Interactive Glassmorphism UI

**User Story:** As a user, I want an engaging and modern interface, so that using the kiosk is enjoyable and intuitive.

#### Acceptance Criteria

1. THE EcoVend_System SHALL render all UI components using glassmorphism design principles (frosted glass effect, transparency, blur)
2. WHEN items are scanned, THE EcoVend_System SHALL display flying item animations showing items moving across the screen
3. WHEN the scanner is active, THE EcoVend_System SHALL display laser scan effect animations
4. WHEN users navigate between screens, THE EcoVend_System SHALL use smooth transition animations
5. WHEN displaying Eco-Coin transactions, THE EcoVend_System SHALL animate coin additions and deductions
6. THE EcoVend_System SHALL maintain consistent visual styling across all modules
7. THE EcoVend_System SHALL ensure UI elements remain readable against animated backgrounds
8. WHEN touch interactions occur, THE EcoVend_System SHALL provide immediate visual feedback

### Requirement 8: User Account Management

**User Story:** As a user, I want to manage my account and view transaction history, so that I can track my recycling activity and rewards.

#### Acceptance Criteria

1. WHEN a user accesses their profile, THE EcoVend_System SHALL display current Eco-Coin balance
2. WHEN a user accesses their profile, THE EcoVend_System SHALL display transaction history including recycling, purchases, and cash-outs
3. WHEN displaying transaction history, THE EcoVend_System SHALL show transaction date, type, amount, and resulting balance
4. THE EcoVend_System SHALL allow users to filter transaction history by type and date range
5. WHEN a user views their profile, THE EcoVend_System SHALL display total items recycled by category
6. THE EcoVend_System SHALL persist user data across sessions
7. WHEN user data is updated, THE EcoVend_System SHALL save changes immediately to prevent data loss

### Requirement 9: Item Classification and Pricing

**User Story:** As a system administrator, I want the system to accurately classify and price recyclable items, so that users receive fair compensation for their recycling efforts.

#### Acceptance Criteria

1. THE EcoVend_System SHALL maintain a classification database mapping item types to Eco-Coin values
2. THE EcoVend_System SHALL support classification of plastic bottles, aluminum cans, glass bottles, paper, and cardboard
3. WHEN calculating Eco-Coin values, THE EcoVend_System SHALL consider item type, size, and condition
4. THE EcoVend_System SHALL apply higher Eco-Coin values for items in better condition
5. THE EcoVend_System SHALL maintain consistent pricing across all kiosk instances
6. WHEN classification confidence is low, THE AI_Vision_Scanner SHALL request manual verification or reject the item
7. THE EcoVend_System SHALL log all classification decisions for audit and improvement purposes
