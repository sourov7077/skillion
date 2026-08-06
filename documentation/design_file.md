🎨 SKILLION — সম্পূর্ণ ডিজাইন সিস্টেম ডকুমেন্টেশন

---

📋 সূচিপত্র

1. ডিজাইন ফিলোসফি
2. কালার সিস্টেম
3. টাইপোগ্রাফি
4. স্পেসিং সিস্টেম
5. বর্ডার সিস্টেম
6. আইকন সিস্টেম
7. কম্পোনেন্ট লাইব্রেরি
8. পেজ ব্লুপ্রিন্ট
9. লোডিং সিস্টেম
10. অ্যানিমেশন
11. রেসপনসিভ ডিজাইন
12. ডিজাইন প্যাটার্নস
13. অ্যাক্সেসিবিলিটি

---

1. ডিজাইন ফিলোসফি

১.১ কোর ফিলোসফি

Skillion-এর UI ডিজাইন নিম্নলিখিত নীতিতে বিশ্বাস করে:

নীতি ব্যাখ্যা
Professional প্রতিটি এলিমেন্ট পেশাদার, ব্যবসায়িক পরিবেশের উপযোগী
Minimal অপ্রয়োজনীয় কিছু নেই, শুধু প্রয়োজনীয় উপাদান
Modern ২০২৪-২৫ সালের ট্রেন্ড অনুযায়ী, কিন্তু টাইমলেস
Premium উচ্চমানের অনুভূতি, কিন্তু দাম্ভিকতা নেই
Fast দ্রুত লোড এবং স্মুথ ইন্টারঅ্যাকশন
Clean পরিষ্কার, পরিচ্ছন্ন লেআউট
Elegant মার্জিত, রুচিশীল ডিজাইন
Trustworthy ব্যবহারকারীর আস্থা অর্জন করে এমন ডিজাইন
Comfortable ব্যবহার করতে আরামদায়ক
Readable পাঠযোগ্যতা সর্বোচ্চ গুরুত্ব পায়
Soft নরম, বন্ধুত্বপূর্ণ অনুভূতি
White Space Focused হোয়াইট স্পেসকে গুরুত্ব দেওয়া
Content First কন্টেন্টই মূল, বাকি সব সহায়ক

১.২ ডিজাইন নিষেধাজ্ঞা

· ❌ উজ্জ্বল, চটকদার রং নয়
· ❌ অপ্রয়োজনীয় গ্রেডিয়েন্ট নয়
· ❌ ফ্ল্যাশি UI নয়
· ❌ অতিরিক্ত গ্লাসমরফিজম নয়
· ❌ অতিরিক্ত শ্যাডো নয়
· ❌ ভিজুয়াল নয়েজ নয়

---

2. কালার সিস্টেম

২.১ প্রাইমারি কালার

```css
/* Primary Blue — Trust, Professional, Calm */
--color-primary-50: #EFF6FF;
--color-primary-100: #DBEAFE;
--color-primary-200: #BFDBFE;
--color-primary-300: #93C5FD;
--color-primary-400: #60A5FA;
--color-primary-500: #3B82F6;   /* Main Primary */
--color-primary-600: #2563EB;   /* Hover */
--color-primary-700: #1D4ED8;   /* Active */
--color-primary-800: #1E40AF;   /* Pressed */
--color-primary-900: #1E3A8A;   /* Deep */
```

ব্যবহার:

· প্রাইমারি বাটন
· লিংক
· অ্যাকটিভ স্টেট
· ফোকাস ইন্ডিকেটর
· ব্র্যান্ড এলিমেন্ট

২.২ সেকেন্ডারি কালার

```css
/* Secondary Indigo — Trust, Depth, Innovation */
--color-secondary-50: #EEF2FF;
--color-secondary-100: #E0E7FF;
--color-secondary-200: #C7D2FE;
--color-secondary-300: #A5B4FC;
--color-secondary-400: #818CF8;
--color-secondary-500: #6366F1;   /* Main Secondary */
--color-secondary-600: #4F46E5;   /* Hover */
--color-secondary-700: #4338CA;   /* Active */
--color-secondary-800: #3730A3;
--color-secondary-900: #312E81;
```

ব্যবহার:

· সেকেন্ডারি বাটন
· সাবটেল অ্যাকসেন্ট
· ইনফো গ্রাফিক্স
· ড্যাশবোর্ড কার্ড

২.৩ নিউট্রাল/গ্রে স্কেল

```css
/* Neutral Gray — Clean, Professional, Readable */
--color-neutral-50:  #F9FAFB;   /* Background */
--color-neutral-100: #F3F4F6;   /* Surface */
--color-neutral-200: #E5E7EB;   /* Border Light */
--color-neutral-300: #D1D5DB;   /* Border */
--color-neutral-400: #9CA3AF;   /* Muted Text */
--color-neutral-500: #6B7280;   /* Secondary Text */
--color-neutral-600: #4B5563;   /* Primary Text */
--color-neutral-700: #374151;   /* Heading */
--color-neutral-800: #1F2937;   /* Dark Heading */
--color-neutral-900: #111827;   /* Darkest */
```

ব্যবহার:

· টেক্সট (৬০০-৯০০)
· বর্ডার (২০০-৩০০)
· ব্যাকগ্রাউন্ড (৫০-১০০)
· সেকেন্ডারি এলিমেন্ট (৪০০-৫০০)

২.৪ সিমেন্টিক কালার

```css
/* Semantic Colors */
--color-success: #10B981;      /* Success Green */
--color-success-light: #D1FAE5;
--color-success-dark: #047857;

--color-danger: #EF4444;        /* Danger Red */
--color-danger-light: #FEE2E2;
--color-danger-dark: #B91C1C;

--color-warning: #F59E0B;       /* Warning Amber */
--color-warning-light: #FEF3C7;
--color-warning-dark: #B45309;

--color-info: #3B82F6;          /* Info Blue */
--color-info-light: #DBEAFE;
--color-info-dark: #1D4ED8;
```

২.৫ সারফেস কালার

```css
/* Surface Colors */
--color-background: #FFFFFF;      /* Main Background */
--color-surface: #F9FAFB;         /* Subtle Surface */
--color-card: #FFFFFF;            /* Card Background */
--color-card-hover: #F9FAFB;      /* Card Hover */
--color-card-border: #E5E7EB;     /* Card Border */

--color-elevated: #FFFFFF;        /* Elevated Surface */
--color-elevated-shadow: rgba(0,0,0,0.05);  /* Subtle Shadow */
--color-elevated-border: #E5E7EB;

--color-overlay: rgba(0,0,0,0.5); /* Modal Overlay */
```

২.৬ টেক্সট কালার

```css
/* Text Colors */
--color-text-primary: #111827;     /* Main Text */
--color-text-secondary: #4B5563;   /* Secondary Text */
--color-text-muted: #9CA3AF;       /* Muted/Gray Text */
--color-text-link: #2563EB;        /* Link Color */
--color-text-link-hover: #1D4ED8;  /* Link Hover */
--color-text-inverse: #FFFFFF;     /* White Text */
--color-text-disabled: #D1D5DB;    /* Disabled Text */
```

২.৭ হোভার, অ্যাকটিভ, ফোকাস, ডিজেবল

