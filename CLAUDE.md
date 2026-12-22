# 圣诞北欧！

- `index.html` is an encrypted wrapper: the trip page is decrypted in the browser and written with `document.write`.
- Keep the **back-to-Lyra button** when you rebuild `index.html`: the `addBack()` function in the wrapper script, the call `addBack()` right after `document.close()` in `open()`, and the `addBack();` before `tryStored();`. On phones (home-screen app) there is no browser back button, so without it the page can't be left. The button always opens the Lyra home page (`location.origin + '/'`).
- Bump the cache name `V` in `sw.js` when the page changes.
- Before rebuilding, read the live synced trip data and merge what the travellers changed (packing list, costs, logs) into the built-in data. Never ship over it.
- The service worker must only delete caches named `cn-v<number>`: `cn-img` holds photos not yet uploaded, and other apps share this origin.
- After every rebuild, test the wrapper itself (type the password, reload, scroll) and check that `#lyraBack` and `#lyraBack2` exist. `addBack()` must keep retrying until the page's `h1` exists.
- On phones the way back to Lyra is the first item of the page's own bottom bar (`#bnav [data-lyra]`), so the round `#lyraBack2` is hidden there. Keep one of them visible at all times.
