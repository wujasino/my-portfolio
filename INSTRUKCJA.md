# Instrukcja uruchomienia projektu

## Krok 1: Instalacja Node.js
1. Idź na https://nodejs.org
2. Pobierz wersję LTS (Long Term Support) 
3. Zainstaluj Node.js
4. Zrestartuj VS Code

## Krok 2: Instalacja zależności
Otwórz terminal w VS Code i wykonaj:
```powershell
cd "c:\Users\patry\OneDrive\Pulpit\interactive-designer-cv-main"
npm install
```

## Krok 3: Uruchomienie aplikacji
```powershell
npm run dev
```

## Krok 4: Otwórz w przeglądarce
Aplikacja będzie dostępna pod adresem: http://localhost:5173

## Alternatywnie z Bun (szybsze)
Jeśli chcesz używać Bun zamiast npm:

1. Zainstaluj Bun:
```powershell
irm bun.sh/install.ps1 | iex
```

2. Uruchom projekt:
```powershell
bun install
bun run dev
```

## Co zawiera projekt:
- ✅ React 18 + TypeScript
- ✅ Vite (bundler)
- ✅ Tailwind CSS (styling)
- ✅ Shadcn/ui (komponenty UI)
- ✅ React Router (routing)
- ✅ React Hook Form + Zod (formularze)
- ✅ Framer Motion (animacje)
- ✅ Responsywny design
- ✅ Gotowe sekcje: Hero, O mnie, Projekty, Case Studies, Umiejętności, Kontakt

## Struktura aplikacji:
- `src/App.tsx` - główny komponent aplikacji
- `src/pages/Index.tsx` - strona główna z portfolio
- `src/components/ui/` - komponenty UI (Shadcn)
- `src/assets/` - obrazy i zasoby
- `public/` - pliki statyczne

Aplikacja jest w pełni funkcjonalna i gotowa do personalizacji!