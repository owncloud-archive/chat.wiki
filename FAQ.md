**Strophe can't connect**
````
Add the mod_http_bind to the modules object:
{modules,
    [
        {mod_http_bind, []}
    ]
}.
````