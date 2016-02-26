# Regions

## GET /regions
_returns all the known regions without children_

**response**
```
[
  {
    id: integer,
    name: string,
    description: string,
    area: geojson
  }
]
```


## GET /regions/:id
_returns the region with its children_

**response**
```
{
  id: integer,
  name: string,
  description,  
  area: geojson,
  services: [
    name: string,
    description: string,
    contact_information: string
  ]
}
```

##POST /regions
_creates a new region. Requires superadmin rights_

**request**
```
{
  id: integer,
  name: string,
  description,  
  area: geojson
}
```

**response**
```
{
  id: integer,
  name: string,
  description,  
  area: geojson,
  services: [
    name: string,
    description: string,
    contact_information: string
  ]
}
```

##PUT /regions/:id
_updates an existing region. Requires superadmin rights_

**request**
```
{
  id: integer,
  name: string,
  description,  
  area: geojson
}
```

**response**
```
{
  id: integer,
  name: string,
  description,  
  area: geojson,
  services: [
    name: string,
    description: string,
    contact_information: string
  ]
}
```