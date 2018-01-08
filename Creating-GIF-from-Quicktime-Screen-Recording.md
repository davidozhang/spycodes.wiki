- `ffmpeg -y -i _location-of-input-mov-file_ -vf fps=10,palettegen palette.png`

- `ffmpeg -i _location-of-input-mov-file_ -i palette.png -filter_complex "fps=10,paletteuse" _location-of-output-gif-file_`
