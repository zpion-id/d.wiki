[Dokumentasi moviepy](https://zulko.github.io/moviepy/index.html)
# Install `moviepy`

## Install dengan pip :

```
pip install moviepy
```

## Install dengan conda

```
conda install -c conda-forge moviepy
```

# [Konveri dari mp4 ke mp3](https://stackoverflow.com/questions/55081352/how-to-convert-mp4-to-mp3-using-python)

```
import os
from moviepy.editor import *
video = VideoFileClip(os.path.join("path","to","movie.mp4"))
video.audio.write_audiofile(os.path.join("path","to","movie_sound.mp3"))
```

atau

```
import os
from moviepy.editor import (
    VideoFileClip,
)
video = VideoFileClip(os.path.join("path","to","movie.mp4"))
video.audio.write_audiofile(os.path.join("path","to","movie_sound.mp3"))
```

## Konversi secara rekursif

```
import os
from moviepy.editor import (VideoFileClip)

path = os.getcwd()
for root, dirs, files in os.walk(path):
    for file in files:	    
        if os.path.isfile(os.path.join(root,file)):
    	    if(file.endswith(".mp4")):
                video = VideoFileClip(os.path.join(root,file))
                video.audio.write_audiofile(os.path.join(root,file).replace('.mp4', '.mp3'))
```
