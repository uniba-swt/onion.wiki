1. Add parent URL path (e.g., "^assets") that will be responsible for serving out the files:
```
onion *o = onion_new(O_THREADED);
onion_set_hostname(o, argv[3]);
onion_set_port(o, argv[4]);
onion_url *urls = onion_root_url(o);
onion_url_add(urls, "", handler_root);
onion_url_add(urls, "^assets", handler_assets);
```

2. Define the handler function:


handler_assets
onion_shortcut_response_file

3. For macOS, you may need to define additional MIME types:
`mime.c`
```
onion_dict_add(onion_mime_dict, "pdf", "application/pdf", 0);
```
