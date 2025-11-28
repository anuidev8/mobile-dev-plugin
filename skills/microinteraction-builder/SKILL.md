<!-- skills/microinteraction-builder/SKILL.md -->
---
name: microinteraction-builder
description: Create smooth 60fps microinteractions for mobile UI using React Native Reanimated, Skia, and Moti
allowed_tools: Write, Edit, Read, Bash
---

# Microinteraction Builder Skill

## Animation Libraries for React Native

### Primary Libraries (Choose based on complexity):
1. **React Native Reanimated 3** - High-performance animations on UI thread (60 FPS)
2. **Moti** - Built on Reanimated with simpler API, great for declarative animations
3. **React Native Skia** - GPU-accelerated rendering for complex canvas animations
4. **Lottie React Native** - After Effects animations in JSON format

### Companion Libraries:
- **React Native Gesture Handler** - Touch gestures and interactions
- **React Native Haptic Feedback** - Tactile feedback for iOS/Android

## Instructions
1. Analyze component requirements and choose library:
   - Simple animations (fade, scale, translate) → Moti
   - Complex gestures (drag, swipe, pinch) → Reanimated + Gesture Handler
   - Canvas/custom drawing animations → Skia + Reanimated
   - Designer-created animations → Lottie
2. Install required packages via npm/yarn
3. Implement gesture handlers with React Native Gesture Handler
4. Add haptic feedback using React Native Haptic Feedback
5. Ensure 60fps performance on both iOS and Android
6. Test animations with reduced motion accessibility settings

## Best Practices
- Always use worklets for Reanimated (runs on UI thread)
- Avoid JavaScript bridge for animations
- Implement `useReducedMotion` hook for accessibility
- Use `withSpring` and `withTiming` from Reanimated for natural motion
- Batch Skia operations for better GPU performance
- Add loading states and error boundaries
- Test on physical devices (both iOS and Android)

## Example Setup Commands
```bash
# Reanimated + Gesture Handler
npx expo install react-native-reanimated react-native-gesture-handler

# Moti (includes Reanimated)
npx expo install moti

# Skia
npx expo install @shopify/react-native-skia

# Lottie
npx expo install lottie-react-native

# Haptic Feedback
npx expo install expo-haptics
```