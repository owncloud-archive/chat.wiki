**Strophe can't connect**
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
