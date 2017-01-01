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

## Example c_id

```
// static bool pipe_piece_crtc(void *c, void *p)
struct pipe_internal *pipe = p;
drmModeRes *res = pipe->connector->res;
pipe->crtc_id = res->crtcs[crtc_index];
// ...
// static struct sp_dev *create_sp_dev_from_name(char *name)
struct sp_dev *dev;
dev = calloc(1, sizeof(*dev));
strcpy(devPath, "/dev/dri/");
strcat(devPath, name);
fd = open(devPath, O_RDWR);
dev->fd = fd;
r = drmModeGetResources(dev->fd);
dev->num_crtcs = r->count_crtcs;
dev->crtcs = calloc(dev->num_crtcs, sizeof(struct sp_crtc));
for (i = 0; i < dev->num_crtcs; i++) {
  dev->crtcs[i].crtc = drmModeGetCrtc(dev->fd, r->crtcs[i]);
  if (!dev->crtcs[i].crtc) {
    printf("failed to get crtc %d\n", i); goto err;
  }
  dev->crtcs[i].pipe = i;
}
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
  - `struct pipe_ctx ctx = {connector_count, connectors, self->crtc_mask, self->connector_ranks, UINT32_MAX, 0 }`
