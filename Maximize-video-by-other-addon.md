For example: [Foxy Gestures](https://addons.mozilla.org/zh-TW/firefox/addon/foxy-gestures/)
```
executeInBackground(() => {
    getActiveTab(tab => {
        chrome.runtime.sendMessage('MaximizeVideo@ettoolong', {
            action: 'maximizeVideo',
            tabId: tab.id
            autoSelect: true,
            supportFlash: true,
            minWidth: 100,
            minHeight: 100
        });
    });
}, []);
```

optional parameters (If not provide, use preference in Maximize Video):
* autoSelect: boolean
* supportFlash: boolean
* minWidth: integer
* minHeight: integer

