Overview of Existing Data Models

## News/Announcements
## Events
## Places/Companies
## Tours

## Job Listings/Jobs

```
mutation{
  createGenericItem(
    title: // Job title
    genericType: "Job"
    externalId: String 
    payload: {
      employmentType: String // Type of employment, e.g., Full-time, Part-time, Remote, Apprenticeship
    }
    contacts: [{
      id: ID
      firstName: String
      lastName: String
      phone: String
      email: String
      fax: String
      webUrls: {
        url: String
        description: String
      }
    }]
    contentBlocks: [
      body: String // Job advertisement text in HTML
    ]
    mediaContents: [{
      captionText: // Alt-Text
      contentType: "image"
      copyright: String
      sourceURL: [
        url: String // Path of the image
      },{
      captionText: // Alt-Text
      contentType: "logo"
      copyright: String
      sourceURL: [
        url: String // Path of the image
      }]
    ]
    dates: [
      dateEnd: String // Expiry date of the ad in the format "dd.mm.YYYY", mandatory     
    ]
    publicationDate: String //  Release date of the ad in the format "dd.mm.YYYY", mandatory, default is = CreatedAt
    companies [{ // only once in the CMS
      name: String
      address: {
        street: String
        zip: String
        city: String
      }
      contact: {
        firstName: String
        lastName: String
        phone: String
        email: String
        webUrls: {
          url: String
          description: String
        }
      }]
    }    
  ){
    id 
    createdAt
    updatedAt
    title
    genericType
    externalId
    payload {
      employmentType
    }
    contacts {
      id
      firstName
      lastName
      phone
      email
      fax
      webUrls {
        url
        description
      }
    }
    contentBlocks {
      body
    }
    mediaContents {
      captionText
      contentType
      copyright
      sourceURL {
        url
      }
    }
    dates {
      dateEnd
    }
    publicationDate
    companies {
      name
      address {
        street
        zip
        city
      }
      contact {
        firstName
        lastName
        phone
        email
        webUrls {
          url
          description
        }
      }
    }
  }
}
```

## (Commercial) Offers

```
mutation{
  createGenericItem(
    title: // Title of the offer
    genericType: "Offer"
    externalId: String 
    contentBlocks: [
      body: String // Text of the ad in HTML
    ]
    mediaContents: [{
      captionText: // Alt-Text
      contentType: "image"
      copyright: String
      sourceURL: [
        url: String // Pfad des Bildes
      },{
      captionText: // Alt-Text
      contentType: "logo"
      copyright: String
      sourceURL: [
        url: String // Path of the image
      }]
    ]
    dates: [
      dateEnd: String // Expiry date of the ad in the format "dd.mm.YYYY", mandatory     
    ]
    publicationDate: String // Release date of the ad in the format "dd.mm.YYYY", mandatory, default is = CreatedAt 
    companies [{ // only once in the CMS
      name: String
      address: {
        street: String
        zip: String
        city: String
      }
      contact: {
        id: ID
        firstName: String
        lastName: String
        phone: String
        email: String
        fax: String
        webUrls: {
          url: String
          description: String
        }
      }
    }]
  ){
    id 
    createdAt
    updatedAt
    title
    genericType
    externalId
    contentBlocks {
      body
    }
    mediaContents {
      captionText
      contentType
      copyright
      sourceURL {
        url
      }
    }
    dates {
      dateEnd
    }
    publicationDate
    companies {
      name
      address {
        street
        zip
        city
      }
      contact {
        id
        firstName
        lastName
        phone
        email
        fax
        webUrls {
          url
          description
        }
      }
    }
  }
}
```

## Construction Sites


```
mutation{
  createGenericItem(
    title: // Name of the construction site
    genericType: "ConstructionSite"
    externalId: String 
    categories: [category]
    payload: {
      cause: String
      description: String
      direction: String
      locationDescription: String
      restrictions: [String]
    }
    mediaContents: [{
      captionText: // Alt-Text
      contentType: "image"
      copyright: String
      sourceURL: [
        url: String // Path of the image
      }]
    }]
    dates: [
      dateStart: String // Start date of the construction site in the format "dd.mm.YYYY HH:mm:ss", mandatory
      dateEnd: String // End date of the construction site in the format "dd.mm.YYYY HH:mm:ss", mandatory
    ]
    addresses: {
      street: String
      zip: String
      city: String
      geoLocation: GeoLocation
    }
    }]
  ){
    id 
    createdAt
    updatedAt
    title
    genericType
    externalId
    ...
    }
  }
}
```

## Gastronomy Offers

// TODO: Nachtragen

## Static Pages
## Service Links
