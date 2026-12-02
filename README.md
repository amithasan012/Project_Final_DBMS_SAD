# Recipe Sharing - A Firebase-Based Recipe Community App

<p align="center">
  <img width="512" height="512" alt="recipe-book" src="https://github.com/user-attachments/assets/7cc9a0f0-1791-4610-8162-5c107566d776" />

</p>

<p align="center">
  <strong>Share recipes, discover cuisines, and cook together.</strong>
</p>

## Objective

The objective of **Recipe Sharing** is to provide a simple and secure Android platform where home cooks can discover recipes and share their own cooking ideas. Users can create an account, add one recipe photo with a title, cuisine, rating, and ingredients/instructions, search recipes by title or cuisine, and manage only the recipes that they created.

## Introduction

Recipe Sharing is a Kotlin Android application developed in Android Studio with Firebase Authentication and Cloud Firestore. The application focuses on a clear student-project workflow rather than complex commercial features: a user signs in, browses recipes, searches the feed, shares a recipe, and can later edit or delete their own recipe.

The UI uses a high-contrast blue design with black input text and hints for visibility, white primary-button labels, and live Firestore lists. The project uses **Cloud Firestore**, not Firebase Realtime Database, and avoids paid APIs. Because Firebase Cloud Storage requires a billing-enabled project under current Firebase policy, the app compresses a selected recipe image and saves a small data URI inside the Firestore recipe document. 

## Features

### Account Management

- Register with a unique username, email address, password, and password confirmation.
- Reserve case-insensitive unique usernames through the `usernames/{lowercaseUsername}` collection.
- Sign in with Firebase email/password authentication.
- Restore an existing authenticated session when the app is reopened.
- Send a password-reset email from the Login screen.
- Change a password after confirming the current password.
- Log out securely from the navigation drawer.

### Recipe Management

- Add exactly one recipe image for each recipe post.
- Enter a recipe title, cuisine, one-to-five rating, and 10–1024 character ingredients/instructions.
- Preview the selected recipe image before sharing.
- Compress and resize the selected image before saving so it stays inside a Firestore-safe document size.
- View only the current user's posts on **My Recipes**.
- Edit a recipe title, cuisine, rating, ingredients/instructions, or image from an inline editor.
- Delete a recipe after a confirmation dialog.

### Recipe Discovery

- Browse a live RecyclerView feed of shared recipe cards.
- Each card includes the recipe image, title, cuisine, rating, username, date, and recipe details.
- Search while typing by **recipe title** or **cuisine**.
- Search is case-insensitive: `Italian`, `italian`, and `ITALIAN` return the same matching results.
- Pull down to refresh the recipe feed.

### Navigation and Security

- Navigation drawer: Feed, Add Recipe, My Recipes, Change Password, and Log Out.
- Drawer header displays the current user's username and email.
- Firestore rules require authentication and enforce recipe ownership.
- A user can update or delete a recipe only when the stored `uid` matches their Firebase Auth UID.
- Private `users/{uid}` profiles remain protected; recipe cards store the display username needed by the public feed.
- Clear validation, loading states, and network error messages are included.

## Workflow

### New User

1. Open the app and select **Create an account**.
2. Enter a unique username, valid email address, password, and matching confirmation password.
3. Firebase Authentication creates the account and a Firestore transaction reserves the lowercase username.
4. The user is taken to the Recipe Feed.

### Signed-In Cook

1. Browse recent recipes on the Feed.
2. Use the search box to find a recipe title or cuisine.
3. Open the drawer and select **Add Recipe**.
4. Select one local JPG/PNG recipe image, enter the title/cuisine, choose a rating, and write ingredients/instructions.
5. Select **Share Recipe**; the compressed image and recipe data are saved to Firestore.
6. Open **My Recipes** to edit the recipe or delete it after confirmation.
7. Use **Change Password** or **Log Out** from the drawer when needed.

## Methodology

The application follows a standard Android architecture suitable for a small Kotlin/Firebase project:

- **Kotlin + XML:** Kotlin manages application behaviour; XML provides the Android layouts.
- **Single Activity + Fragments:** `MainActivity` hosts navigation and the drawer. Individual Fragments provide Login, Register, Feed, Add Recipe, My Recipes, and Change Password screens.
- **Repository pattern:** `FirebaseRepository` keeps Firebase calls separate from UI code.
- **Firebase Authentication:** Handles email/password account creation, sign-in, session persistence, password-reset email delivery, reauthentication, and password updates.
- **Cloud Firestore:** Stores users, username reservations, and recipe documents. Snapshot listeners provide live Feed/My Recipes updates.
- **ImageCodec:** Uses Android's Open Document picker, retains image read access, reduces image size, JPEG-compresses it, and converts it to a small data URI before sharing.
- **Firestore Security Rules:** Protect user profiles, username reservations, and recipe ownership on the server side.

## Application Benefits