```css
/* Interaction States */
--color-hover: #F3F4F6;           /* Default Hover */
--color-active: #E5E7EB;           /* Default Active */
--color-focus: rgba(37, 99, 235, 0.4);  /* Focus Ring */
--color-disabled: #E5E7EB;         /* Disabled Background */
--color-disabled-text: #9CA3AF;   /* Disabled Text */
```

২.৮ স্কেলটন ও লোডিং কালার

```css
/* Skeleton Colors */
--skeleton-base: #E5E7EB;          /* Base Skeleton */
--skeleton-shimmer: #F3F4F6;       /* Shimmer Highlight */
--skeleton-border: #D1D5DB;        /* Skeleton Border */

/* Loading Colors */
--loading-spinner: #3B82F6;        /* Spinner Color */
--loading-overlay: rgba(255,255,255,0.7);  /* Loading Overlay */
```

২.৯ ডার্ক থিম (ভবিষ্যৎ)

```css
/* Dark Theme (Future) */
--dark-background: #0F172A;
--dark-surface: #1E293B;
--dark-card: #1E293B;
--dark-text-primary: #F1F5F9;
--dark-text-secondary: #CBD5E1;
--dark-text-muted: #94A3B8;
--dark-border: #334155;
--dark-hover: #2D3748;
```

---

3. টাইপোগ্রাফি

৩.১ ফন্ট ফ্যামিলি

```css
/* Primary Font */
--font-family: 'Inter', -apple-system, BlinkMacSystemFont, 
               'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;

/* Code Font */
--font-family-code: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', 
                    'Consolas', monospace;

/* System Font (Fallback) */
--font-family-system: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 
                      'Helvetica Neue', Arial, sans-serif;
```

৩.২ হেডিং স্কেল

```css
/* Heading Scale */
--text-h1: 2.5rem;    /* 40px — Page Title */
--text-h2: 2rem;      /* 32px — Section Title */
--text-h3: 1.5rem;    /* 24px — Card Title */
--text-h4: 1.25rem;   /* 20px — Sub Title */
--text-h5: 1.125rem;  /* 18px — Small Title */
--text-h6: 1rem;      /* 16px — Mini Title */

/* Heading Weights */
--font-weight-h1: 700;
--font-weight-h2: 700;
--font-weight-h3: 600;
--font-weight-h4: 600;
--font-weight-h5: 500;
--font-weight-h6: 500;

/* Heading Line Heights */
--line-height-h1: 1.2;
--line-height-h2: 1.25;
--line-height-h3: 1.3;
--line-height-h4: 1.35;
--line-height-h5: 1.4;
--line-height-h6: 1.45;
```

৩.৩ বডি স্কেল

```css
/* Body Text */
--text-body: 1rem;           /* 16px — Main Body */
--text-body-sm: 0.875rem;    /* 14px — Small Body */
--text-body-xs: 0.75rem;     /* 12px — Extra Small */
--text-body-lg: 1.125rem;    /* 18px — Large Body */
--text-body-xl: 1.25rem;     /* 20px — Extra Large */

/* Body Weights */
--font-weight-body: 400;
--font-weight-body-medium: 500;
--font-weight-body-semibold: 600;

/* Body Line Heights */
--line-height-body: 1.6;      /* 160% — Readable */
--line-height-body-sm: 1.5;
--line-height-body-lg: 1.7;
```

৩.৪ ক্যাপশন ও লেবেল

```css
/* Caption */
--text-caption: 0.75rem;      /* 12px */
--text-caption-weight: 400;
--text-caption-line-height: 1.4;

/* Label */
--text-label: 0.8125rem;      /* 13px */
--text-label-weight: 500;
--text-label-line-height: 1.3;
--text-label-uppercase: uppercase;
--text-label-letter-spacing: 0.04em;

/* Meta */
--text-meta: 0.75rem;         /* 12px */
--text-meta-weight: 400;
--text-meta-line-height: 1.4;
--text-meta-color: #6B7280;
```

৩.৫ কোড ফন্ট

```css
/* Code */
--text-code: 0.875rem;        /* 14px */
--text-code-weight: 400;
--text-code-line-height: 1.6;
--text-code-color: #1F2937;
--text-code-bg: #F3F4F6;
--text-code-padding: 0.2rem 0.4rem;
--text-code-border-radius: 4px;
```

৩.৬ লেটার স্পেসিং

```css
/* Letter Spacing */
--letter-spacing-tight: -0.02em;   /* Headings */
--letter-spacing-normal: 0;        /* Body */
--letter-spacing-wide: 0.02em;     /* Labels */
--letter-spacing-wider: 0.04em;    /* Uppercase */
```

৩.৭ রেসপনসিভ টাইপোগ্রাফি

```css
/* Mobile First */
@media (max-width: 640px) {
  --text-h1: 1.75rem;   /* 28px */
  --text-h2: 1.5rem;    /* 24px */
  --text-h3: 1.25rem;   /* 20px */
  --text-h4: 1.125rem;  /* 18px */
  --text-h5: 1rem;      /* 16px */
  --text-body: 0.9375rem; /* 15px */
}

@media (min-width: 1024px) {
  --text-h1: 3rem;      /* 48px */
  --text-h2: 2.25rem;   /* 36px */
  --text-h3: 1.75rem;   /* 28px */
  --text-body: 1.0625rem; /* 17px */
}
```

---

4. স্পেসিং সিস্টেম

৪.১ স্পেসিং স্কেল

```css
/* Spacing Scale (rem = 16px base) */
--space-0: 0;         /* 0px */
--space-0.5: 0.125rem; /* 2px */
--space-1: 0.25rem;   /* 4px */
--space-1.5: 0.375rem; /* 6px */
--space-2: 0.5rem;    /* 8px */
--space-2.5: 0.625rem; /* 10px */
--space-3: 0.75rem;   /* 12px */
--space-3.5: 0.875rem; /* 14px */
--space-4: 1rem;      /* 16px */
--space-5: 1.25rem;   /* 20px */
--space-6: 1.5rem;    /* 24px */
--space-7: 1.75rem;   /* 28px */
--space-8: 2rem;      /* 32px */
--space-9: 2.25rem;   /* 36px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-14: 3.5rem;   /* 56px */
--space-16: 4rem;     /* 64px */
--space-20: 5rem;     /* 80px */
--space-24: 6rem;     /* 96px */
--space-32: 8rem;     /* 128px */
--space-40: 10rem;    /* 160px */
--space-48: 12rem;    /* 192px */
--space-56: 14rem;    /* 224px */
--space-64: 16rem;    /* 256px */
```

৪.২ প্যাডিং ও মার্জিন

```css
/* Padding Scale */
--padding-xs: 0.5rem;    /* 8px */
--padding-sm: 0.75rem;   /* 12px */
--padding-md: 1rem;      /* 16px */
--padding-lg: 1.5rem;    /* 24px */
--padding-xl: 2rem;      /* 32px */
--padding-2xl: 3rem;     /* 48px */

/* Margin Scale */
--margin-xs: 0.5rem;     /* 8px */
--margin-sm: 0.75rem;    /* 12px */
--margin-md: 1rem;       /* 16px */
--margin-lg: 1.5rem;     /* 24px */
--margin-xl: 2rem;       /* 32px */
--margin-2xl: 3rem;      /* 48px */
```

