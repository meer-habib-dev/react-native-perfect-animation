---
name: react-native-perfect-animation
description: >-
  Production-grade React Native / Reanimated animation performance on Fabric (New Architecture).
  Covers the Margelo×Discord shadow-tree pipeline, animated props registry bloat, layout vs
  non-layout props, Reanimated feature flags, and coding patterns that keep animations at 60fps.
version: 1.0.0
license: MIT
references:
  - https://blog.margelo.com/margelo-discord-react-native-performance
  - https://reactnative.dev/architecture/render-pipeline
  - https://docs.swmansion.com/react-native-reanimated/docs/guides/feature-flags
---

# React Native — perfect animation (Reanimated + Fabric)

Use this skill when implementing or debugging **janky animations** on **React Native New Architecture (Fabric)**, especially with **Reanimated** shared values, `useAnimatedStyle`, lists, and navigation transitions.

Primary source: [How Margelo Helped Discord Improve React Native's New Architecture Performance](https://blog.margelo.com/margelo-discord-react-native-performance).

---

## Mental model (what actually runs the animation)

None of `useSharedValue`, `useAnimatedStyle`, or `withTiming` *alone* “drives” the loop. The driver is assigning to a shared value (`.value =`), which schedules work on the **UI runtime** (a separate JS runtime on the UI thread, via worklets).

Rough pipeline every frame:

1. **`useSharedValue`** → creates a **mutable** (often on RN JS thread first; writes are scheduled to UI runtime).
2. **`.value = withTiming(...)`** → not a synchronous JS write; work is handed to the **UI runtime**.
3. **`valueSetter` / animation object** → advances with Reanimated’s **UI-thread `requestAnimationFrame`** (Choreographer / CADisplayLink), not RN’s JS `requestAnimationFrame`.
4. **`useAnimatedStyle`** → registers a **mapper**: “when these shared values change, recompute style.”
5. **`createAnimatedComponent` / Animated.View** → registers **view descriptors** (native tag + shadow node): “send updates to these mounted views.”
6. Updates batch to **`global._updateProps`** (JSI into C++) → **`animatedPropsRegistry`** → flushed in **`performOperations()`**.

If this mental model is wrong in your head (e.g. you assume `.value =` is instant on JS), you will mis-debug “why is this slow?”

---

## Fabric shadow tree (why animation touches so much C++)

- Each host component has a **Shadow Node** under a **Root Shadow Node** → the **Shadow Tree**.
- Fabric ShadowNodes are **immutable**: you don’t mutate in place; you **clone** affected nodes and **commit** a new revision.
- Reanimated applies animated props via **`shadowTree.commit(...)`** with **`mountSynchronously: true`** (unlike typical React commits, which may mount asynchronously).
- React state updates also go through **`shadowTree.commit`** (`completeRoot` → `completeSurface`). Reanimated must stay consistent with React’s view of props.

**Critical insight:** Reanimated maintains an **animated props registry**. On **every** animation flush *and* on **React commits**, work may need to **merge animated state** with the tree. A **commit hook** reapplies latest animated props so React doesn’t “win” with stale values (e.g. animated `backgroundColor` snapping back).

---

## The real bottleneck (Discord / Margelo)

The expensive operation is not “JavaScript is slow” — it is often **`cloneShadowTreeWithNewProps`**: a recursive walk that **clones shadow nodes** for everything that must receive merged props.

**Registry bloat scenario (very common in real apps):**

- Screen has **many** components that ever used `useAnimatedStyle` (list rows, chips, idle enter animations, etc.).
- Those nodes stay in the **animated props registry** until unmounted / reconciled — even when **not animating**.
- You animate **one** small thing (e.g. nav bell). Reanimated may still **traverse/clone work proportional to all registered animated nodes**, not just the one moving piece.

Result: **one opacity tween** can still correlate with **large shadow-tree cloning** → dropped frames (“2006 PowerPoint” feel).

**Second cost:** committing for some prop changes can trigger **layout passes** (especially around text/inputs). Doing a layout pass **every frame** for props that **don’t affect layout** (e.g. opacity) is wasted work. There is a **fast path** for non-layout UI updates, but it has **correctness tradeoffs** (see feature flags below).

---

## Reanimated feature flags (upstream fix summary)

Margelo’s Discord fix was essentially: **sync settled animation state back to React** so the shadow tree and React agree, then **evict idle nodes from the animated props registry early**. That restored smoothness and allowed safer fast paths.

Always **measure before/after** on target devices.

| Flag | Role |
|------|------|
| **`FORCE_REACT_RENDER_FOR_SETTLED_ANIMATIONS`** | After animations settle, sync props back to React and **clean registry entries** — addresses the main “clone hundreds of nodes for one tween” issue. **On by default since Reanimated v4.3.0** (verify your version). |
| **`ANDROID_SYNCHRONOUSLY_UPDATE_UI_PROPS`** / **`IOS_SYNCHRONOUSLY_UPDATE_UI_PROPS`** | **Fast path**: update **non-layout** props on the UI thread without going through full shadow commit where applicable. Can interact badly with systems that assume shadow tree is sole source of truth; **pairing with settled-animation sync** makes it viable for many apps. |

Docs: [Reanimated feature flags](https://docs.swmansion.com/react-native-reanimated/docs/guides/feature-flags).

**Practical note:** The article references removal of an earlier problematic fast path ([reanimated#7014](https://github.com/software-mansion/react-native-reanimated/pull/7014)) due to **Pressable / touch correctness** — favor **correctness first**, then enable fast paths when your RN/Reanimated versions and flags align.

---

## Coding rules (app-level — keep animations “cheap”)

1. **Minimize animated surface area**  
   Prefer **one** animated wrapper per row instead of many nested `useAnimatedStyle` leaves. Avoid “everything is `Animated.View` just in case.”

2. **Tear down animated subtrees**  
   When lists virtualise, ensure **unmounted** rows actually unmount animated components so they **leave the registry**. Don’t keep 500 invisible animated nodes mounted.

3. **Don’t animate layout props unless you need to**  
   Animating **width/height/padding/position** forces layout-related work. Prefer **transform** + **opacity** when possible; use **Layout Animations** / dedicated APIs where they fit, but be mindful of the same shadow commit costs on Fabric.

4. **Be careful combining heavy React re-renders with constant Reanimated updates**  
   Frequent React commits + busy registry = more **commit hook** + **clone** work. Stabilize props, memoize, reduce unnecessary parent state updates during gestures.

5. **Settled state should match React**  
   If you turn off or fight **`FORCE_REACT_RENDER_FOR_SETTLED_ANIMATIONS`**, you increase risk of **stale React props** fighting animated props and can **increase** how much Reanimated must reconcile on every React commit.

6. **Profile like production**  
   Test **low-end Android** with New Arch on. Jank often appears only when the shadow tree is large or the registry is full.

---

## Debugging checklist

- **Reanimated + RN versions** — Are feature flags available and defaults what you think?
- **Count of mounted `useAnimatedStyle` components** on the active screen — could hundreds be idle?
- **Are you animating layout-affecting props at 60fps?**
- **Does jank correlate with React state updates** (list data refresh, theme, navigation) while animations run?
- **Pressable / hit testing** — if enabling synchronous UI prop updates, verify taps and overlapping gestures.

---

## Future direction (ecosystem)

React Native **0.85+** introduces work toward a **shared animation backend** (collaboration Meta + Software Mansion). Reanimated is expected to **move toward** that implementation over time — stay current on RN and Reanimated release notes when polishing animation performance.

Announcement: [React Native 0.85 — new animation backend](https://reactnative.dev/blog/2026/04/07/react-native-0.85#new-animation-backend).

---

## When to read the long-form article

Read the Margelo post when you need **source-level** explanations (mapper, `performOperations`, `cloneShadowTreeWithNewProps`, commit hook diagram, and why **opacity became expensive** in pathological cases).

---

## One-line summary

**On Fabric, smooth Reanimated animation is as much about shadow-tree cloning and registry size as it is about JS thread FPS — keep the animated props registry small, let settled animations sync to React, and use platform fast paths only when your stack and QA say they’re safe.**