- Gives home cooks a focused place to share recipes and food ideas.
- Makes recipes easier to understand by presenting title, cuisine, rating, image, author, date, and instructions in one card.
- Supports instant recipe/cuisine discovery through live search.
- Gives authors control over their own content without allowing them to modify another user's recipe.
- Uses Firebase services appropriate for a small classroom/demo application without requiring paid APIs.

## Screenshots

> **Note:** The images below are blue UI mock-ups created from the implemented XML layouts. Replace the files inside `docs/images/` with emulator screenshots before publishing if real runtime screenshots are required.

### Account Management

| Login | Create Account | Change Password |
|---|---|---|
| <img width="1080" height="2340" alt="image" src="https://github.com/user-attachments/assets/5582d697-df4f-451c-9f11-d966aad8dc99" />
 | <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/f5946260-261b-4c2e-a190-0acbe99e6809" />
 | <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/e2acc141-1bdf-4b25-96b8-27e621aacfa8" />
 |

### Recipe Discovery and Navigation

| Recipe Feed and Search | Navigation Drawer |
|---|---|
| <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/13d8f4ea-7fce-48de-b3f8-7a849141dcca" />
 | <img width="1080" height="2340" alt="image" src="https://github.com/user-attachments/assets/defebf66-7cff-455d-a35c-5669d1788a5a" />
 |

### Recipe Creation and Management

| Add Recipe | My Recipes / Inline Edit |
|---|---|
| <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/04598081-1251-4137-ba36-ae254cba2226" />
 | <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/fd626c88-6d2d-431f-b07c-d1cbf2f3412a" />
 |

## Firebase Data Design

```text
users/{uid}
  uid, username, usernameLowercase, email, createdAt

usernames/{lowercaseUsername}
  uid, username

recipes/{recipeId}
  uid, username
  recipeTitle, recipeTitleLowercase
  cuisine, cuisineLowercase
  rating, description, recipeImageBase64
  createdAt, updatedAt
```

## Getting Started

1. Download or clone this repository.
2. Open the outer **`RecipeSharing`** folder in Android Studio — do not open only the `app` folder.
3. Wait for Gradle sync to finish.
4. Create a Firebase project and register an Android app with this package name:

   ```text
   com.recipesharing.app
   ```

5. Download Firebase's `google-services.json` file and place it here:

   ```text
   RecipeSharing/app/google-services.json
   ```

6. Enable **Email/Password** under Firebase Console → Authentication → Sign-in method.
7. Create a **Cloud Firestore** database in Production mode.
8. In Firebase Console → Firestore Database → Rules, publish the contents of:

   ```text
   firebase/firestore.rules
   ```

9. Select an emulator or Android device and click **Run ▶** in Android Studio.

> Do not paste `firebase/firestore.rules` into **Realtime Database → Rules**. This project uses Cloud Firestore, and the two rule formats are different.

## Requirements

- Android Studio with JDK 17 support
- Android SDK / emulator or a physical device running API 24 (Android 7.0) or newer
- Internet connection for Firebase services and Gradle dependency download
- Firebase project with Authentication and Cloud Firestore enabled
- `google-services.json` placed in `app/` (not included in the repository because it belongs to your Firebase project)

## Project Structure

```text
RecipeSharing/
├── app/
│   ├── src/main/java/com/recipesharing/app/
│   │   ├── data/       # RecipePost model and Firebase repository
│   │   ├── ui/         # Activity, fragments, RecyclerView adapter
│   │   └── util/       # Image compression and view helpers
│   └── src/main/res/   # XML layouts, theme, navigation, menu, drawables
├── docs/
│   ├── images/         # README logo and UI mock-ups/screenshots
│   ├── Recipe_Sharing_Project_Report.docx
│   └── Recipe_Sharing_Project_Presentation.pptx
├── firebase/
│   ├── firestore.rules
│   └── storage.rules   # disabled reference; Cloud Storage is not used
├── README.md
└── build.gradle.kts
```

## Testing Checklist

- [ ] Invalid email, missing password, mismatched password, and duplicate username show clear feedback.
- [ ] A remembered signed-in user opens directly on the Recipe Feed after restarting the app.
- [ ] A recipe cannot be shared without one image, title, cuisine, rating, and valid ingredients/instructions.
- [ ] Search matches recipe-title and cuisine values without case sensitivity.
- [ ] A user can edit or delete only their own recipes.
- [ ] Incorrect current password is rejected during password change.
- [ ] Password-reset email requests show clear feedback from the Login screen.
- [ ] Logging out returns to Login and does not reopen authenticated pages with Back.

## Contributions

This is a student project. Improvements and suggestions are welcome. Before adding a feature, keep the project's free-plan requirement and Firebase security rules in mind. If you change the Firestore document structure, update `firebase/firestore.rules` at the same time.

## Contact

```text
mihirima432@gmail.com
```

## Author

**Naima Akter Mithila**  
**2320411**  
*Department of CSE*  
*University of Brahmanbaria*  
**Year:** 2026
