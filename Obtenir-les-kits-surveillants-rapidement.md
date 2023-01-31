```javascript
ACCESS_TOKEN = JSON.parse(localStorage.getItem('ember_simple_auth-session')).authenticated.access_token;
Array.from(document.querySelectorAll('.session-summary-list a[href^="/sessions/"')).forEach(x=>{x.setAttribute('href', 'https://certif.pix.fr/api' + x.getAttribute('href') + '/supervisor-kit?accessToken=' + ACCESS_TOKEN);})
```