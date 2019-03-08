1. Add parent URL path (e.g., "^assets") that will be responsible for serving out the files:
```
onion *o = onion_new(O_THREADED);
onion_set_hostname(o, argv[3]);
onion_set_port(o, argv[4]);
onion_url *urls = onion_root_url(o);
onion_url_add(urls, "", handler_root);
onion_url_add(urls, "^assets", handler_assets);
```