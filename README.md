# Design System Template

This is a portable design system package based on Tailwind CSS v4, Radix UI, and custom theming. You can copy this folder into any React project and use Claude Code to automatically integrate it.

## What's Included

- **Tailwind CSS v4** with custom CSS variables for theming
- **40+ Pre-built UI Components** from Radix UI (buttons, forms, dialogs, etc.)
- **Plus Jakarta Sans** font from Google Fonts
- **Light/Dark mode** support with `next-themes`
- **Utility functions** for className merging

## Design System Features

- Custom color palette with CSS variables
- Consistent typography scale (12px - 28px)
- Standardized spacing system (4px increments)
- Border radius tokens
- Responsive utilities
- Accessible components

## How to Use

### Step 1: Copy This Folder
Copy the entire `design-system-template` folder into the root of your React project.

### Step 2: Give Claude Code This Prompt

Open Claude Code in your React project and paste this prompt:

---

**PROMPT START:**

I have a `design-system-template` folder in my project root that contains a complete design system. Please integrate it into my React app by doing the following:

1. **Install Dependencies**: Read the `design-system-template/dependencies.json` file and install all the dependencies listed there using npm.

2. **Copy UI Components**: Copy all files from `design-system-template/components/ui/` to `src/components/ui/` in my project. Create the directory if it doesn't exist.

3. **Integrate CSS**:
   - If I have an existing `src/index.css` or `src/App.css` file, back it up by renaming it to `[filename].backup.css`
   - Copy `design-system-template/index.css` to `src/index.css`
   - Make sure my main entry file (e.g., `src/main.tsx`, `src/index.tsx`, or `src/App.tsx`) imports this CSS file with `import './index.css'` (or adjust the path as needed)

4. **Update tsconfig.json**: Ensure my `tsconfig.json` has the path alias `@/components` pointing to `./src/components` so imports like `import { Button } from '@/components/ui/button'` work correctly. If the alias doesn't exist, add it to the `paths` section under `compilerOptions`.

5. **Clean Up**: After successfully completing all the above steps, delete the `design-system-template` folder from my project.

6. **Verify**: After integration, let me know what was done and show me a simple example of how to use one of the components (like Button or Card).

**PROMPT END:**

---

### Step 3: Let Claude Code Work

Claude Code will:
- Install all required dependencies
- Copy components to the correct location
- Set up the CSS properly
- Configure path aliases
- Delete the template folder when done

### Step 4: Start Using Components

After integration, you can import and use components like this:

```tsx
import { Button } from '@/components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'

function MyComponent() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Hello World</CardTitle>
      </CardHeader>
      <CardContent>
        <p>This is using the design system!</p>
        <Button>Click me</Button>
      </CardContent>
    </Card>
  )
}
```

## Available Components

- **Forms**: Button, Input, Textarea, Select, Checkbox, Radio, Switch, Slider, Label
- **Layout**: Card, Separator, Tabs, Sheet, Sidebar, Resizable
- **Feedback**: Alert, Alert Dialog, Dialog, Drawer, Toast (Sonner), Tooltip, Progress, Skeleton
- **Navigation**: Dropdown Menu, Context Menu, Navigation Menu, Menubar, Breadcrumb, Pagination
- **Data Display**: Table, Badge, Avatar, Hover Card, Chart
- **Other**: Accordion, Collapsible, Scroll Area, Popover, Calendar, Command (⌘K), Toggle, Carousel

## Color Palette

### Light Theme
- Primary: #7e3dd4 (purple)
- Accent: #e55ccd (pink)
- Background: #f2f2ec (off-white)
- Foreground: #1e0b3a (dark purple)

### Dark Theme
- Primary: #e55ccd (pink)
- Accent: #7e3dd4 (purple)
- Background: #1e0b3a (dark purple)
- Foreground: #f2f2ec (off-white)

## Typography

- Font Family: Plus Jakarta Sans
- Weights: 400 (normal), 500 (medium), 700 (bold)
- Scale: 12px, 14px, 16px, 20px, 24px, 28px

## Customization

All colors and design tokens are defined as CSS variables in `src/index.css` after integration. You can customize them by editing the `:root` and `.dark` sections.

## Need Help?

See the `DESIGN_SYSTEM.md` file in the original supabase-app-template for detailed documentation on:
- Component usage examples
- Theme customization
- Dark mode setup
- Responsive design patterns
- Best practices

## Reusing This Template

Keep a copy of the `design-system-template` folder outside your projects. Whenever you start a new React project, just:
1. Copy the folder into your project root
2. Give Claude Code the prompt above
3. Start building with a complete design system

---

Made with ❤️ using Tailwind CSS v4 + Radix UI
