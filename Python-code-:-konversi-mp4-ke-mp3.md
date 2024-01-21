```
import os
from moviepy.editor import (VideoFileClip)
import sys

def convert():
    '''
    konversi secara rekursif direktori dan subdirektori :
    python -m mp4_to_mp3 all

    konversi file tertentu :
    python -m mp4_to_mp3 file.mp4    
    '''
    if len(sys.argv) == 1 :
        print(convert.__doc__)
        print('current direktori : '+os.getcwd())
        for x in os.listdir():
            if x.endswith(".mp4"):
                print(x)
        arg_input = input('\nKonvert current direktori (y/N): ')
        if arg_input == 'y' :
            convert_alt()

    if len(sys.argv) == 2 :
        if sys.argv[1] =='all' :
            convert_all()
        if sys.argv[1] !='all' :
            convert_spesific()
  
def convert_all():
    path = os.getcwd()
    for root, dirs, files in os.walk(path):
        for file in files:	    
            if os.path.isfile(os.path.join(root,file)):
        	    if(file.endswith(".mp4")):
                     video = VideoFileClip(os.path.join(root,file))
                     video.audio.write_audiofile(os.path.join(root,file).replace('.mp4', '.mp3'))
                     return True
    return False


def convert_spesific():
    file = sys.argv[0]
    if os.path.isfile(file):
        if(file.endswith(".mp4")):
             video = VideoFileClip(file)
             video.audio.write_audiofile(file.replace('.mp4', '.mp3'))
             return True
    return False

def convert_alt():
    for x in os.listdir():
        if x.endswith(".mp4"):
            video = VideoFileClip(x)
            video.audio.write_audiofile(x.replace('.mp4', '.mp3'))

if __name__ == "__main__":
    convert()
    print('Program selesai')
```