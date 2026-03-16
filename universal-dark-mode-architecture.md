# Universal Dark Mode Product - Technical Architecture

## Product Overview
A cross-platform application that forces dark mode on every application, window, and web page - regardless of native dark mode support.

## Product Name Ideas
- **DarkForce**
- **NightShift Pro**
- **UniversalDark**
- **ShadowMode**

---

## Technical Architecture

### Phase 1: Browser-First Approach (MVP)

#### Component 1: Browser Extension
**Target Browsers:** Chrome, Firefox, Edge, Safari

**Core Features:**
- Inject CSS to force dark mode on all websites
- Smart color inversion (preserve images/videos)
- Custom color palette selection
- Per-site customization and whitelisting
- Sync settings across devices

**Technology Stack:**
- Manifest V3 for Chrome/Edge
- WebExtensions API for Firefox
- JavaScript/TypeScript
- CSS injection engine
- Storage API for settings

**Key Algorithm:**
```javascript
// Pseudo-code for intelligent dark mode
1. Analyze page structure (DOM)
2. Identify text elements, backgrounds, borders
3. Apply color transformations:
   - White backgrounds → Dark gray/black
   - Black text → White/light gray
   - Preserve images/videos (exclude from inversion)
   - Adjust link colors for contrast
4. Handle dynamic content (AJAX, SPAs)
5. Maintain WCAG contrast ratios
```

---

### Phase 2: Desktop Application

#### Component 2: Native Desktop App
**Target OS:** Windows, macOS, Linux

**Core Features:**
- System-wide window color manipulation
- Per-application profiles
- Hotkey toggle (global shortcut)
- System tray integration
- Auto-launch on startup

**Technology Stack:**

**Option A: Electron-based (Cross-platform)**
- Electron framework
- Node.js backend
- React/Vue frontend
- Native OS APIs via Node modules

**Option B: Native (Better performance)**
- Windows: C++ with Win32 API / .NET
- macOS: Swift with Cocoa
- Linux: GTK+ or Qt

**Architecture Layers:**
```
┌─────────────────────────────────┐
│   User Interface (Settings)     │
│   - App whitelist/blacklist     │
│   - Color customization         │
│   - Hotkeys configuration       │
└─────────────────────────────────┘
           ↓
┌─────────────────────────────────┐
│   Core Engine                   │
│   - Window detection            │
│   - Color transformation        │
│   - Graphics hook manager       │
└─────────────────────────────────┘
           ↓
┌─────────────────────────────────┐
│   OS Integration Layer          │
│   - Graphics API hooks          │
│   - Window manager integration  │
│   - Display color management    │
└─────────────────────────────────┘
```

---

### Implementation Methods

#### Method 1: Display Overlay (Simplest - MVP)
**How it works:**
- Create a transparent, non-interactive overlay window
- Apply color filters using composition effects
- Sits on top of all windows

**Pros:**
- Easy to implement
- Works on everything immediately
- No app-specific logic needed

**Cons:**
- Can't distinguish between images and UI
- May look inverted rather than natural
- Performance impact on games/videos

