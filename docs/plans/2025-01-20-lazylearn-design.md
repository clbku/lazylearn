# LazyLearn - Design Document

**Date:** 2025-01-20
**Status:** Approved
**Version:** 1.0

## Overview

LazyLearn is a passive English vocabulary learning application for macOS. Words are displayed via custom toast notifications at configurable intervals, allowing users to learn vocabulary without interrupting their workflow. The app runs in the background with a system tray icon for quick access.

## Goals

- **Passive Learning**: Learn vocabulary through spaced repetition without active study sessions
- **Flexible Modes**: Support both learning new words and reviewing known vocabulary
- **Hybrid Content**: Built-in vocabulary decks (TOEIC, IELTS) plus user-customizable words
- **Dual Scheduling**: Simple fixed intervals or advanced SM-2 spaced repetition algorithm

## Architecture

### App Structure

```
LazyLearn.app
├── LazyLearn (Swift main app)
│   ├── AppDelegate.swift          # Lifecycle management
│   ├── NotificationManager.swift  # Toast scheduling & display
│   ├── VocabularyService.swift    # Data layer (Core Data)
│   └── Views/
│       ├── MainWindow.swift        # Vocabulary management UI
│       └── SettingsView.swift      # Config: timing, mode, etc.
├── LazyLearnMenuBar (Helper)
│   └── MenuBarController.swift     # System tray icon & menu
└── Models/
    ├── Vocabulary.swift            # Word, meaning, example, deck
    └── Schedule.swift              # Timing config (fixed/SM-2)
```

### Tech Stack

- **SwiftUI**: Main UI - modern, concise, native feel
- **AppKit**: Menu bar app - mature, reliable system integration
- **Core Data**: Storage - native, lightweight, iCloud sync ready
- **UserNotifications**: System notifications - native, no complex permissions
- **Combine**: Reactive patterns - clean data flow

### Process Architecture

Single-process design with background scheduler:

1. User boots Mac → App launches (hidden via LSUIElement)
2. Menu bar icon appears → NotificationManager reads config
3. Timer triggers → VocabularyService.fetchNextWord()
4. NotificationManager shows custom toast window
5. User clicks action → Update word status
6. Schedule next notification based on mode

## Core Components

### 1. NotificationManager

Responsible for toast scheduling and display.

**Key Methods:**
- `scheduleNextWord(mode: ScheduleMode)`: Schedule based on config
- `showWordToast(_ word: Vocabulary)`: Display custom window
- `dismissToast()`: Close current toast

**Scheduling Modes:**
- **Fixed Interval**: Simple timer every X minutes
- **Spaced Repetition**: SM-2 algorithm with review intervals based on ease factor

### 2. VocabularyService

Data layer for vocabulary CRUD operations.

**Key Methods:**
- `fetchNextWord(mode: LearningMode) -> Vocabulary?`: Get next word to display
- `addWord(_ word: Vocabulary)`: Add new vocabulary
- `updateWordStatus(_ id: UUID, status: LearningStatus)`: Update learning state
- `builtInDecks() -> [Deck]`: Return built-in vocabulary decks
- `userDecks() -> [Deck]`: Return user-created decks

### 3. MenuBarController

System tray integration.

**Features:**
- Always-visible menu bar icon
- Quick actions: Next Word, Pause, Settings, Quit
- Popup with today's progress

### 4. ToastManager

Custom window lifecycle management.

**Key Methods:**
- `showToast(word: Vocabulary)`: Display custom SwiftUI window
- `dismissToast()`: Close with animation
- Auto-dismiss after 15 seconds

## Data Model

### Core Data Schema

```swift
// Vocabulary Entity
Vocabulary {
    id: UUID
    term: String              // English word
    meaning: String           // Vietnamese meaning
    example: String           // Example sentence
    pronunciation: String?    // IPA or audio URL
    deck: Deck                // Relationship
    status: LearningStatus
    createdAt: Date
    nextReviewAt: Date?

    // SM-2 Algorithm fields
    easeFactor: Double
    interval: Int
    repetitionCount: Int
}

// Deck Entity
Deck {
    id: UUID
    name: String
    isBuiltIn: Bool
    words: Set<Vocabulary>    // Relationship
    createdAt: Date
}
```

