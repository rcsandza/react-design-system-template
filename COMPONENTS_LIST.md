# Complete Component List

All 48 components and utilities included in this design system.

## Form Components (13)

| Component | Import Path | Description |
|-----------|-------------|-------------|
| Button | `@/components/ui/button` | Primary/secondary/outline/ghost/destructive buttons |
| Input | `@/components/ui/input` | Text input with validation states |
| Textarea | `@/components/ui/textarea` | Multi-line text input |
| Label | `@/components/ui/label` | Form labels |
| Select | `@/components/ui/select` | Dropdown select (Radix UI) |
| Checkbox | `@/components/ui/checkbox` | Checkbox with custom styling |
| Radio Group | `@/components/ui/radio-group` | Radio button groups |
| Switch | `@/components/ui/switch` | Toggle switch |
| Slider | `@/components/ui/slider` | Range slider |
| Input OTP | `@/components/ui/input-otp` | One-time password input |
| Form | `@/components/ui/form` | Form wrapper with validation |
| Calendar | `@/components/ui/calendar` | Date picker calendar |
| Command | `@/components/ui/command` | Command palette (⌘K) |

## Layout Components (8)

| Component | Import Path | Description |
|-----------|-------------|-------------|
| Card | `@/components/ui/card` | Card container with header/content/footer |
| Separator | `@/components/ui/separator` | Horizontal/vertical divider |
| Tabs | `@/components/ui/tabs` | Tab navigation |
| Sheet | `@/components/ui/sheet` | Slide-out side panel |
| Sidebar | `@/components/ui/sidebar` | Navigation sidebar |
| Resizable | `@/components/ui/resizable` | Resizable panel layout |
| Scroll Area | `@/components/ui/scroll-area` | Custom scrollbar container |
| Aspect Ratio | `@/components/ui/aspect-ratio` | Maintain aspect ratio wrapper |

## Feedback Components (10)

| Component | Import Path | Description |
|-----------|-------------|-------------|
| Alert | `@/components/ui/alert` | Info/warning/error alerts |
| Alert Dialog | `@/components/ui/alert-dialog` | Modal confirmation dialogs |
| Dialog | `@/components/ui/dialog` | Modal dialogs |
| Drawer | `@/components/ui/drawer` | Bottom/side drawer (mobile-friendly) |
| Sonner | `@/components/ui/sonner` | Toast notifications (Sonner) |
| Tooltip | `@/components/ui/tooltip` | Hover tooltips |
| Progress | `@/components/ui/progress` | Progress bars |
| Skeleton | `@/components/ui/skeleton` | Loading skeletons |
| Popover | `@/components/ui/popover` | Popovers and floating UI |
| Hover Card | `@/components/ui/hover-card` | Hover preview cards |

## Navigation Components (7)

| Component | Import Path | Description |
|-----------|-------------|-------------|
| Dropdown Menu | `@/components/ui/dropdown-menu` | Context menus and dropdowns |
| Context Menu | `@/components/ui/context-menu` | Right-click context menus |
| Navigation Menu | `@/components/ui/navigation-menu` | Site navigation header |
| Menubar | `@/components/ui/menubar` | Menu bar navigation |
| Breadcrumb | `@/components/ui/breadcrumb` | Breadcrumb navigation |
| Pagination | `@/components/ui/pagination` | Page pagination |
| Sidebar | `@/components/ui/sidebar` | Collapsible navigation sidebar |

## Data Display Components (6)

| Component | Import Path | Description |
|-----------|-------------|-------------|
| Table | `@/components/ui/table` | Data tables |
| Badge | `@/components/ui/badge` | Status badges |
| Avatar | `@/components/ui/avatar` | User avatar images |
| Chart | `@/components/ui/chart` | Charts (Recharts integration) |
| Carousel | `@/components/ui/carousel` | Image/content carousels |
| Hover Card | `@/components/ui/hover-card` | Hover preview cards |

## Interactive Components (4)

| Component | Import Path | Description |
|-----------|-------------|-------------|
| Accordion | `@/components/ui/accordion` | Expandable accordion sections |
| Collapsible | `@/components/ui/collapsible` | Show/hide content toggle |
| Toggle | `@/components/ui/toggle` | Toggle buttons |
| Toggle Group | `@/components/ui/toggle-group` | Group of toggle buttons |

## Utilities (2)

| Utility | Import Path | Description |
|---------|-------------|-------------|
| cn() | `@/components/ui/utils` | Merge className strings (tailwind-merge + clsx) |
| useMobile() | `@/components/ui/use-mobile` | Hook to detect mobile viewport |

## Quick Import Reference

### Most Commonly Used

```tsx
// Buttons and Forms
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Textarea } from '@/components/ui/textarea'

// Cards and Layout
import { Card, CardHeader, CardTitle, CardContent, CardFooter } from '@/components/ui/card'
import { Separator } from '@/components/ui/separator'
import { Tabs, TabsList, TabsTrigger, TabsContent } from '@/components/ui/tabs'

// Dialogs and Feedback
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogFooter } from '@/components/ui/dialog'
import { toast } from 'sonner'
import { Alert, AlertTitle, AlertDescription } from '@/components/ui/alert'

// Navigation
import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem } from '@/components/ui/dropdown-menu'

// Utils
import { cn } from '@/components/ui/utils'
```

## Button Variants

```tsx
<Button variant="default">Default</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="destructive">Destructive</Button>
<Button variant="outline">Outline</Button>
<Button variant="ghost">Ghost</Button>
<Button variant="link">Link</Button>

<Button size="default">Default</Button>
<Button size="sm">Small</Button>
<Button size="lg">Large</Button>
<Button size="icon">Icon</Button>
```

## Badge Variants

```tsx
<Badge>Default</Badge>
<Badge variant="secondary">Secondary</Badge>
<Badge variant="destructive">Destructive</Badge>
<Badge variant="outline">Outline</Badge>
```

## Alert Variants

```tsx
<Alert>Info Alert</Alert>
<Alert variant="destructive">Error Alert</Alert>
```

## Complete List of Files

```
components/ui/
├── accordion.tsx
├── alert-dialog.tsx
├── alert.tsx
├── aspect-ratio.tsx
├── avatar.tsx
├── badge.tsx
├── breadcrumb.tsx
├── button.tsx
├── calendar.tsx
├── card.tsx
├── carousel.tsx
├── chart.tsx
├── checkbox.tsx
├── collapsible.tsx
├── command.tsx
├── context-menu.tsx
├── dialog.tsx
├── drawer.tsx
├── dropdown-menu.tsx
├── form.tsx
├── hover-card.tsx
├── input-otp.tsx
├── input.tsx
├── label.tsx
├── menubar.tsx
├── navigation-menu.tsx
├── pagination.tsx
├── popover.tsx
├── progress.tsx
├── radio-group.tsx
├── resizable.tsx
├── scroll-area.tsx
├── select.tsx
├── separator.tsx
├── sheet.tsx
├── sidebar.tsx
├── skeleton.tsx
├── slider.tsx
├── sonner.tsx
├── switch.tsx
├── table.tsx
├── tabs.tsx
├── textarea.tsx
├── toggle-group.tsx
├── toggle.tsx
├── tooltip.tsx
├── use-mobile.ts
└── utils.ts
```

Total: 48 files (46 components + 2 utilities)
