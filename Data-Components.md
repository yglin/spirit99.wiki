# Spirit
Stands for posts, goods, services, items, events, people, ...blahblah..., any thing that can have location.

## Properties
| property key | required |   type   |                       description                       | default value |
|:------------:|:--------:|:--------:|:-------------------------------------------------------:|:-------------:|
|      id      |     *    |  string  |                id of the spirit instance                |      none     |
|     title    |     *    |  string  |                  Readable title or name                 |      none     |
|   thumbnail  |          |    url   |            Url points to the thumbnail image            |      none     |
|   latitude   |     *    |   float  |             latitude coordinate of location             |      none     |
|   longitude  |     *    |   float  |             longitude coordinate of location            |      none     |
|   startTime  |          | datetime | Start time for event spirit, otherwise it's create time |      none     |
|    endTime   |          | datetime |                End time for event spirit                |      none     |
|   category   |          |  string  |    Category id which this spirit instance belongs to    |      none     |

# Spirit Portal
Used to instruct how to access, view, manipulate, or navigate spirits.

## Properties
| key | required | type | description | default value |
|:----------:|:--------:|:------:|:--------------------------------------------------:|:-------------:|
| id | * | string | id of the spirit | none |
| title | * | string | Readable title or name of the spirit | none |
| queryUrl | * | url | Use this url to ajax-query spirits within map area | none |
| createUrl | * | url | Redirect to this url for creating new spirit | none |
| viewUrl | * | url | Redirect to this url for viewing spirit's details | none |
| categories |  | array | Array of [category objects](https://github.com/yglin/spirit99/wiki/Data-Components/#category) | none |

# Category
Used to categorize spirit instances(of a single spirit).

## Properties
| property key | required |  type  |          description         | default value |
|:------------:|:--------:|:------:|:----------------------------:|:-------------:|
|      id      |     *    | string |          Category id         |      none     |
|     title    |     *    | string |        Category title        |      none     |
|  iconObject  |          | object | [A google-map-api icon object](https://developers.google.com/maps/documentation/javascript/reference#Icon) |      none     |
 
# Station
## Properties
|  property key | required |    type    |                       description                       | default value |
|:-------------:|:--------:|:----------:|:-------------------------------------------------------:|:-------------:|
|   portalUrl   |     *    |     url    |           Url to get station's data, as below           |      none     |
|       id      |     *    |   string   |                        Station id                       |      none     |
|     title     |     *    |   string   |                   Station title / name                  |      none     |
|    logoUrl    |          |     url    |              Url to image as station's logo             |      none     |
|     intro     |          | string/url | Introduction text or url to station's introduction page |      none     |
|    soundFX    |          |    array   |                Array of sound-fx objects                |      none     |
| spiritPortals |     *    |    array   |                 Array of [spirit portals](https://github.com/yglin/spirit99/wiki/Data-Components/#spirit-portal)                 |      none     |