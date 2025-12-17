# Python Music Player 🎵

A simple command-line MP3 music player built with Python and Pygame. Play, pause, resume, and stop your favorite MP3 tracks directly from your terminal.

## Features

- 🎶 Play MP3 files from a local folder
- ⏸️ Pause and resume playback
- ⏹️ Stop playback
- 📋 Display a numbered list of available songs
- 🎯 Simple keyboard controls

## Prerequisites

- Python 3.x
- Pygame library

## Installation

1. Clone this repository:
```bash
git clone https://github.com/relxop/Python-music-player.git
cd python-music-player
```

2. Install the required dependency:
```bash
pip install pygame
```

3. Create a `music` folder in the same directory as the script:
```bash
mkdir music
```

4. Add your MP3 files to the `music` folder.

## Usage

Run the player:
```bash
python music_player.py
```

### Controls

Once a song is playing, you can use the following commands:

- `P` - Pause the current song
- `R` - Resume playback
- `S` - Stop playback and return to song list
- `Q` - Quit the application (from the main menu)

### Example

```
***** MP3 Player *****
My song list
1. song1.mp3
2. song2.mp3
3. song3.mp3

Enter the song # to play: (or 'Q' to quit): 1

Now Playing: song1.mp3
Commands: [P]ause, [R]esume, [S]top
> P
Paused
> R
Resumed
> S
Stopped
```

## Project Structure

```
python-music-player/
│
├── music_player.py    # Main application file
├── music/            # Folder containing MP3 files
│   ├── song1.mp3
│   ├── song2.mp3
│   └── ...
└── README.md
```

## How It Works

1. The application scans the `music` folder for MP3 files
2. Displays a numbered list of available songs
3. User selects a song by entering its number
4. Pygame mixer loads and plays the selected song
5. User can control playback with keyboard commands
6. Returns to the main menu when playback is stopped

## Troubleshooting

**"Folder 'music' not found"**
- Make sure you have created a `music` folder in the same directory as the script

**"No mp3 files found"**
- Ensure your MP3 files are placed inside the `music` folder
- Check that the files have the `.mp3` extension

**"Audio initialization failed"**
- Make sure Pygame is properly installed
- Check that your system's audio drivers are working correctly

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Built with [Pygame](https://www.pygame.org/)
- Thanks to the Python community for the excellent documentation

---

Made with ❤️ using Python
