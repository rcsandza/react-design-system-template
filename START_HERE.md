# 🎨 Start Here - Design System Template

Welcome! This is your portable, reusable design system for React projects.

## 📦 What You Have

A complete folder at:
```
/Users/ray/Desktop/Software/design-system-template/
```

This contains:
- ✅ 46 pre-built UI components (buttons, forms, dialogs, cards, etc.)
- ✅ Tailwind CSS v4 with custom theming
- ✅ Light/Dark mode support
- ✅ Plus Jakarta Sans font
- ✅ All necessary CSS and utilities
- ✅ Ready to copy & paste into any React project

## 🚀 How to Use (3 Steps)

### Step 1: Copy the Folder
Copy this entire `design-system-template` folder into the root of your React project.

```bash
# Example:
cp -r design-system-template /path/to/your/react-project/
```

### Step 2: Open Claude Code
Open Claude Code in your React project directory.

### Step 3: Paste This Prompt

Copy and paste this into Claude Code:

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

That's it! Claude Code will handle everything automatically.

## 📚 Documentation Files

- **QUICK_START.md** - TL;DR version with the prompt
- **README.md** - Full documentation
- **COMPONENTS_LIST.md** - All 48 components with import paths
- **.package-info.txt** - Package metadata

## 🎯 After Integration

Once Claude Code finishes, you can start using components like this:

```tsx
import { Button } from '@/components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'
import { toast } from 'sonner'

function MyComponent() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Hello World</CardTitle>
      </CardHeader>
      <CardContent>
        <Button onClick={() => toast.success('It works!')}>
          Click me
        </Button>
      </CardContent>
    </Card>
  )
}
```

## 🔄 Reusing for Future Projects

**Keep this folder!** You can use it for any new React project:

1. Copy `design-system-template` to new project
2. Give Claude Code the prompt
3. Start building with the design system

Store it somewhere safe like:
- Your Documents folder
- A "templates" directory
- Your Dropbox/Google Drive

## 🛠️ What's Included

### Components (46)
- Forms: Button, Input, Select, Checkbox, Switch, Slider, etc.
- Layout: Card, Tabs, Sidebar, Separator, etc.
- Dialogs: Dialog, Alert Dialog, Drawer, Sheet
- Feedback: Toast, Tooltip, Alert, Progress, Skeleton
- Navigation: Dropdown Menu, Breadcrumb, Pagination
- Data: Table, Badge, Avatar, Charts

### Theming
- CSS variables for all colors
- Light/Dark mode ready
- Customizable design tokens
- Consistent spacing & typography

### Utilities
- `cn()` - Smart className merger
- `useMobile()` - Mobile detection hook

## 💡 Tips

1. **Keep the original** - Don't modify this folder, keep it as a template
2. **Customize after integration** - Edit colors in `src/index.css` after Claude Code integrates it
3. **Check COMPONENTS_LIST.md** - See all available components before building
4. **Use the `cn()` utility** - For conditional className merging

## 🆘 Need Help?

- Check **QUICK_START.md** for troubleshooting
- See **COMPONENTS_LIST.md** for component import paths
- Read **README.md** for detailed docs

---

**Ready?** Copy this folder to your React project and give Claude Code the prompt!
