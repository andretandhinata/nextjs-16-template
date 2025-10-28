# Next.js 16 Full-Stack Template

A modern, batteries-included Next.js 16 template with:

- **tRPC** for end-to-end typesafe APIs
- **shadcn/ui** for beautiful, accessible React components
- **Tailwind CSS v4** for rapid, utility-first styling
- **All shadcn components** pre-installed and ready to use

## Features

- ⚡️ Next.js 16 with `src` directory structure
- 🚀 React Compiler enabled
- 🏎️ Turbopack for lightning-fast builds and HMR
- 🗺️ App Router (latest routing paradigm)
- 🔎 Biome linter for code quality and formatting
- 🛡️ tRPC: Type-safe API routes, easy client/server integration
- 🎨 shadcn/ui: All components registered, fully customizable
- 💨 Tailwind CSS v4: For styling and rapid prototyping
- 🏁 Ready to develop: Just clone, install, and start coding

## Getting Started

1. **Clone this repo**
    ```bash
    git clone https://github.com/your-username/your-nextjs-template.git
    cd your-nextjs-template
    ```

2. **Install dependencies**
    ```bash
    pnpm install
    # or
    npm install
    # or
    yarn install
    ```

3. **Start the development server**
    ```bash
    pnpm dev
    # or
    npm run dev
    # or
    yarn dev
    ```

4. **Open [http://localhost:3000](http://localhost:3000) in your browser**

## Stack Overview

### Next.js 16

- Uses the recommended `src` directory structure
- React Compiler enabled for optimal performance
- Turbopack for ultra-fast dev experience
- App Router for file-based routing

### tRPC

- Typesafe API routes
- No codegen or REST endpoints needed
- Works seamlessly with Next.js app router

### shadcn/ui

- All components imported and registered
- Easy to customize via Tailwind
- Accessible & composable React primitives

### Tailwind CSS v4

- Utility-first CSS framework
- Super fast styling and prototyping
- Latest version for best DX

### Biome

- Used for linting and formatting (instead of ESLint/Prettier)
- Fast, standards-compliant, easy configuration

## Components Included (shadcn/ui)

- Accordion
- Alert
- Avatar
- Badge
- Button
- Calendar
- Card
- Checkbox
- Dialog
- Dropdown Menu
- Form
- Input
- Menubar
- Modal
- Navigation Menu
- Pagination
- Popover
- Progress
- Radio Group
- Scroll Area
- Select
- Separator
- Sheet
- Skeleton
- Slider
- Switch
- Table
- Tabs
- Textarea
- Toast
- Toggle
- Tooltip

All components are preconfigured and usable out-of-the-box.

## Example Usage

```tsx
import { Button } from "@/components/ui/button";

export default function Home() {
  return (
    <main>
      <Button variant="default">Hello Shadcn Button</Button>
    </main>
  );
}
```

## Project Structure

```
├── src/
│   ├── app/                # Next.js app router directory
│   ├── components/         # All shadcn/ui components
│   ├── server/             # tRPC routers and procedures
│   └── styles/             # Tailwind CSS config and globals
├── tailwind.config.js      # Tailwind v4 config
├── biome.json              # Biome linter configuration
└── ...
```

## Customization

- **Tailwind**: Edit `tailwind.config.js` to customize themes, colors, etc.
- **shadcn/ui**: Tweak component styles in `/src/components/ui/` as desired.
- **tRPC**: Add API procedures in `/src/server/`.
- **Biome**: Configure linting and formatting in `biome.json`.

## Contributing

PRs welcome! Please open issues for suggestions or bugs.

## License

MIT

---

Built with ❤️ by [AndreTandhinata]