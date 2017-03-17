# Checklist for new pages

* `render()` method must call separately `renderMainPanel()` and `renderAdminPanel()`.
    - The latter is subject to the user being logged in

* `currentUser`, relevant *subscriptions*, and `loading` status must be passed as `props` to the page
