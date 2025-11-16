# CLAUDE.md - AI Assistant Guide for Holomat Project

**Last Updated:** November 16, 2025
**Purpose:** Guide for AI assistants (Claude, GPT, etc.) working with the Holomat codebase
**Project:** Gesture-Controlled Projection System

---

## Quick Start for AI Assistants

This document helps AI assistants understand the Holomat codebase structure, conventions, and best practices for making changes safely and effectively.

### What is Holomat?

Holomat is an **interactive projection system** that uses **hand tracking** for gesture-controlled interactions. Users interact with projected applications using hand gestures detected via MediaPipe, without touching any physical surface.

**Key Technologies:**
- MediaPipe for hand tracking
- OpenCV for camera and calibration
- Pygame for UI rendering
- PyTorch + Transformers for AI features

---

## Project Architecture

### Directory Structure

```
/home/user/Holomat/
│
├── Core System Files
│   ├── run.py                    # Entry point - launches home screen
│   ├── home_screen.py            # Radial app launcher with 8 slots
│   ├── camera_manager.py         # Hand tracking & coordinate transformation
│   ├── hand_calibartion.py       # Calibration tool (4-point setup)
│   └── M.npy                     # Perspective transformation matrix
│
├── Configuration
│   ├── sample.env                # Environment template (DO NOT COMMIT .env)
│   └── .env                      # User's actual config (gitignored)
│
├── apps/                         # Modular application system
│   ├── app_1/                    # Measurement Tool ✅
│   │   ├── app_1.py              # Main application code
│   │   └── app_1.jpg             # App icon
│   ├── app_2/                    # 3D Depth Scanner ✅
│   ├── app_3/                    # Arcade Games ✅
│   ├── app_4/                    # Brick Breaker ✅
│   ├── app_5/                    # ❌ Not implemented
│   ├── app_6/                    # Google Calendar ✅
│   ├── app_7/                    # ❌ Not implemented
│   └── app_8/                    # ❌ Not implemented
│
├── resources/                    # Images, fonts, icons
│   ├── app_*.jpg                 # App thumbnails
│   ├── fonts/good-times/         # Custom fonts
│   ├── weather/images/           # Weather icons
│   └── spotify/                  # Spotify control images
│
├── audio/                        # Sound effects for UI feedback
│   ├── startup.wav
│   ├── home.wav
│   ├── confirmation.wav
│   ├── back.wav
│   ├── quick_click.wav
│   ├── drawing.wav
│   └── reject.wav
│
├── scans/                        # Output: saved depth maps
│
└── Documentation
    ├── README.md                 # Basic setup guide
    ├── UPDATES.md               # Project status report
    └── CLAUDE.md                # This file
```

---

## Code Flow & Execution

### System Startup Sequence

1. **Entry Point:** `run.py`
   - Imports are minimal (imports home_screen module)
   - Creates Pygame window in fullscreen
   - Initializes CameraManager with M.npy
   - Calls `run_home_screen()`

2. **Home Screen:** `home_screen.py`
   - Creates 8-app radial launcher
   - Continuously polls camera_manager for hand positions
   - Detects hover on app circles
   - Dynamically imports and launches selected app

3. **App Launch:** `apps/app_X/app_X.py`
   - Each app implements `run(screen, camera_manager)`
   - Takes over the screen and game loop
   - Returns to home screen when done
   - Apps are responsible for their own home button

### Camera Manager Workflow

```python
# Initialize once at startup
camera_manager = CameraManager('./M.npy', SCREEN_WIDTH, SCREEN_HEIGHT)

# Every frame:
if camera_manager.update():  # Capture frame, run MediaPipe
    landmarks = camera_manager.get_transformed_landmarks()  # Get screen coords
    if landmarks:
        for hand in landmarks:
            # hand[0-20] = 21 landmarks
            # hand[8] = index finger tip
            # hand[4] = thumb tip
```

### Coordinate System

**Three coordinate spaces to understand:**

1. **Camera Space:** Raw camera pixels (e.g., 640x480)
2. **Normalized Space:** MediaPipe landmarks (0.0-1.0)
3. **Screen Space:** Projected display (1920x1200)

**Transformation Flow:**
```
Camera → MediaPipe → Normalized (0-1) → Camera Pixels → M.npy → Screen Coords
```

The `M.npy` matrix is created by `hand_calibartion.py` and maps camera view to screen coordinates.

---

## Coding Conventions

