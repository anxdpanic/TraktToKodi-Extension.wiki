**Legend**
* <> = return value
* <%> = url quoted return value
* imdb_id, tmdb_id, tvdb_id, trakt_id = base content ids (Movie/TV Show)
---

**Open movie:** 
```
plugin://<addon_id>/?mode=open&video_type=movie&trakt_id=<trakt_id>&imdb_id=<imdb_id>&tmdb_id=<tmdb_id>&title=<%title>&year=<year>
```

**Play movie:** 
```
plugin://<addon_id>/?mode=play&video_type=movie&trakt_id=<trakt_id>&imdb_id=<imdb_id>&tmdb_id=<tmdb_id>&title=<%title>&year=<year>
```

**Open show:** 
```
plugin://<addon_id>/?mode=open&video_type=show&trakt_id=<trakt_id>&imdb_id=<imdb_id>&tmdb_id=<tmdb_id>&tvdb_id=<tvdb_id>&title=<%title>&year=<year>
```

**Open season:** 
```
plugin://<addon_id>/?mode=open&video_type=season&season=<season>&season_id=<trakt_season_id>&trakt_id=<trakt_id>&imdb_id=<imdb_id>&tmdb_id=<tmdb_id>&tvdb_id=<tvdb_id>&title=<%title>&year=<year>
```

**Open episode:** 
```
plugin://<addon_id>/?mode=open&video_type=episode&season=<season>&episode=<episode>&trakt_id=<trakt_id>&imdb_id=<imdb_id>&tmdb_id=<tmdb_id>&tvdb_id=<tvdb_id>&episode_id=<trakt_episode_id>&title=<%title>&year=<year>&ep_title=<%episode_title>
```

**Play episode:** 
```
plugin://<addon_id>/?mode=play&video_type=episode&season=<season>&episode=<episode>&trakt_id=<trakt_id>&imdb_id=<imdb_id>&tmdb_id=<tmdb_id>&tvdb_id=<tvdb_id>&episode_id=<trakt_episode_id>&title=<%title>&year=<year>&ep_title=<%episode_title>
```
