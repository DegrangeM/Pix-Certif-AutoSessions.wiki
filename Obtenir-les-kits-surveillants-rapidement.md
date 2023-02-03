```javascript
{
    const ACCESS_TOKEN = JSON.parse(localStorage.getItem('ember_simple_auth-session')).authenticated.access_token;
    const SESSIONS = Array.from(document.querySelectorAll('.session-summary-list tbody tr')).map(x => x.querySelectorAll('td')).map(x => ({
        id: x[0].textContent.trim(),
        statut: x[8].textContent
    })).filter(x => x.statut === 'Créée')
    let p = Promise.resolve();
    for (let session of SESSIONS) {
        p = p.then(
            () => {
                window.open('https://certif.pix.fr/api/sessions/' + session.id + '/supervisor-kit?accessToken=' + ACCESS_TOKEN);
                return new Promise((resolve) => setTimeout(resolve, 1000));
            });
    }
}
```

<!--
```javascript
ACCESS_TOKEN = JSON.parse(localStorage.getItem('ember_simple_auth-session')).authenticated.access_token;
Array.from(document.querySelectorAll('.session-summary-list a[href^="/sessions/"')).forEach(x=>{x.setAttribute('href', 'https://certif.pix.fr/api' + x.getAttribute('href') + '/supervisor-kit?accessToken=' + ACCESS_TOKEN);})
```
-->