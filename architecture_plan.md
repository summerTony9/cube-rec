# Magic Cube Recognition & Simulation Project - Architecture Plan

## 1. Project Overview
**Goal**: Real-time Rubik's Cube recognition via webcam, synchronizing a digital twin, and providing advanced timing analytics (CFOP splits).
**Language**: Python
**Key Challenge**: Reconstructing the full 3D state from partial 2D camera views over multiple frames.

## 2. System Architecture

The system is divided into four main decoupled modules:

### 2.1. Perception Layer (Vision Module)
Responsible for processing raw video frames.
*   **Frame Capture**: OpenCV video stream handling.
*   **Cube Detection**: Finding the cube ROI (Region of Interest) in the frame.
    *   Techniques: Canny edge detection, Contour filtering (looking for square-like grids).
*   **Facelet Extraction**: Identifying the 9 stickers (facelets) on visible faces.
    *   Techniques: K-Means clustering for dynamic color calibration (lighting robustness), Hough transform for line detection.
*   **Color Classification**: Mapping raw RGB/HSV values to standard cube colors (White, Yellow, Red, Orange, Green, Blue).

### 2.2. State Estimation Layer (The "Brain")
Responsible for maintaining the "True" state of the cube by integrating partial observations.
*   **Orientation Tracker**:
    *   **Critical**: Since we can't see all sides, we must track the cube's orientation relative to the camera to know *which* face we are looking at.
    *   *Approach*: Use Optical Flow (Lucas-Kanade) or Feature Matching (ORB/SIFT) on the cube's surface to detect rotation events (Yaw/Pitch/Roll).
*   **State Fusion / Mapping**:
    *   Maintains a probabilistic model of the cube state.
    *   Updates the internal 6x9 color grid based on the current estimated orientation and the visible facelets from the Perception Layer.
    *   **Conflict Resolution**: Handles sensor noise (e.g., is that sticker Red or Orange?) by temporal smoothing (voting across multiple frames).

### 2.3. Simulation & Logic Layer
*   **Cube Data Structure**:
    *   Representing the cube (e.g., 54-element array or bitboard).
    *   Standard notation support (U, D, L, R, F, B moves).
*   **Move Detection**:
    *   Inferring discrete moves (e.g., "U'" or "R2") by comparing State $t$ vs State $t-1$.
*   **Solver/Analyzer**:
    *   **CFOP State Detection**: Algorithms to check logic conditions:
        *   *Cross*: Are bottom edges aligned?
        *   *F2L*: Are first two layers complete?
        *   *OLL/PLL*: Top layer state checks.
    *   Uses libraries like `kociemba` for solving or state verification.

### 2.4. Presentation Layer (UI/UX)
*   **3D Visualizer**: Renders the "Digital Twin" state.
    *   Libraries: `Ursina Engine` (simpler, Pythonic) or `PyOpenGL` / `PyGame`.
*   **Dashboard**:
    *   Shows the webcam feed with AR overlays (detected grids).
    *   Displays timers (Total, Cross, F2L, OLL, PLL).

---

## 3. Technology Stack

*   **Language**: Python 3.10+
*   **Vision**: `opencv-python` (cv2), `numpy`
*   **Machine Learning (Optional but recommended)**: `mediapipe` (for hand occlusion handling) or simple `scikit-learn` (for color clustering).
*   **3D Rendering**: `ursina` or `pygame` + `pyopengl`
*   **Cube Logic**: `kociemba` (for existing solver utils)

---

## 4. Implementation Roadmap

### Phase 1: Basic Vision (The "Eye")
- [ ] Setup OpenCV camera loop.
- [ ] Implement robust grid detection (finding the 3x3 pattern).
- [ ] Implement color sampler (getting HSV values from grid centers).
- [ ] Create a static color calibrator (user shows all 6 sides to calibrate "Red", "Blue", etc.).

### Phase 2: State Tracking (The "Memory")
- [ ] Implement a "Face Mapping" algorithm: determining which face (Up/Front/Right) is currently visible based on center piece colors.
- [ ] **Multi-frame Integration**: Create a class `CubeMap` that fills in the 54 colors as the user rotates the cube.
- [ ] Handle "Conflicting Inputs" (e.g., frame 1 says sticker X is Red, frame 2 says Orange -> wait for more confidence).

### Phase 3: Move Detection & 3D Sync
- [ ] Detect when the color state changes (a move happens).
- [ ] Render the virtual cube in 3D.
- [ ] Sync the virtual cube's colors to the detected state.

### Phase 4: Timer & Analytics
- [ ] Implement CFOP phase detectors.
- [ ] Add start/stop timer logic based on move activity.

## 5. Key Algorithm: Handling Rotation & Partial Views

Since the webcam only sees ~3 faces max:
1.  **Anchor Strategy**: Relies on Center Pieces. The center pieces (usually) never move relative to each other.
    *   If we see White center and Green center, we know we are looking at the White-Green edge.
    *   If the user rotates the WHOLE cube, the centers move. We must track this global rotation.
2.  **Tracking Strategy**:
    *   Use **Optical Flow** to detect whole-cube rotations (x, y, z axes).
    *   If the cube rotates, update our "Virtual Camera" position relative to the internal cube state.
    *   Update the specific facelets currently in view.

