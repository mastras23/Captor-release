# Captor

Captor is a Windows camera tethering application for live view, remote capture and photo transfer. When digitising film, its **QuickNeg** view lets you see a live positive preview of both colour and black-and-white negatives as you frame and photograph them.

![Captor showing a negative preview, RGB histogram and camera connection settings](screenshot.png)

## Features

- Switch between normal live view and positive previews for colour or black-and-white negatives. Automatic preview adjustment is available, with manual colour-mask controls.
- Monitor exposure using an RGB histogram of the original camera live view.
- Trigger the camera remotely and receive photos in a chosen folder, with an optional RAW-only filter and metadata display.
- Connect compatible **Sony** cameras over **USB or Wi-Fi**, **Canon** cameras over Wi-Fi (CCAPI), and **Nikon** cameras over USB (PTP). Supported features depend on the camera model.

QuickNeg affects the live preview only: photos and their metadata are saved as received from the camera.

## Getting started

1. Download a Windows x64 package from [Releases](https://github.com/mastras23/Captor-release/releases), extract the whole folder and run the application. The package requires the [.NET 11 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/11.0) (choose the Windows x64 installer under .NET Desktop Runtime).
2. Open connection settings, choose your camera brand and connection type, and connect the camera. Select a folder for received photos.
3. Choose **Neg B&W** or **Neg colour** for a live positive preview, check the histogram, and capture your frame from the camera or the application.

## Use with Negator

[Negator](https://github.com/mastras23/Negator-release) complements Captor for film digitisation: use Captor to preview and transfer camera photos, then use Negator to organise and convert the negatives. Together they make the scanning workflow easier.
