
# Spotify Genre Analysis

The goal of this project if to find similar traits amongst the top and bottom 5 genres on spotify. 


## Authors

- [RayShawn Payton-Kilgore](https://github.com/RayShawn-PK)


## Badges



![GitHub commit status](https://img.shields.io/github/checks-status/RayShawn-PK/Spotify-Genre-Popularity/ad24ba30799bb2db38e93af8414a134678bf0c34)




## Usage/Examples

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

spotify = pd.read_csv("spotify_dataset.csv")
unique_spotify = spotify.drop_duplicates(subset='track_id')

genre_counts = unique_spotify["track_genre"].value_counts().sort_values(ascending=False)
```





## Feedback

If you have any feedback, please reach out to me at Rlpkilgore@outlook.com

