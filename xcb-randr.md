Install:

```
sudo apt-get install libxcb-randr0-dev
```

...but my use of the redshift source as reference implementation suggests that xcb/randr isn't supported. The program compiles, but init gets a null response from `xcb_randr_query_version_reply`, and continuing regardless of this failure leads to a segfault.