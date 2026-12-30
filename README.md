
# 🚶‍♂️ StrideTrack

100% vibe code

**Note:** Please note that there are still features that have not yet been installed, but the app works perfectly fine.

A user-friendly Android app (.apk) designed to help you track your walks, set personal goals, and keep track of them. The app is built with a focus on seamless mobile user experience.

> **Note:** StrideTrack now supports **Google Health Connect**! You can automatically sync walking and hiking sessions directly from smartwatches (like Garmin, Samsung Galaxy, and Fitbit) or companion apps without manual entry.

---

## 📸 Screenshots

<div align="center">
  <img src="001.jpg" width="300" alt="Dashboard" />
    &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="004.jpg" width="300" alt="Settings" />
</div>
<br />
<div align="center">
  <img src="003.jpg" width="300" alt="History" />
    &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="002b.jpg" width="300" alt="New Screenshot 2" />
</div>

<br />
<div align="center">
  <img src="ny_history.jpg" width="300" alt="History Updates" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="ny_yearly.jpg" width="300" alt="Yearly Overview" />
</div>
<br />
<div align="center">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img width="1045" height="6874" alt="settings231" src="https://github.com/user-attachments/assets/aa5021cb-27eb-48a3-968d-781c1d9e4faa" />
  

</div>

---

## ✨ Features

- **📊 Dashboard:** Get a full overview of your daily, weekly, and monthly progress directly on the front page.
- **🎯 Goals:** Set personal goals for how much you want to walk per week, month, and year, and track how close you are to reaching them.
- **📝 Log Walk:** Easy and quick logging of the distance you've walked on your latest trips.
- **📅 History:** Every walk grouped by month, with totals, editing and deletion.
- **🏆 Badges:** 12 achievements unlocked by your walking history, found under Settings → Achievements.
- **⚙️ Settings:** Customize the app to your needs and easily delete your data.
- **📱 Android App (.apk):** Built as a native app via Capacitor, ready to install on your Android phone.

## 🔒 Data & Privacy

StrideTrack is built with a 100% focus on user privacy and data ownership, employing a **Local-First with Opt-In Cloud Sync** philosophy:

- **Local-First by Default:** Everything you enter (how far you walk, times, goals, preferences) is saved **locally on your own phone**. The app works 100% offline and does not require an account to use. No one else has access to your local data.
- **Voluntary Cloud Backup (Opt-In):** We have integrated a secure, voluntary cloud backup system using **Supabase**. If you choose to connect a profile, your walk logs and goals will be automatically backed up in the cloud, protecting your history from physical device loss or app deletion.
- **Database-Level Protection:** When using cloud sync, your data is secured at the lowest database engine level using PostgreSQL **Row-Level Security (RLS)**. Only your authenticated user account has permission to read, write, or modify your walking data.
- **Offline / Local Backups:** If you prefer not to use the cloud, you can still manually export and import your complete walking history as a local backup file at any time via the settings.

## 🛠️ Technologies

The project is built with modern web technologies to ensure the best performance and experience:

- **Frontend Framework:** React 18
- **Programming Language:** TypeScript
- **Styling:** Tailwind CSS (with custom color themes)
- **Build Tool:** Vite
- **Icons:** Lucide React
- **Mobile/Native App:** Capacitor (Built for Android / APK)

## 🚀 Getting Started (Run Locally)

To run the project locally on your own machine:

1. **Clone the project:**
   ```bash
   git clone https://github.com/KS71/WalkGoal.git
   ```
2. **Enter the folder:**
   ```bash
   cd WalkGoal
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```
4. **Start the app:**
   ```bash
   npm run dev
   ```

## 👨‍💻 Development & History

