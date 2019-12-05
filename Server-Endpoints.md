## Tileserver
All tiles are currently located under 
`/data/v3/<z:float>/<x:float>/<y:float>.pbf`
### Styles
`/styles/<stylename:str>/style.json`

## Open elevation API
`/elevation/api/v1/lookup?locations=<lat:float>,<long:float>`

To get more than one elevation data per request see [open-elevation api docs](https://github.com/Jorl17/open-elevation/blob/master/docs/api.md).

## Offline map API
### Requesting offline file
`/offline/<float:north>/<float:west>/<float:south>/<float:east>/<int:min_zoom>/<int:max_zoom>/`

or optional with default `min_zoom=0` and `max_zoom=14`

`/offline/<float:north>/<float:west>/<float:south>/<float:east>/`

#### Respone (json)
```
{
  "east": float,
  "file_size": str,
  "id": str, //uuid
  "max_zoom": int,
  "min_zoom": int,
  "north": float,
  "south": float,
  "west": float
}
```
:warning: **Note: This request takes some time to process.**

### Download offline file
Requests the file via content-type: application/octet-stream.

`/download/<str:id>/`