### File Naming
- Core files: `snake_case.py`
- Apps: `app_X/app_X.py` where X = 1-8
- Resources: `app_X.jpg` for icons

### Import Standards
```python
import pygame
from pygame import mixer
import sys
import time
import os
from camera_manager import CameraManager
from dotenv import load_dotenv
```

**Always include:**
- `from dotenv import load_dotenv` then `load_dotenv()`
- `import os` for environment variables
- `import sys` for clean exits

### Color Scheme
```python
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
NAVY_BLUE = (20, 20, 40)      # Primary UI background
LIGHT_BLUE = (173, 216, 230)  # Primary UI accent/borders
```

**Use these constants for consistency across apps.**

### Screen Resolution
```python
SCREEN_WIDTH = int(os.getenv('SCREEN_WIDTH'))   # Default: 1920
SCREEN_HEIGHT = int(os.getenv('SCREEN_HEIGHT')) # Default: 1200
SCREEN_SIZE = (SCREEN_WIDTH, SCREEN_HEIGHT)
```

**Never hardcode screen dimensions.**

### Hand Landmark Indices
```python
# MediaPipe hand landmarks (21 total)
WRIST = 0
THUMB_TIP = 4
INDEX_FINGER_TIP = 8
MIDDLE_FINGER_TIP = 12
RING_FINGER_TIP = 16
PINKY_TIP = 20

# Usage:
hand_landmarks = camera_manager.get_transformed_landmarks()[0]
index_pos = hand_landmarks[8]  # (x, y) in screen space
thumb_pos = hand_landmarks[4]
```

### Gesture Detection Patterns

#### Pinch Gesture (Most Common)
```python
def distance(p1, p2):
    return math.sqrt((p1[0] - p2[0])**2 + (p1[1] - p2[1])**2)

thumb_pos = hand_landmarks[4]
index_pos = hand_landmarks[8]
dist = distance(thumb_pos, index_pos)

if dist < 50:  # Pinch threshold
    # Pinch detected
```

#### Hover Detection
```python
# Used for circular buttons
def is_hovered(finger_pos, circle_center, circle_radius):
    return math.hypot(
        finger_pos[0] - circle_center[0],
        finger_pos[1] - circle_center[1]
    ) <= circle_radius
```

---

## Application Development Guide

### Creating a New App

#### Step 1: Create App Directory
```bash
mkdir apps/app_X
cd apps/app_X
```

#### Step 2: Create App Icon
Place a `app_X.jpg` image (recommended: square, 150x150px minimum)

#### Step 3: Implement App Module

**Template:**
```python
import pygame
from pygame import mixer
import sys
import time
import os
from dotenv import load_dotenv

load_dotenv()

# Initialize Pygame
pygame.init()
mixer.init()

SCREEN_WIDTH = int(os.getenv('SCREEN_WIDTH'))
SCREEN_HEIGHT = int(os.getenv('SCREEN_HEIGHT'))
SCREEN_SIZE = (SCREEN_WIDTH, SCREEN_HEIGHT)

# Colors
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
NAVY_BLUE = (20, 20, 40)
LIGHT_BLUE = (173, 216, 230)

def play_sound(file_path):
    mixer.music.load(file_path)
    mixer.music.play()

def run(screen, camera_manager):
    """
    Main entry point for the app.

    Args:
        screen: Pygame display surface (1920x1200 fullscreen)
        camera_manager: CameraManager instance for hand tracking
    """
    running = True

    # Home button (standard position)
    home_button_center = (150, 100)
    home_button_radius = 50

    while running:
        # Update camera and get hand data
        if not camera_manager.update():
            continue

        # Handle pygame events
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
                pygame.quit()
                camera_manager.release()
                sys.exit()

        # Clear screen
        screen.fill(BLACK)

        # Get hand landmarks
        transformed_landmarks = camera_manager.get_transformed_landmarks()
        if transformed_landmarks:
            for hand_landmarks in transformed_landmarks:
                index_pos = (
                    int(hand_landmarks[8][0]),
                    int(hand_landmarks[8][1])
                )

                # YOUR APP LOGIC HERE

                # Check home button
                dist_to_home = math.hypot(
                    index_pos[0] - home_button_center[0],
                    index_pos[1] - home_button_center[1]
                )
                if dist_to_home <= home_button_radius:
                    running = False
                    play_sound('audio/back.wav')

        # Draw home button (always draw last, on top)
        pygame.draw.circle(screen, NAVY_BLUE, home_button_center, home_button_radius)
        pygame.draw.circle(screen, LIGHT_BLUE, home_button_center, home_button_radius, 5)
        font = pygame.font.Font(None, 36)
        text_surface = font.render('Home', True, WHITE)
        text_rect = text_surface.get_rect(center=home_button_center)
        screen.blit(text_surface, text_rect)

        pygame.display.flip()
        pygame.time.delay(1)  # ~60 FPS
```

