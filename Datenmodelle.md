Übersicht zu den vorhandenen Datenmodellen

## Nachrichten/Meldungen
## Veranstaltungen
## Orte/Firmen
## Touren

## Stellenanzeigen/Jobs

```
mutation{
  createGenericItem(
    title: // Bezeichnung des Jobs
    genericType: "Job"
    externalId: String 
    payload: {
      employmentType: String // Art der Anstellung, z.B. Vollzeit, Teilzeit, Remote, Ausbildung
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
      body: String // Text der Stellenanzeige in HTML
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
        url: String // Pfad des Bildes
      }]
    ]
    dates: [
      dateEnd: String // Ablaufdatum der Anzeige im Format "dd.mm.JJJJ", Pflicht     
    ]
    publicationDate: String // VÖ-Datum der Anzeige im Format "dd.mm.JJJJ", Pflicht, Default ist = CreatedAt
    companies [{ // im CMS nur einmal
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

## (Werbliche) Angebote

```
mutation{
  createGenericItem(
    title: // Bezeichnung des Angebots
    genericType: "Offer"
    externalId: String 
    contentBlocks: [
      body: String // Text der Anzeige in HTML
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
        url: String // Pfad des Bildes
      }]
    ]
    dates: [
      dateEnd: String // Ablaufdatum der Anzeige im Format "dd.mm.JJJJ", Pflicht     
    ]
    publicationDate: String // VÖ-Datum der Anzeige im Format "dd.mm.JJJJ", Pflicht, Default ist = CreatedAt
    companies [{ // im CMS nur einmal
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

## Baustellen


```
mutation{
  createGenericItem(
    title: // Bezeichnung der Baustelle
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
        url: String // Pfad des Bildes
      }]
    }]
    dates: [
      dateStart: String // Startdatum der Baustelle im Format "dd.mm.JJJJ HH:mm:ss", Pflicht
      dateEnd: String // Ablaufdatum der Baustelle im Format "dd.mm.JJJJ HH:mm:ss", Pflicht     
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

## Gastro-Angebote

// TODO: Nachtragen

## Statische Seiten
## Service-Links

