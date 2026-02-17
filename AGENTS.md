# PROJECT KNOWLEDGE BASE

**Generated:** 2026-02-17
**Commit:** ed06f5e
**Branch:** main

## OVERVIEW
voxnote is a 100% open-source, Mac-native AI dictation app built with Swift/SwiftUI. Runs offline using WhisperKit (Core ML) for Apple Silicon optimization. Menu bar app with global hotkeys, transcription history, and optional AI enhancement.

## STRUCTURE
```
pindrop/
├── voxnote/                    # Main app bundle
│   ├── voxnoteApp.swift        # @main entry point
│   ├── AppCoordinator.swift    # Service orchestration
│   ├── Services/               # 28 service files (core logic)
│   │   └── Transcription/      # WhisperKit, Parakeet, TTS engines
│   ├── UI/                     # SwiftUI views
│   │   ├── Main/, Settings/, Onboarding/, Components/
│   │   └── Theme/
│   ├── Models/                 # SwiftData models
│   └── Utils/                  # Logger, Icons, AlertManager
├── voxnoteTests/               # XCTest suite (25 files)
├── voxnote.xcodeproj/         # Xcode project
├── justfile                    # Build automation (NOT Makefile)
├── BUILD.md                    # Build guide
└── README.md                   # Project overview
```

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| App entry | `voxnote/voxnoteApp.swift` | @main annotation |
| Service init | `voxnote/AppCoordinator.swift` | Orchestrates all services |
| Transcription | `voxnote/Services/Transcription/` | WhisperKit, Parakeet, SpeakerDiarization |
| Settings | `voxnote/Services/SettingsStore.swift` | AppStorage + Keychain |
| Hotkeys | `voxnote/Services/HotkeyManager.swift` | Global shortcuts |
| History | `voxnote/Services/HistoryStore.swift` | SwiftData persistence |
| Tests | `voxnoteTests/` | XCTest, TestHelpers/ |

## CODE MAP
| Symbol | Type | Location | Role |
|--------|------|----------|------|
| voxnoteApp | @main | voxnote/voxnoteApp.swift | Entry point |
| AppCoordinator | class | voxnote/AppCoordinator.swift | Lifecycle |
| TranscriptionService | class | voxnote/Services/TranscriptionService.swift | Core transcription |
| ModelManager | class | voxnote/Services/ModelManager.swift | ML model downloads |
| SettingsStore | class | voxnote/Services/SettingsStore.swift | Settings + Keychain |
| HotkeyManager | class | voxnote/Services/HotkeyManager.swift | Global hotkeys |
| AudioRecorder | class | voxnote/Services/AudioRecorder.swift | AVAudioEngine |

## CONVENTIONS (DEVIATIONS)
- **Build system**: Justfile (not Makefile). Use `just build`, `just test`, `just dmg-self-signed`
- **No TypeScript/Node**: Pure Swift project. No ESLint, Prettier, or package.json
- **Single external dependency**: WhisperKit via Swift Package Manager
- **CI runner**: Custom `macos-26` label (verify in `.github/workflows/ci.yml`)
- **Release**: Sparkle-based updates with EdDSA signing

## ANTI-PATTERNS (THIS PROJECT)
- Never commit private keys (RELEASING.md: "private key is NEVER committed")
- No secrets in code - use Keychain via SettingsStore

## COMMANDS
```bash
just build              # Debug build
just test               # Run tests
just run                # Build + run
just dmg-self-signed    # Create self-signed DMG
just release 1.5.5      # Full release workflow
just lint               # SwiftLint
just format             # SwiftFormat
```

## NOTES
- Menu bar app only (no dock icon)
- Requires macOS 14.0+ (Sonoma)
- Requires Apple Silicon (M1+) for optimal performance
- Accessibility permission enables direct text insertion; works with clipboard without it
