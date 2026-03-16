# photogra-method-cli
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

CLI version of [photogra-method](https://github.com/code4fukui/photogra-method) for macOS.

## Features
- Converts video files to a series of JPEG images
- Generates 3D models from a set of JPEG images using the photogrammetry method
- Supports various output detail levels (preview, reduced, medium, full, raw)
- Configurable feature sensitivity and sample ordering

## Requirements
- macOS
- ffmpeg (installed via Homebrew or other package manager)
- Xcode

## Usage
1. Clone the repository:
   ```
   git clone https://github.com/code4fukui/photogra-method-cli.git
   ```
2. Open the Xcode project and build the `photogra-method-cli` target.
3. Run the compiled app from the terminal, passing in the path to a video file or a folder of JPEG images:
   ```
   ./photogra-method-cli /path/to/video.mp4
   ```
   or
   ```
   ./photogra-method-cli /path/to/images/folder
   ```
4. The app will process the input and generate a USDZ file in the same directory as the input.

## License
This project is licensed under the [MIT License](LICENSE).
