# OBS FFmpeg Custom CLI Encoder

⚠️ **Notice: Active Development and Releases are on GitLab** ⚠️

This GitHub repository serves solely as a mirror and pointer. The main source code, CI/CD pipelines, issue tracking, and compiled releases are hosted exclusively on our GitLab instance.

👉 **[Go to the Official Repository on GitLab](https://gitlab.furries.tech/furries.tech/obs-ffmpeg)** 👈

---

## 📌 About The Project

**OBS FFmpeg Custom CLI Encoder** is an OBS Studio video encoder plugin that runs a full, custom FFmpeg command instead of relying on a fixed set of UI toggles. It pipes raw video from OBS directly to a real `ffmpeg` binary and reads it back, giving you absolute control over your encoding pipeline.

**🤖 100% AI-Built, Under Human Supervision:** Every line of this C++ plugin and CI pipeline was written by AI (Claude), directed, reviewed, and hardware-tested by a human developer.

### ✨ Key Features
* **Full Command-Line Control:** Type your encoder and options exactly as you would in an FFmpeg terminal. If your FFmpeg build can do it, this plugin can do it.
* **Unlock Advanced Hardware Features:** Bypass OBS limitations to access full capabilities of `av1_amf`, `hevc_amf`, `h264_amf`, NVENC, QSV, and more.
* **Granular Rate Control:** Perfectly tuned for specialized setups, like using AMD AV1 in QVBR mode for flexible, quality-driven replay buffers.
* **Broad Codec Slots:** Output slots designed specifically for custom H.264, HEVC, and AV1 commands.
* **Cross-Platform:** Works seamlessly on both Windows and Linux, dynamically utilizing your local or custom-path `ffmpeg` executable.

## 🚀 Downloads, Issues, and Contributions

We do **not** monitor Issues, Pull Requests, or host release binaries on GitHub. 

To download the latest Windows `.dll` or Linux `.so`, view the full documentation, or report a bug, please visit the main repository:
🔗 **[gitlab.furries.tech/furries.tech/obs-ffmpeg](https://gitlab.furries.tech/furries.tech/obs-ffmpeg)**
