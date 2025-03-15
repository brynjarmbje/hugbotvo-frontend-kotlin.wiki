Recently, we focused on:

Improving responsiveness and visual polish of the UI.
Ensuring content does not clash with notches or system bars.
Implementing a new game mode (Shake Challenge) to satisfy class requirements for local storage and mobile-specific features.
UI & Layout Enhancements
Responsive Layouts
Dynamic Sizing:
Option buttons and other interactive elements were re-sized programmatically based on screen width. We transitioned from fixed dimensions (e.g., option_fixed_height) to calculating sizes as a percentage of screen width. This change ensures that the UI adapts gracefully to different devices.

Notch & System Insets:
We addressed issues with content (e.g., welcome text and titles) appearing behind system bars or notches. Using the android:fitsSystemWindows="true" attribute and, in some cases, a layered approach (FrameLayout containing a full-screen background and a content container) helped keep interactive content safely below the notch while still allowing immersive backgrounds.

Navigation and Drawer Layout
DrawerLayout Fixes:
To ensure that the hamburger menu and other navigation elements do not clash with notches, we adopted a layered layout within the DrawerLayout. A full-screen background (or animated background) is placed behind the content container, which has fitsSystemWindows enabled. This separates the visual background from the insets applied to content.
Game Implementations
Regular Games
For the letter, number, and location games, we:

Updated buttons to use MaterialButton with custom styles (e.g., AdventurousFlashyButtonStyle).
Added animations such as bounce and side-slide to make the UI feel lively.
Ensured that UI elements were responsive across different screen sizes by dynamically calculating dimensions.
Shake Challenge
The Shake Challenge is a new game mode that:

Mobile-Specific Feature:
Utilizes the device’s accelerometer to detect shaking. The game measures how long the user can shake the phone continuously. If no shake is detected for more than one second, the game ends.

Local Storage Integration:
The game uses Android’s SharedPreferences to store and update the high score. Even if the user leaves the game or the app, the high score persists until the app is uninstalled or its data is cleared.

User Feedback:
A Lottie animation (using shake_bottle.json) runs during shaking, and a looping techno beat (techno_beat.mp3) plays while shaking is detected. When shaking stops, both the animation and music cease immediately.
An AlertDialog is then displayed using a custom, “cool and hip” dialog layout, which includes:

The final score.
A display of the current high score.
Two buttons: “Spila aftur” (Play Again) to reset the game and “Hætta” (Quit) to return to the game selection screen.
Sensor Event Management:
To avoid accidental restart of the game while the dialog is visible, we disable shake listening by using a flag (isDialogShowing). This prevents new sensor events from interfering with the final result.

Local Storage Integration
We integrated local storage via SharedPreferences to save game scores:

High Score Storage:
When a game (specifically, the Shake Challenge) ends, the final score is compared with the stored high score. If the new score exceeds the stored value, it updates the SharedPreferences.
Persistence:
The high score persists across game sessions and even after the user exits the app.
Mobile-Specific Features
Shake Detection:
The Shake Challenge uses the device’s accelerometer to track motion. We implemented a sensor listener that computes acceleration magnitude and measures the duration of continuous shaking.

Media Playback:
A MediaPlayer instance plays a looping techno beat during active shaking. The beat stops as soon as the shaking stops.

Responsive Animations:
Lottie animations are used both for the background and for indicating active shaking, providing visual feedback that the game is responsive to the user’s movements.

Troubleshooting & Lessons Learned
Layout Insets:
We encountered challenges with views overlapping system bars. The solution was to use fitsSystemWindows and layered layouts.

Sensor Event Handling:
Initial issues with sensor events interfering during dialog display were resolved by introducing a flag (isDialogShowing) to disable sensor processing.

Memory & Resource Management:
Managing MediaPlayer and sensor listeners was critical to avoid memory leaks and ensure smooth operation across sessions.

UI Responsiveness:
Transitioning from fixed dimensions to programmatic calculations (or using ConstraintLayout percent attributes) was key to ensuring the app looks good on all devices.

Future Improvements
Enhanced Animations:
Further refine animations for smoother transitions between game states.
User Feedback:
Incorporate additional feedback (such as haptic feedback) during the Shake Challenge.
Performance Optimization:
Continuously monitor resource usage, particularly around sensor handling and media playback.
Extended Local Storage:
Consider saving more user data (like historical scores or game statistics) to provide a richer user experience.