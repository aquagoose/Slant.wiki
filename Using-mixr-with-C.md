Mixr is fully compatible with C. Its usage is nearly the same as the Rust API, however the functions have been converted to C-compatible functions. Just like the Rust API, you can have as many separate systems as you would like.

### Creating & Deleting a System
Creating and deleting a system uses these two functions:

```c
void* mxCreateSystem(AudioFormat format, uint16_t channels);

void mxDeleteSystem(void* system);
```