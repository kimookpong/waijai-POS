# Restaurant Management System (Tablet-First) – Design Specification

## Overview

This document defines the UI/UX design context for a production-grade Restaurant Management System optimized for tablet devices (iPad / Android tablets). The system includes POS, Kitchen Display (KDS), Inventory, and Management features with offline-first and real-time capabilities.

---

## 1. Design Principles

- Tablet-first (NOT mobile-first)
- Touch-first interaction (no hover dependency)
- Fast operation (≤ 3 taps per core action)
- High readability in busy environments
- Error prevention over error handling
- Offline-first behavior
- Real-time synchronization awareness

---

## 2. Target Users

### 2.1 Staff (POS)

- Takes orders
- Manages tables
- Handles payments

### 2.2 Kitchen Staff (KDS)

- Prepares food
- Tracks order status

### 2.3 Manager / Owner

- Oversees operations
- Manages menu, inventory, reports

---

## 3. Environment Constraints

- Loud, high-pressure environment
- Fast-paced interaction
- Limited attention span
- Possible unstable internet
- Touch-only usage

---

## 4. Layout System

- Grid: 12-column
- Margin: 16–24px
- Minimum touch target: 44px
- Spacing: ≥ 8px between elements
- Orientation: Landscape only

---

## 5. Design System

### 5.1 Color Roles

| Type    | Color Meaning     |
| ------- | ----------------- |
| Primary | Main actions      |
| Success | Completed actions |
| Warning | Pending / delay   |
| Danger  | Errors / cancel   |

---

### 5.2 Table Status Colors

| Status       | Color  |
| ------------ | ------ |
| Available    | Gray   |
| Occupied     | Blue   |
| Waiting Food | Orange |
| Served       | Green  |
| Billing      | Purple |

---

### 5.3 Kitchen Status Colors

| Status    | Color  |
| --------- | ------ |
| New       | Blue   |
| Preparing | Orange |
| Done      | Green  |
| Cancelled | Red    |

---

### 5.4 Typography

- Headline: 20–28px
- Body: 16–18px
- Kitchen Display: ≥ 24px

---

## 6. Core Components

- Button (Primary / Secondary / Danger)
- Table Card
- Menu Item Card
- Order Summary Panel
- Status Badge
- Bottom Action Bar
- Modal (confirmation)
- Toast Notification

---

## 7. Navigation Structure

### POS Flow

Table View → Order Screen → Payment

### Kitchen Flow

Kitchen Board (Single Screen)

### Manager Flow

Dashboard → Menu → Inventory → Settings

---

## 8. Screen Specifications

---

### 8.1 Table View (POS Home)

#### Layout

- Grid-based table cards
- Top bar:
  - Branch name
  - User
  - Shift info
- Bottom bar:
  - Add table
  - Refresh

#### Table Card Content

- Table number
- Customer count
- Total amount
- Open duration

#### Interaction

- Tap → Open order
- Long press → Quick actions:
  - Move table
  - Close table

---

### 8.2 Order Screen

#### Layout (Split View)

- Left: Menu categories + items
- Right: Order summary

#### Features

- Add/remove items
- Modifier selection
- Notes per item

#### Bottom Action Bar

- Send to kitchen
- Move table
- Merge/split bill
- Payment

#### UX Rules

- Instant feedback on item add
- No confirmation for normal actions
- Confirmation required for:
  - Cancel order
  - Clear order

---

### 8.3 Payment Screen

#### Layout

- Order summary
- Payment methods

#### Features

- Split bill
- Partial payment
- Tip (optional)

#### Actions

- Confirm payment
- Print receipt

---

### 8.4 Kitchen Display (KDS)

#### Layout

Kanban board:

New | Preparing | Done

#### Order Card

- Table number
- Item list (large text)
- Time elapsed
- Notes

#### Interaction

- Tap → Mark done
- Drag → Change status

#### UI Rules

- Large fonts
- High contrast colors
- Minimal scrolling

---

### 8.5 Inventory Screen

#### Layout

- List view of ingredients
- Stock levels

#### Features

- Adjust stock
- Low stock alerts

---

## 9. Offline UX Design

### Indicators

- Offline icon
- “Pending sync” label

### Behavior

- Actions succeed immediately (optimistic UI)
- Sync occurs in background
- No technical exposure to user

---

## 10. Error Handling

### Scenarios

- Network failure
- Payment failure
- Sync issues

### Patterns

- Toast notifications
- Retry button
- Non-blocking UI

---

## 11. Feature Toggle UX

### Behavior

- Disabled features:
  - Hidden completely OR
  - Disabled with explanation

### Examples

- No inventory → hide inventory tab
- No split bill → hide split option

---

## 12. Micro Interactions

- Add item → scale animation
- Success → green highlight
- Error → shake animation

---

## 13. Performance UX

- Skeleton loading
- Instant UI feedback
- Optimistic updates

---

## 14. Accessibility

- High contrast colors
- Large readable fonts
- Touch-friendly spacing

---

## 15. PWA-Specific UX

### Requirements

- Installable (standalone mode)
- Works offline
- Fast load (< 3s)

### States to Design

- Offline mode
- Sync pending
- Sync success
- Sync failure

---

## 16. Device Modes

- POS Mode
- Kitchen Mode
- Manager Mode

Each mode should:

- Load only relevant UI
- Hide unrelated features
- Optimize layout for role

---

## 17. Interaction Rules (Critical)

1. No deep navigation (> 2 levels)
2. Always visible primary actions
3. Avoid modal overuse
4. Prevent accidental destructive actions
5. Maintain consistent layout across screens

---

## 18. Design Output Requirements

Each screen must include:

- Default state
- Loading state
- Empty state
- Error state
- Offline state

---

## 19. Design Goals Summary

- Speed over aesthetics
- Clarity over density
- Reliability over flexibility
- Simplicity under pressure

---

## 20. Notes for Implementation

- Design must map directly to component-based frontend
- Avoid complex animations
- Ensure consistent state handling (online/offline)
- Support real-time updates without UI flicker