**v2.6.3:**
- **Year Picker:** Yearly Progress can now show earlier years. Weeks, monthly chart and all key numbers follow the selected year. Shown once there are walks from more than one year.
- **Compare Years:** New section at the bottom of Yearly Progress with distance, number of walks and yearly goal for every year, green when the goal was reached.
- **Same Time Last Year:** New section at the top of Yearly Progress comparing the distance walked by today's date with the same date last year, green when ahead and red when behind. Hidden when there are no walks from the year before. The "vs last year" tile is replaced by "Yearly goal" in percent.
- **Green Weeks:** Weeks where the weekly goal was reached are now green instead of yellow, matching "Goal reached" in the monthly chart.
- **Fix:** The day of the year was counted one too high, which skewed ahead/behind and daily averages for the yearly goal.

**v2.6.2:**
- **Foldables, Tablets & Landscape:** Meets Google Play's "Adaptive ready" (Tier 3) quality standard. Dashboard, Log Walk and Set Target grow with their content and scroll in short windows (phone in landscape, split-screen) instead of being squeezed or cut off (`short:` variant in `index.css`). The bottom navigation and toasts follow the app column on wide screens, and the app keeps clear of side system bars and camera cutouts in landscape. Open items and deadlines are tracked in `PLAY_ADAPTIVE_KRAV.md`.

**v2.6.1:**
- **Monthly Chart:** Yearly Progress replaces the 12 month boxes with a bar chart of distance per month in the app's style: yellow bars, green when the monthly goal was reached, a dashed line for the current monthly goal, the current month framed and future months as dashed stubs. Plain SVG, no chart library.
- **This Year Stats:** 14 colour-coded tiles under the chart: walks, distance, walks per week, average per walk/day/week/month, longest walk, best month, best week, goal months reached, active days, longest streak and distance compared to the same date last year. Pink = counts, yellow = distance, green = records, teal = consistency.
- Yearly Progress now scrolls when the content is taller than the screen.

**v2.6.0:**
- **Reliable Cloud Sync:** Every walk now carries a last-changed timestamp and the newest copy wins when syncing, so edits made offline are no longer lost. Deleting a walk marks it as deleted in the cloud (and retries until confirmed), so deleted walks can no longer reappear on the next sync, and other devices remove them too. Goals carry their own timestamp, so a new phone no longer overwrites the goals in the cloud. Requires the Supabase migration in `supabase/2026-10-31_sync_timestamps.sql`; deleted rows are purged after 30 days by `supabase/2026-10-31_purge_deleted_walks.sql`.
- **App-Styled Dialogs:** All system pop-ups (delete all data, backup messages, Health Connect toggles, log out) are replaced by a confirm dialog and toast in the app's own style (`components/Dialog.tsx`).
- **Visible Health Connect Status:** Settings shows "Last checked: 3 min ago" (also when nothing new was found) and a "Sync now" button. A small indicator appears at the top of the screen while a Health Connect or cloud sync is running.
- **Privacy Policy:** Website updated to describe how deleted walks are handled in the cloud.

**v2.5.1:**
- **29 Badges:** The badge set grows from 12 to 29, with more milestones for number of walks (25 to 1000), longest single walk (10 km, half marathon, marathon), a 100-day streak, 10 weeks and 6 months of reached goals in a row, double weekly goal, Early Bird, Night Owl, Comeback and Connected (Health Connect).
- **Miles-Friendly Badges:** Distance badges have their own round targets in miles (e.g. 500 km / 300 mi), and descriptions show only the selected unit.
- **Badges Shortcut:** The top-right button on the Dashboard goal card now opens Badges. Goal setup is still reachable from the bottom navigation bar.
- **One-Screen Layouts:** Dashboard, Log Walk, Set Your Target and Yearly Progress now fit on one screen without scrolling, with content centred vertically. Inputs stay reachable when the keyboard is open.
- **Consistent Headers:** Set Your Target now uses the same header style as Log Walk, and its goal card fills the available space.