### Required App Components

Every app MUST include:

1. ✅ **Home Button** at `(150, 100)` with radius `50`
2. ✅ **Sound feedback** for interactions
3. ✅ **Event loop** handling `pygame.QUIT`
4. ✅ **Camera update check** before accessing landmarks
5. ✅ **Function signature:** `def run(screen, camera_manager):`

### Optional But Recommended

- Clear/reset button for stateful apps
- Visual cursor at index finger position
- Loading states for API calls
- Error handling for API failures

---

## Best Practices for AI Assistants

### DO ✅

1. **Preserve existing patterns**
   - Use the same color scheme
   - Follow gesture detection patterns
   - Keep home button consistent

2. **Check file existence before importing**
   - Verify app files exist before editing
   - Check for required dependencies

3. **Handle errors gracefully**
   ```python
   if not camera_manager.update():
       continue  # Skip frame if camera fails
   ```

4. **Use environment variables**
   ```python
   SCREEN_WIDTH = int(os.getenv('SCREEN_WIDTH'))
   ```

5. **Add sound feedback**
   - User interactions should have audio confirmation
   - Use existing sounds in `/audio/`

6. **Test coordinate bounds**
   - CameraManager clips coordinates, but double-check
   - Pygame will error on negative coordinates

7. **Comment complex logic**
   - Especially gesture detection algorithms
   - Document magic numbers

8. **Follow the module pattern**
   - Apps are imported dynamically
   - Must work as `apps.app_X.app_X` module path

### DON'T ❌

1. **Don't hardcode screen dimensions**
   - Always use `os.getenv('SCREEN_WIDTH')`

2. **Don't modify core files without good reason**
   - `camera_manager.py` is stable
   - `home_screen.py` should rarely change

3. **Don't break the app interface**
   - Apps must accept `(screen, camera_manager)`
   - Apps must return control to home screen

4. **Don't commit sensitive data**
   - Never commit `.env` files
   - API keys stay in environment variables

5. **Don't assume hand detection**
   - Always check `if transformed_landmarks:`
   - Handle cases where no hands are visible

6. **Don't create resource conflicts**
   - Only one app runs at a time
   - Clean up resources before returning

7. **Don't use blocking operations**
   - No `time.sleep()` in main loop
   - Use `pygame.time.delay(1)` for frame limiting

8. **Don't skip the event loop**
   - Always process `pygame.event.get()`
   - Required for window management

---

## Common Tasks Guide

### Task: Adding a New App

