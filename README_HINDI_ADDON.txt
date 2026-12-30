AMIT MODIFY APP - VERSION 1.1 UPDATE

Naye options:
1. SELECT INSTALLED GAME: Android launcher se launchable installed apps/games ki list.
2. Selected game open karne ka button.
3. EDIT APP / APK: user-owned APK choose karke scan karne aur custom app-name draft rakhne ka UI.
4. JSON save file picker ab bhi available hai.

Seemayen:
- Android app sandbox ke kaaran doosre installed game ke private data ko seedha read/write nahi kar sakta.
- APK scanner sirf archive structure inspect karta hai; app label/icon patch, APK rebuild ya signing nahi karta.
- Custom app name field abhi draft-only hai, APK binary me apply nahi hota.
- Coins/Gems JSON editor sirf user ki exported/accessible JSON save file me matching keys badalta hai.
- Online/server-side currency ya third-party game protection bypass nahi hota.

Android Studio/AndroidIDE me project open karke Gradle sync aur build karein.
