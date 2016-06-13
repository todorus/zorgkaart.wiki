# Services

## GET /services
_returns all services filtered by any supplied parameter(s)_

_a service that has authorises set to true, authorises government aid to pay for the other services_

**parameters**
```
producttype: integer
ground: integer
adult: integer (0 or 1)
postalcode: string
```

**response**
```
[
  {
     id: integer,
     producttype: integer,
     ground: integer,
     adult: boolean,
     authorises: boolean,
     organisation: {
       name: string,
       description: string,
       contact_information: string
     }
  }
]
```

# Regions

## GET /regions
_returns all regions filtered by any supplied parameter(s)_

**parameters**
```
query: string (search for matching name)
limit: integer (defaults to 10)
page: integer (defaults to 0)
```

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
  name: string,
  description,  
  children: [
    integer (Region.id)
  ]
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
    id: integer,
    producttype: integer,
    ground: integer,
    adult: boolean,
    authorises: boolean,
    organisation: {
      name: string,
      description: string,
      contact_information: string
    }
  ]
}
```

## POST /regions/atomize
_Converts Regions to their smallest components (atom). In OpenKaart, postal codes are the smallest possible component, so this method will return a collection of postal codes that make up the same surface as the supplied Regions._

**request**
```
regions: [
  integer (Region.id)
]
```

**response**
```
[
  {
    id: integer,
    name: string,  
    area: geojson
  }
]
```

## POST /regions/merge
_Converts Regions to a single encompassing region_

**request**
```
regions: [
  integer (Region.id)
]
```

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

# Organisations

## GET /organisations
_returns all organisations without children_

**response**
```
{
  name: string,
  description: string,
  contact_information: string
}
```

## GET /organisations/:id
_returns a full organisation_

**response**
```
{
  name: string,
  description: string,
  contact_information: string,
  regions: [
    {
      id: integer,
      name: string,
      description: string,
      area: geojson
    }
  ]
}
```

## POST /organisations
_Creates a new organisation. Only the name is required_

**request**
```
{
  name: string,
  description: string,
  contact_information: string,
  regions: [ 
    integer (Region.id) 
  ]
}
```

**response**
```
{
  name: string,
  description: string,
  contact_information: string,
  regions: [
    {
      id: integer,
      name: string,
      description: string,
      area: geojson
    }
  ]
}
```
