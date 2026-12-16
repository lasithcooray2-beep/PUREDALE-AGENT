PUREDALE PUBLIC WEBSITE — DEPLOYMENT NOTES

Files:
- index.html: public homepage for Google Search
- app.html: private management app with Firebase sign-in gate
- firebase.json: Firebase Hosting configuration
- firestore.rules: per-user Firestore access rules
- robots.txt and sitemap.xml: search-engine discovery

Important:
1. The proposed Hosting address is https://puredale-local-system-linked.web.app.
   Firebase assigns/validates the final site ID during Hosting setup; this URL is not live until deployed.
2. Before deploying, confirm that the Firebase project is puredale-local-system-linked.
3. Deploying firestore.rules replaces the project's active Firestore rules. Review first if other apps
   in this Firebase project use additional collections/rules. These rules preserve access to users/{uid}/appData/*
   and deny other paths by default.
4. The app's private UI is gated by Firebase Authentication. Firestore rules are the actual data protection.
5. Do not publish sales/customer data in the public homepage.
6. Google indexing is not immediate and cannot be guaranteed. After deployment, verify the domain in
   Google Search Console and submit /sitemap.xml.