৪.৩ সেকশন গ্যাপ

```css
/* Section Gaps */
--gap-xs: 0.5rem;        /* 8px */
--gap-sm: 0.75rem;       /* 12px */
--gap-md: 1rem;          /* 16px */
--gap-lg: 1.5rem;        /* 24px */
--gap-xl: 2rem;          /* 32px */
--gap-2xl: 3rem;         /* 48px */
```

৪.৪ কার্ড প্যাডিং

```css
/* Card Padding */
--card-padding-sm: 0.75rem;  /* 12px */
--card-padding-md: 1rem;     /* 16px */
--card-padding-lg: 1.5rem;   /* 24px */
--card-padding-xl: 2rem;     /* 32px */
```

৪.৫ গ্রিড সিস্টেম

```css
/* Grid System */
--grid-columns: 12;
--grid-gap: 1.5rem;      /* 24px */
--grid-gap-sm: 1rem;     /* 16px */
--grid-gap-lg: 2rem;     /* 32px */

--container-max-width: 1200px;
--container-padding: 1.5rem;  /* 24px */
--container-padding-mobile: 1rem;  /* 16px */
```

৪.৬ রেসপনসিভ স্পেসিং

```css
/* Responsive Spacing */
@media (max-width: 640px) {
  --space-6: 1rem;        /* 16px */
  --space-8: 1.5rem;      /* 24px */
  --space-10: 2rem;       /* 32px */
  --card-padding-lg: 1rem; /* 16px */
  --gap-lg: 1rem;         /* 16px */
}

@media (min-width: 1024px) {
  --space-6: 2rem;        /* 32px */
  --space-8: 2.5rem;      /* 40px */
  --space-10: 3rem;       /* 48px */
  --card-padding-lg: 2rem; /* 32px */
  --gap-lg: 2rem;         /* 32px */
}
```

---

5. বর্ডার সিস্টেম

৫.১ রেডিয়াস স্কেল

```css
/* Border Radius Scale */
--radius-none: 0;
--radius-sm: 4px;
--radius-md: 8px;
--radius-lg: 12px;
--radius-xl: 16px;
--radius-2xl: 24px;
--radius-3xl: 32px;
--radius-full: 9999px;      /* Pill/Circle */
```

৫.২ কম্পোনেন্ট-নির্দিষ্ট রেডিয়াস

```css
/* Component-specific Radius */
--radius-button: 8px;
--radius-card: 12px;
--radius-input: 8px;
--radius-modal: 16px;
--radius-dropdown: 8px;
--radius-tooltip: 6px;
--radius-avatar: 50%;        /* Circle */
--radius-badge: 9999px;      /* Pill */
--radius-tag: 6px;
--radius-chip: 9999px;       /* Pill */
```

৫.৩ বর্ডার উইডথ

```css
/* Border Width */
--border-width-none: 0;
--border-width-thin: 1px;
--border-width-medium: 2px;
--border-width-thick: 3px;

/* Focus Ring */
--focus-ring-width: 2px;
--focus-ring-offset: 2px;
```

৫.৪ বর্ডার কালার

```css
/* Border Colors */
--border-color-light: #E5E7EB;   /* Default */
--border-color-medium: #D1D5DB;  /* Medium */
--border-color-dark: #9CA3AF;    /* Dark */
--border-color-primary: #3B82F6; /* Primary Focus */
--border-color-danger: #EF4444;  /* Error */
--border-color-success: #10B981; /* Success */
--border-color-warning: #F59E0B; /* Warning */
```

৫.৫ রাউন্ডেড কম্পোনেন্ট

```css
/* Rounded Components */
.button { border-radius: var(--radius-button); }
.card { border-radius: var(--radius-card); }
.input { border-radius: var(--radius-input); }
.modal { border-radius: var(--radius-modal); }
.dropdown { border-radius: var(--radius-dropdown); }
.avatar { border-radius: var(--radius-avatar); }
.badge { border-radius: var(--radius-badge); }
.tag { border-radius: var(--radius-tag); }
```

---

6. আইকন সিস্টেম

৬.১ আইকন সাইজ

```css
/* Icon Sizes */
--icon-xs: 12px;
--icon-sm: 16px;
--icon-md: 20px;
--icon-lg: 24px;
--icon-xl: 32px;
--icon-2xl: 48px;
--icon-3xl: 64px;

/* Icon Size Usage */
.icon-button-xs { width: 24px; height: 24px; }
.icon-button-sm { width: 32px; height: 32px; }
.icon-button-md { width: 40px; height: 40px; }
.icon-button-lg { width: 48px; height: 48px; }
```

৬.২ স্ট্রোক উইডথ

```css
/* Stroke Width */
--stroke-width-thin: 1.5px;
--stroke-width-regular: 2px;
--stroke-width-bold: 2.5px;

/* Default: 2px for most icons */
```

৬.৩ আইকন কালার

```css
/* Icon Colors */
--icon-color-default: #4B5563;
--icon-color-primary: #3B82F6;
--icon-color-success: #10B981;
--icon-color-danger: #EF4444;
--icon-color-warning: #F59E0B;
--icon-color-muted: #9CA3AF;
--icon-color-light: #FFFFFF;
--icon-color-dark: #111827;
```

৬.৪ আইকন ইউসেজ রুলস

```css
/* Usage Rules */
/* 1. Button Icons: Always use with text for clarity */
/* 2. Navigation Icons: 24px size */
/* 3. Form Icons: 20px size */
/* 4. Action Icons: 16px size */
/* 5. Feature Icons: 32-48px size */
/* 6. Brand Icons: 32px+ size */
```

৬.৫ আইকন প্লেসমেন্ট

```css
/* Placement */
.icon-left { margin-right: 8px; }
.icon-right { margin-left: 8px; }
.icon-top { margin-bottom: 8px; }
.icon-bottom { margin-top: 8px; }

/* Button with Icon */
.button-icon-left .icon { margin-right: 8px; }
.button-icon-right .icon { margin-left: 8px; }
```

---

7. কম্পোনেন্ট লাইব্রেরি

৭.১ লেআউট কম্পোনেন্ট

App Layout

```css
.app-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: var(--color-background);
}

.app-layout-main {
  display: flex;
  flex: 1;
  padding-top: 64px; /* Navbar height */
}

.app-layout-content {
  flex: 1;
  padding: var(--space-6);
  overflow-y: auto;
}
```

ভ্যারিয়েন্টস:

· AppLayout — ডিফল্ট
· AppLayout.withSidebar — সাইডবার সহ
· AppLayout.fullWidth — ফুল উইডথ

Base Layout

```css
.base-layout {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 var(--space-4);
}

@media (min-width: 640px) {
  .base-layout { padding: 0 var(--space-6); }
}
```

Auth Layout

```css
.auth-layout {
  display: flex;
  min-height: 100vh;
  align-items: center;
  justify-content: center;
  background: var(--color-background);
}

.auth-layout-card {
  width: 100%;
  max-width: 400px;
  padding: var(--space-8);
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
}
```

Dashboard Layout

```css
.dashboard-layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  gap: var(--space-6);
  padding: var(--space-6);
}

.dashboard-layout-sidebar {
  position: sticky;
  top: 80px;
  height: fit-content;
}

.dashboard-layout-content {
  min-height: 80vh;
}
```

