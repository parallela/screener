# screener

A lightweight Rust image hosting server for personal screenshot sharing, with a small daemon that uploads new screenshots for you.

Save a screenshot to the watched folder. The daemon uploads it and copies the link to your clipboard.

> [!WARNING]
> The daemon deletes the local file after a successful upload, and anyone who has the link can open the image.

## Server

```sh
cd src/remote-server
cargo run --release
```

Settings come from environment variables or a `.env` file in that folder:

```env
SECRET_KEY=your-own-long-random-key
BASE_URL=https://i.example.com
STORAGE_PATH=/data
```

| Variable | Default | |
|---|---|---|
| `SECRET_KEY` | required | Uploads have to send this key |
| `BASE_URL` | `https://i.lstan.eu` | Start of every link, set it to your own domain |
| `STORAGE_PATH` | `/data` | Where the images are stored |
| `BIND_ADDR` | `0.0.0.0:3000` | Address and port |
| `MAX_UPLOAD_MB` | `50` | Largest upload |
| `MAX_FOLDER_SIZE_GB` | `30` | The cleanup runs when the folder is larger than this |
| `FILES_TO_DELETE_ON_CLEANUP` | `30` | How many of the oldest images one cleanup removes |

You can also upload without the daemon:

```sh
curl -H "X-Secret-Key: your-own-long-random-key" -F "file=@screenshot.png" https://i.example.com/upload
```

```json
{"link":"https://i.example.com/aB3xY.png"}
```

`GET /health` answers with `ok`.

## Local daemon

Create `src/local-daemon/.env`:

```env
WATCH_FOLDER=/Users/you/Pictures/screenshots
API_URL=https://i.example.com/upload
SECRET_KEY=your-own-long-random-key
```

Then start it with `./run-local.sh`. It picks up new `.png`, `.jpg` and `.jpeg` files in that folder, but not in subfolders.

### Start with macOS

Build it with `cargo build --release -p local-daemon`, put your own paths, URL and key into `eu.lstan.screener.plist` and copy the file to `~/Library/LaunchAgents`.

### Start with Windows

```powershell
cargo build --release -p local-daemon
copy target\release\local-daemon.exe windows\
copy windows\local-daemon.env.example windows\local-daemon.env
```

Fill in `windows\local-daemon.env` and write out the full path for `WATCH_FOLDER`, because `%USERPROFILE%` is not replaced. Then add the startup task:

```powershell
powershell -ExecutionPolicy Bypass -File windows\install-startup-task.ps1
```

`uninstall-startup-task.ps1` removes it again.
