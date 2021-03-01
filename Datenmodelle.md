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
    contentBlocks: [
      body: String // Text der Stellenanzeige in HTML
    ]
    mediaContents: [{
      captionText: // Alt-Text
      contentType: "Image"
      copyright: String
      sourceURL: [
        url: String // Pfad des Bildes
      },{
      captionText: // Alt-Text
      contentType: "Logo"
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
## Baustellen
## Gastro-Angebote


## Statische Seiten
## Service-Links