**v2.5.0:**
- **Badges:** 12 achievements computed from your walking history, such as First Steps, Marathon (42.2 km total), On Fire (7-day streak), Week Warrior (weekly goal 3 weeks in a row) and Year Champion. Open them from the new Achievements section in Settings. Earned badges show the date they were unlocked; locked ones show how far you are from them.
- **Badge Celebration:** A short pop-up appears the first time a new badge is earned, with a shortcut to the full list.
- **Roadmap Updated:** The "Coming Soon" list in Settings now reflects what is actually planned.

**v2.4.3:**
- **Offline Font:** Space Grotesk is now bundled with the app instead of being fetched from Google Fonts on every launch. The app no longer contacts Google at startup and looks right without a network connection.
- **First-Run Hint:** A fresh install now shows a short welcome box on the Dashboard and in History explaining how to log the first walk.
- **Separate Health Connect Timestamp:** Health Connect imports no longer overwrite the cloud "Last Synced" time. Settings shows a dedicated "Last import" time under Health Connect.
- **Collision-Safe Walk IDs:** New walks use `crypto.randomUUID()` instead of a short random string.
- **Cleanup:** Removed the unused Tailwind v3 config, the unused Gemini API key wiring, and a duplicated comment.

**v2.4.2:**
- **Backup Reminder:** Users without a cloud account now see a banner on the Dashboard when their last backup file is over 30 days old (or was never taken), with a one-tap "Back up" button. Dismissing it hides it for 7 days.
- **Fixed Streak Counting:** The streak in History now uses the phone's local date instead of UTC, so a walk logged just after midnight counts on the correct day.
- **Heatmap Respects Week Start:** The 28-day consistency grid on the Dashboard now starts on Sunday when that is selected in Settings.
- **Removed Unused Dark Mode Code:** The hidden theme toggle and its logic were removed.

**v2.3.9:**
- **Per-Install Usage Id:** The anonymous usage ping now includes a random id generated on-device and stored only in the app, so repeat opens from the same install can be told apart from different installs. No personal data or location is included, and it resets if the app's data is cleared or it is reinstalled.

**v2.3.8:**
- **Anonymous Usage Tracking:** StrideTrack now sends a tiny, fully anonymous ping (event type + timestamp only) when the app is opened or a walk is logged, so the developer can see whether the app is actually being used. No personal data or location is ever included, and it can be disabled per-device under Settings → Developer → Exclude This Device From Stats.
- **Android Release Build Hardening:** Release builds now enable code minification and resource shrinking, reducing app size and improving obfuscation.

**v2.3.6:**
- **Fixed Stalled Health Connect Imports:** The workout query relied on the plugin's default cap of 100 records, which returns only the *oldest* 100 sessions in range. Once a user had more than 100 workouts in their sync window, no new walks were imported at all. The query now pages through every session, and the window is capped at 90 days to keep it cheap.
- **Fixed 0 km Imports:** Distance is now read from Health Connect's distance records directly. The plugin requests distance and active calories in a single aggregate call, which always failed with a SecurityException because StrideTrack intentionally does not hold the calories permission — silently discarding the distance along with it.
- **No More Double-Counted Walks:** When the same walk is recorded by both a watch and the phone, only the more trustworthy source is kept. Sources are ranked (Garmin, Polar, Strava above Samsung Health, Fitbit and Google Fit), and overlapping sessions from lower-ranked sources are discarded.
- **Health Connect Diagnostics:** New Diagnose button under Settings → Integrations reports permission status, every session Health Connect returns with its type, time, distance and source, and whether each one was imported, skipped or previously deleted.

**v2.3.5:**
- **Fixed Goal Input:** The distance goal field can now be cleared completely instead of leaving a stubborn "0" behind, which previously caused values like "010" when typing a new goal. Tapping the field also selects the current value so it can be overwritten directly.
- **Save Confirmation:** Saving a goal now shows a clear "Goal saved" banner. Previously the confirmation was wiped instantly by a state refresh, making it look like nothing happened and prompting repeat taps.