1. **Choose app slot** (1-8, prefer 5, 7, or 8 as they're empty)
2. **Create directory** `apps/app_X/`
3. **Add app icon** `apps/app_X/app_X.jpg`
4. **Implement** `apps/app_X/app_X.py` with `run()` function
5. **Test** by selecting from home screen

### Task: Integrating an API

1. **Add to sample.env** with placeholder values
2. **Document in README.md** how to get API keys
3. **Load in app** with `os.getenv('API_KEY_NAME')`
4. **Handle errors** - what if key is missing?
5. **Add loading state** - APIs can be slow
6. **Cache when possible** - reduce API calls

Example:
```python
WEATHER_API_KEY = os.getenv('WEATHER_API_KEY')
if not WEATHER_API_KEY:
    # Show error message on screen
    show_error("Weather API key not configured")
    return
```

### Task: Debugging Hand Tracking

1. **Visualize all landmarks**
   ```python
   for i, landmark in enumerate(hand_landmarks):
       x, y = int(landmark[0]), int(landmark[1])
       pygame.draw.circle(screen, (255, 0, 0), (x, y), 3)
       font = pygame.font.Font(None, 16)
       text = font.render(str(i), True, WHITE)
       screen.blit(text, (x, y))
   ```

2. **Print distances**
   ```python
   print(f"Pinch distance: {distance(thumb, index):.2f}")
   ```

3. **Check transformation matrix**
   ```python
   print(f"M matrix shape: {camera_manager.M.shape}")
   print(f"M matrix:\n{camera_manager.M}")
   ```

### Task: Adding Audio Feedback

1. **Choose appropriate sound** from `/audio/`
   - `startup.wav` - App initialization
   - `confirmation.wav` - Successful action
   - `quick_click.wav` - Button press
   - `drawing.wav` - Continuous action
   - `back.wav` - Navigation back
   - `reject.wav` - Failed action

2. **Use the play_sound function**
   ```python
   def play_sound(file_path):
       mixer.music.load(file_path)
       mixer.music.play()

   play_sound('audio/confirmation.wav')
   ```

3. **Don't overlap sounds** - sounds will interrupt each other

### Task: Working with Existing Apps

**Before modifying an app:**

1. Read the entire app file
2. Test the current functionality
3. Understand gesture interactions
4. Note any hardcoded values
5. Preserve working features

**When refactoring:**

1. Extract common code to utilities (future improvement)
2. Keep backwards compatibility
3. Test thoroughly
4. Update comments

---

## Debugging & Testing

### Manual Testing Checklist

When modifying an app, verify:

- [ ] App launches from home screen
- [ ] Home button returns to launcher
- [ ] Hand tracking works smoothly
- [ ] Gestures are responsive
- [ ] Sounds play correctly
- [ ] No crashes or exceptions
- [ ] Screen is cleared properly
- [ ] Resources are released
- [ ] Works with 0, 1, and 2 hands
- [ ] Handles camera failures

### Common Issues & Solutions

#### Issue: App won't launch from home screen
**Solution:** Check module import path
```python
# home_screen.py expects:
app = f'app_{circle.app_index}.app_{circle.app_index}'
mod = __import__(f'apps.{app}', fromlist=[''])

# So file must be: apps/app_X/app_X.py
```

#### Issue: Coordinates are off-screen
**Solution:** CameraManager already clips, but verify:
```python
transformed_coords = np.clip(
    transformed_coords,
    [0, 0],
    [self.width - 1, self.height - 1]
)
```

#### Issue: Gestures not detecting
**Solution:** Check thresholds
```python
# Pinch detection
if distance(thumb, index) < 50:  # Try increasing to 60-70

# Hover detection
if distance(finger, button) <= radius:  # Try radius * 1.2
```

#### Issue: Sound not playing
**Solution:** Check file path
```python
# Correct (relative to project root):
play_sound('audio/confirmation.wav')

# Incorrect (relative to app directory):
play_sound('./audio/confirmation.wav')  # Won't work from app subdirectory
```

#### Issue: ImportError or ModuleNotFoundError
**Solution:** Install dependencies
```bash
pip install opencv-python mediapipe pygame python-dotenv
```

---

## API Integration Reference

### Currently Configured APIs

| API | Status | Config Keys | Purpose |
|-----|--------|-------------|---------|
| Google Calendar | ✅ Implemented | OAuth credentials file | App 6: Show events |
| Weather | ⚠️ Configured | `WEATHER_API_KEY`, `WEATHER_URL`, `WEATHER_CITY` | Not implemented |
| Spotify | ⚠️ Configured | `SPOTIFY_*` (4 keys) | Not implemented |
| OpenAI Assistant | ⚠️ Configured | `API_KEY`, `ASSISTANT_ID`, `THREAD_ID` | Not implemented |
| SmartThings | ⚠️ Configured | `SMARTTHINGS_API_TOKEN` | Not implemented |
| Stock API | ⚠️ Configured | `STOCK_SYMBOLS` | Not implemented |
| Sports API | ⚠️ Configured | `SPORTS` | Not implemented |

### Google Calendar Implementation (Reference)

Located in `/home/user/Holomat/apps/app_6/app_6.py`

**Key lessons from this implementation:**

1. **OAuth flow** handled with `google-auth-oauthlib`
2. **Credentials saved** to `token.json` (gitignored)
3. **Events cached** - API called once per day selection
4. **Pinch gestures** used for navigation (month change, day selection)
5. **Visual feedback** - current day in red, selected in blue

**Pattern to follow for other API apps:**
```python
import os
from dotenv import load_dotenv

load_dotenv()

API_KEY = os.getenv('API_KEY_NAME')

def fetch_data():
    if not API_KEY:
        return None  # Handle missing key

    try:
        # API call here
        response = api.get(API_KEY)
        return response.data
    except Exception as e:
        print(f"API Error: {e}")
        return None

def run(screen, camera_manager):
    data = fetch_data()
    if data is None:
        # Show error UI
        pass
    else:
        # Show data
        pass
```

---

## Environment Configuration

### Required Variables
```bash
SCREEN_WIDTH=1920
SCREEN_HEIGHT=1200
```

### Optional API Variables
```bash
# Weather
WEATHER_API_KEY=your_key_here
WEATHER_URL=https://api.weatherapi.com/v1
WEATHER_CITY=Chicago

# Spotify
SPOTIFY_USERNAME=your_username
SPOTIFY_CLIENT_ID=your_client_id
SPOTIFY_CLIENT_SECRET=your_secret
SPOTIFY_REDIRECT_URI=http://localhost:8888/callback

# OpenAI
API_KEY=sk-...
ASSISTANT_ID=asst_...
THREAD_ID=thread_...

# Stock
STOCK_SYMBOLS=AAPL,GOOGL,MSFT,AMZN,TSLA

# Sports
SPORTS=SOCCER,MLB,NHL,NFL,NBA,WNBA

# Smart Home
SMARTTHINGS_API_TOKEN=your_token
```

### Configuration Best Practices

1. **Never commit `.env`** - it's in `.gitignore`
2. **Keep `sample.env` updated** - add new variables here
3. **Document required vs optional** - in README.md
4. **Validate on startup** - check required variables exist
5. **Provide defaults** - when reasonable

---

## Code Quality Standards

### When Writing Code

1. **Follow existing style** - consistency matters more than perfection
2. **Add comments for complex logic** - especially gesture detection
3. **Use meaningful variable names** - `index_pos` not `ip`
4. **Extract magic numbers** - create constants
5. **Handle errors** - don't let exceptions crash the app

### Type Hints (Optional but helpful)

```python
from typing import Tuple, Optional, List

def distance(p1: Tuple[int, int], p2: Tuple[int, int]) -> float:
    return math.sqrt((p1[0] - p2[0])**2 + (p1[1] - p2[1])**2)

def run(screen: pygame.Surface, camera_manager: CameraManager) -> None:
    pass
```

### Documentation Strings

```python
def run(screen, camera_manager):
    """
    Main entry point for App X.

    This app provides [description of functionality].

    Gestures:
        - Pinch: [action]
        - Hover home button: Return to launcher

    Args:
        screen: Pygame display surface
        camera_manager: CameraManager instance

    Returns:
        None - control returns to home screen on exit
    """
```

---

## Git & Version Control

### Branch Strategy
- Work on feature branches: `claude/feature-name-sessionID`
- Commit working changes regularly
- Push when features are complete

### Commit Message Format
```
Add weather app implementation

- Fetch current weather from API
- Display temperature and conditions
- Show 5-day forecast
- Add weather icons
- Handle API errors gracefully

Implements App 5
```

### What to Commit
- ✅ Source code (`.py` files)
- ✅ Resources (images, fonts, audio)
- ✅ Documentation (`.md` files)
- ✅ Configuration templates (`sample.env`)

### What NOT to Commit
- ❌ `.env` files (contains secrets)
- ❌ `__pycache__/` directories
- ❌ `.pyc` files
- ❌ API tokens or credentials
- ❌ `token.json` (OAuth credentials)
- ❌ Virtual environment directories

---

## Performance Considerations

### Frame Rate
- Target: 60 FPS (16ms per frame)
- MediaPipe adds ~5-10ms latency
- Keep rendering under 6ms
- Use `pygame.time.delay(1)` not `time.sleep()`

### Optimization Tips

1. **Minimize API calls**
   - Cache responses
   - Call only when necessary
   - Use async when possible (advanced)

2. **Optimize drawing**
   - Only redraw changed areas (advanced)
   - Use dirty rect updating (advanced)
   - Limit font rendering

3. **Reduce allocations**
   - Pre-load images
   - Reuse objects
   - Don't create new objects in loop

4. **Profile if needed**
   ```python
   import time
   start = time.time()
   # ... code ...
   print(f"Operation took {(time.time() - start)*1000:.2f}ms")
   ```

---

## Security Considerations

### API Keys
- **Never** hardcode API keys in source
- **Always** use environment variables
- **Never** commit `.env` to git
- **Rotate** keys if accidentally committed

### Input Validation
- Hand coordinates are already clipped by CameraManager
- Validate user selections (array bounds)
- Sanitize any text input (future feature)

### Camera Access
- Only used for hand tracking
- No recording or storage of video
- Camera released on exit

---

## Troubleshooting Guide

### Camera Not Working

1. **Check camera index**
   ```python
   # Try different indices
   self.cap = cv2.VideoCapture(0)  # Try 1, 2, etc.
   ```

2. **Check permissions** - camera access allowed?

3. **Check if camera is in use** - close other apps

### Calibration Issues

1. **Recalibrate** - delete `M.npy` and run `hand_calibartion.py`
2. **Check lighting** - MediaPipe needs good lighting
3. **Hand visibility** - ensure hand is fully visible to camera

### Import Errors

1. **Check Python path** - run from project root
2. **Install dependencies** - see dependency list
3. **Check file names** - `app_X/app_X.py` pattern

### Performance Issues

1. **Reduce hand tracking confidence** - already at 0.1
2. **Lower resolution** - use smaller camera resolution
3. **Disable unused features** - comment out heavy processing
4. **Check CPU usage** - depth estimation is heavy

---

## Testing Checklist for New Features

Before committing new code:

- [ ] Code runs without errors
- [ ] Hand tracking works correctly
- [ ] Gestures are responsive
- [ ] UI elements render properly
- [ ] Home button works
- [ ] Sounds play appropriately
- [ ] No hardcoded credentials
- [ ] Environment variables used correctly
- [ ] Error handling in place
- [ ] Commented complex sections
- [ ] Tested with 0, 1, 2 hands
- [ ] Tested gesture edge cases
- [ ] No console errors/warnings
- [ ] Returns to home screen properly
- [ ] Resources cleaned up

---

## Future Improvements Roadmap

### Short Term
1. ✅ Create CLAUDE.md and UPDATES.md
2. Implement missing apps (5, 7, 8)
3. Add requirements.txt
4. Update README.md

### Medium Term
1. Extract common UI components
2. Create app development template
3. Add error handling framework
4. Implement testing

### Long Term
1. Multi-user profiles
2. Custom gesture recording
3. Plugin system for apps
4. Performance monitoring dashboard

---

## Resources & References

### External Documentation
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html)
- [Pygame Documentation](https://www.pygame.org/docs/)
- [OpenCV Python Tutorials](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)

### Project Documentation
- `README.md` - Setup and installation
- `UPDATES.md` - Project status and roadmap
- `CLAUDE.md` - This file

### Video Tutorial
- Available on creator's Patreon (Part 2)
- Covers calibration and debugging

---

## Quick Reference

### Key File Paths
```python
# Transformation matrix
M_PATH = './M.npy'

# Audio
AUDIO_DIR = 'audio/'
STARTUP = 'audio/startup.wav'
HOME = 'audio/home.wav'
CONFIRM = 'audio/confirmation.wav'
BACK = 'audio/back.wav'
CLICK = 'audio/quick_click.wav'
DRAWING = 'audio/drawing.wav'
REJECT = 'audio/reject.wav'

# Apps
APP_DIR = 'apps/app_X/'
APP_ICON = 'apps/app_X/app_X.jpg'
APP_MODULE = 'apps/app_X/app_X.py'
```

### Key Functions
```python
# Camera manager
camera_manager.update() -> bool
camera_manager.get_transformed_landmarks() -> Optional[List[np.ndarray]]
camera_manager.release() -> None

# Sound
play_sound(file_path: str) -> None

# Gestures
distance(p1: Tuple, p2: Tuple) -> float
is_hovered(pos: Tuple, center: Tuple, radius: int) -> bool
```

### Hand Landmarks
```python
WRIST = 0
THUMB_CMC = 1
THUMB_MCP = 2
THUMB_IP = 3
THUMB_TIP = 4
INDEX_FINGER_MCP = 5
INDEX_FINGER_PIP = 6
INDEX_FINGER_DIP = 7
INDEX_FINGER_TIP = 8
# ... 21 total landmarks
```

---

## Contact & Support

For questions about this codebase:
1. Check this CLAUDE.md file
2. Check UPDATES.md for status
3. Check README.md for setup
4. Review existing app implementations
5. Ask the repository owner

For AI assistants:
- Reference this file for all development questions
- Follow established patterns
- Maintain consistency
- Document your changes

---

## Changelog

### 2025-11-16
- Created initial CLAUDE.md
- Documented architecture and conventions
- Added app development guide
- Created troubleshooting section

---

*This guide is maintained for AI assistants working with the Holomat codebase. Update this file when adding new features, patterns, or conventions.*
