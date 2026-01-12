# Quick Start Guide

## TL;DR

1. Copy `design-system-template` folder to your React project root
2. Open Claude Code in your project
3. Paste the prompt from README.md
4. Done! Start using components with `import { Button } from '@/components/ui/button'`

## The Prompt (Copy This)

```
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
```

## First Component Example

After integration, create a test component:

```tsx
import { Button } from '@/components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'

export default function TestComponent() {
  return (
    <div className="p-8">
      <Card className="max-w-md">
        <CardHeader>
          <CardTitle>Design System Loaded!</CardTitle>
        </CardHeader>
        <CardContent className="space-y-4">
          <p>Your design system is now integrated.</p>
          <div className="flex gap-2">
            <Button variant="default">Primary</Button>
            <Button variant="secondary">Secondary</Button>
            <Button variant="outline">Outline</Button>
          </div>
        </CardContent>
      </Card>
    </div>
  )
}
```

## Most Common Components

```tsx
// Buttons
import { Button } from '@/components/ui/button'
<Button variant="default">Click me</Button>

// Cards
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'

// Forms
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Textarea } from '@/components/ui/textarea'
import { Select } from '@/components/ui/select'
import { Checkbox } from '@/components/ui/checkbox'

// Dialogs
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'

// Toasts
import { toast } from 'sonner'
toast.success('Success!')

// Tooltips
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from '@/components/ui/tooltip'
```

## Troubleshooting

### Import errors with `@/components`
Make sure your `tsconfig.json` has:
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

### CSS not loading
Check that your main entry file imports the CSS:
```tsx
import './index.css'  // or './App.css' depending on location
```

### Vite/Bundler config
If using Vite, ensure `vite.config.ts` has the path alias:
```ts
import path from 'path'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

## Support

For detailed documentation, component examples, and customization guides, see the full README.md file.
