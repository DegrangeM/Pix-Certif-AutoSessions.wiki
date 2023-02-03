- Se rendre sur la page listant les certifications

- Modifier le nombre de certif à afficher afin que toutes les certifs de cette année soient afficher (le mettre à 100 par exemple)

- Ouvrir la console de développeur et coller le script en bas de cette page

- Le script va lancer le téléchargement de toutes les certifs affichées sur la page qui ont le statut `Créée` et dont l'année de la date de passation est égale à l'année en cours. Il faudra éventuellement accepter les téléchargements multiples. Chaque téléchargement est espacé d'une demi-seconde.

```javascript
{
    const ANNEE = new Date().getFullYear()
    const ACCESS_TOKEN = JSON.parse(localStorage.getItem('ember_simple_auth-session')).authenticated.access_token;
    const SESSIONS = Array.from(document.querySelectorAll('.session-summary-list tbody tr')).map(x => x.querySelectorAll('td')).map(x => ({
        id: x[0].textContent.trim(),
        site: x[1].textContent.trim(),
        date: x[3].textContent.trim(),
        statut: x[8].textContent
    })).filter(x => x.statut === 'Créée').filter(x => x.date.match(/[0-9]{4}/)[0] == ANNEE)
    let p = Promise.resolve();
    for (let session of SESSIONS) {
        p = p.then(
            () => fetch('https://certif.pix.fr/api/sessions/' + session.id + '/supervisor-kit?accessToken=' + ACCESS_TOKEN)
        ).then(
            r => r.blob()
        ).then(b => {
            console.log(session.site + '-' + session.id);
            const lien = document.createElement('a');
            lien.setAttribute('href', URL.createObjectURL(b));
            lien.setAttribute('download', session.site + '-' + session.id)
            lien.click();
            return new Promise((resolve) => setTimeout(resolve, 500));
        });
    }
    p = p.catch(e => { alert(e); });
}
```

<!--```javascript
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
```-->

<!--
```javascript
ACCESS_TOKEN = JSON.parse(localStorage.getItem('ember_simple_auth-session')).authenticated.access_token;
Array.from(document.querySelectorAll('.session-summary-list a[href^="/sessions/"')).forEach(x=>{x.setAttribute('href', 'https://certif.pix.fr/api' + x.getAttribute('href') + '/supervisor-kit?accessToken=' + ACCESS_TOKEN);})
```
-->