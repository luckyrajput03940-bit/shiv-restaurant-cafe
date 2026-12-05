# Shiv Restaurant's Cafe — Android APK build project

This is an Expo / React Native project prepared for an Android APK build.

## Build an installable APK
A real APK has not been compiled in this workspace. To build it, you need an Expo account and EAS Build (cloud build service).

1. Install Node.js on a computer.
2. Unzip this project and open a terminal in its folder.
3. Run:
   ```bash
   npm install
   npm install -g eas-cli
   eas login
   eas build:configure
   eas build --platform android --profile preview
   ```
4. When the cloud build finishes, EAS provides an APK download link. Download it and install it on your Android phone.

## Project details
- App name: Shiv Restaurant's Cafe
- Android package: com.shivrestaurant.cafe
- Restaurant WhatsApp order number: 8445209805
- Menu: starter menu transcribed from the menu photos supplied in the conversation

## Important launch checks
- Verify every menu item and price against the original printed menu. Some unclear prices are set to Price on request.
- Confirm restaurant address, opening hours, delivery radius and charges.
- Test WhatsApp ordering on the restaurant phone.
- This starter does not include online payment processing, live order database, push notifications, or a restaurant admin login.
- Before public release, add a privacy policy and complete Google Play developer account and app listing requirements.