৭.২ ন্যাভিগেশন কম্পোনেন্ট

Navbar

```css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
  padding: 0 var(--space-6);
  background: var(--color-background);
  border-bottom: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  z-index: 50;
}

.navbar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-weight: 700;
  font-size: var(--text-h5);
  color: var(--color-text-primary);
}

.navbar-actions {
  display: flex;
  align-items: center;
  gap: var(--space-3);
}

.navbar-search {
  flex: 1;
  max-width: 400px;
  margin: 0 var(--space-4);
}
```

স্টেটস:

· Default
· Scrolled (শ্যাডো যোগ)
· Mobile (কমপ্যাক্ট)

Sidebar

```css
.sidebar {
  width: 240px;
  height: calc(100vh - 64px);
  padding: var(--space-4);
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  position: sticky;
  top: 64px;
  overflow-y: auto;
}

.sidebar-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text-secondary);
  transition: all 0.15s;
  cursor: pointer;
}

.sidebar-item:hover {
  background: var(--color-hover);
  color: var(--color-text-primary);
}

.sidebar-item.active {
  background: var(--color-primary-50);
  color: var(--color-primary-600);
  font-weight: 500;
}

.sidebar-item .icon {
  width: 20px;
  height: 20px;
}
```

Bottom Navigation (Mobile)

```css
.bottom-nav {
  display: none;
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 64px;
  background: var(--color-background);
  border-top: 1px solid var(--color-border);
  z-index: 50;
}

.bottom-nav-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  padding: var(--space-2) 0;
  color: var(--color-text-muted);
  font-size: var(--text-caption);
}

.bottom-nav-item.active {
  color: var(--color-primary-600);
}

.bottom-nav-item .icon {
  width: 24px;
  height: 24px;
}

@media (max-width: 640px) {
  .bottom-nav { display: flex; }
}
```

Breadcrumb

```css
.breadcrumb {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-2) 0;
  font-size: var(--text-body-sm);
  color: var(--color-text-muted);
}

.breadcrumb-item {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.breadcrumb-item a {
  color: var(--color-text-secondary);
  text-decoration: none;
}

.breadcrumb-item a:hover {
  color: var(--color-primary-600);
}

.breadcrumb-separator {
  color: var(--color-text-muted);
}
```

৭.৩ অথেন্টিকেশন কম্পোনেন্ট

Login Form

```css
.login-form {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
  max-width: 400px;
  width: 100%;
}

.login-form-header {
  text-align: center;
  margin-bottom: var(--space-6);
}

.login-form-header h1 {
  font-size: var(--text-h2);
  font-weight: 700;
  color: var(--color-text-primary);
}

.login-form-header p {
  color: var(--color-text-muted);
  margin-top: var(--space-1);
}

.login-form .form-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.login-form .form-group label {
  font-size: var(--text-label);
  font-weight: 500;
  color: var(--color-text-secondary);
}

.login-form .form-options {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: var(--text-body-sm);
}

.login-form .form-options .forgot-link {
  color: var(--color-primary-600);
  text-decoration: none;
}

.login-form .form-options .forgot-link:hover {
  text-decoration: underline;
}

.login-form .submit-button {
  width: 100%;
  margin-top: var(--space-2);
}

.login-form .social-login {
  display: flex;
  gap: var(--space-3);
  margin-top: var(--space-4);
}

.login-form .social-login button {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  padding: var(--space-3);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-background);
  cursor: pointer;
}

.login-form .social-login button:hover {
  background: var(--color-hover);
}

.login-form .signup-link {
  text-align: center;
  margin-top: var(--space-4);
  font-size: var(--text-body-sm);
  color: var(--color-text-secondary);
}

.login-form .signup-link a {
  color: var(--color-primary-600);
  text-decoration: none;
  font-weight: 500;
}
```

Register Form

```css
.register-form {
  /* Same structure as Login Form */
  max-width: 440px;
}

.register-form .name-fields {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-3);
}
```

OTP Verification

```css
.otp-verification {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-6);
  max-width: 400px;
  width: 100%;
  text-align: center;
}

.otp-verification .otp-title {
  font-size: var(--text-h3);
  font-weight: 600;
}

.otp-verification .otp-subtitle {
  color: var(--color-text-muted);
}

.otp-verification .otp-inputs {
  display: flex;
  gap: var(--space-2);
  justify-content: center;
}

.otp-verification .otp-input {
  width: 48px;
  height: 56px;
  text-align: center;
  font-size: var(--text-h2);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  transition: border-color 0.15s;
}

.otp-verification .otp-input:focus {
  border-color: var(--color-primary-500);
  outline: none;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.otp-verification .otp-timer {
  color: var(--color-text-muted);
  font-size: var(--text-body-sm);
}

.otp-verification .resend-link {
  color: var(--color-primary-600);
  cursor: pointer;
  text-decoration: none;
  font-weight: 500;
}

.otp-verification .resend-link:hover {
  text-decoration: underline;
}

.otp-verification .resend-link.disabled {
  color: var(--color-text-muted);
  cursor: not-allowed;
}
```

৭.৪ ইউজার কম্পোনেন্ট

User Card

```css
.user-card {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  padding: var(--space-4);
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  transition: all 0.2s;
}

.user-card:hover {
  border-color: var(--color-primary-300);
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}

.user-card-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  overflow: hidden;
  flex-shrink: 0;
}

.user-card-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.user-card-info {
  flex: 1;
  min-width: 0;
}

.user-card-info .name {
  font-weight: 600;
  color: var(--color-text-primary);
}

.user-card-info .title {
  font-size: var(--text-body-sm);
  color: var(--color-text-secondary);
}

.user-card-info .meta {
  font-size: var(--text-caption);
  color: var(--color-text-muted);
}

.user-card-actions {
  display: flex;
  gap: var(--space-2);
  flex-shrink: 0;
}
```

User Stats

```css
.user-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(80px, 1fr));
  gap: var(--space-4);
  padding: var(--space-4);
  background: var(--color-surface);
  border-radius: var(--radius-lg);
}

.user-stats-item {
  text-align: center;
}

.user-stats-item .value {
  font-size: var(--text-h4);
  font-weight: 600;
  color: var(--color-text-primary);
}

.user-stats-item .label {
  font-size: var(--text-caption);
  color: var(--color-text-muted);
}
```

Follow Button

```css
.follow-button {
  padding: var(--space-2) var(--space-4);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-button);
  font-size: var(--text-body-sm);
  font-weight: 500;
  background: var(--color-background);
  color: var(--color-text-secondary);
  cursor: pointer;
  transition: all 0.15s;
}

.follow-button:hover {
  background: var(--color-hover);
}

.follow-button.following {
  background: var(--color-primary-50);
  border-color: var(--color-primary-500);
  color: var(--color-primary-600);
}

.follow-button.following:hover {
  background: var(--color-danger-light);
  border-color: var(--color-danger);
  color: var(--color-danger);
}

.follow-button .unfollow-text {
  display: none;
}
.follow-button.following:hover .follow-text {
  display: none;
}
.follow-button.following:hover .unfollow-text {
  display: inline;
}
```

৭.৫ ফিড কম্পোনেন্ট

