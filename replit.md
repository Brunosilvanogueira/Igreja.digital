# Igreja Digital — Totem de Autoatendimento

A church self-service kiosk app built with Expo Router (React Native). Designed for touchscreen totems in portrait orientation.

## Architecture

- **Frontend**: Expo Router (file-based routing), React Native
- **Backend**: Express.js server (port 5000)
- **Fonts**: Cinzel (headings) + Lato (body) via @expo-google-fonts
- **State**: DataContext (AsyncStorage) for all content data; local useState for ephemeral UI state

## Design System

- Gold `#C9A84C`, Ivory `#FAF7F0`, Dark Blue `#1A2744`
- All colors in `constants/colors.ts`
- Default data in `constants/data.ts` (fallback when AsyncStorage is empty)

## Screen Structure

```
app/
  index.tsx            — Home (clock, next mass, grid navigation; 5-tap cross logo opens admin)
  missas.tsx           — Mass schedule with day filters
  eventos.tsx          — Monthly calendar with event bottom sheet
  avisos.tsx           — Church notices with category badges
  campanhas.tsx        — Campaigns with animated progress bars
  doacoes.tsx          — Donations with numeric keypad
  dizimo.tsx           — Tithe with name/month fields
  pagamento/
    pix.tsx            — PIX QR code payment screen
    cartao.tsx         — Card payment (simulated PINPad Q25 flow)
    sucesso.tsx        — Payment success screen
    erro.tsx           — Payment error screen
  admin/
    _layout.tsx        — Admin stack navigator
    index.tsx          — Admin dashboard (4 content sections)
    avisos.tsx         — CRUD for notices
    missas.tsx         — CRUD for mass schedules
    eventos.tsx        — CRUD for events
    campanhas.tsx      — CRUD for campaigns
```

## Key Components

- `components/IdleOverlay.tsx` — 60-second idle timeout overlay
- `components/NumericKeypad.tsx` — Custom numeric keypad for value entry
- `components/ScreenHeader.tsx` — Reusable back-button header (dark theme)
- `components/AdminHeader.tsx` — Back + title + add button header (light theme)
- `components/ErrorBoundary.tsx` — App-level error boundary

## Data Context

- `contexts/DataContext.tsx` — Provides all content (missas, eventos, avisos, campanhas) via AsyncStorage with CRUD operations
- All public screens read from context; admin screens write via context
- `resetToDefaults()` restores all data to constants/data.ts defaults

## Admin Access

- Hidden: tap the cross/logo icon on the home screen 5 times within 2 seconds
- No PIN required (kiosk intended for staff-only hardware access)
- Admin panel has a light white/gray theme distinct from the dark public screens

## Workflows

- **Start Frontend**: `npm run expo:dev` — Expo dev server on port 8081
- **Start Backend**: `npm run server:dev` — Express server on port 5000

## PINPad Note

The Q25 TecToy PINPad integration requires native Android code (Kotlin MethodChannel + EventChannel via USB OTG). In this Expo Go build, the card payment flow is simulated with a step-by-step UI. For production, a native build with the PinpadManager.kt implementation from the spec is required.
