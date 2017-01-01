1. [drmModeCrtcSetGamma](https://sourcecodebrowser.com/libdrm/2.4.15/xf86drm_mode_8h.html#a95b96c1caeae6d2c1224800cc84fcb46)

## Example

```
float gamma = 2.2f;
float table = TABLE_LINEAR;
// get pipe from plumber
int fd = pipe.fd;
ret = set_gamma(fd, pipe.crtc_id, gamma_size, table, gamma);
// static int set_gamma(int fd, uint32_t crtc_id, int gamma_size, int gamma_table, float gamma)
res = drmModeCrtcSetGamma(fd, crtc_id, gamma_size, r, g, b);
```

## Example Plumber

- `alloc` memory for `plumber`
- `plumber->fd=-1`
- `plumber->crtc_mask = 0xffffffff` (end bs_drm_pipe_plumber_init, end bs_drm_pipe_plumber_new)
- `plumber->connector_ptr = &connector` (end bs_drm_pipe_plumber_connector_ptr)
- `plumber->crtc_mask = 0xFFFF` (end bs_drm_pipe_plumber_crtc_mask)
- (don't worry about `!internal` b/c chromebook will use internal display, not external display)
- `bs_drm_pipe_plumber_make`
  - for all `/dev/dri/card%d` (`0..DRM_MAX_MINOR`)
    - open file
    - `drmModeRes *res = drmModeGetResources(fd)`
    - run sum of valid fds and 'connectors'
  - organize array of `fd_connector *connectors` for foregoing
  - `struct pipe_ctx ctx = {connector_count, connectors, self->crtc_mask, self->connector_ranks, bs_rank_skip, 0 }`
