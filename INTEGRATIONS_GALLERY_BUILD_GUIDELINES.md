# Integrations Gallery - Build Guidelines

## Overview

This document provides comprehensive guidelines for building a standalone Integrations Gallery page that replicates the design and functionality of the Partner Portal integrations page. This gallery should be built as a standalone page in a separate application.

## Reference Implementation

The reference implementation is located at:
- **Source**: `src/pages/agent/AgentIntegrations.tsx` (Partner Portal version)
- **Modal Component**: `src/components/integrations/IntegrationConnectionModal.tsx`

**IMPORTANT**: The Partner Portal integrations page (`/agent/integrations`) should remain unchanged. This guide is for building a separate, standalone version.

---

## Core Requirements

### 1. Page Structure

The page should have the following structure:

```
┌─────────────────────────────────────┐
│ Header (Simple, no sidebar)        │
├─────────────────────────────────────┤
│                                     │
│  Page Title & Description          │
│                                     │
│  Category Filter Buttons           │
│  [All] [CRM] [Marketing] [etc]     │
│                                     │
│  Integration Cards Grid             │
│  ┌─────┐ ┌─────┐ ┌─────┐          │
│  │Card │ │Card │ │Card │          │
│  └─────┘ └─────┘ └─────┘          │
│                                     │
│  Info Card (About Integrations)     │
│                                     │
├─────────────────────────────────────┤
│ Footer                              │
└─────────────────────────────────────┘
```

### 2. Integration Data Structure

Each integration must follow this TypeScript interface:

```typescript
interface Integration {
  id: string;                    // Unique identifier (lowercase, hyphenated)
  name: string;                  // Display name (e.g., "HubSpot")
  description: string;           // Short description (1 sentence)
  icon: string;                  // Path to logo (e.g., "/integration-logos/hubspot.svg")
  category: 'CRM' | 'Marketing' | 'Analytics' | 'Communication';
  status: 'connected' | 'disconnected' | 'pending';
  lastSync?: string;            // Optional: Last sync timestamp (e.g., "2 minutes ago")
  features: string[];            // Array of feature names (e.g., ["Contact sync", "Deal tracking"])
  authType: 'oauth' | 'api_key' | 'credentials';
}
```

### 3. Sample Integration Data

Use this as a reference for integration data:

```typescript
const integrations: Integration[] = [
  {
    id: 'hubspot',
    name: 'HubSpot',
    description: 'Sync contacts, deals, and companies with HubSpot CRM',
    icon: '/integration-logos/hubspot.svg',
    category: 'CRM',
    status: 'connected',
    lastSync: '2 minutes ago',
    features: ['Contact sync', 'Deal tracking', 'Company data', 'Activity logging'],
    authType: 'oauth'
  },
  {
    id: 'salesforce',
    name: 'Salesforce',
    description: 'Integrate with Salesforce to manage leads and opportunities',
    icon: '/integration-logos/salesforce.svg',
    category: 'CRM',
    status: 'disconnected',
    features: ['Lead management', 'Opportunity tracking', 'Account sync', 'Custom fields'],
    authType: 'oauth'
  },
  {
    id: 'pipedrive',
    name: 'Pipedrive',
    description: 'Connect your Pipedrive pipeline for seamless deal management',
    icon: '/integration-logos/pipedrive.svg',
    category: 'CRM',
    status: 'disconnected',
    features: ['Pipeline sync', 'Deal stages', 'Contact import', 'Activity sync'],
    authType: 'api_key'
  },
  {
    id: 'zoho',
    name: 'Zoho CRM',
    description: 'Sync your Zoho CRM data for comprehensive client management',
    icon: '/integration-logos/zoho.svg',
    category: 'CRM',
    status: 'pending',
    features: ['Contact sync', 'Lead management', 'Custom modules', 'Reports'],
    authType: 'credentials'
  },
  {
    id: 'mailchimp',
    name: 'Mailchimp',
    description: 'Connect Mailchimp to sync email marketing campaigns and subscriber data',
    icon: '/integration-logos/mailchimp.svg',
    category: 'Marketing',
    status: 'disconnected',
    features: ['Campaign sync', 'Subscriber management', 'Email analytics', 'Automation'],
    authType: 'oauth'
  },
  {
    id: 'slack',
    name: 'Slack',
    description: 'Get real-time notifications and updates in your Slack workspace',
    icon: '/integration-logos/slack.svg',
    category: 'Communication',
    status: 'disconnected',
    features: ['Notifications', 'Channel updates', 'Team alerts', 'Activity feed'],
    authType: 'oauth'
  }
];
```

---

## Design System Requirements

