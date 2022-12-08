Mixr is fully compatible with C. Its usage is nearly the same as the Rust API, however the functions have been converted to C-compatible functions. Just like the Rust API, you can have as many separate systems as you would like.

This guide will give you all the info you need to use mixr in C.

## Structures
### AudioFormat
#### Implementation

```c
typedef struct {
    uint8_t channels;
    int32_t sampleRate;
    uint8_t bitsPerSample;
} AudioFormat;
```

### ChannelProperties
This struct contains an `InterpolationType` enum, which we define here:

```c
enum InterpolationType {
    NONE,
    LINEAR
};
```

#### Implementation
```c
typedef struct {
    double            volume;
    double            speed;
    double            panning;
    bool              loop;
    InterpolationType interpolationType;
} ChannelProperties;
```

### AudioResult
Many of mixr's Rust functions return `Result<(), AudioError>`. This has been translated over to C, with the `AudioResult` enum. Certain functions, such as `mxUpdateBuffer`, return an `AudioResult`, and if an error is encountered, silently fail. If no error is reported, `OK` is returned.

#### Example
```c
if (mxUpdateBuffer(...) != OK)
    printf("Failed to update buffer!");
```

#### Implementation

```c
enum AudioResult {
    OK,

    INVALID_BUFFER,
    INVALID_CHANNELS,
    NO_CHANNELS
};
```

### Creating & Deleting a System
Creating and deleting a system uses these two functions:

## Functions
### mxCreateSystem
Create a new audio system.

```c
void* mxCreateSystem(AudioFormat format, uint16_t channels);
```

### mxDeleteSystem
Delete the given audio system.

```c
void mxDeleteSystem(void* system);
```

### mxCreateBuffer
Create a new audio buffer.

```c
int32_t mxCreateBuffer(void* system);
```

### mxDeleteBuffer
Delete the given audio buffer.

```c
AudioResult mxDeleteBuffer(void* system, int32_t buffer);
```

### mxUpdateBuffer
Update the given buffer, with the given data.

```c
AudioResult mxUpdateBuffer(void* system, int32_t buffer, uint8_t* data, uintptr_t dataLength, AudioFormat format);
```

### mxPlayBuffer
Play the given buffer in the given channel.

```c
AudioResult mxPlayBuffer(void* system, int32_t buffer, uint16_t channel, ChannelProperties properties);
```

### mxQueueBuffer
Queue the given buffer on the given channel.

```c
AudioResult mxQueueBuffer(void* system, int32_t buffer, uint16_t channel);
```

### mxSetChannelProperties
Set the properties of a given channel while it is playing.

```c
AudioResult mxSetChannelProperties(void* system, uint16_t channel, ChannelProperties properties);
```

### mxPlay
Resume an already playing channel if it has been paused.

```c
AudioResult mxPlay(void* system, uint16_t channel);
```

### mxPause
Pause a channel, so it can be resumed later.

```c
AudioResult mxPause(void* system, uint16_t channel);
```

### mxStop
Stop a channel. Note: Once a channel has been stopped, `mxPlay` will have no effect.

```c
AudioResult mxStop(void* system, uint16_t channel);
```

### mxAdvance
Advance mixr by a sample.

```c
uint16_t mxAdvance(void* system);
```

### mxGetNumChannels
Query the number of channels available to mixr.

```c
uint16_t mxGetNumChannels(void* system);
```

### mxIsPlaying
Query if the given channel is playing a buffer.

```c
bool mxIsPlaying(void* system, uint16_t channel);
```

### mxGetAvailableChannel
Get an available channel that is not currently playing anything, if any are available.

```c
uint16_t mxGetAvailableChannel(void* system);
```

### mxSetBufferFinishedCallback
Set the callback that will be called when a buffer has finished playing.

```c
void mxSetBufferFinishedCallback(void* system, BufferFinishedCallback);
```

## Callbacks
### BufferFinishedCallback
```c
void BufferFinishedCallback(uint16_t channel, int32_t buffer) { ... }