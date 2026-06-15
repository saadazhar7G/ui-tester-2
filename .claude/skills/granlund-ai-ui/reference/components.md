# Granlund AI UI Components

Use these patterns after reading [design-system.md](design-system.md).

## Logo Chip

The logo image comes from the bundled skill asset copied to `public/Granlund_logo_vertical_RGB.png`.

```tsx
function LogoChip({ serviceName }: { serviceName: string }) {
  return (
    <div
      className="glass-nested"
      style={{
        borderRadius: 999,
        padding: "5px 12px 5px 8px",
        display: "flex",
        alignItems: "center",
        gap: 8,
        minHeight: 34,
      }}
    >
      <img
        src="/Granlund_logo_vertical_RGB.png"
        alt="Granlund"
        style={{ width: 30, height: "auto", display: "block" }}
      />
      <span style={{ fontSize: 12, fontWeight: 600, color: "var(--granlund-green)" }}>
        {serviceName}
      </span>
    </div>
  );
}
```

## Header

```tsx
function AppHeader({ serviceName, actions }: { serviceName: string; actions?: React.ReactNode }) {
  return (
    <header
      style={{
        position: "sticky",
        top: 0,
        zIndex: 20,
        display: "flex",
        alignItems: "center",
        justifyContent: "space-between",
        gap: 16,
        padding: "12px 24px",
        background: "rgba(255,255,255,0.56)",
        backdropFilter: "blur(20px)",
        WebkitBackdropFilter: "blur(20px)",
        borderBottom: "1px solid rgba(255,255,255,0.72)",
      }}
    >
      <LogoChip serviceName={serviceName} />
      <div style={{ display: "flex", alignItems: "center", gap: 8 }}>{actions}</div>
    </header>
  );
}
```

## Buttons

Use icons from Lucide when a familiar symbol exists.

```tsx
import { motion } from "motion/react";

const SPRING = [0.34, 1.56, 0.64, 1] as const;

const buttonStyles = {
  green: {
    background: "linear-gradient(160deg, #00a05a 0%, #006b3c 64%)",
    boxShadow: "0 4px 18px rgba(0,107,60,0.30)",
    color: "white",
    border: "none",
  },
  orange: {
    background: "linear-gradient(160deg, #f07030 0%, #e85d04 64%)",
    boxShadow: "0 4px 18px rgba(232,93,4,0.30)",
    color: "white",
    border: "none",
  },
  ghost: {
    background: "rgba(255,255,255,0.58)",
    backdropFilter: "blur(18px)",
    WebkitBackdropFilter: "blur(18px)",
    border: "1px solid rgba(255,255,255,0.80)",
    boxShadow: "0 2px 8px rgba(0,0,0,0.06)",
    color: "var(--text-primary)",
  },
};

function GlassButton({
  variant = "ghost",
  children,
  onClick,
  disabled,
}: {
  variant?: "green" | "orange" | "ghost";
  children: React.ReactNode;
  onClick?: () => void;
  disabled?: boolean;
}) {
  return (
    <motion.button
      onClick={onClick}
      disabled={disabled}
      style={{
        ...buttonStyles[variant],
        borderRadius: 8,
        padding: "10px 16px",
        fontSize: 12,
        fontWeight: 500,
        letterSpacing: 0,
        minHeight: 36,
        cursor: disabled ? "not-allowed" : "pointer",
        opacity: disabled ? 0.5 : 1,
      }}
      whileHover={!disabled ? { scale: 1.02 } : undefined}
      whileTap={!disabled ? { scale: 0.98 } : undefined}
      transition={{ duration: 0.18, ease: SPRING }}
    >
      {children}
    </motion.button>
  );
}
```

## Status Badges

```tsx
const confidenceColor = (value: number) => {
  if (value >= 0.85) return "var(--granlund-green)";
  if (value >= 0.6) return "var(--granlund-orange)";
  return "var(--status-error)";
};
```

```tsx
function StatusBadge({ label, color }: { label: string; color: string }) {
  return (
    <span
      style={{
        display: "inline-flex",
        alignItems: "center",
        minHeight: 20,
        padding: "2px 7px",
        borderRadius: 999,
        fontSize: 10,
        fontWeight: 600,
        color,
        background: "color-mix(in srgb, currentColor 10%, transparent)",
        border: "1px solid color-mix(in srgb, currentColor 18%, transparent)",
      }}
    >
      {label}
    </span>
  );
}
```

## Row States

| State | Background | Border |
|-------|------------|--------|
| Default | `rgba(255,255,255,0.56)` | `rgba(255,255,255,0.76)` |
| Warning | `rgba(232,93,4,0.06)` | `rgba(232,93,4,0.22)` |
| Error | `rgba(220,38,38,0.05)` | `rgba(220,38,38,0.20)` |
| Approved | `rgba(0,107,60,0.06)` | `rgba(0,107,60,0.20)` |
| Selected | `rgba(0,107,60,0.08)` | `rgba(0,107,60,0.34)` |

Rows should use `border-radius: 8px`, stable padding, and no layout shift on hover.