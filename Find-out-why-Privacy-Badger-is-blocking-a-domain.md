Is Privacy Badger breaking a site by blocking too much? This page will help you find out why Privacy Badger learned to block a specific domain. You should follow the instructions here before filing a "broken site" issue report.

## 1. Find the culprit domain
Visit the broken site and open Privacy Badger's popup window. This will show you a list of domains next to sliders set to red, yellow, or green. Most likely, the culprit is one of the "blocked" domains (set to red).

Try toggling individual blocked domains to "allowed," then reload the page. Keep doing so until you find the domain or domains which, when unblocked, allow the page to load correctly. This domain is the *probable culprit*, and you'll need it for later.

## 2. Open Privacy Badger's extension background page

### In Chrome: 
1. Navigate to `chrome://extensions`
2. Enable "developer mode" in the top right corner
3. Click on the "background page" link in Privacy Badger's box
![Accessing the Chrome background page](https://i.imgur.com/Mu79MVm.png)
4. Select the Console tab

### In Edge: 
1. Navigate to `edge://extensions`
2. Enable "Developer mode" in the left Extensions pane
3. Click on the "background.html" link in Privacy Badger's box
![Accessing the Edge background page](https://i.imgur.com/vfBAkFf.png)
4. Select the Console tab

### In Firefox: 
1. Navigate to `about:debugging`
2. Click on "This Firefox"
3. Scroll down to find the entry for Privacy Badger and click "Inspect"
4. Select the Console tab

## 3. Copy the following JavaScript and paste it into the background page console
Replace "XXX" with the culprit domain you discovered above (NOT the domain of the broken site) and run it.

```javascript
(async function () {
  const { getBaseDomain } = await import('../lib/basedomain.js');
  const STR = getBaseDomain("XXX");
  let out = [],
    actionMap = badger.storage.getStore('action_map'),
    snitchMap = badger.storage.getStore('snitch_map');
  out.push("**** ACTION_MAP for " + STR);
  for (let domain of actionMap.keys()) {
    if (domain.indexOf(STR) != -1) {
      out.push(domain + " " + JSON.stringify(actionMap.getItem(domain), null, 2));
    }
  }
  out.push("**** SNITCH_MAP for " + STR);
  for (let base of snitchMap.keys()) {
    if (base.indexOf(STR) != -1) {
      out.push(base + " " + JSON.stringify(snitchMap.getItem(base), null, 2)); 
    }
  }
  if (out.length == 2) {
    console.log(
      "\n\nNo debug information found ...\n\n" +
      "Please double-check that you put in the correct \"culprit\" domain. " +
      "You want the domain that Badger blocks on the page. " +
      "You don't want the page's own domain.\n\n"
    );
  } else {
    console.log("\n\n" + out.join("\n") + "\n\n");
  }
}());
```

This should print the decisions your Badger reached for the domain in question and any related domains, as well as the sites where Badger saw these domains perform tracking actions.