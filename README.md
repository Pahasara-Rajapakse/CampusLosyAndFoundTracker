# Campus Lost & Found Tracker

Campus Lost & Found is a cross-platform mobile application for posting, finding, updating, and removing notices about items lost or found around a campus. It provides a simple shared notice board so students and staff can quickly publish an item description, select a location, add a contact number, and track whether the item is still lost or has been found.

The app is built with Expo, React Native, Expo Router, and TypeScript. Data is stored in Cloud Firestore, allowing every open app instance to receive live updates without manually refreshing the screen.

## Features

- Create a lost or found notice with:
  - Item name
  - Campus location
  - Contact number
  - Lost or Found status
- View live notices from Cloud Firestore.
- Filter the notice feed by **All**, **Lost**, or **Found**.
- See summary counts for lost and found items.
- Quickly toggle an item's status between Lost and Found.
- Edit an existing notice.
- Delete a notice with a confirmation prompt.
- Sort notices by their Firestore creation timestamp, newest first.
- Responsive Expo Router interface for Android, iOS, and web.
- Loading, empty, validation, and connection-error states.

## Technology Stack

| Area | Technology |
| --- | --- |
| Framework | React Native with Expo SDK 58 |
| Navigation | Expo Router |
| Language | TypeScript |
| Backend | Firebase Cloud Firestore |
| UI | React Native components and StyleSheet |
| Icons | Expo Vector Icons (`@expo/vector-icons`) |
| State Management | React hooks |
| Package Manager | npm |

## Application Overview

The application uses a single main screen containing the header, item statistics, status filters, live item feed, and create/edit modal. The UI reads and writes a shared Firestore collection, while `onSnapshot` keeps the local list synchronized with real-time database changes.

### Main Screen

[src/app/index.tsx](src/app/index.tsx) provides the complete user interface and client-side behavior:

- Opens a modal for creating or editing notices.
- Validates that item name, location, and contact fields are not empty.
- Displays Lost and Found totals.
- Filters the visible item list by status.
- Toggles an item's status.
- Confirms before deleting an item.
- Displays loading and connection states.

### Firestore Service

[src/services/itemService.ts](src/services/itemService.ts) contains the application's Firestore CRUD operations:

- `addItem` creates a document.
- `subscribeToItems` listens for real-time collection updates.
- `updateItem` edits item details.
- `toggleItemStatus` changes Lost to Found or Found to Lost.
- `deleteItem` permanently removes a document.

### Firebase Configuration

[src/config/firebaseConfig.ts](src/config/firebaseConfig.ts) initializes the Firebase Web SDK and exports the Firestore database instance.

### Routing

[src/app/_layout.tsx](src/app/_layout.tsx) is the Expo Router root layout and hides the default navigation header.

## Firestore Data Model

The app stores records in the `lost_items` collection.

```text
lost_items/{itemId}
├── title: string
├── location: string
├── contact: string
├── status: "Lost" | "Found"
└── createdAt: server timestamp
```

Records are queried with `createdAt` in descending order, so the most recently posted items appear first.

## Firebase Setup

1. Create or open a Firebase project at the Firebase Console.
2. Enable **Cloud Firestore** and choose a database location.
3. Register a Web app in the Firebase project settings.
4. Copy the Web app configuration values.
5. Replace the configuration object in [src/config/firebaseConfig.ts](src/config/firebaseConfig.ts) with the values for your Firebase project.

The app is currently configured for the `lost_items` collection. Firebase security rules must allow the operations needed by the app to read, create, update, and delete documents.

For a production application, add authentication and restrict Firestore access. A basic development rule is not sufficient for a secure public deployment. Configure rules that verify the authenticated user and, when needed, restrict modifications to the user who created each notice.

Example collection document structure:

```ts
{
  title: "Black Umbrella",
  location: "Science Faculty Canteen",
  contact: "077-1234567",
  status: "Lost",
  createdAt: serverTimestamp(),
}
```

## Prerequisites

