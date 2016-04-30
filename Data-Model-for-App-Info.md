JSON format for sending to /songs
```
data: {  
        "song":       {    
                          "danceability": 0.735,
                          "energy": 0.578,
                          "key": 5,
                          "loudness": -11.84,
                          "mode": 0,
                          "speechiness": 0.0461,
                          "acousticness": 0.514,
                          "instrumentalness": 0.0902,
                          "liveness": 0.159,
                          "valence": 0.624,
                          "tempo": 98.002,
                          "duration_ms": 255349,
                          "time_signature": 4,
                      },
        "name":       "",
        "heart_rate": float
      }
```
JSON Format for sending to songs/:id

```
data:{
      heart_rate: float
}
```

[Spotify Reference](https://developer.spotify.com/web-api/get-audio-features/)