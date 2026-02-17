# Test Suite

**Location:** `voxnoteTests/`

## OVERVIEW
XCTest unit tests for the voxnote app. 25 test files covering services, models, and utilities.

## STRUCTURE
```
voxnoteTests/
├── TestHelpers/              # Mocks and test utilities
│   ├── MockAudioCaptureBackend.swift
│   ├── MockPermissionProvider.swift
│   └── ...
└── *Tests.swift              # 25 unit test files
```

## CONVENTIONS
- Test files named `*Tests.swift`
- TestHelpers for mock objects
- Use `just test` to run all tests

## TEST COMMANDS
```bash
just test              # Run all tests
just test-coverage    # Run with coverage
```
