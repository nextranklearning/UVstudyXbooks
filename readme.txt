UVstudyX BOOKS — FIREBASE AUTHENTICATION + BOOK ORDERING

Existing project structure and Firebase project are preserved.

ADMIN SIGN-IN
- The admin panel now uses Firebase Email/Password Authentication.
- No admin password is stored in frontend source, HTML, localStorage, or sessionStorage.
- The signed-in UID must have a Firestore document at admins/{uid} with role: "admin".
- Create/authorize the account in Firebase Console > Authentication > Users.
- The Firestore admins document is managed manually by the project owner; website rules deny all writes to admins.

FIRESTORE
- Existing books collection and document IDs are preserved.
- Public read access is enabled for books.
- Only signed-in UIDs whose admins/{uid}.role equals "admin" can create, update, or delete books.
- Legacy books without createdAt/orderIndex remain loadable because the client fetches the full collection without orderBy.
- Reordering writes orderIndex only; book URLs and content fields are preserved.

FIREBASE CONSOLE SETUP
1. Authentication > Sign-in method: enable Email/Password.
2. Authentication > Users: create the intended admin account (or use the existing one).
3. Copy that account's UID. In Firestore, ensure admins/{UID} exists with role (string) = admin.
4. Publish the included firestore.rules. Confirm the deployed rules match this file.
5. Host the site on the authorized domain and test sign-in, book reads, and admin writes.

IMPORTANT
- Firebase web config and the ImgBB upload key are client-side values used by the existing site; they are not Firebase service-account credentials.
- Never add service-account JSON or private keys to this project.
- Firebase Auth + Firestore permissions must be tested in the live Firebase project. Local syntax checks do not prove live permissions.