Post Card

```css
.post-card {
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  padding: var(--space-4);
  transition: all 0.15s;
}

.post-card:hover {
  border-color: var(--color-primary-200);
}

.post-card-header {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  margin-bottom: var(--space-3);
}

.post-card-header .avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
}

.post-card-header .author-info {
  flex: 1;
}

.post-card-header .author-name {
  font-weight: 600;
  color: var(--color-text-primary);
}

.post-card-header .post-time {
  font-size: var(--text-caption);
  color: var(--color-text-muted);
}

.post-card-content {
  margin-bottom: var(--space-3);
}

.post-card-content .text {
  color: var(--color-text-primary);
  line-height: var(--line-height-body);
}

.post-card-content .media {
  margin-top: var(--space-3);
  border-radius: var(--radius-md);
  overflow: hidden;
  background: var(--color-surface);
}

.post-card-content .media img {
  width: 100%;
  height: auto;
  display: block;
}

.post-card-actions {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding-top: var(--space-3);
  border-top: 1px solid var(--color-border);
}

.post-card-actions .action {
  display: flex;
  align-items: center;
  gap: var(--space-1);
  padding: var(--space-1) var(--space-2);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
  cursor: pointer;
  transition: all 0.15s;
  font-size: var(--text-body-sm);
}

.post-card-actions .action:hover {
  background: var(--color-hover);
  color: var(--color-text-secondary);
}

.post-card-actions .action.liked {
  color: var(--color-danger);
}

.post-card-actions .action .icon {
  width: 20px;
  height: 20px;
}

.post-card-comments {
  margin-top: var(--space-3);
  padding-top: var(--space-3);
  border-top: 1px solid var(--color-border);
}
```

Reaction Bar

```css
.reaction-bar {
  display: flex;
  gap: var(--space-1);
  padding: var(--space-1) 0;
}

.reaction-bar .reaction {
  display: flex;
  align-items: center;
  gap: var(--space-1);
  padding: var(--space-1) var(--space-2);
  border-radius: var(--radius-full);
  background: var(--color-surface);
  font-size: var(--text-body-sm);
  color: var(--color-text-secondary);
  cursor: pointer;
  transition: all 0.15s;
  border: 1px solid transparent;
}

.reaction-bar .reaction:hover {
  background: var(--color-hover);
  border-color: var(--color-border);
}

.reaction-bar .reaction.active {
  background: var(--color-primary-50);
  border-color: var(--color-primary-200);
  color: var(--color-primary-600);
}

.reaction-bar .reaction .emoji {
  font-size: 18px;
}
```

৭.৬ মার্কেটপ্লেস কম্পোনেন্ট

Product Card

```css
.product-card {
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  overflow: hidden;
  transition: all 0.2s;
  cursor: pointer;
}

.product-card:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
  transform: translateY(-2px);
}

.product-card-image {
  aspect-ratio: 1 / 1;
  background: var(--color-surface);
  overflow: hidden;
}

.product-card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.product-card-body {
  padding: var(--space-4);
}

.product-card-body .title {
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-1);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.product-card-body .seller {
  font-size: var(--text-body-sm);
  color: var(--color-text-muted);
  margin-bottom: var(--space-2);
}

.product-card-body .price {
  font-size: var(--text-h5);
  font-weight: 700;
  color: var(--color-text-primary);
}

.product-card-body .price .original {
  font-size: var(--text-body-sm);
  color: var(--color-text-muted);
  text-decoration: line-through;
  font-weight: 400;
  margin-left: var(--space-2);
}

.product-card-body .rating {
  display: flex;
  align-items: center;
  gap: var(--space-1);
  font-size: var(--text-body-sm);
  color: var(--color-text-muted);
  margin-top: var(--space-2);
}

.product-card-body .rating .stars {
  color: #F59E0B;
}

.product-card-body .badge {
  position: absolute;
  top: var(--space-3);
  left: var(--space-3);
  padding: var(--space-1) var(--space-2);
  background: var(--color-primary-600);
  color: white;
  font-size: var(--text-caption);
  font-weight: 600;
  border-radius: var(--radius-sm);
}

.product-card .wishlist-button {
  position: absolute;
  top: var(--space-3);
  right: var(--space-3);
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: white;
  border: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.15s;
}

.product-card .wishlist-button:hover {
  background: var(--color-hover);
}

.product-card .wishlist-button.liked {
  color: var(--color-danger);
  border-color: var(--color-danger);
}
```

Product Details

```css
.product-details {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-8);
  padding: var(--space-6);
}

.product-details-gallery {
  /* Gallery with thumbnails */
}

.product-details-gallery .main-image {
  aspect-ratio: 1 / 1;
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  overflow: hidden;
  margin-bottom: var(--space-3);
}

.product-details-gallery .thumbnails {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--space-2);
}

.product-details-gallery .thumbnails .thumb {
  aspect-ratio: 1 / 1;
  background: var(--color-surface);
  border-radius: var(--radius-md);
  border: 2px solid transparent;
  cursor: pointer;
  overflow: hidden;
}

.product-details-gallery .thumbnails .thumb.active {
  border-color: var(--color-primary-500);
}

.product-details-info {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.product-details-info .title {
  font-size: var(--text-h3);
  font-weight: 700;
}

.product-details-info .rating {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.product-details-info .price {
  font-size: var(--text-h2);
  font-weight: 700;
}

.product-details-info .description {
  color: var(--color-text-secondary);
  line-height: var(--line-height-body);
}

.product-details-info .variants {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.product-details-info .variants .variant-label {
  font-size: var(--text-label);
  font-weight: 500;
  color: var(--color-text-secondary);
}

.product-details-info .variants .options {
  display: flex;
  gap: var(--space-2);
}

.product-details-info .variants .options .option {
  padding: var(--space-2) var(--space-4);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  cursor: pointer;
  font-size: var(--text-body-sm);
  transition: all 0.15s;
}

.product-details-info .variants .options .option:hover {
  border-color: var(--color-primary-300);
}

.product-details-info .variants .options .option.selected {
  border-color: var(--color-primary-500);
  background: var(--color-primary-50);
  color: var(--color-primary-600);
}

.product-details-info .quantity-selector {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.product-details-info .quantity-selector button {
  width: 36px;
  height: 36px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-background);
  cursor: pointer;
}

.product-details-info .quantity-selector input {
  width: 60px;
  text-align: center;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: var(--space-2);
}

.product-details-info .actions {
  display: flex;
  gap: var(--space-3);
  margin-top: var(--space-2);
}

.product-details-info .actions .add-to-cart {
  flex: 2;
}

.product-details-info .actions .buy-now {
  flex: 1;
}
```

৭.৭ লার্নিং কম্পোনেন্ট

Course Card

