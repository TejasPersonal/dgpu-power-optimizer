# Your dedicated GPU is draining your battery on Linux without you realizing

Linux software isn't built with battery efficiency on hybrid GPU setups in mind. The DGPU gets woken up multiple times, or even used, **without any benefit to you**.

The result: significantly faster battery drain, and many apps load slowly because they won't open until the DGPU wakes up, which can take a moment every time you launch one.

![Meme](meme.png)

I set out to find out **when and why the DGPU wakes up, and whether we can fix it.** The answer is **yes**.

---

## 🖥️ Test Setup

|                    |                           |
| ------------------ | ------------------------- |
| **Integrated GPU** | Intel Arc Graphics        |
| **Dedicated GPU**  | Nvidia RTX 4060           |
| **Vulkan support** | Both                      |
| **Distro**         | CachyOS (Arch-based)      |
| **Desktop**        | COSMIC (Wayland)          |
| **switcherooctl**  | Not active during testing |

---

## 🔧 Step 1: Prepare the Integrated GPU

Before optimizing the Nvidia GPU's suspended state, make sure the iGPU is ready to take over. Install:

- `intel-media-driver`: VAAPI (video encode/decode); installs mesa implicitly
- `vulkan-intel`: Vulkan support
- `mesa`: the driver

Optionally, install `intel-gpu-tools` to get `intel_gpu_top`, which lets you confirm GPU video decoding/encoding is happening on the iGPU during playback.

---

## 📊 Step 2: Monitor the DGPU's Power State

First, find your Nvidia GPU's PCI address. Mine is `0000:01:00.0`. Then poll its status:

```bash
watch -n 1 cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status
```

This checks every second:

- `suspended` = sleeping ✅ (good)
- `active` = drawing power, but not necessarily doing anything useful ⚠️

> **Don't use `nvidia-smi` to check this.** Running it wakes the GPU up, so it can't observe the suspended state. It's quite delicate.

---

## 🧪 Test Results

### ✅ Hybrid-GPU-friendly programs

- OpenGL-based programs
- Chromium-based browsers
- COSMIC apps (except `cosmic-player` while playing video)
- egui-based apps (I only tested `ytm-rs`)

### ❌ Hybrid-GPU-incompatible programs

**Apps that probe/wake the GPU momentarily:**

| App               | When                            | Cause  |
| ----------------- | ------------------------------- | ------ |
| Firefox           | First video played in a session | EGL    |
| Most GNOME apps   | Startup                         | Vulkan |
| Zed (code editor) | Startup                         | Vulkan |

> Generally, if a program has probed your DGPU once, it will wake it **again at exit** while "cleaning up".

**Apps that use the DGPU by default for rendering the UI:**

- `mpv` (Vulkan)
- `vkcube` (Vulkan)

**Apps that use the DGPU to decode/encode video:**

_(GStreamer is a multimedia framework widely used as the base for video players.)_

| App                     | When                         | Cause                                     |
| ----------------------- | ---------------------------- | ----------------------------------------- |
| mpv                     | Config contains `hwdec=auto` | mpv                                       |
| GStreamer-based players | Always                       | GStreamer decoder/encoder rank precedence |

**Apps that initialize the DGPU and leave it awake, unused:**

| App                     | When                                                                                                                        | Cause                              |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| mpv                     | Config contains `hwdec=auto`, even after the Vulkan and codec issues were resolved and processing was happening on the iGPU | mpv                                |
| GStreamer-based players | Multiple VAAPI drivers installed, even with processing on the iGPU after setting codec rankings to favor integrated         | The optional `libva-nvidia-driver` |

---

## 🎯 Root Causes

1. **Vulkan**
2. **EGL**
3. **mpv**
4. **GStreamer**

---

## ✅ The Fix

Solutions are quite simple.

### 1. Environment variables

Add these to `/etc/environment`:

```bash
# Gives Vulkan the GPU to use upfront so it doesn't probe
VK_LOADER_DRIVERS_SELECT=*intel*

# Forces the iGPU on EGL so it doesn't enumerate
__EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json

# Demotes Nvidia decoders so Intel decoders take precedence (GStreamer)
GST_PLUGIN_FEATURE_RANK=nvh264dec:256,nvh265dec:256,nvav1dec:256

# Forces Intel VAAPI. Optional: removing libva-nvidia-driver is recommended instead
LIBVA_DRIVER_NAME=iHD
```

### 2. mpv config

Add this to your preferred config file (I use `/etc/mpv/mpv.conf`):

```
# Chooses Intel VAAPI upfront so mpv doesn't touch the DGPU just to check available decoders
hwdec=vaapi
```

---

## 💡 Important Tip

Many system/resource monitoring tools **continuously probe the DGPU**, keeping it awake. Find a way to disable that, or use an alternate tool.

---

## 🔍 Different Hardware?

Systems with different GPUs need different settings, packages, and solutions. You can use the suspended-status poller to see when your DGPU wakes up, then use AI to find the _why_ and the solution. You most likely won't need entirely new solutions, just alternative settings to mine, which is manageable.

If you have a setup similar to mine, I'm pretty confident this will cover the majority of issues.
