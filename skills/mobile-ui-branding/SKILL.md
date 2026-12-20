# Mobile UI Branding — سكيل واجهات الموبايل والبراندنج

Owner order 2026-12-20. Essence distilled in own words from top-20 Android UI GitHub repos (inspected metadata/README level, stars+licence recorded 2026-12-20; no code copied or run). GPL repos: essence only, never copy code.

## Top 20 repos inspected
```
material-components/material-components-android | 17515★ | Apache-2.0 | [MAINTENANCE MODE] Modular and customizable Material Design UI components for Android
nickbutcher/plaid | 16143★ | Apache-2.0 | An Android app which provides design news & inspiration as well as being an example of implementing 
Gurupreet/ComposeCookBook | 6900★ | MIT | A Collection on all Jetpack compose UI elements, Layouts, Widgets and Demo screens to see it's poten
airbnb/Showkase | 2324★ | Apache-2.0 | 🔦 Showkase is an annotation-processor based Android library that helps you organize, discover, searc
callstack/react-native-paper | 14519★ | MIT | Material Design for React Native (Android & iOS)
akveo/react-native-ui-kitten | 10669★ | MIT | React Native UI library built on the Eva Design System: 30+ themeable, accessible components for iOS
mikepenz/MaterialDrawer | 11650★ | Apache-2.0 | The flexible, easy to use, all in one drawer library for your Android project. Now brand new with ma
Hamza417/Inure | 2046★ | GPL-3.0 | An elegant and beautiful premium Android app manager with Root and Shizuku support, a built-in termi
CRED-CLUB/synth-android | 1031★ | Apache-2.0 | Synth is CRED's inbuilt library for using Neumorphic components in your app.
gabriel-TheCode/AestheticDialogs | 631★ | Apache-2.0 | 📱 An Android Library built with Jetpack Compose for 💫 fluid, 😍 beautiful, 🎨 custom Dialogs.
Zomato/sushi-ui-android | 111★ | Apache-2.0 | Sushi Design System - UI Kit for Android apps
Decathlon/vitamin-android | 87★ | Apache-2.0 | Decathlon Design System UI components for Android applications
wanteddev/montage-android | 45★ | MIT | 🎨 Wanted Android Design System - Montage
Trendyol/komposto | 43★ | Apache-2.0 | Android design system built with Jetpack Compose. 20+ reusable UI components with design tokens, RTL
gabrieldrn/carbon-compose | 336★ | Apache-2.0 | IBM's Carbon design system implementation in Compose Multiplatform
vipulasri/JetInstagram | 841★ | Apache-2.0 | JetInstagram is an Instagram UI clone app built with Jetpack Compose.
CuriousNikhil/neumorphic-compose | 471★ | Apache-2.0 | Neumorphism UI on Android with Jetpack Compose.
SimformSolutionsPvtLtd/SSComposeCookBook | 726★ | MIT | A Collection of major Jetpack compose UI components which are commonly used.🎉🔝👌
MindorksOpenSource/Jetpack-Compose-Android-Examples | 527★ | Apache-2.0 | Learn Jetpack Compose for Android by Examples. Learn how to use Jetpack Compose for Android App Deve
florent37/Shrine-MaterialDesign2 | 220★ | Apache-2.0 | implementation of Material Design 2 Shrine project
```
Essence per family: Material Components/Plaid = token-driven components + motion; ComposeCookBook/SSCompose/Mindorks = component catalogue by example; Showkase = discoverable component gallery; Paper/UI Kitten/Eva = themeable accessible systems; Sushi/Vitamin/Montage/Komposto/Carbon = corporate design-system tokens+RTL; Inure = premium dark polish; Synth/Neumorphic = soft-shadow restraint; AestheticDialogs = fluid dialog motion; JetInstagram = feed clone fidelity; Shrine = brand-forward commerce layout; MaterialDrawer = navigation patterns.

