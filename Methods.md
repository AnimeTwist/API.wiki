All API requests need to be made with the following base URL:
```
https://twist.moe/api
```

### Overview

#### Anime
Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/anime` | [Get all entries](#get-all-entries)
`GET` | `/anime/<slug>` | [Get single entry](#get-single-entry)

****

## Anime

### Get all entries
```
GET /anime
```

#### Response
- **code:** `200 OK`
- **body:** list of [anime object](Structures#anime-object) containing [slug object](Structures#slug-object)

### Get single entry
```
GET /anime/<slug>
```

#### Parameters

- **`slug`:** The anime slug value.

#### Response
- **code:** `200 OK` if anime is found otherwise `404 NOT FOUND`
- **body:** list of [anime object](Structures#anime-object) containing [slug object](Structures#slug-object) and [episode object](Structures#episode-object)