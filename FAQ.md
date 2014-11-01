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

Run the following command in the root of your owncloud installation:
````
./occ chat-backend:enable backend
````
Replace `backend` with the id of the backend you want to enable, e.g. `och`.


## Disabling a backend

Run the following command in the root of your owncloud installation:
````
./occ chat-backend:disable backend
````
Replace `backend` with the id of the backend you want to enable, e.g. `och`.

