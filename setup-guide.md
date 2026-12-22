# Setup (to use real Gmail login and a shared register)

1. Go to console.firebase.google.com and create a project.
2. Authentication > Sign-in method: enable **Google** and **Email/Password**.
3. Authentication > Users > Add user: `admin@lab.local` with a strong password. Do this first. In the app the user name is `admin`.
4. Create a **Firestore Database**, open **Rules**, paste the rules below and publish.
5. Project settings > Your apps > Web: copy the config object into `index.html` in place of `null`.
6. Host `index.html` (Firebase Hosting or Netlify). Add that site's domain under Authentication > Settings > Authorized domains. Gmail login does not work by double-clicking the file.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /entries/{id} {
      function admin() { return request.auth != null && request.auth.token.email == 'admin@lab.local'; }
      function mine() { return request.auth != null && resource.data.uid == request.auth.uid; }
      allow read: if admin() || mine();
      allow create: if request.auth != null && request.resource.data.uid == request.auth.uid;
      allow update: if mine() && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['out']);
    }
  }
}
```