### Typography

**MANDATORY**: Follow these exact typography rules:

- **H1 Title (Page Title)**:
  - Font: Space Grotesk (or equivalent sans-serif)
  - Size: 32px
  - Weight: Bold (700)
  - Color: #0a214a

- **H2/H3 Titles (Category Headers, Card Titles)**:
  - Font: DM Sans (or equivalent sans-serif)
  - Size: 16px
  - Weight: Semibold (600)
  - Color: #0a214a

- **Body Text (Descriptions)**:
  - Font: DM Sans
  - Size: 16px
  - Weight: Normal (400)
  - Color: #0a214a

- **Labels (Feature Labels, Button Labels)**:
  - Font: DM Sans
  - Size: 14px
  - Weight: Medium (500)
  - Color: #0a214a

- **Small Text (Last Sync, Feature Tags)**:
  - Font: DM Sans
  - Size: 12-13px
  - Weight: Normal (400)
  - Color: #0a214a

### Colors

**MANDATORY**: Use these exact color values:

- **Primary Blue**: `#005dfe`
- **Text Color**: `#0a214a`
- **Background**: `#F4F8FF` (alice blue)
- **Card Background**: `#ffffff` (white)
- **Border Color**: `#CBDEFF` (light blue)
- **Success/Connected**: `#10b981` (green)
- **Warning/Pending**: `#f59e0b` (yellow/amber)
- **Error/Disconnected**: `#ef4444` (red)
- **Feature Badge Background**: `#eaf2ff` (very light blue)

### Spacing (8pt Grid System)

**MANDATORY**: All spacing must be divisible by 8 or 4:

- **Page Container Padding**: 32px (px-8) or 24px (px-6)
- **Section Gap**: 32px (gap-8)
- **Card Gap**: 16px (gap-4)
- **Card Internal Padding**: 24px (p-6)
- **Element Gaps**: 16px (gap-4), 8px (gap-2), 12px (gap-3)
- **Border Radius**: 8px (rounded-lg)

### Component Specifications

#### Integration Card

**Structure**:
```
┌─────────────────────────────────┐
│ [Icon] Integration Name         │
│         [Status Badge]           │
│                                 │
│ Description text...             │
│                                 │
│ ─────────────────────────────  │
│ Enabled Features:                │
│ [Tag] [Tag] [Tag]               │
│                                 │
│ ─────────────────────────────  │
│ ✓ Last synced 2 minutes ago     │
│                                 │
│ ─────────────────────────────  │
│ [Connect Button] or             │
│ [Toggle Switch] Active/Paused   │
└─────────────────────────────────┘
```