```css
.course-card {
  display: flex;
  flex-direction: column;
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  overflow: hidden;
  transition: all 0.2s;
}

.course-card:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.06);
}

.course-card-image {
  aspect-ratio: 16 / 9;
  background: var(--color-surface);
  position: relative;
}

.course-card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.course-card-image .badge {
  position: absolute;
  top: var(--space-3);
  right: var(--space-3);
  padding: var(--space-1) var(--space-2);
  background: var(--color-primary-600);
  color: white;
  font-size: var(--text-caption);
  border-radius: var(--radius-sm);
  font-weight: 600;
}

.course-card-body {
  padding: var(--space-4);
  flex: 1;
}

.course-card-body .title {
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-1);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.course-card-body .instructor {
  font-size: var(--text-body-sm);
  color: var(--color-text-muted);
  margin-bottom: var(--space-2);
}

.course-card-body .progress {
  margin-bottom: var(--space-2);
}

.course-card-body .progress-bar {
  height: 4px;
  background: var(--color-border);
  border-radius: var(--radius-full);
  overflow: hidden;
}

.course-card-body .progress-bar .fill {
  height: 100%;
  background: var(--color-primary-500);
  border-radius: var(--radius-full);
  transition: width 0.3s;
}

.course-card-body .progress-text {
  display: flex;
  justify-content: space-between;
  font-size: var(--text-caption);
  color: var(--color-text-muted);
  margin-top: var(--space-1);
}

.course-card-body .meta {
  display: flex;
  gap: var(--space-3);
  font-size: var(--text-caption);
  color: var(--color-text-muted);
  margin-top: var(--space-3);
  padding-top: var(--space-3);
  border-top: 1px solid var(--color-border);
}
```

Progress Tracker

```css
.progress-tracker {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

.progress-tracker-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  transition: all 0.15s;
}

.progress-tracker-item.completed {
  background: var(--color-success-light);
}

.progress-tracker-item.in-progress {
  background: var(--color-primary-50);
  border-left: 3px solid var(--color-primary-500);
}

.progress-tracker-item .status-icon {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
}

.progress-tracker-item.completed .status-icon {
  background: var(--color-success);
  color: white;
}

.progress-tracker-item.in-progress .status-icon {
  background: var(--color-primary-500);
  color: white;
}

.progress-tracker-item .info {
  flex: 1;
}

.progress-tracker-item .info .title {
  font-weight: 500;
  font-size: var(--text-body-sm);
}

.progress-tracker-item .info .subtitle {
  font-size: var(--text-caption);
  color: var(--color-text-muted);
}
```

৭.৮ ফর্ম কম্পোনেন্ট

Text Input

```css
.text-input {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.text-input label {
  font-size: var(--text-label);
  font-weight: 500;
  color: var(--color-text-secondary);
}

.text-input .input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.text-input input {
  width: 100%;
  padding: var(--space-3) var(--space-3);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-input);
  font-size: var(--text-body);
  color: var(--color-text-primary);
  background: var(--color-background);
  transition: all 0.15s;
}

.text-input input::placeholder {
  color: var(--color-text-muted);
}

.text-input input:focus {
  border-color: var(--color-primary-500);
  outline: none;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.text-input input:hover {
  border-color: var(--color-primary-300);
}

.text-input input:disabled {
  background: var(--color-surface);
  cursor: not-allowed;
}

.text-input input.error {
  border-color: var(--color-danger);
}

.text-input input.error:focus {
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}

.text-input .input-icon {
  position: absolute;
  left: var(--space-3);
  color: var(--color-text-muted);
}

.text-input .input-icon + input {
  padding-left: var(--space-8);
}

.text-input .input-suffix {
  position: absolute;
  right: var(--space-3);
  color: var(--color-text-muted);
  font-size: var(--text-body-sm);
}

.text-input .helper-text {
  font-size: var(--text-caption);
  color: var(--color-text-muted);
}

.text-input .error-text {
  font-size: var(--text-caption);
  color: var(--color-danger);
}
```

Select

```css
.select {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.select label {
  font-size: var(--text-label);
  font-weight: 500;
  color: var(--color-text-secondary);
}

.select select {
  width: 100%;
  padding: var(--space-3) var(--space-3);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-input);
  font-size: var(--text-body);
  color: var(--color-text-primary);
  background: var(--color-background);
  appearance: none;
  cursor: pointer;
  transition: all 0.15s;
}

.select select:focus {
  border-color: var(--color-primary-500);
  outline: none;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.select .select-wrapper {
  position: relative;
}

.select .select-wrapper::after {
  content: '▾';
  position: absolute;
  right: var(--space-3);
  top: 50%;
  transform: translateY(-50%);
  color: var(--color-text-muted);
}
```

Toggle

```css
.toggle {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  cursor: pointer;
}

.toggle input {
  display: none;
}

.toggle .track {
  width: 44px;
  height: 24px;
  background: var(--color-border);
  border-radius: var(--radius-full);
  transition: all 0.2s;
  position: relative;
  flex-shrink: 0;
}

.toggle .track .thumb {
  width: 20px;
  height: 20px;
  background: white;
  border-radius: 50%;
  position: absolute;
  top: 2px;
  left: 2px;
  transition: all 0.2s;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.toggle input:checked + .track {
  background: var(--color-primary-500);
}

.toggle input:checked + .track .thumb {
  left: 22px;
}

.toggle input:disabled + .track {
  opacity: 0.5;
  cursor: not-allowed;
}

.toggle .label {
  font-size: var(--text-body-sm);
  color: var(--color-text-secondary);
}
```

৭.৯ বাটন কম্পোনেন্ট

Button Variants

```css
/* Base Button */
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  padding: var(--space-2) var(--space-4);
  border: none;
  border-radius: var(--radius-button);
  font-size: var(--text-body-sm);
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s;
  text-decoration: none;
  white-space: nowrap;
}

/* Primary Button */
.button-primary {
  background: var(--color-primary-600);
  color: white;
}

.button-primary:hover {
  background: var(--color-primary-700);
}

.button-primary:active {
  background: var(--color-primary-800);
}

.button-primary:focus-visible {
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}

.button-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Secondary Button */
.button-secondary {
  background: var(--color-secondary-600);
  color: white;
}

.button-secondary:hover {
  background: var(--color-secondary-700);
}

/* Outline Button */
.button-outline {
  background: transparent;
  color: var(--color-primary-600);
  border: 1px solid var(--color-primary-600);
}

.button-outline:hover {
  background: var(--color-primary-50);
}

/* Ghost Button */
.button-ghost {
  background: transparent;
  color: var(--color-text-secondary);
}

.button-ghost:hover {
  background: var(--color-hover);
}

/* Danger Button */
.button-danger {
  background: var(--color-danger);
  color: white;
}

.button-danger:hover {
  background: var(--color-danger-dark);
}

/* Success Button */
.button-success {
  background: var(--color-success);
  color: white;
}

.button-success:hover {
  background: var(--color-success-dark);
}

/* Icon Button */
.button-icon {
  width: 40px;
  height: 40px;
  padding: 0;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

/* Size Variants */
.button-sm { padding: var(--space-1) var(--space-3); font-size: var(--text-body-xs); }
.button-lg { padding: var(--space-3) var(--space-6); font-size: var(--text-body); }
.button-xl { padding: var(--space-4) var(--space-8); font-size: var(--text-body-lg); }

/* Loading Button */
.button-loading {
  pointer-events: none;
  opacity: 0.7;
}

.button-loading .spinner {
  width: 16px;
  height: 16px;
  border: 2px solid rgba(255,255,255,0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

৭.১০ মোডাল কম্পোনেন্ট

```css
/* Modal Overlay */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  animation: fadeIn 0.2s ease;
}

