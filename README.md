# 病友交流群 · shared schedule

A one-page shared calendar: everyone with the link can see where people in their group will be, and add their own stops.

- Hosting: GitHub Pages (this repository)
- Data: Google Firebase Firestore (config at the top of `index.html`)

## Admin mode
Open the site once with `#admin` at the end of the address (for example `https://<you>.github.io/<repo>/#admin`).
That browser can then rename the page, create, rename and delete groups, and edit anyone's stops.

## Firestore rules
Paste this under Firestore Database → Rules so the site keeps working after test mode expires:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{col}/{id} {
      allow read, write: if col in ['plans', 'groups', 'meta', 'approvals', 'shares'];
    }
  }
}
```

Anyone with the link can read and change the data, so only share the link with people you trust.