**Card Styling**:
- Background: White (#ffffff)
- Border: 1px solid #CBDEFF
- Border Radius: 8px
- Padding: 24px (p-6)
- Shadow: Subtle shadow (if using shadow system)
- Gap between elements: 16px (gap-4)

**Icon Container**:
- Size: 64px × 64px (w-16 h-16)
- Background: White
- Border: 1px solid #CBDEFF
- Border Radius: 8px
- Padding: 8px (p-2)
- Image: Object-contain, full width/height

**Status Badge**:
- Use status badge component with types:
  - `verified` (green) for "Connected"
  - `pending` (yellow) for "Pending"
  - `greyedOut` (grey) for "Not Connected"

**Feature Tags**:
- Background: #eaf2ff
- Text: #0a214a
- Font: DM Sans, 12px, normal
- Border: None
- Padding: Small (4-8px)
- Border Radius: 4px

**Last Sync Indicator**:
- Icon: Check mark (green #10b981)
- Text: DM Sans, 12px, normal, #0a214a
- Only show when status is "connected" and lastSync exists

#### Category Filter Buttons

**Styling**:
- Default state: Secondary variant (outlined)
- Active state: Primary variant (filled, blue background)
- Size: Medium (md)
- Gap between buttons: 8px (gap-2)
- Font: DM Sans, 14px, medium

**Categories**:
- "All" (default, shows all integrations)
- Dynamic categories from integration data (CRM, Marketing, Analytics, Communication)

#### Connect Button

**Styling**:
- Variant: Tertiary (outlined with border)
- Size: Medium (md)
- Icon: Plug icon (left side, 16px)
- Text: "Connect"
- Border: 1px solid (use design system border color)

#### Toggle Switch

**Styling**:
- When checked: Active/Connected state
- When unchecked: Paused/Pending state
- Label: "Active" or "Paused" (DM Sans, 14px, medium)
- Gap between switch and label: 16px (gap-4)

#### Disconnect Link

**Styling**:
- Text: "Disconnect"
- Color: #ef4444 (red)
- Hover: #dc2626 (darker red)
- Font: DM Sans, 14px, medium
- Text Decoration: Underline
- Only show when status is "pending"

#### Info Card (About Integrations)

**Structure**:
```
┌─────────────────────────────────┐
│ [Icon] About Integrations        │
│                                 │
│ Description text explaining     │
│ what integrations do...         │
└─────────────────────────────────┘
```

**Styling**:
- Same as integration cards
- Icon: AlertCircle icon, 20px, color #005dfe
- Title: DM Sans, 16px, semibold
- Description: DM Sans, 14px, normal

---

## Responsive Design

### Breakpoints

**Desktop (≥768px)**:
- Grid: 3 columns
- Full feature display
- All controls visible

**Tablet (480px - 767px)**:
- Grid: 2 columns
- Compact card design
- All features accessible

**Mobile (<480px)**:
- Grid: 1 column
- Stacked card design
- Touch-optimized controls

### Implementation

Use container width measurement with ResizeObserver:

```typescript
const containerRef = useRef<HTMLDivElement>(null);
const [containerWidth, setContainerWidth] = useState(0);

useEffect(() => {
  const updateContainerWidth = () => {
    if (containerRef.current) {
      setContainerWidth(containerRef.current.offsetWidth);
    }
  };

  updateContainerWidth();
  window.addEventListener('resize', updateContainerWidth);
  
  const resizeObserver = new ResizeObserver(updateContainerWidth);
  if (containerRef.current) {
    resizeObserver.observe(containerRef.current);
  }

  return () => {
    window.removeEventListener('resize', updateContainerWidth);
    resizeObserver.disconnect();
  };
}, []);

const getGridCols = () => {
  if (containerWidth >= 768) return 'grid-cols-3';
  if (containerWidth >= 480) return 'grid-cols-2';
  return 'grid-cols-1';
};
```

---

## Functionality Requirements

### 1. State Management

**Required State**:
- Integration status states (connected/disconnected/pending)
- Selected integration for modal
- Modal open/close state
- Selected category filter
- Container width for responsive calculations

**State Updates**:
- When connecting: Update status to "connected"
- When toggling: Switch between "connected" and "pending"
- When disconnecting: Update status to "disconnected"
- Show toast notifications for all actions

### 2. Category Filtering

**Behavior**:
- Default: Show all integrations
- When category selected: Filter integrations by category
- Show category headers only when "All" is selected
- Update URL query parameter (optional, for shareable links)

**Implementation**:
```typescript
const [selectedCategory, setSelectedCategory] = useState<string | null>(null);

const filteredIntegrations = selectedCategory
  ? integrations.filter(i => i.category === selectedCategory)
  : integrations;

const groupedIntegrations = filteredIntegrations.reduce((acc, integration) => {
  const category = integration.category;
  if (!acc[category]) {
    acc[category] = [];
  }
  acc[category].push({
    ...integration,
    status: integrationStates[integration.id] || integration.status
  });
  return acc;
}, {} as Record<string, Integration[]>);
```

### 3. Connection Flow

**Steps**:
1. User clicks "Connect" button
2. Open connection modal
3. Based on `authType`:
   - **OAuth**: Show OAuth redirect flow
   - **API Key**: Show API key input form
   - **Credentials**: Show username/password form
4. After successful connection, update status to "connected"
5. Show success toast notification

### 4. Status Management

**Toggle Behavior**:
- Connected → Pending (when toggled off)
- Pending → Connected (when toggled on)
- Show appropriate toast message

**Disconnect Behavior**:
- Pending → Disconnected
- Show disconnect toast message
- Only show disconnect button when status is "pending"

### 5. Connection Modal

**Required Features**:
- Support for 3 auth types (OAuth, API Key, Credentials)
- Multi-step flow (Auth → Permissions → Success)
- Form validation
- Loading states
- Error handling
- Success animation

**Modal Structure**:
```
Step 1: Authentication
  - OAuth: Redirect button
  - API Key: Input field
  - Credentials: Username + Password fields

Step 2: Permissions
  - Checkbox list of permissions
  - Grant Permissions button

Step 3: Success
  - Success icon
  - Success message
  - Auto-close after 2 seconds
```

---

## Component Dependencies

### Required Components

1. **Card Component**
   - Card container with border and shadow
   - Card content with padding

2. **Button Component**
   - Variants: default, secondary, tertiary
   - Sizes: sm, md, lg
   - Icon support

3. **Switch Component**
   - Toggle functionality
   - Checked/unchecked states

4. **Badge Component**
   - Variants for different styles
   - Text display

5. **Status Badge Component**
   - Types: verified, pending, greyedOut
   - Color-coded status display

6. **Modal Component**
   - Open/close functionality
   - Multi-step support
   - Form handling

7. **Toast/Notification System**
   - Success notifications
   - Error notifications
   - Info notifications

### Required Icons

- `Plug` - Connect button icon
- `Check` - Last sync indicator
- `AlertCircle` - Info card icon
- `ExternalLink` - OAuth redirect icon
- `Lock` - Security indicator
- `Loader2` - Loading spinner
- `CheckCircle2` - Success icon

---

## Code Structure

### Component Structure

```typescript
export default function IntegrationsGallery() {
  // State management
  const [integrationStates, setIntegrationStates] = useState<Record<string, Integration['status']>>(...);
  const [selectedIntegration, setSelectedIntegration] = useState<Integration | null>(null);
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [selectedCategory, setSelectedCategory] = useState<string | null>(null);
  const [containerWidth, setContainerWidth] = useState(0);

  // Refs
  const containerRef = useRef<HTMLDivElement>(null);

  // Effects
  useEffect(() => {
    // Container width tracking
  }, []);

  // Handlers
  const handleConnectClick = (integration: Integration) => { ... };
  const handleConnect = async () => { ... };
  const handleToggleStatus = (integrationId: string, currentStatus: Integration['status']) => { ... };
  const handleDisconnect = (integrationId: string) => { ... };
  const getStatusBadge = (status: Integration['status']) => { ... };
  const getGridCols = () => { ... };

  // Data processing
  const categories = Array.from(new Set(integrations.map(i => i.category)));
  const filteredIntegrations = ...;
  const groupedIntegrations = ...;

  return (
    <div className="min-h-screen">
      <Header />
      <main>
        {/* Page content */}
      </main>
      <Footer />
      {/* Connection Modal */}
    </div>
  );
}
```

### Key Functions

**handleConnectClick**:
- Sets selected integration
- Opens modal

**handleConnect**:
- Updates integration status to "connected"
- Shows success toast
- Closes modal

**handleToggleStatus**:
- Toggles between "connected" and "pending"
- Shows appropriate toast message

**handleDisconnect**:
- Updates integration status to "disconnected"
- Shows disconnect toast

**getStatusBadge**:
- Returns appropriate status badge component based on status

**getGridCols**:
- Returns grid column class based on container width

---

## Tracking & Analytics

**MANDATORY**: Add `data-track` attributes to all interactive elements:

- Filter buttons: `data-track="integration-filter-{category}"`
- Connect buttons: `data-track="integration-{id}-connect"`
- Toggle switches: `data-track="integration-{id}-toggle"`
- Disconnect buttons: `data-track="integration-{id}-disconnect"`
- Modal actions: `data-track="integration-{id}-{action}"`

---

## Image Assets

### Logo Requirements

**Location**: `/public/integration-logos/` or equivalent public assets folder

**Format**: SVG (preferred), PNG, or WebP

**Size**: 64px × 64px or proportional

**Naming**: Lowercase with hyphens (e.g., `hubspot.svg`, `salesforce.svg`)

**Error Handling**: Implement image error handling:

```typescript
<img 
  src={integration.icon} 
  alt={integration.name}
  className="w-full h-full object-contain"
  onError={(e) => {
    const target = e.target as HTMLImageElement;
    target.style.display = 'none';
  }}
/>
```

---

## Testing Checklist

### Visual Testing
- [ ] All integrations display correctly
- [ ] Integration logos load (or handle errors gracefully)
- [ ] Status badges show correct colors
- [ ] Category filter works for all categories
- [ ] Responsive layout works on mobile, tablet, desktop
- [ ] Cards have correct spacing and styling
- [ ] Typography matches design system
- [ ] Colors match design system

### Functional Testing
- [ ] Connect button opens modal
- [ ] Connection modal works for all auth types
- [ ] Status toggle works (connected ↔ pending)
- [ ] Disconnect button works
- [ ] Toast notifications appear correctly
- [ ] Features list shows when connected
- [ ] Last sync information displays when connected
- [ ] Category filtering works correctly
- [ ] Grid layout adapts to screen size

### Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile browsers (iOS Safari, Chrome Mobile)

---

## Implementation Steps

### Step 1: Setup
1. Create new page component file
2. Set up routing
3. Import required dependencies

### Step 2: Data Structure
1. Define Integration interface
2. Create integrations data array
3. Set up initial state

### Step 3: Layout
1. Create page structure (Header, Main, Footer)
2. Add page title and description
3. Implement responsive container

### Step 4: Category Filter
1. Extract unique categories
2. Create filter buttons
3. Implement filtering logic

### Step 5: Integration Cards
1. Create card component structure
2. Implement responsive grid
3. Add integration data display
4. Implement status badges

### Step 6: Actions
1. Implement Connect button
2. Implement Toggle switch
3. Implement Disconnect link
4. Add toast notifications

### Step 7: Connection Modal
1. Create modal component
2. Implement OAuth flow
3. Implement API Key form
4. Implement Credentials form
5. Add permissions step
6. Add success step

### Step 8: Styling
1. Apply typography rules
2. Apply color system
3. Apply spacing rules
4. Add responsive breakpoints

### Step 9: Testing
1. Visual testing
2. Functional testing
3. Browser testing
4. Responsive testing

### Step 10: Polish
1. Add loading states
2. Add error handling
3. Add accessibility features
4. Add tracking attributes

---

## Common Pitfalls to Avoid

1. **Don't use arbitrary spacing values** - Always use 8pt grid (4, 8, 12, 16, 24, 32, etc.)
2. **Don't mix font families** - Use Space Grotesk only for H1, DM Sans for everything else
3. **Don't use wrong colors** - Use exact hex values specified
4. **Don't forget error handling** - Handle image loading errors, form validation, etc.
5. **Don't skip responsive design** - Must work on all screen sizes
6. **Don't forget tracking** - Add data-track attributes to all interactive elements
7. **Don't hardcode data** - Make integrations data easily configurable
8. **Don't forget accessibility** - Add alt text, ARIA labels, keyboard navigation

---

## Reference Code Snippets

### Status Badge Mapping

```typescript
const getStatusBadge = (status: Integration['status']) => {
  switch (status) {
    case 'connected':
      return <StatusBadge type="verified" label="Connected" />;
    case 'pending':
      return <StatusBadge type="pending" label="Pending" />;
    case 'disconnected':
      return <StatusBadge type="greyedOut" label="Not Connected" />;
    default:
      return null;
  }
};
```

### Grouping Integrations by Category

```typescript
const groupedIntegrations = integrations.reduce((acc, integration) => {
  const category = integration.category;
  if (!acc[category]) {
    acc[category] = [];
  }
  acc[category].push({
    ...integration,
    status: integrationStates[integration.id] || integration.status
  });
  return acc;
}, {} as Record<string, Integration[]>);
```

### Card Rendering

```typescript
{categoryIntegrations.map((integration) => {
  const isConnected = integrationStates[integration.id] === 'connected';
  const isPending = integrationStates[integration.id] === 'pending';

  return (
    <Card key={integration.id}>
      {/* Icon and Name */}
      <div className="flex items-center gap-3">
        <div className="w-16 h-16 bg-white rounded-lg border border-[#CBDEFF] p-2">
          <img src={integration.icon} alt={integration.name} />
        </div>
        <div>
          <h3>{integration.name}</h3>
          {getStatusBadge(integration.status)}
        </div>
      </div>

      {/* Description */}
      <p>{integration.description}</p>

      {/* Features (when connected) */}
      {isConnected && (
        <div>
          <p>Enabled Features:</p>
          <div className="flex flex-wrap gap-2">
            {integration.features.map((feature) => (
              <Badge key={feature}>{feature}</Badge>
            ))}
          </div>
        </div>
      )}

      {/* Last Sync (when connected) */}
      {isConnected && integration.lastSync && (
        <div>
          <CheckIcon />
          <span>Last synced {integration.lastSync}</span>
        </div>
      )}

      {/* Actions */}
      <div>
        {isConnected || isPending ? (
          <div>
            <Switch checked={isConnected} />
            <span>{isConnected ? 'Active' : 'Paused'}</span>
            {isPending && <button onClick={() => handleDisconnect(integration.id)}>Disconnect</button>}
          </div>
        ) : (
          <Button onClick={() => handleConnectClick(integration)}>
            <PlugIcon />
            Connect
          </Button>
        )}
      </div>
    </Card>
  );
})}
```

---

## Final Notes

- This is a **standalone page** - it should not be part of any portal or require authentication
- The design should match the Partner Portal integrations page **exactly** in terms of styling and layout
- All functionality should work independently
- The page should be fully responsive
- All design system rules must be followed strictly
- The existing Partner Portal integrations page should remain **unchanged**

---

## Questions?

If you need clarification on any aspect of this implementation:
1. Refer to the reference implementation: `src/pages/agent/AgentIntegrations.tsx`
2. Check the modal component: `src/components/integrations/IntegrationConnectionModal.tsx`
3. Review the design system guidelines in the repository

Good luck building the integrations gallery! 🚀