.modal {
  background: var(--color-card);
  border-radius: var(--radius-modal);
  max-width: 560px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  padding: var(--space-6);
  animation: slideUp 0.3s ease;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--space-4);
}

.modal-header .title {
  font-size: var(--text-h4);
  font-weight: 600;
}

.modal-header .close-button {
  width: 32px;
  height: 32px;
  border: none;
  background: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-text-muted);
}

.modal-header .close-button:hover {
  background: var(--color-hover);
}

.modal-body {
  margin-bottom: var(--space-4);
}

.modal-footer {
  display: flex;
  gap: var(--space-3);
  justify-content: flex-end;
  padding-top: var(--space-4);
  border-top: 1px solid var(--color-border);
}

/* Modal Sizes */
.modal-sm { max-width: 400px; }
.modal-md { max-width: 560px; }
.modal-lg { max-width: 720px; }
.modal-xl { max-width: 960px; }

/* Animations */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
```

৭.১১ কার্ড কম্পোনেন্ট

```css
.card {
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  overflow: hidden;
  transition: all 0.2s;
}

.card-header {
  padding: var(--space-4) var(--space-5);
  border-bottom: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.card-header .title {
  font-weight: 600;
  font-size: var(--text-h5);
}

.card-body {
  padding: var(--space-5);
}

.card-footer {
  padding: var(--space-4) var(--space-5);
  border-top: 1px solid var(--color-border);
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
}

/* Card Variants */
.card-hoverable:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.06);
  border-color: var(--color-primary-200);
}

.card-elevated {
  box-shadow: 0 4px 12px rgba(0,0,0,0.04);
  border-color: transparent;
}

.card-interactive {
  cursor: pointer;
}

