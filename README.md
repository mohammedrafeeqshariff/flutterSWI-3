# 📱 From Figma to Flutter: Building a Responsive & Consistent UI for FlexiFit

## Case Study: *“The App That Looked Perfect, But Only on One Phone”*

At **FlexiFit**, our fitness tracking app initially looked flawless in Figma and performed perfectly on a Pixel 7. However, once users tried the app on smaller iPhones and larger tablets, critical layout issues appeared—overlapping elements, excessive spacing, and poor usability.

This README explains **how we translated a static Figma design into a fully responsive Flutter UI**, while preserving **visual consistency, responsiveness, and accessibility** across devices.

---

## 🚨 The Core Problem: Static Design Meets Dynamic Reality

### What went wrong with the initial approach?
Our early Flutter implementation closely followed Figma’s **fixed pixel values**, which caused problems:

- ❌ Fixed widths/heights broke layouts on smaller screens
- ❌ Spacing felt cramped on phones and too loose on tablets
- ❌ Touch targets became inconsistent across devices
- ❌ Platform differences (iOS vs Android) were ignored

**Key lesson:**  
> A design that works at one resolution is not a design — it’s a screenshot.

---

## 🎯 Design Goal

Preserve the **intent** of the Figma design while ensuring:

- ✅ Visual consistency across screen sizes
- ✅ Responsive layouts that adapt naturally
- ✅ Usability and accessibility on all devices

We followed the **Design Triangle**:
**Consistency · Responsiveness · Accessibility**

---

## 🛠️ Flutter Strategy: Making the UI Adaptive

### 1️⃣ Layout Structure: From Fixed Pixels to Flexible Systems

#### ❌ What we avoided
```dart
Container(
  width: 360,
  height: 56,
)