## Best 100 tips (branding + mobile UI)
1. One brand color owns the screen; everything else neutral
2. Logo mark works at 24px monochrome
3. Name says the job in two words
4. App icon: one shape, no text, readable at 48px
5. Brand voice: one sentence tone guide
6. Signature motion: one branded transition
7. Signature sound/haptic on success
8. Dark and light both branded, not inverted
9. Splash = logo on brand color, under 1s
10. Empty states carry brand illustration style
11. Error copy in brand voice, never raw codes
12. Store screenshots show outcome first
13. Consistent corner radius = brand fingerprint
14. One display font + one text font max
15. Arabic font with real weights (Cairo/Tajawal)
16. Numbers font tabular for scoreboards
17. Brand gradient used once per screen max
18. Share card auto-branded with logo+result
19. Watermark-free but recognizable layout
20. Brand tokens named semantically, not by hex
21. Thumb zone: primary action bottom third
22. Touch targets 48dp minimum, 56dp primary
23. 8dp spacing grid, no random gaps
24. One primary action per screen
25. Score/hero number dominates hierarchy
26. Safe areas: notch, gesture bar, keyboard
27. RTL mirrored layout, icons flip logically
28. Content max-width on tablets, centered
29. Cards: one idea, one action
30. Bottom nav max 5, labels always
31. FAB only for the single creation action
32. Lists: 56-72dp rows, dividers hairline
33. Sticky header collapses on scroll
34. Skeleton screens, never spinners alone
35. Pull-to-refresh only where data refreshes
36. Progressive disclosure: advanced in drawer
37. Forms: one column, labels above fields
38. Inline validation, error under field
39. Keyboard type matches input
40. Autofill and paste allowed everywhere
41. Contrast 4.5:1 text, 3:1 large/UI
42. Color never sole carrier of meaning
43. Semantic colors: success/warn/error/info
44. Dynamic color optional, brand fixed option
45. Type scale 12/14/16/20/24/32/48
46. Line height 1.4-1.6 Arabic
47. Letter-spacing 0 for Arabic, never split letters
48. Headlines short, verbs first
49. Numbers LTR inside RTL text
50.  tabular figures prevent score jitter
51. Weight contrast over size contrast
52. Max 3 text colors per screen
53. Disabled state 38% opacity + no shadow
54. Focus ring visible for accessibility
55. Elevation: tonal before shadow (Material3)
56. Borders 1dp, low contrast
57. Gradient direction consistent app-wide
58. Charts: direct labels, no legend hunt
59. Icons: one family, one stroke weight
60. Icon+label for unfamiliar actions
61. Motion 150-300ms, ease-out enter
62. Shared-element for hero transitions
63. Haptic tick on count, double on milestone
64. Sound optional, off by default in public
65. Loading under 300ms: no indicator
66. Success animation under 600ms
67. Error shake max once, subtle
68. Reduced-motion setting respected
69. Pull physics match platform
70. Ripple/press state instant <100ms
71. Optimistic UI with rollback message
72. Undo instead of confirm dialogs
73. Toast: one line, action optional
74. Badge counts capped 99+
75. Live region announces score changes
76. Sensor state always visible (live/paused)
77. Calibration flow guided with visuals
78. Sensitivity slider with live preview
79. Session timer pauses with app background
80. Keep screen awake during active session
81. TalkBack/VoiceOver labels on all controls
82. Font scaling to 200% without clipping
83. Landscape usable or locked with reason
84. Offline-first: core works no network
85. Data persists across kill/restart
86. Share result as image + text
87. Onboarding max 3 screens, skippable
88. Permission asked in context, with why
89. Privacy: sensor data stays on device
90. Crash-free: guard sensor absence
91. Battery: throttle sensor when idle
92. Test 360x640 and 390x844 and tablet
93. Test Arabic RTL + English LTR
94. Test dark/light + font scale
95. Screenshot tests for hero screens
96. Component catalogue (Showkase-style)
97. Design tokens single source of truth
98. Version design system, changelog
99. Measure: time-to-first-action
100. Ship MVP, iterate from real use

## Gates
- Hero number readable at arm's length; primary action in thumb zone; 48dp targets.
- Arabic RTL words-only shaping, tabular numbers, contrast AA.
- Sensor/permission states explicit; offline core; reduced-motion respected.
- Screenshot proof 390x844 + 360x640, dark+light, console=0.
