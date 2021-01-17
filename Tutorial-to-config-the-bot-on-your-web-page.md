To initialize the bot, use the code below:

```javascript
const initialPayload = `hello ${this.detectUserLanguage() || 'en'}`;
WebChat.default.init({
        selector: '#webchat',
        initPayload: initialPayload,
        channelUuid: 'f2cc9ec6-07f1-407a-8948-ece57761d88e',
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