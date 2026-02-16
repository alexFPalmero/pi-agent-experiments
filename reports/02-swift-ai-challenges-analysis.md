# Report 2: Why Less Powerful Models Struggle with Swift

## The Problem

Swift is uniquely challenging for AI code generation compared to languages like Python or JavaScript:

1. **Training data scarcity**: Significantly less Swift code exists in public repositories compared to JavaScript, Python, or TypeScript.
2. **Rapid evolution**: Swift's concurrency model, Observation framework, and SwiftUI navigation have all changed fundamentally in the last 2-3 years. Most training data is outdated.
3. **Platform coupling**: Swift code depends heavily on Apple's frameworks, which have closed-source implementations and platform-specific behavior.
4. **Strict type system**: Swift's type system catches errors that would pass silently in dynamic languages, making LLM hallucinations immediately visible.

---

## Documented Failure Modes

### Category 1: Outdated Patterns (Most Common)

Models default to patterns from their training data, which is typically 2+ years old:

| What Models Generate | What They Should Generate | Since |
|---|---|---|
| `ObservableObject` + `@Published` | `@Observable` macro | iOS 17 (2023) |
| `@StateObject` / `@ObservedObject` | `@State` with `@Observable` | iOS 17 (2023) |
| `@EnvironmentObject` | `@Environment` with `@Observable` | iOS 17 (2023) |
| `NavigationView` | `NavigationStack` | iOS 16 (2022) |
| Completion handlers | `async/await` | iOS 15 (2021) |
| `DispatchQueue.main.async` | `@MainActor` | iOS 15 (2021) |
| `Timer.scheduledTimer` | `Task.sleep` / Clock API | iOS 16 (2022) |
| XCTest (`XCTestCase`) | Swift Testing (`@Test`, `#expect`) | Xcode 16 (2024) |
| `#available(iOS 13, *)` checks | Modern deployment targets | Outdated |

### Category 2: Hallucinated APIs

Models invent methods, properties, and initializers that do not exist:

- Constructors with wrong parameter names or types
- Properties that exist on a different type (e.g., `buffer.floatChannelData` on a type that lacks it)
- Swift Testing methods that do not exist
- Nearly 20% of package recommendations point to non-existent libraries

### Category 3: Type System Errors

- Float/Double conversion mismatches (one model produced 50 errors immediately)
- Invalid multi-assignment syntax (`var a, b, c: Float = 0.0` is not valid Swift)
- Missing `import` statements (`import Combine`, `import SwiftUI`, etc.)
- Wrong generic constraint syntax

### Category 4: Concurrency Mistakes

- Blocking the main thread with synchronous operations
- Using `DispatchSemaphore` or `DispatchGroup` to wait on async work (deadlock risk)
- Misusing actors (stateless actors, split isolation)
- Ignoring `Sendable` requirements
- Overusing `Task.detached` instead of `nonisolated` functions
- Using `MainActor.run` instead of applying `@MainActor` isolation

### Category 5: Platform Confusion

- Using iOS-only APIs in macOS code (e.g., `AVAudioSession` on macOS)
- Mixing UIKit and SwiftUI patterns incorrectly
- Wrong `#available` checks

### Category 6: Architectural Gaps

- Placeholder comments instead of implementations ("// TODO: implement")
- No dependency injection
- No testing strategy
- Massive view bodies instead of extracted components

---

## What Developers Actually Do

Experienced Swift developers use **preamble prompts** to steer AI models:

> "Use Swift 6, avoid using dispatch, use Observation, use NavigationStack, use Swift Testing, use async/await instead of completion handlers."

This is exactly what a SKILL.md automates -- it injects the right context without the developer needing to remember every directive.

---

## The SKILL.md Opportunity

A well-crafted Swift SKILL.md can dramatically improve output quality by:

1. **Correcting training data bias**: Explicitly stating which APIs are deprecated and what replaces them
2. **Preventing hallucinations**: Providing correct API signatures for commonly misused types
3. **Enforcing modern patterns**: Making async/await, @Observable, and NavigationStack the default
4. **Teaching nuances**: Concurrency pitfalls, capture list rules, Sendable requirements
5. **Setting guardrails**: "NEVER use X, ALWAYS use Y" rules that override stale training data

The key insight is that a SKILL.md does not need to teach Swift from scratch. It needs to **correct the specific ways models fail** and **update their knowledge to modern Swift**.
