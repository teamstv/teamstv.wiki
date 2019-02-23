This is the project for showing nice stuff and photos on office TVs using some raspberry.

Python back-end provides following endpoints: 

| url | desc | params | output |
|---|---|---|---|
| `/address` | returns ip address of the server |  | `192.168.231.1` |
| `/images/<folder>`  | returns list of pictures inside given folder with options to sort by mtime and giving hash of last changes for the folder based on mtime and number of files| [order=mtime][mtime=true][hash=true] |`{"images": ["images/car/avtr.jpg", "images/car/avatar.jpg"], "last_m_hash": 4108070269962873886}` OR `["images/car/avatar.jpg", "images/car/avtr.jpg"]` when no mtime param given|
| `/images/<folder>/<file>`  | serves a picture by it's folder and filename | | picture (mimetype='image/gif') |
| `/descriptions/<folder>/<file>` | serves pic description from txt file named the same way as a picture |  | `"Nice event photo"` or `""` if there's no description file found |
| `/lmt/images/<folder>/`  | returns last mtime for all files in a given folder  |   | `"2018-10-29T15:50:36.013507"` |
| `/index`  | serves main page  |   | <html/> |
| `/events/current`  | returns list of events that should be currently displayed  |  | `[{"sdate": "2018-02-08T09:00:00+03:00", "edate": "2018-02-08T21:00:00+03:00", "blocks": [1, 2], "widget": "carousel", "data": {"folder": "/images/events", "interval": 20000}, "uid": "V4jdbQHZyandex", "last_modified": "2018-04-13T08:26:28+00:00"},...]` |
