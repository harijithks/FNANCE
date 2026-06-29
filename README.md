# FinanceTracker - Personal Finance Android App

A comprehensive Android application for tracking personal finances, investments, and making informed financial decisions using NPV (Net Present Value) calculations and time value of money concepts.

## Features

### Core Financial Tracking
- **Income & Expense Management** - Track all financial transactions with categories
- **Investment Portfolio** - Monitor investments across stocks, bonds, mutual funds, real estate, crypto, and fixed deposits
- **Real-time Balance** - Live calculation of total balance, net savings, and savings rate
- **Categorization** - Pre-built categories for income and expenses with custom category support

### SMS Auto-Reading
- Automatically detects bank SMS messages
- Parses transaction amounts, types, and merchants
- Records transactions without manual entry
- Supports major Indian banks and payment apps (HDFC, ICICI, SBI, Axis, Kotak, PayTM, Google Pay, PhonePe, etc.)

### Data Visualization & Analytics
- **Dashboard** - Overview cards with key metrics
- **Bar Charts** - Monthly income vs expense comparison
- **Line Charts** - Savings trend analysis
- **Pie Charts** - Category breakdown for expenses and income
- **Dynamic Infographics** - Visual representation of financial health

### Financial Decision Tools
- **NPV Calculator** - Evaluate investment projects with Net Present Value
- **IRR Calculator** - Internal Rate of Return for cash flow analysis
- **Payback Period** - Calculate investment recovery time
- **Profitability Index** - Investment efficiency metric
- **Present Value / Future Value** - Time value of money calculations

### Export & Backup
- **Beautiful PDF Reports** - Professional financial reports with charts and summaries
- **CSV Export** - Export transactions and investments to CSV format
- **Google Drive Backup** - Automatic cloud backup and restore
- **Date Range Filtering** - Export specific time periods

### Filtering & Search
- **Date Filters** - Today, week, month, year, and custom ranges
- **Type Filters** - Income, expense, investment
- **Search** - Full-text search across descriptions and categories
- **Category Filtering** - View by specific categories

## Technology Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose with Material Design 3
- **Architecture**: MVVM with Repository pattern
- **Database**: Room (SQLite) with coroutines support
- **DI**: Manual dependency injection via Application class
- **Charts**: Custom Canvas-based composables
- **PDF**: iText7 for PDF generation
- **CSV**: Apache Commons CSV
- **Cloud**: Google Drive API for backup

## Project Structure

```
com.financetracker/
├── data/
│   ├── model/          # Room entities (Transaction, Investment, Category)
│   ├── dao/            # Data Access Objects
│   ├── database/       # Room database and type converters
│   └── repository/    # Business logic and data aggregation
├── ui/
│   ├── components/    # Reusable UI components (charts, cards)
│   ├── screens/       # Full screen composables
│   ├── navigation/    # Navigation graph and routes
│   ├── theme/         # Colors, typography, themes
│   └── viewmodel/     # State management
├── utils/             # NPV calculator, date utils, exporters, SMS parser
├── service/           # SMS receiver and backup service
└── MainActivity.kt    # Entry point
```

## Setup Instructions

1. Open the project in Android Studio (Arctic Fox or later)
2. Sync Gradle files
3. Add `google-services.json` to `app/` directory for Google Drive backup (optional)
4. Build and run on an Android device or emulator (API 24+)

## Permissions Required

- `READ_SMS` / `RECEIVE_SMS` - For automatic transaction detection
- `INTERNET` - For Google Drive backup
- `WRITE_EXTERNAL_STORAGE` - For PDF/CSV export (Android 10 and below)
- `MANAGE_EXTERNAL_STORAGE` - For file management on newer Android versions

## NPV & Investment Analysis

The app incorporates advanced financial concepts:

### NPV Calculation
Evaluates investments by discounting future cash flows to present value:
```
NPV = -Initial Investment + Σ(CashFlow_t / (1 + r)^t)
```

### IRR Calculation
Uses Newton-Raphson method to find the discount rate where NPV = 0.

### Time Value of Money
- Future Value: FV = PV × (1 + r)^n
- Present Value: PV = FV / (1 + r)^n
- Compound Interest: A = P(1 + r/n)^(nt)
- EMI Calculator for loans

## Screenshots & UI Flow

1. **Dashboard** - Summary cards, monthly bar chart, expense pie chart, recent transactions
2. **Transactions** - Searchable list with date/type/category filters, CRUD operations
3. **Add Transaction** - Type selector, amount input, category dropdown, description, recurring option
4. **Investments** - Portfolio summary, investment list with profit/loss, add dialog
5. **Analytics** - Income/expense trends, savings line chart, expense/income breakdowns, key metrics
6. **NPV Calculator** - Tabbed interface for NPV/IRR and PV/FV calculations
7. **Export** - PDF report generation, CSV export for transactions and investments
8. **Settings** - SMS toggle, Google Drive backup/restore, tools access

## Data Model

### Transaction
- `id`: Long (auto-generated)
- `type`: INCOME | EXPENSE | INVESTMENT
- `amount`: Double
- `category`: String
- `description`: String
- `date`: Date
- `source`: manual | sms
- `isRecurring`: Boolean

### Investment
- `id`: Long (auto-generated)
- `name`: String
- `type`: STOCKS | BONDS | MUTUAL_FUNDS | REAL_ESTATE | CRYPTO | FIXED_DEPOSIT | OTHER
- `initialAmount`: Double
- `currentValue`: Double
- `purchaseDate`: Date
- `expectedReturnRate`: Double
- `riskLevel`: String

## Testing

Unit tests are included in `app/src/test/`:
- NPV calculation verification
- Future value accuracy
- Present value accuracy

Run tests via:
```bash
./gradlew test
```

## Future Enhancements

- Budget planning and alerts
- Recurring transaction scheduler
- Multi-currency support
- Stock price API integration
- Investment goal tracking
- Debt management module
- Tax calculation helper
- Dark mode optimization
- Widget support for home screen
- Biometric app lock

## License

This project is for educational and personal use.

## Author

Developed as a comprehensive personal finance solution with advanced investment analysis capabilities.
