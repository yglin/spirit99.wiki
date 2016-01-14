# Spirit
Stands for posts, goods, services, items, events, people, ...blahblah..., any thing that can have location.

## Properties
| property key | required |  type  |                    description                    | default value |
|:------------:|:--------:|:------:|:-------------------------------------------------:|:-------------:|
|      id      |     *    | string |             id of the spirit instance             |      none     |
|     title    |     *    | string |               Readable title or name              |      none     |
|   category   |          | string | Category id which this spirit instance belongs to |      none     |

# Spirit Meta
Used to instruct how to access, view, manipulate, or navigate spirits.

## Properties
| key | required |  type  |                        description                        | default value |
|:------------:|:--------:|:------:|:---------------------------------------------------------:|:-------------:|
|      id      |     *    | string |                      id of the spirit                     |      none     |
|     title    |     *    | string |            Readable title or name of the spirit           |      none     |
|    restUrl   |          |   url  |        A RESTful url used to CRUD data with server        |      none     |
|   createUrl  |          |   url  | If given, will use this url for CREATE instead of restUrl |      none     |
|    readUrl   |          |   url  |  If given, will use this url for READ instead of restUrl  |      none     |
|   updateUrl  |          |   url  | If given, will use this url for Update instead of restUrl |      none     |
|   deleteUrl  |          |   url  | If given, will use this url for DELETE instead of restUrl |      none     |
|  categories  |          |  array |                 Array of category objects                 |      none     |
|   thumbnail  |          |  html  |              Thumbnail view template                      |      none     |

# Station
## Properties