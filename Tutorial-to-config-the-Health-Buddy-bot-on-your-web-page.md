First step is load the bot script.

```html
<script src="https://storage.googleapis.com/push-webchat/widget-latest.js"></script>
```

After this, to initialize the bot, use the code below:

```javascript
const initialPayload = `hello ${this.detectUserLanguage() || 'en'}`;
WebChat.default.init({
        selector: '#webchat',
        initPayload: initialPayload,
        channelUuid: channelUuid,
        host: 'https://rapidpro.ilhasoft.mobi',
        title: 'HealthBuddy',
        inputTextFieldHint: "Type a question...",
        profileAvatar: require('@/assets/img/doctor-darker.png'),
        openLauncherImage: require('@/assets/img/doctor-square.png'),
        disableTooltips: true,
        docViewer: true,
        showFullScreenButton: true,
        autoOpen: true,
        hideWhenNotConnected: false,
        params: {
          images: {
            dims: {
              width: 712,
              height: 844
            }
          },
          storage: "local"
        },
});
```

The first line in the script is responsible to get the user language. The implementation of the function `detectUserLanguage()` depends on the your web page. So it is not explained here. The possibles code language sent to the bot can be find in this [link](https://www.metamodpro.com/browser-language-codes), but you need to check if your language is know by the bot. 

The `selector` property contains the element id of the html that is responsible to render the bot. The `initialPayload` property indicates the initial message send to the bot. In this case, it is the user language. To see more information about other properties and how to configure the bot appearance, go to the  [push web chat documentation](https://github.com/push-platform/push-webchat) or this [tutorial](https://docs.ilhasoft.mobi/l/en/channels-category/untitled-article-en). 

If you need to change the bot language without reload the page, you can use the code below:

```javascript
const message = `hello ${this.detectUserLanguage() || 'en'}`;
WebChat.send(message);
```

And if you need open or clear the chat bot, use:

```javascript
WebChat.open();
WebChat.clear();
```

In this [repository](https://github.com/bothub-it/health-buddy-widget) you can view a sample in details how you can configure the bot of Health Buddy and change your appearance.  