### Learning Status Enum

```swift
enum LearningStatus {
    case new           // Never seen
    case learning      // In progress
    case review        // Due for review
    case mastered      // Fully learned
}
```

### SM-2 Algorithm

Spaced repetition calculation:

1. **Correct response** (quality ≥ 3):
   - Increment repetition count
   - Calculate interval: 1d → 6d → previous × ease factor
   - Update next review date

2. **Incorrect response** (quality < 3):
   - Reset repetition count to 0
   - Set interval to 1
   - Reduce ease factor

3. **Ease factor update**:
   - EF' = EF + (0.1 - (5 - q) × (0.08 + (5 - q) × 0.02))
   - Minimum bound: 1.3

## UI Design

### Custom Toast View

SwiftUI window with:

- **Word display**: Large text, pronunciation button
- **Meaning**: Secondary text color
- **Example sentence**: Italic formatting
- **Action buttons**: Known, Learning, Skip
- **Background**: `.ultraThinMaterial` (macOS blur effect)
- **Positioning**: Top-right of active screen
- **Auto-dismiss**: 15 seconds

### MainWindow

Vocabulary management interface:

- **Sidebar**: Deck list with built-in indicators
- **Main content**: Word table with search
- **Toolbar**: Add, Import, Export buttons
- **Minimum size**: 700×400

### SettingsView

Configuration interface with tabs:

1. **Schedule Tab**:
   - Schedule mode picker (Fixed/SM-2)
   - Interval slider (5-120 minutes)
   - Learning mode (New/Review/Mixed)
   - Auto-play pronunciation toggle
   - Pause toggle

2. **Decks Tab**:
   - Deck list with built-in labels
   - Active deck selection
   - Create custom deck button

3. **Statistics Tab**:
   - Total words, Mastered, Learning, New counts
   - Weekly progress chart

## Error Handling

### Error Types

```swift
enum LazyLearnError {
    case notificationPermissionDenied
    case vocabularyNotFound(UUID)
    case deckCorrupted(String)
    case importFailed(String)
    case audioPlaybackFailed(URL)
}
```

### Strategy

- **Graceful degradation**: Never crash, fall back to safe defaults
- **User alerts**: Critical errors show NSAlert with context
- **Permission handling**: Guide users to System Settings when needed
- **Logging**: Console logging for debugging

## Testing

### Unit Tests

- VocabularyService CRUD operations
- SM-2 algorithm calculations
- Interval scheduling logic
- Error handling paths

### UI Tests

- Menu bar icon existence
- Adding words through UI
- Toast appearance and interaction
- Settings navigation

## Implementation Roadmap

### Phase 1: Foundation (Week 1)

- Xcode project setup
- Core Data model
- VocabularyService implementation
- MenuBarController basic functionality

### Phase 2: Toast System (Week 2)

- CustomToastView in SwiftUI
- ToastManager window lifecycle
- Fixed interval scheduling
- SM-2 algorithm
- Permission handling

### Phase 3: Main App UI (Week 3)

- MainWindow with deck browser
- Word list with search
- SettingsView with all tabs
- Import/Export functionality

### Phase 4: Polish & Launch (Week 4)

- Pronunciation playback
- Comprehensive test suite
- Performance profiling
- Code signing & notarization
- Documentation

## Success Criteria

- User can learn vocabulary without opening the main app
- Toast notifications are non-intrusive but visible
- SM-2 algorithm effectively schedules reviews
- Built-in decks provide immediate value
- Custom words allow personalization
- Battery impact is minimal

## Future Enhancements

- iCloud sync across devices
- Vocabulary import from Anki/Quizlet
- Community deck sharing
- Voice recognition for pronunciation practice
- Widget support
- iOS companion app
