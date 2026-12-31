# Thumblino

Thumblino is an image catalog and photo manager for Linux and Windows, written in Rust. It is currently in active development and is **alpha software**. Features may change, and data loss cannot be ruled out. Keep backups of your images and catalog.

## Origin and disclaimer

Thumblino is inspired by ThumbsPlus. It is a complete new development in Rust and **not** an official successor, port, or affiliated product of ThumbsPlus. There is no connection to the makers of ThumbsPlus.

## Main features

- Manage image folders in a tree with thumbnails, including removable and network drives.
- Catalog images in a local SQLite database; changes are picked up again on later scans.
- Organize images with ratings, keywords, descriptions, and color labels.
- Read and write metadata in XMP sidecar files and embedded metadata.
- Search, filter, sort, and compare images.
- Strong visual similarity search: find images that look alike using perceptual hashes (with adjustable color weight), AI models (DINOv2, CLIP), or face recognition. You can also sort a folder by similarity.
- View images, run slideshows, and edit single images (rotate, crop, resize, adjust, remove red eyes).
- Batch processing, duplicate search, and export functions.
- Optional update check on GitHub.

## Download and build

Prebuilt Linux and Windows files are placed in `dist/` for each version. To build from source you need Rust and Cargo:

```
cargo build --release --offline
```

## License

Thumblino is licensed under GPL-3.0-only. See `LICENSE` and `licenses/`.
