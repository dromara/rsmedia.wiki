Welcome to the rsmedia wiki!

## Hardware acceleration

- encoder:
```rust
fn main() {
    rsmedia::init().unwrap();

    let settings = Settings::preset_h264(1280, 720, false)
        .with_bit_rate(6000000)
        // libx264, h264_nvenc, h264_vaapi
        .with_codec_name("h264_nvenc".to_string());

    let mut encoder = EncoderBuilder::new(Path::new("rainbow.mp4"), settings)
        //  container format for the encoder
        .with_format("mp4")
        // use hw_accel cuda
        .with_hardware_device(HWDeviceType::CUDA)
        .with_options(Options::preset_h264())
        .build()
        .expect("failed to create encoder");
}
```

realtime streaming:
```rust
fn main() {
    rsmedia::init().unwrap();

    let settings = Settings::preset_h264_nvenc(1280, 720, false)
        .with_bit_rate(6000000)
        // libx264, h264_nvenc, h264_vaapi
        .with_codec_name("h264_nvenc".to_string());

    let mut encoder = EncoderBuilder::new(Path::new("rtmp://127.0.0.1/live/livestream1"), settings)
        //  container format for the encoder
        .with_format("flv")
        // use hw_accel cuda
        .with_hardware_device(HWDeviceType::CUDA)
        .with_options(Options::preset_h264())
        .build()
        .expect("failed to create encoder");
}
```

- decoder:

```rust 
    // video stream
    let source = "https://img.qunliao.info/4oEGX68t_9505974551.mp4"
        .parse::<url::Url>()
        .unwrap();
    
    // local file
    // let source = std::path::Path::new("rainbow.mp4");

    let mut decoder = DecoderBuilder::new(source)
        .with_resize(Resize::Exact(1920, 1080))
        // decode codec h264_cuvid
        .with_codec_name("h264_cuvid".to_string())
        // hw_accel cuda
        .with_hardware_device(HWDeviceType::CUDA)
        .build()
        .expect("failed to create decoder");
```