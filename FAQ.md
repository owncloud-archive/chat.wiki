## Strophe can't connect

If you are using ejabberd, add the mod_http_bind to the modules object:
````
{modules,
    [
        {mod_http_bind, []}
    ]
}.
````
Restart ejabberd:
````
sudo ejabberdctl restart
````

## Shipped Backends

 - och (stable)
 - xmpp (in development)

## Enabling a backend

You can enable a chat backend via the admin panel of your owncloud installation or via the command line.

### Via admin
![backend](https://cloud.githubusercontent.com/assets/2996275/5517670/01150378-88f5-11e4-918c-14c1176b47ea.png)

### Via command line

Run the following command in the root of your owncloud installation to enable a chat backend:
````
./occ chat-backend:enable backend
````
Replace `backend` with the id of the backend you want to enable, e.g. `och`.

Run the following command in the root of your owncloud installation to disable a chat backend:
````
./occ chat-backend:disable backend
````
Replace `backend` with the id of the backend you want to enable, e.g. `och`.

## CSP - Content Security Policy
````
// bosh server is at xmpp.example.com:5280/htt-bin
'custom_csp_policy' =>
        "default-src 'self' xmpp.example.com:5280/htt-bind ; script-src 'self' 'unsafe-eval'; ".
        "style-src 'self' 'unsafe-inline'; frame-src *; img-src *; ".
        "font-src 'self' data:; media-src *",
````

## Uninstall Chat app
You'll have to remove the chat tables in your database via an OCC command:
````
occ chat:uninstall
```
[Documentation about OCC command](https://doc.owncloud.org/server/8.0/admin_manual/configuration_server/occ_command.html?highlight=occ)


