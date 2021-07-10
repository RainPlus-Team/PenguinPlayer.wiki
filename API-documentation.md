# APIs
You can find APIs in the following table inside `window.PPlayer`.
| Property | Description |
| -------- | ----------- |
| `initialize(id: string)` or <code>initialize(options: <a href="#penguinplayeroptions">PenguinPlayerOptions</a>)</code> | Initialize the player, can only be executed once |
| `play(id?: number)` | Play, changes current song when `id` is specified |
| `pause()` | Pause |
| `next()` | Next song |
| `previous()` | Previous song |
| <code>setPlaymode(playmode: <a href="#playmodes">Playmodes</a>)</code> | Set current playmode |
| `addEventListener(name: string, listener: Function)` | Add a listener |
| `removeEventListener(name: string, listener: Function)` | Remove a listener |
| `volume: number` | Set or get current volume, between `0 - 1` |
| `currentTime: number` | Get or set current time |
| `duration: number` _**get only**_ | Get current song's duration |
| `paused: boolean` _**get only**_ | Get if the player is paused |
| <code>song: <a href="#song">Song</a></code> _**get only**_ | Get current song |
| <code>playlist: <a href="#song">Song</a>[]</code> _**get only**_ | Get current playlist |

# Interfaces

## PenguinPlayerOptions
| Property | Description | Default Value |
| -------- | ----------- | ------------- |
| <code>playlist: string \| <a href="#playlist">Playlist</a>[]</code> | Player's playlist | _None_ |
| `autoplay?: boolean` | Should play after playlist is loaded? | `true` |
| `startIndex?: number` | Which song should be played after playlist is loaded? | _Random_ |
| `overrideVolume?: number` | Volume of the player | `1` or user setting |
| <code>overridePlaymode?: <a href="#playmodes">Playmodes</a></code> | Playmode of the player | <code><a href="#playmodes">Playmodes</a>.ListLoop</code> or user setting |

## Song
| Property | Description |
| -------- | ----------- |
| `provider: string` | ID of the source provider |
| `name: string` | Song name |
| `artists: string` | Artists of the song, split with `, ` |
| `album?: string` | Album of the song |
| `thumbnail?: string` | Thumbnail URL of the song |
| `thumbnailNoCrossOrigin?: string` | Should thumbnail be loaded without `crossOrigin`? |

## Playlist
This type can be either [`FilePlaylist`](#fileplaylist), [`NeteasePlaylist`](#neteaseplaylist) or [`QQPlaylist`](#qqplaylist)

### BasePlaylist
| Property | Description |
| -------- | ----------- |
| `type: string` | Type of playlist |
| `options: any` | Options for playlist |

### FilePlaylist
This type is extended from [`BasePlaylist`](#baseplaylist)
| Property | Description |
| -------- | ----------- |
| `type` = `"file"` | _None_ |
| <code>options: <a href="#fileplaylistitem">FilePlaylistItem</a>[]</code> | Files in playlist |

### NeteasePlaylist
This type is extended from [`BasePlaylist`](#baseplaylist)
| Property | Description |
| -------- | ----------- |
| `type` = `"netease"` | _None_ |
| `options: string` | ID of playlist |

### QQPlaylist
This type is extended from [`BasePlaylist`](#baseplaylist)
| Property | Description |
| -------- | ----------- |
| `type` = `"qq"` | _None_ |
| `options: string` | ID of playlist |

## FilePlaylistItem
| Property | Description |
| -------- | ----------- |
| `name: string` | Song name |
| `artists: string[]` | Song artists |
| `url: string` | URL of the song file |
| `thumbnail?: string` | Thumbnail URL of the song |
| `album?: string` | Album name |

# Enums

## Playmodes
| Entry | Value | Description |
| ----- | ----- | ----------- |
| `List` | `0` | Play one by one, doesn't repeat the playlist |
| `ListLoop` | `1` | Play one by one, repeats the playlist |
| `SingleLoop` | `2` | Repeat current song |
| `Random` | `3` | Play randomly |