**v2.3.3:**
- **New App Icon:** Refreshed the app with a brand new StrideTrack launcher icon and matching splash screen.
- **Rebranding:** Renamed the app package to `com.stridetrack.app` to fully align with the StrideTrack brand.
- **Cleaner Health Connect Permissions:** Removed all unused Health Connect permissions, keeping only distance and workout access.

**v2.3.1:**
- **Danger Zone / Delete All Data:** Added a secure option in Settings to permanently delete all local walks, goals, and settings with dual confirmation prompts.
- **Official Website Link:** Added a direct "Visit Website" link to [stridetrack.fit](https://stridetrack.fit) under the Settings Support section.
- **Streamlined Health Connect Permissions:** Optimized read permissions by removing step and calorie tracking from Health Connect integration to focus purely on high-fidelity distance and workouts, reducing permission overhead.
- **Removed Goal Step Estimates:** Simplified goal setup and walks by tracking pure distance, removing estimated step counts.

**v2.3.0:**
- **Google Health Connect Integration:** Automatically sync walks and hikes directly from smartwatches (Garmin, Samsung, Fitbit) and companion apps.
- **Selective Source Filtering (No Double-Counting):** Prioritizes GPS smartwatch distance over phone background step sensors to prevent double-counting.
- **De-duplication & Local Deletion Memory:** Prevents duplicates with deterministic ID mapping and remembers deleted Health Connect activities so they do not reappear on subsequent syncs.
- **In-App English Setup Guide:** Added a step-by-step setup and troubleshooting guide explaining connections and permission management.
- **Direct System Settings Shortcuts:** Easily adjust, grant, or revoke individual Health Connect permissions directly from the Settings menu.
- **Weekday Formatting:** Formats synced walks with matching generic weekday titles (e.g. "Wednesday") to align with manual logs.

**v2.2.1:**
- **Press-and-Hold Deletion:** Replaced the touch-swipe-to-delete item gesture on History with an elegant, responsive press-and-hold (long press) gesture. This completely avoids touch conflicts with side-swipe page navigation.
- **Improved Spacing Layout:** Decreased vertical empty space on the History tab between the header tip and the stats cards row for a more compact and readable mobile display.

**v2.2.0:**
- **Cloud Sync Integration:** Securely back up all your walking logs, goals, and settings in the cloud using Supabase. Logs are seamlessly synchronized between device local storage and your database.
- **Double Password Verification:** Added confirmation input on registration modal to ensure accurate profile password setup.
- **English Localization:** Translated and standardized all new Settings UI elements, modals, and synchronizing workflows to match the rest of the application.
- **Local Data Backup Clarity:** Refined Settings category and descriptions to clearly distinguish local file backups from cloud sync.

**v2.1.6:**
- **Swipe Navigation:** You can now smoothly swipe left and right to navigate between the different pages in the app.

**v2.1.5:**
- **Yearly Overview:** All months now consistently show the distance walked.
- **History:** Monthly group headers now turn green when the goal for that month is reached.
- **Settings:** Removed Daily Reminders. Updated the Roadmap to include Google Health Connect Integration.

**v2.1.4:**
- **Monthly History Grouping:** Walks in the History tab are now automatically grouped by month with collapsible sections.
- **Monthly Totals:** Each month now displays the total distance walked directly in the header.
- **Auto-Expand:** The most recent month is automatically expanded for quick access.

**v2.1.3:**
- Added the ability to manually select the time of the walk instead of defaulting to 'Now'.
- Implemented a festive "Goal Reached" graphic when progress reaches 100% or more.

**v2.1.1:**
- Added Settings navigation to sub-headers (Log Walk, Goal Setup, History).
- Added Last Backup date display with 12h/24h format support in Settings.
- Added a brand new Yearly Overview Statistics screen.
- Improved header styling across all pages to prevent overlap with the Android status bar.
