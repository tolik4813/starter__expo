# Expo React Native Starter

A modern, production-ready React Native starter project built with Expo, TypeScript, ESLint, Prettier, and Husky.

## Features

- ⚡ **Expo Router** - File-based routing for React Native
- 📘 **TypeScript** - Full type safety
- 🎨 **ESLint + Prettier** - Code quality and formatting
- 🪝 **Husky** - Git hooks for pre-commit and pre-push
- 📁 **Well-organized structure** - Scalable folder architecture
- 🔧 **Path aliases** - Clean imports with `@/` prefix

## Quick Start

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Expo CLI (optional, but recommended)

### Installation

1. Clone the repository:

```bash
git clone <your-repo-url>
cd starter__expo
```

2. Install dependencies:

```bash
npm install
# or
yarn install
```

3. Start the development server:

```bash
npm start
# or
yarn start
```

4. Run on your preferred platform:
   - Press `i` for iOS simulator
   - Press `a` for Android emulator
   - Press `w` for web browser
   - Scan QR code with Expo Go app on your device

## Available Scripts

| Script                 | Description                             |
| ---------------------- | --------------------------------------- |
| `npm start`            | Start Expo development server           |
| `npm run android`      | Start Expo and open Android emulator    |
| `npm run ios`          | Start Expo and open iOS simulator       |
| `npm run web`          | Start Expo and open web browser         |
| `npm run lint`         | Run ESLint to check for code issues     |
| `npm run lint:fix`     | Run ESLint and automatically fix issues |
| `npm run format`       | Format code with Prettier               |
| `npm run format:check` | Check if code is formatted correctly    |
| `npm run type-check`   | Run TypeScript type checking            |

## Project Structure

```
starter__expo/
├── app/                    # Expo Router pages
│   ├── _layout.tsx        # Root layout
│   └── index.tsx          # Home screen
├── src/
│   ├── components/        # Reusable UI components
│   │   └── Button/
│   ├── screens/           # Screen components
│   ├── navigation/        # Navigation configuration
│   ├── services/          # API and external services
│   │   └── api/
│   ├── utils/             # Utility functions
│   ├── hooks/             # Custom React hooks
│   ├── types/             # TypeScript type definitions
│   ├── constants/         # App constants (colors, spacing, etc.)
│   └── store/             # State management
├── assets/                # Images, fonts, and other assets
├── .husky/                # Git hooks
├── app.json               # Expo configuration
├── tsconfig.json          # TypeScript configuration
├── .eslintrc.js           # ESLint configuration
├── .prettierrc            # Prettier configuration
└── package.json           # Dependencies and scripts
```

## Git Hooks

This project uses Husky to run automated checks:

- **pre-commit**: Runs ESLint and Prettier on staged files
- **pre-push**: Runs type checking and linting before pushing

## Code Quality

### ESLint

ESLint is configured with:

- TypeScript support
- React and React Native rules
- React Hooks rules
- Prettier integration

### Prettier

Prettier is configured with sensible defaults for consistent code formatting.

## Path Aliases

The project uses path aliases for cleaner imports:

```typescript
import Button from '@components/Button';
import { useDebounce } from '@hooks/useDebounce';
import { COLORS } from '@constants';
import { formatDate } from '@utils/format';
```

Available aliases:

- `@/` - `./src/`
- `@components/` - `./src/components/`
- `@screens/` - `./src/screens/`
- `@navigation/` - `./src/navigation/`
- `@services/` - `./src/services/`
- `@utils/` - `./src/utils/`
- `@hooks/` - `./src/hooks/`
- `@types/` - `./src/types/`
- `@constants/` - `./src/constants/`
- `@assets/` - `./assets/`
- `@store/` - `./src/store/`

## Development

### Adding New Components

1. Create component in `src/components/YourComponent/`
2. Export from `src/components/index.ts`
3. Import using `@components/YourComponent`

### Adding New Screens

1. Create screen component in `src/screens/`
2. Add route in `app/` directory (Expo Router)
3. Export from `src/screens/index.ts` if needed

## Environment Variables

Create a `.env` file in the root directory:

```
EXPO_PUBLIC_API_URL=https://api.example.com
```

Access variables using `process.env.EXPO_PUBLIC_*`

## Contributing

1. Create a feature branch
2. Make your changes
3. Run `npm run lint:fix` and `npm run format`
4. Commit your changes (Husky will run checks)
5. Push to your branch

## License

MIT
