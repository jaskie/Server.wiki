updated May 2025
##  1. Introduction
Current modern FFmpeg binaries for MS Windows are already compiled with pthreads support (--w32threads-disabled) which is mandatory for using additional mpegts UDP output parameters (e.g. bitrate, burst_bits, fifo_size, buffer_size). These additional output parameters are crucial for stable CBR output and for DVB-T compatible UDP streams.
FFmpeg with pthreads enabled uses an additional thread for capturing and sending UDP packets, avoiding spikes, bursts, packet loses and other inconsistencies.
Creating a real DVB-T compatible mpegts CBR stream can be a challenging task, especially with libx264 (software) or h264_nvenc (hardware) FFmpeg encoders. The only muxer capable of creating good CBR (using null packet padding/stuffing) is mpegts, and that's the muxer we want to use for DVB streaming anyway.

## 2. FFmpeg examples
Below are presented two simple FFmpeg command-line examples which create proper CBR
MPEG-TS multicast stream over UDP using libx264 (software encoding) or h264_nvenc
(hardware encoding).
### a. using libx264
```bash
ffmpeg -re -i input.mp4 \
    -c:v libx264 -preset veryfast -x264-params "nal-hrd=cbr:force-cfr=1" \
    -b:v 5200k -minrate 5200k -maxrate 5200k -bufsize 1120k \
    -pix_fmt yuv420p -g 50 \
    -c:a mp2 -b:a 192k \
    -f mpegts -muxrate 5600k \
    "udp://239.1.1.1:1000?pkt_size=1316&bitrate=5600000&burst_bits=280000"
```
### b. using h264_nvenc
```bash
ffmpeg -re -i input.mp4 \
    -c:v h264_nvenc -preset fast -rc cbr \
    -b:v 5200k -minrate 5200k -maxrate 5200k -bufsize 1120k \
    -pix_fmt yuv420p -g 50 \
    -c:a mp2 -b:a 192k \
    -f mpegts -muxrate 5600k \
    "udp://239.1.1.1:1000?pkt_size=1316&bitrate=5600000&burst_bits=280000"
```
## 3. CasparCG (this fork only!) examples
Both ffmpeg examples above can be easily translated into CasparCG `<stream>` consumer configurations:
### for using with `h264_nvenc` encoder
```xml
<stream>
 <path>udp://239.1.1.1:1000?pkt_size=1316&bitrate=5600000&burst_bits=280000</path>
 <vcodec>h264_nvenc</vcodec>
 <acodec>mp2</acodec>
 <narrow>false</narrow>
 <options>pix_fmt=yuv420p,g=50,preset=fast,rc=cbr,minrate=5200k,maxrate=5200k,bufsize=1120k,muxrate=5600k,pcr_period=30</options>
 <vrate>5200</vrate>
 <arate>192</arate>
 <video_stream_id>200</video_stream_id>
 <audio_stream_id>300</audio_stream_id>
 <output-metadata>service_provider="Test",service_name="Test"</output-metadata>
 <audio-metadata>language=en</audio-metadata>
 <video-metadata></video-metadata>
</stream>
```
or using `libx264` encoder:
```xml
<stream>
 <path>udp://239.1.1.1:1000?pkt_size=1316&bitrate=5600000&burst_bits=280000</path>
 <vcodec>libx264</vcodec>
 <acodec>mp2</acodec>
 <narrow>false</narrow>
 <options>pix_fmt=yuv420p,g=50,preset=veryfast,x264opts=nal-hrd=cbr:force-cfr=1,minrate=5200k,maxrate=5200k,bufsize=1120k,muxrate=5600k,pcr_period=30</options>
 <vrate>5200</vrate>
 <arate>192</arate>
 <video_stream_id>200</video_stream_id>
 <audio_stream_id>300</audio_stream_id>
 <output-metadata>service_provider="Test",service_name="Test"</output-metadata>
 <audio-metadata>language=en</audio-metadata>
 <video-metadata></video-metadata>
</stream>
```
## 4. Step-by-step parameters breakdown
### Encoding parameters part
`-x264-params "nal-hrd=cbr:force-cfr=1"`

Enables constant bitrate (CBR) mode with NAL HRD signaling. `force-cfr=1` ensures constant frame rate. Parameter is valid only for `libx264` encoder.

`-rc cbr`

Use Constant Bitrate rate control mode. Parameter is valid only for `h264_nvenc` encoder.

`-b:v 5200k`

Set target video bitrate to 5200 kbps. In case we want to have strict CBR, the target bitrate (`b:v`), minimum bitrate (`minrate`) and maximum bitrate (`maxrate`) parameters should be exactly the same.

`-minrate 5200k` / `-maxrate 5200k`

Equality forces the encoder to stay exactly at 5200 kbps which is essential for strict CBR.

`-bufsize 1000k`

Too small buffer (e.g. less than 10% of video bitrate) may limit quality in high-motion scenes while big buffer sizes (suggested optimal bufsize for mp4 encoding = 2x video bitrate) may still reproduce theoretically stable CBR stream over larger timing intervals (2s), causing bigger stream spikes and momentary fluctuations.

`-pix_fmt yuv420p`

Ensures the most compatible pixel format (required for broadcast or playback on many
devices).

`-g 50`

Set GOP (Group of Pictures) size to 50. Useful for controlling keyframe interval (e.g., 2s at 25
fps).

`-muxrate 5600k`

Set total output bitrate, including video, audio, and TS overhead (~400 kbps margin). 5600k includes 5200k (video) + 128k (audio) + ~5% for TS overhead.

### UDP Multicast Stream URL part
`udp://239.1.1.1:1000`

Destination IP (multicast) and port.

`?pkt_size=1316`

Standard MPEG-TS packet size (for compatibility with receivers).

`&bitrate=5600000`

The mpegts UDP output parameter bitrate is used to inform FFmpeg's internal muxer how much data (in bits per second) will be sent over the UDP transport. Actual CBR bitrate enforced by MPEG-TS muxer (muxrate) should be identical to output bitrate.

It is not required, but it helps FFmpeg:
- Schedule output packets more accurately
- Throttle the stream properly (if -re is used)
- Maintain smoother streaming behavior over networks

`&burst_bits=280000`

UDP burst size prevents flooding network buffers. The burst_bits parameter controls the maximum number of bits that FFmpeg is allowed to send in a single network burst over UDP. It helps to throttle the output data, prevents large packet spikes and simulates more consistent bit flow.
If burst_bits is too large, you risk network bursts, jitter, or dropouts. On the other hand, if it is too small, you might underutilize bandwidth, increasing latency.

The general formula to calculate optimal `burst_bits` is:

_burst_bits = bitrate (bps) × desired burst duration (seconds)_

![obraz](https://github.com/user-attachments/assets/0e216206-b062-415d-b0a1-be3d2cb0ccab)
