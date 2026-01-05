# SpendWise - Personal Finance Tracker

A frontend-only personal finance dashboard built with React, featuring expense tracking, budget management, and insightful reports.

## Features

- 📊 **Dashboard**: View spending summaries, income, and budget status
- 💰 **Transactions**: Add, edit, and delete transactions with full CRUD operations
- 📈 **Reports**: Monthly spending trends and category-wise breakdowns
- 🔍 **Insights**: Automatic duplicate detection and overspending alerts
- 💾 **Local Storage**: All data persists in browser localStorage

## Tech Stack

- **React 18** - UI library
- **React Router** - Client-side routing
- **Recharts** - Data visualization
- **Vite** - Build tool
- **Vitest** - Testing framework
- **React Testing Library** - Component testing

## Getting Started

### Prerequisites

- Node.js 16+ and npm

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:3000`

### Building for Production

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

## Testing

### Running Tests

```bash
# Run tests in watch mode (development)
npm test

# Run tests once and exit (CI mode)
npm run test:ci

# Run tests with coverage report
npm run test:ci
```

**Note:** This project uses **Vitest** (Jest-compatible) which is the recommended testing framework for Vite projects. It provides the same API as Jest with better Vite integration.

### Test Coverage

The project includes comprehensive test coverage:

#### ✅ **Calculation Utilities** (100% coverage)
**File:** `src/utils/__tests__/calculations.test.js`  
**31 tests** covering:
- Total spent/income calculations (with and without month filter)
- Category spending aggregation
- Monthly trends
- Budget calculations
- Duplicate detection
- Month-over-month comparisons
- Edge cases (empty arrays, null values)

#### ✅ **Validation** (96.77% coverage)
**File:** `src/utils/__tests__/validation.test.js`  
**12 tests** covering:
- Form validation rules
- Date validation (future dates, required)
- Amount validation (zero, negative, NaN, too large)
- Category and merchant validation
- Notes length validation
- Edge cases

#### ✅ **Components** (89.78% coverage)
**File:** `src/components/__tests__/Dashboard.test.jsx`  
**7 tests** covering:
- Component rendering with data
- Empty state handling
- Month selector functionality
- Data display (totals, top category)
- Insights section

### Test Structure

Tests are located alongside the code they test:
- Component tests: `src/components/__tests__/`
- Utility tests: `src/utils/__tests__/`

### Example Test

```javascript
import { describe, it, expect } from 'vitest';
import { getTotalSpent } from '../calculations';

describe('getTotalSpent', () => {
  it('should calculate total from transactions', () => {
    const transactions = [
      { date: '2024-01-15', amount: 1000, type: 'expense' },
      { date: '2024-01-20', amount: 500, type: 'expense' }
    ];
    const total = getTotalSpent(transactions);
    expect(total).toBe(1500);
  });

  it('should return 0 for empty array', () => {
    const total = getTotalSpent([]);
    expect(total).toBe(0);
  });
});
```

### Test Setup

- **Framework:** Vitest (Jest-compatible)
- **Testing Library:** React Testing Library
- **Environment:** jsdom (browser simulation)
- **Coverage:** v8 provider
- **Setup file:** `src/test/setup.js` (mocks localStorage, matchMedia, etc.)

## Project Structure

```
src/
├── components/          # React components
│   ├── Dashboard.jsx
│   ├── Transactions.jsx
│   ├── Reports.jsx
│   └── __tests__/      # Component tests
├── utils/              # Utility functions
│   ├── calculations.js
│   ├── storage.js
│   ├── validation.js
│   └── __tests__/      # Utility tests
├── hooks/              # Custom React hooks
├── data/               # Synthetic data generation
└── test/               # Test setup files
```

## Data

This application uses **synthetic data** for demonstration purposes. All transaction data is generated programmatically and stored in browser localStorage. No real financial data is used or transmitted.

## Development

### Resetting Data

To regenerate synthetic data (useful during development):

```javascript
// In browser console
window.resetSyntheticData()
```

### Code Quality

- ESLint configuration recommended
- Prettier for code formatting
- Follow React best practices
- Write tests for new features

## License

Private project for portfolio/demonstration purposes.

# SpendWise
