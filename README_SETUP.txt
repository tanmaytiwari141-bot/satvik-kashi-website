SATVIK KASHI — Firebase-connected catalogue preview

FILES
- index.html: customer catalogue reads active products from Firestore.
- admin.html: admin phone OTP sign-in and product add/edit/delete.

IMPORTANT STATUS
- These files use Firebase project satvik-kashi.
- Product catalogue uses Firestore collection: products.
- Product photos are entered as external image URLs; Firebase Storage is not used.
- Customer checkout, customer OTP account, orders, payments, delivery tracking, and full admin authorization setup are NOT complete. Do not accept real payments or customer orders yet.

SECURITY SETUP REQUIRED BEFORE ADMIN WRITES WORK
1. Deploy both files on an authorized HTTPS domain (Firebase Hosting can host both).
2. In Firebase Console > Authentication > Settings > Authorized domains, add the hosting domain if it is not already listed.
3. Open admin.html on that domain and sign in using the store admin's phone number. Complete reCAPTCHA and OTP on your own device. Never share OTP.
4. After sign-in, the page displays the Firebase UID. Keep it private.
5. In Firestore > Rules, replace ADMIN_UID_HERE below with that UID, then publish. Do not use test mode or allow all writes.

RULES TO PUBLISH (replace ADMIN_UID_HERE with the admin UID)

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isAdmin() {
      return request.auth != null && request.auth.uid == "ADMIN_UID_HERE";
    }
    match /products/{productId} {
      allow read: if isAdmin() || resource.data.active == true;
      allow create: if isAdmin() && request.resource.data.keys().hasAll(['name','price','discount','stock','category','description','imageUrl','active']);
      allow update: if isAdmin();
      allow delete: if isAdmin();
    }
    match /{document=**} {
      allow read, write: if false;
    }
  }
}

NOTE: The current customer page only reads active products. The admin page requires a UID allowlist in rules for read/write access. First OTP sign-in can happen before that rule is added; Firestore access will remain denied until the correct UID is added.
