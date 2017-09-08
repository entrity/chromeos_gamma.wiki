Redshift provides a great effect and a decent interface. See [Redshift source code](https://github.com/jonls/redshift/blob/master/src/gamma-randr.c)

** Command line interface **
```
redshift -O 3000 # manual one-shot turn-on
redshift -x # turn off
```


** src/gamma-randr.c **
```
#include <xcb/xcb.h>
#include <xcb/randr.h>
/* ... */
colorramp_fill(gamma_r, gamma_g, gamma_b, setting);
/* Set new gamma ramps */
xcb_void_cookie_t gamma_set_cookie = xcb_randr_set_crtc_gamma_checked(state->conn, crtc, ramp_size, gamma_r, gamma_g, gamma_b);
error = xcb_request_check(state->conn, gamma_set_cookie);
```