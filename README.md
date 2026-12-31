# FrameTranscode v0.1.0

FrameTranscode converts an explicitly selected local clip to a **full-resolution** documented delivery or preservation profile. It is not a proxy downscaler or clip joiner. It refuses uncertain conversions and publishes only after checking the actual encoded result.

## Requirements and run

Python 3.10+, FFmpeg and FFprobe on PATH, with FFV1 and libx264 encoders. The Python package has no runtime dependencies, account, cloud, or paid-service requirements.

From the extracted source folder:

```
python -m frametranscode --help
python -m frametranscode "source.mov" --profile archive-ffv1 --out "archive.mkv" --report "archive_report.json"
python -m frametranscode "source.mov" --profile view-h264 --out "view.mov" --report "view_report.json"
```

Or install as a command:

```
python -m pip install .
frametranscode --version
```

Select exactly one local media file; output must be a new file in an existing directory, with the extension required by the profile. Optional verification report must be a new JSON file. A JSON result is also printed to stdout. No source or existing destination is changed.

## Profiles

| Profile | Container | Video | Audio |
|---|---|---|---|
| archive-ffv1 | MKV | FFV1 level 3, slice CRC, original decoded pixel format and full resolution; every decoded pixel hash verified | Original decoded signed integer 16-bit or 32-bit PCM; exact sample sequence hash |
| view-h264 | MOV | H.264 CRF 20, full resolution, 8-bit 4:2:0 **lossy**; timing and dimensions verified, not pixel equality | 24-bit canonical PCM, source rate and channels preserved; exact canonical decoded sample hash |

The archive profile is lossless **relative to the supported decoded source samples**, not an assertion that a lossy original is restored or that compressed bitstreams, container metadata, camera RAW, or arbitrary higher-precision audio are preserved. Signed 24-bit source audio decoded by FFmpeg as s32 is stored as 32-bit PCM. Floating-point decoded audio is refused for archive instead of silently quantized. Viewer converts decoded audio to PCM24 (including AAC input); validation is at this precision, not the encoded source bitstream or any precision beyond 24 bits. Viewing output is MOV rather than MP4 so PCM audio avoids AAC priming/padding. Files may be larger than the source, especially FFV1 or PCM audio. No output quality or file-size guarantee beyond the measured checks.

## Strict timing and metadata limits

- Exactly one playable video, optional multiple audio streams, no unsupported extra video, subtitle, attachment or data tracks. Timecode tracks may be supported only in the viewing profile.
- CFR source cadence must be verifiable across all frames against a declared rational FPS within one source timestamp tick. Regardless of cadence tolerance, the converted output must preserve **every decoded relative video PTS exactly**, original FPS, frame count and duration.
- FFmpeg's Matroska muxer normally stores 1 ms video timestamps. The archive profile refuses exact source timestamps or final frame duration not representable in integer milliseconds. For example many native 23.976/24/29.97 MOV clips cannot pass FFV1 MKV without timing quantization and will be held. A source already represented in regular quantized MKV timestamps can pass only if all actual relative timestamps and duration remain equal. No timing change is guessed.
- Video absolute media start can shift; source/target video start PTS are separately reported. Every audio stream's decoded start **relative to video** must match exactly. Audio sample rate, channels, decoded count and duration must match. Audio block timestamp continuity is checked within one container timestamp tick plus one sample period (packetization itself may change). Canonical sample hashes must match per mapped stream.
- H264 viewing preserves an unambiguous existing MOV timecode, including valid drop-frame values, only if exact readback verifies it. No timecode is manufactured. Archive MKV refuses embedded timecode because this profile cannot certify equivalent track metadata.
- Interlaced, rotated, anamorphic/non-square-pixel and HDR/Dolby Vision sources are refused. Viewing requires even width/height; no resize/crop is applied.
- Verified known color tags must survive. Source/target audio layout, language and titles are reported; mono/stereo channel layout metadata can be absent in MKV PCM while actual channels and hashes still match. Known multichannel layout changes fail. Arbitrary vendor metadata, global tags, chapters, RAW/sensor data and camera-specific fields are not certified. Preserve the original file.
- FFmpeg uses a local media-demuxer/protocol whitelist, and any reported decode/encode error is a HOLD. Use current FFmpeg on trusted media. This version does not fix corrupt or VFR sources, adjust speed or sync, rescale or convert display orientation.

## Publication and verification

Hash the original file before conversion. Encode into a temporary child directory under the output volume. Independently decode and inspect the output: frame count, all relative video PTS, native FPS, frame duration, geometry, codec/pixel format, known color tags, timecode, every audio stream's actual samples/rate/channels/relative start/duration and canonical decoded PCM SHA-256. FFV1 archive additionally compares ordered per-frame decoded raw-pixel SHA-256 and reports an aggregate digest; a changed pixel causes HOLD.

Rehash the source and hash the verified output, then publish using an exclusive atomic hardlink. NTFS/ext4 normally support this; filesystems without no-clobber hardlinks are held rather than risking a partial/overwritten output. Normal failures remove the tool's temporary output. A hard process kill/power loss may leave an unapproved temporary folder. Keep source and destination stable during operation; file hashes detect observed changes but do not provide a filesystem snapshot.

Result PASS = exit 0, HOLD = exit 2. If the MOV/MKV passed but optional report failed to publish, the output remains intact and exit is 1; inspect stdout report. Command syntax errors also use exit 2. A HOLD does not create a final output. This tool is not a media repair service or NLE conformance certificate; review real playback before delivery.

## Tests

```
python -m unittest discover -s tests -v
```

23 synthetic tests use generated video patterns, mathematical non-musical test signals and real FFmpeg conversions. Local Python 3.12/FFmpeg 7.1.6 verification includes H.264 viewing, FFV1 lossless pixel hashes, high-bit-depth ProRes input, canonical PCM16/24/32, AAC input, separate audio tracks/offsets, 23.976 viewer timing, nonzero/drop-frame timecode, known color tags, 25/50 FPS archive, fractional PTS refusal, VFR and extra-track refusal, wrong picture/audio detection, source stability and no overwrites. Windows/Linux CI configuration supplied but not run on hosted runners. Real camera masters, hardware storage performance and NLE playback are not yet certified.

## License

No public reuse license is included.