- Node.js 18 or newer recommended
- npm
- Expo Go or an Android/iOS simulator
- A Firebase project with Firestore enabled
- An internet connection

## Installation

Clone the repository and install dependencies:

```bash
git clone <your-repository-url>
cd CampusLostAndFound
npm install
```

Configure Firebase as described above, then start the Expo development server:

```bash
npx expo start
```

### Run on a Platform

Start with a platform-specific command:

```bash
npx expo start --android
npx expo start --ios
npx expo start --web
```

You can also use the scripts declared in [package.json](package.json):

```bash
npm run android
npm run ios
npm run web
```

Scan the QR code with Expo Go for Android or iOS, or open the web target in the browser. Native builds require the corresponding simulator or device setup.

## Project Structure

```text
CampusLostAndFound/
├── assets/
│   └── images/
├── src/
│   ├── app/
│   │   ├── _layout.tsx       # Expo Router root layout
│   │   └── index.tsx         # Main lost-and-found screen
│   ├── config/
│   │   └── firebaseConfig.ts # Firebase initialization
│   └── services/
│       └── itemService.ts    # Firestore CRUD and live listener
├── app.json                  # Expo application configuration
├── package.json              # Dependencies and npm scripts
└── tsconfig.json             # TypeScript configuration
```

## User Workflow

1. Open the app to view live Lost and Found notices.
2. Use **All**, **Lost**, or **Found** to filter the feed.
3. Select **Post** to open the notice form.
4. Enter the item name, location, contact number, and status.
5. Publish the notice to Cloud Firestore.
6. Use **Mark as Found** or **Mark as Lost** to update status.
7. Use the edit icon to change notice details.
8. Use the delete icon to remove a notice after confirming the action.

## Validation and Error Handling

- Required form fields are checked before a notice is submitted.
- The submit button is disabled while a Firestore operation is running.
- Firestore listener errors display a connection alert.
- Create, update, toggle, and delete failures are logged and shown as user alerts.
- Delete operations require confirmation.
- The UI shows a loading indicator while initial Firestore data is syncing.

## Scripts and Quality Checks

Run the Expo linter:

```bash
npm run lint
```

Run the TypeScript compiler without emitting files:

```bash
npx tsc --noEmit
```

Diagnose Expo dependency and configuration issues:

```bash
npx expo-doctor
```

## Configuration Notes

- App name: `CampusLostAndFound`
- Expo Router scheme: `campuslostandfound`
- Default orientation: portrait
- Web output mode: server
- React Compiler: enabled
- Typed routes: enabled
- Firestore collection: `lost_items`

## Current Scope

This version is an educational CRUD and real-time synchronization project. It does not currently include:

- User accounts or authentication
- Role-based permissions
- Image uploads
- In-app messaging
- Push notifications
- Map or location selection
- Search by item name
- Pagination
- Automated moderation
- Report or abuse handling

These areas can be added in future iterations, together with Firebase Authentication and more restrictive Firestore security rules.

## Security and Privacy

Do not publish sensitive phone numbers or personal information unnecessarily. The current app stores contact information as plain text in Firestore, and deletion is permanent.

Before a public release:

- Enable Firebase Authentication.
- Apply authentication and ownership checks in Firestore rules.
- Validate data on the server or through Firebase security rules.
- Avoid logging sensitive user data.
- Review Firebase usage and billing limits.
- Add moderation for inappropriate or fraudulent notices.

## Troubleshooting

### Firestore data does not appear

- Confirm that Firestore is enabled in Firebase.
- Verify the Firebase Web configuration values.
- Check that the security rules allow read access.
- Check the Expo terminal and device logs for listener errors.

### A create, edit, toggle, or delete operation fails

- Confirm that the app has network access.
- Check Firestore security rules.
- Ensure the Firebase project is active.
- Review the Firebase console for quota or permission issues.

### Expo does not start

```bash
npm install
npx expo start --clear
```

## License

No license has been added to this repository. Add a license file before distributing or publishing the project publicly.