**Code Example (Windows - C#):**
```csharp
// Create overlay window
var overlay = new Window
{
    WindowStyle = WindowStyle.None,
    AllowsTransparency = true,
    Background = new SolidColorBrush(Colors.Black),
    Topmost = true,
    // Set to screen dimensions
};

// Apply color matrix effect
var effect = new ColorMatrixEffect
{
    // Invert colors while preserving some hues
    Matrix = InvertMatrix
};
overlay.Effect = effect;
```

---

#### Method 2: Graphics Hook (Advanced - Best Quality)
**How it works:**
- Hook into DirectX/OpenGL/Metal rendering
- Intercept rendering calls
- Modify colors before display

**Pros:**
- High quality results
- Can distinguish UI from content
- Per-app customization possible

**Cons:**
- Very complex to implement
- May trigger anti-cheat in games
- Requires kernel-level access on some systems

**Technical Requirements:**
- Windows: DirectX hook (D3D9/D3D11/D3D12)
- macOS: Metal framework hooks
- Linux: X11/Wayland compositor integration

---

#### Method 3: Hybrid Approach (Recommended)
**Combination strategy:**
1. Browser extension for web content
2. Display overlay for general apps
3. Smart detection to exclude media apps

**Benefits:**
- Best of both worlds
- Easier than full graphics hook
- Better results than pure overlay

---

## Feature Set

### Core Features (MVP)
- ✅ Force dark mode on all windows
- ✅ Browser extension for web pages
- ✅ Toggle on/off (global hotkey)
- ✅ Application whitelist/blacklist
- ✅ Custom color schemes
- ✅ Adjustable intensity

### Advanced Features (V2)
- 🎨 Multiple dark themes (OLED black, gray, blue tint)
- 📅 Schedule-based activation (auto-enable at night)
- 🎮 Game mode (disable for fullscreen apps)
- 📸 Screenshot exclusion (screenshots show original colors)
- 🔧 Per-app color profiles
- 🌐 Cloud sync settings across devices

### Pro Features (Monetization)
- 💼 Custom color palettes (unlimited)
- 🎨 Advanced color manipulation
- 📊 Eye strain tracking
- 🔄 Auto-updates
- 👥 Team/Enterprise licensing

---

## Development Roadmap

### Phase 1: MVP (2-3 months)
**Week 1-2:** Research & prototyping
- Study Dark Reader extension code
- Test overlay techniques on each OS
- Choose tech stack

**Week 3-6:** Browser Extension
- Build Chrome extension
- Implement core dark mode algorithm
- Test on popular websites
- Port to Firefox/Edge

**Week 7-10:** Desktop App (Overlay method)
- Build Electron shell
- Implement display overlay
- Add hotkey support
- Create settings UI

**Week 11-12:** Testing & Polish
- Beta testing
- Bug fixes
- Performance optimization

### Phase 2: Advanced Features (2-3 months)
- Graphics hook implementation (Windows first)
- Smart app detection
- Per-app profiles
- Advanced color customization

### Phase 3: Cross-platform (2 months)
- macOS native version
- Linux support
- Mobile versions (iOS/Android - limited)

---

## Technical Challenges & Solutions

### Challenge 1: Performance
**Problem:** Overlay or hooks can slow down system
**Solution:**
- Use hardware acceleration
- Implement smart caching
- Only process visible windows
- Exclude fullscreen games by default

### Challenge 2: Image/Video Preservation
**Problem:** Don't want to invert photos/videos
**Solution:**
- Browser extension: Exclude `<img>` and `<video>` tags
- Desktop: Detect media applications
- User-configurable exclusions

### Challenge 3: App Compatibility
**Problem:** Some apps may break or look bad
**Solution:**
- Maintain compatibility database
- Auto-detect problematic apps
- Easy whitelist toggle

### Challenge 4: Security/Permissions
**Problem:** Hooking graphics requires elevated permissions
**Solution:**
- Use overlay method first (no special permissions)
- Clear privacy policy
- Optional graphics hook for advanced users

---

## Monetization Strategy

### Free Tier
- Basic dark mode for browsers
- Desktop app with overlay method
- 3 custom color themes
- Ads in settings panel (subtle)

### Pro Tier ($4.99/month or $39.99/year)
- Ad-free
- Advanced graphics hook method
- Unlimited custom themes
- Per-app color profiles
- Priority support
- Cloud sync

### Enterprise Tier ($99/year per user)
- Centralized management
- Deploy across organization
- Custom branding
- Eye strain analytics
- Priority support

---

## Technology Stack Summary

### Browser Extension
- Language: TypeScript
- Build: Webpack/Vite
- Framework: Vanilla JS or Preact (lightweight)
- APIs: WebExtensions API, Storage API, Tabs API

### Desktop App
- Framework: Electron (cross-platform MVP)
- Frontend: React + Tailwind CSS
- Backend: Node.js
- Native modules: node-ffi-napi (for OS APIs)

### Future Native Versions
- Windows: C++ or C#/.NET
- macOS: Swift
- Linux: C++ with Qt

### Backend Services (Optional)
- Settings sync: Firebase or Supabase
- Analytics: Mixpanel
- Payments: Stripe

---

## Competitive Analysis

### Existing Solutions
1. **Dark Reader** (Browser only)
   - Pros: Excellent for web
   - Cons: Doesn't work on desktop apps

2. **Windows Dark Mode** (Built-in)
   - Pros: Native, fast
   - Cons: Apps must support it

3. **f.lux** (Blue light filter)
   - Pros: Proven overlay tech
   - Cons: Not true dark mode

4. **Night Shift** (macOS/iOS)
   - Similar to f.lux

### Our Advantage
- **Universal:** Works everywhere (web + desktop)
- **Smart:** Preserves images/videos
- **Customizable:** Per-app settings
- **Cross-platform:** One solution for all devices

---

## Next Steps

1. **Build Proof of Concept**
   - Simple browser extension
   - Basic overlay app for Windows

2. **User Testing**
   - Share with beta users
   - Gather feedback

3. **Iterate**
   - Improve algorithm
   - Add requested features

4. **Launch**
   - Marketing campaign
   - App stores (Chrome Web Store, Microsoft Store, etc.)

---

## Estimated Costs

### Development (DIY)
- Time: 6-12 months (full-time)
- Cost: $0 (your time)

### Development (Team)
- 2 developers × 6 months × $8k/month = $96k
- Designer × 2 months × $6k/month = $12k
- **Total: ~$110k**

### Operational (Monthly)
- Cloud hosting: $50-200
- CDN: $20-100
- Payment processing: 2.9% of revenue
- Support tools: $50

---

## Legal Considerations

1. **Privacy Policy:** Data collection disclosure
2. **Terms of Service:** Usage guidelines
3. **Accessibility:** Ensure WCAG compliance
4. **Anti-cheat:** Disclaimer for gaming (may be detected)
5. **Licensing:** Open source vs proprietary

---

## Success Metrics

### User Acquisition
- Downloads per month
- Active users
- Retention rate (30-day, 90-day)

### Engagement
- Average daily usage time
- Feature adoption rates
- Settings customization

### Revenue
- Free → Pro conversion rate
- Monthly recurring revenue (MRR)
- Customer lifetime value (LTV)

### Quality
- Bug reports per 1000 users
- App store ratings
- Net Promoter Score (NPS)

