# 3D Model Browser

A Windows app that turns a folder of 3D-printing models (STL, 3MF and OBJ) into a library you can see and search.

**[Download 3D Model Browser.exe](https://github.com/rendez2k/3d-model-browser/raw/main/3D%20Model%20Browser.exe)**

## Getting started

1. Download the file above and put it wherever you like (the Desktop is fine).
2. Open it, and choose the folder your models are in. (You can change it later: Settings, This App, "Your models folder".)

It needs Windows 10 or 11 and nothing else: there's nothing to install. The first time you open it, Windows may
say it doesn't recognise the app. Choose **More info**, then **Run anyway**.

After that it keeps itself up to date: when there's a newer version it fetches it quietly, and you have it the
next time you open the app. You can turn that off in Settings.

## What it does

- Shows one card per model, with a colour 3D preview. Rest the mouse on a card and the model turns round; click it to spin it yourself.
- Search, favourites, "printed" ticks, tags, notes and categories, and a "Print Next" list for what you want to print soon.
- A pack (one folder of separate models) gets a card for each model, and a model with lots of files can be opened out to see every file large.
- Each model's size in millimetres, with a warning if it's too big for your printer.
- For 3MF projects: how many filaments a model needs, flagged if that's more than your printer can load, and, once it's sliced, the print time and weight on its card.
- For MakerWorld downloads: who designed it, the licence, and a button to find it on MakerWorld again.
- Instructions that come with a model (PDFs, readme files) are listed with its files.
- Opens models in Bambu Studio, OrcaSlicer, Snapmaker Orca or PrusaSlicer, whichever you have, or drag a model straight into your slicer.
- Unpacks downloaded .zip, .7z and .rar files, tidies their names and stands new models upright.
- Shows your MyMiniFactory and Cults3D purchases next to the models on your PC.
- Optional, with your own Claude API key: tag ideas from each model's picture, a category suggestion, and the best view chosen for you.
- Can keep a copy of your library on Google Drive.

If it's saved you some time and you'd like to say thanks:

<a href="https://ko-fi.com/robinedwards8098"><img src="coffee.svg" width="160" height="32" alt="Buy me a coffee"></a>

This page only holds the finished app. `latest.json` is the small file the app reads to see whether it's out of date.