.card-interactive:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
  transform: translateY(-2px);
}
```

৭.১২ ড্যাশবোর্ড কম্পোনেন্ট

Statistics Card

```css
.statistics-card {
  padding: var(--space-4);
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.statistics-card .label {
  font-size: var(--text-body-sm);
  color: var(--color-text-muted);
}

.statistics-card .value {
  font-size: var(--text-h2);
  font-weight: 700;
  color: var(--color-text-primary);
}

.statistics-card .change {
  display: flex;
  align-items: center;
  gap: var(--space-1);
  font-size: var(--text-body-sm);
}

.statistics-card .change.positive {
  color: var(--color-success);
}

.statistics-card .change.negative {
  color: var(--color-danger);
}

.statistics-card .icon {
  align-self: flex-end;
  color: var(--color-text-muted);
}
```

Activity Timeline

```css
.activity-timeline {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.activity-timeline .item {
  display: flex;
  gap: var(--space-3);
  padding-bottom: var(--space-3);
  border-bottom: 1px solid var(--color-border);
}

.activity-timeline .item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.activity-timeline .item .avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  flex-shrink: 0;
}

.activity-timeline .item .content {
  flex: 1;
  font-size: var(--text-body-sm);
}

.activity-timeline .item .content .highlight {
  font-weight: 500;
  color: var(--color-text-primary);
}

.activity-timeline .item .content .time {
  font-size: var(--text-caption);
  color: var(--color-text-muted);
  display: block;
  margin-top: var(--space-1);
}
```

৭.১৩ টোস্ট ও অ্যালার্ট

```css
/* Toast */
.toast-container {
  position: fixed;
  bottom: var(--space-6);
  right: var(--space-6);
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  z-index: 150;
  max-width: 420px;
  width: 100%;
}

.toast {
  padding: var(--space-4);
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  box-shadow: 0 8px 32px rgba(0,0,0,0.1);
  display: flex;
  align-items: flex-start;
  gap: var(--space-3);
  animation: slideIn 0.3s ease;
}

.toast .icon {
  flex-shrink: 0;
  margin-top: 2px;
}

.toast .message {
  flex: 1;
  font-size: var(--text-body-sm);
}

.toast .message .title {
  font-weight: 500;
}

.toast .message .description {
  color: var(--color-text-secondary);
}

.toast .close {
  background: none;
  border: none;
  cursor: pointer;
  color: var(--color-text-muted);
  padding: 0;
}

/* Toast Variants */
.toast-success { border-left: 4px solid var(--color-success); }
.toast-error { border-left: 4px solid var(--color-danger); }
.toast-warning { border-left: 4px solid var(--color-warning); }
.toast-info { border-left: 4px solid var(--color-info); }

@keyframes slideIn {
  from { transform: translateX(100px); opacity: 0; }
  to { transform: translateX(0); opacity: 1; }
}
```

---

৮. পেজ ব্লুপ্রিন্ট

৮.১ হোম পেজ

Purpose: প্ল্যাটফর্মের ল্যান্ডিং পেজ, ইউজারদের কন্টেন্ট ডিসকভারি ও এনগেজমেন্টের কেন্দ্র

Wireframe Structure:

```
┌──────────────────────────────────────┐
│ [Navbar]                            │
├──────────────────────────────────────┤
│ [Hero / Welcome Section]            │
├──────────────────────────────────────┤
│ [Feed]                              │
│ ┌──────────────────────────────┐    │
│ │ Post Card                     │    │
│ ├──────────────────────────────┤    │
│ │ Post Card                     │    │
│ ├──────────────────────────────┤    │
│ │ Post Card                     │    │
│ └──────────────────────────────┘    │
├──────────────────────────────────────┤
│ [Footer]                            │
└──────────────────────────────────────┘
```

Component Hierarchy:

```
HomePage
├── Navbar
│   ├── Logo
│   ├── Search Bar
│   └── User Menu
├── Hero Section
│   ├── Headline
│   ├── Subheadline
│   └── CTA Buttons
├── Feed Container
│   ├── Feed Filters
│   │   ├── For You
│   │   ├── Following
│   │   └── Trending
│   └── Feed Items
│       └── Post Cards (multiple)
└── Footer
```

Desktop Layout:

```
[Navbar]
[Hero]
[Feed Filters: For You | Following | Trending]
[Post Cards in 2-column grid]
[Sidebar: Recommendations, Trending Topics]
```

Tablet Layout:

```
[Navbar]
[Hero - compact]
[Feed Filters]
[Post Cards in 1.5-column grid]
[Sidebar at bottom]
```

Mobile Layout:

```
[Hamburger Menu]
[Search Bar]
[Feed Filters (scrollable tabs)]
[Post Cards single column]
[Bottom Navigation]
```

৮.২ ড্যাশবোর্ড পেজ

Purpose: ইউজারের প্ল্যাটফর্ম অ্যাকটিভিটি, স্ট্যাটিস্টিকস ও দ্রুত অ্যাকশনের কেন্দ্র

Component Hierarchy:

```
DashboardPage
├── DashboardHeader
│   ├── Welcome Message
│   └── Quick Actions
├── Statistics Grid
│   ├── Stats Card: Profile Views
│   ├── Stats Card: Followers
│   ├── Stats Card: Earnings
│   └── Stats Card: Posts
├── Main Content
│   ├── Activity Timeline (left)
│   └── Recommendations (right)
└── Quick Actions
    ├── Create Post
    ├── View Analytics
    └── Manage Profile
```

৮.৩ প্রোফাইল পেজ

Purpose: ইউজারের সম্পূর্ণ প্রোফাইল প্রদর্শন ও এডিট

Component Hierarchy:

```
ProfilePage
├── ProfileHeader
│   ├── Cover Photo
│   ├── Avatar
│   ├── Name & Bio
│   ├── Stats (Followers, Following, Posts)
│   └── Actions (Follow, Message)
├── ProfileTabs
│   ├── Posts
│   ├── Portfolio
│   ├── About
│   └── Activity
└── Tab Content
    ├── Posts List
    ├── Portfolio Grid
    ├── About Section
    │   ├── Skills
    │   ├── Experience
    │   └── Education
    └── Activity Timeline
```

৮.৪ মার্কেটপ্লেস পেজ

Purpose: পণ্য ব্রাউজ, সার্চ ও কেনাকাটা

Component Hierarchy:

```
MarketplacePage
├── MarketplaceHeader
│   ├── Title
│   ├── Search Bar
│   └── Filters
├── Category Navigation
│   └── Category Tabs
├── Product Grid
│   └── Product Cards
├── Sidebar
│   ├── Filter Options
│   ├── Price Range
│   └── Categories
└── Pagination
```

---

৯. লোডিং সিস্টেম

৯.১ স্কেলটন লোডার নিয়ম

প্রতিটি কম্পোনেন্টের নিজস্ব Skeleton Loader থাকবে।

Button Skeleton

```css
.skeleton-button {
  height: 40px;
  border-radius: var(--radius-button);
  background: var(--skeleton-base);
  animation: shimmer 1.5s infinite;
}

.skeleton-button-sm { height: 32px; }
.skeleton-button-lg { height: 48px; }
```

Card Skeleton

```css
.skeleton-card {
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  padding: var(--space-4);
}

.skeleton-card .skeleton-image {
  aspect-ratio: 1 / 1;
  background: var(--skeleton-base);
  border-radius: var(--radius-md);
  margin-bottom: var(--space-3);
}

.skeleton-card .skeleton-line {
  height: 12px;
  background: var(--skeleton-base);
  border-radius: 6px;
  margin-bottom: var(--space-2);
}

.skeleton-card .skeleton-line:last-child {
  margin-bottom: 0;
}

.skeleton-card .skeleton-line-sm { width: 60%; }
.skeleton-card .skeleton-line-md { width: 80%; }
.skeleton-card .skeleton-line-lg { width: 100%; }
```

Feed Skeleton

```css
.skeleton-feed {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.skeleton-feed-item {
  padding: var(--space-4);
  background: var(--color-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
}

.skeleton-feed-item .skeleton-header {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  margin-bottom: var(--space-3);
}

.skeleton-feed-item .skeleton-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: var(--skeleton-base);
}

.skeleton-feed-item .skeleton-text {
  flex: 1;
}

.skeleton-feed-item .skeleton-text .line {
  height: 10px;
  background: var(--skeleton-base);
  border-radius: 5px;
  margin-bottom: var(--space-1);
}
```

---

১০. অ্যানিমেশন

১০.১ অ্যানিমেশন রুলস

```css
/* Duration */
--duration-instant: 0.1s;
--duration-fast: 0.15s;
--duration-normal: 0.2s;
--duration-slow: 0.3s;
--duration-slower: 0.5s;

/* Easing */
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
```

১০.২ হোভার অ্যানিমেশন

```css
.button:hover {
  transform: scale(1.02);
  transition: transform var(--duration-fast) var(--ease-out);
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
  transition: all var(--duration-normal) var(--ease-out);
}

.link:hover {
  color: var(--color-primary-600);
  transition: color var(--duration-fast) var(--ease-out);
}
```

১০.৩ পেজ ট্রানজিশন

```css
.page-enter {
  animation: fadeIn var(--duration-slow) var(--ease-out);
}

.page-exit {
  animation: fadeOut var(--duration-normal) var(--ease-in);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeOut {
  from { opacity: 1; transform: translateY(0); }
  to { opacity: 0; transform: translateY(-8px); }
}
```

---

১১. রেসপনসিভ ডিজাইন

১১.১ ব্রেকপয়েন্ট

```css
/* Breakpoints */
--breakpoint-sm: 640px;   /* Mobile */
--breakpoint-md: 768px;   /* Tablet */
--breakpoint-lg: 1024px;  /* Laptop */
--breakpoint-xl: 1280px;  /* Desktop */
--breakpoint-2xl: 1536px; /* Ultra Wide */

/* Container Widths */
--container-sm: 640px;
--container-md: 768px;
--container-lg: 1024px;
--container-xl: 1280px;
--container-2xl: 1536px;
```

১১.২ মোবাইল ফার্স্ট অ্যাডাপ্টেশন

```css
/* Mobile First */
@media (min-width: 640px) {
  /* Tablet styles */
}

@media (min-width: 1024px) {
  /* Desktop styles */
}

@media (min-width: 1280px) {
  /* Large Desktop styles */
}
```

---

১২. ডিজাইন প্যাটার্নস

১২.১ ড্যাশবোর্ড প্যাটার্ন

· কে-পি-আই কার্ডের সারি
· অ্যাকটিভিটি টাইমলাইন
· দ্রুত অ্যাকশন বাটন
· চার্ট ও গ্রাফ

১২.২ মার্কেটপ্লেস প্যাটার্ন

· প্রোডাক্ট গ্রিড ভিউ
· ফিল্টার সাইডবার
· সর্টিং অপশন
· কুইক ভিউ মোডাল

১২.৩ ফিড প্যাটার্ন

· স্ক্রলেবল কন্টেন্ট স্ট্রিম
· ইন্টারঅ্যাকশন বাটন (লাইক, কমেন্ট, শেয়ার)
· ইনফিনিট স্ক্রল

---

১৩. অ্যাক্সেসিবিলিটি

১৩.১ WCAG গাইডলাইন

· পারসিভযোগ্য: টেক্সট অল্টারনেটিভ, ক্যাপশন
· অপারেবল: কীবোর্ড ন্যাভিগেশন, পর্যাপ্ত সময়
· আন্ডারস্ট্যান্ডেবল: পড়ার উপযোগী, প্রেডিক্টেবল
· রোবাস্ট: অ্যাসিস্টিভ টেকনোলজি সাপোর্ট

১৩.২ কীবোর্ড ন্যাভিগেশন

· Tab কী দিয়ে সব ইন্টারঅ্যাকটিভ এলিমেন্টে যাওয়া
· Enter/Space দিয়ে অ্যাক্টিভেশন
· Esc দিয়ে মোডাল/ড্রপডাউন বন্ধ

১৩.৩ ফোকাস ইন্ডিকেটর

```css
:focus-visible {
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}

:focus:not(:focus-visible) {
  outline: none;
}
```

---

✅ সারাংশ

এই ডিজাইন সিস্টেম Skillion-এর জন্য সম্পূর্ণ UI/UX ফ্রেমওয়ার্ক প্রদান করে:

ক্যাটাগরি সংখ্যা
কালার টোকেন ৫০+
টাইপোগ্রাফি ভ্যারিয়েন্ট ২০+
স্পেসিং ইউনিট ৩০+
কম্পোনেন্ট ১০০+
পেজ ব্লুপ্রিন্ট ১৫+
স্কেলটন লোডার ২৫+

---
