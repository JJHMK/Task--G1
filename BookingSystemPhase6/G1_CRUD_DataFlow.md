# G1: Model C, R, U, D Operations (Data Flow)

Tässä dokumentissa on mallinnettu Booking Systemin resurssien CRUD-operaatiot (Create, Read, Update, Delete) sekvenssikaavioina. Kaaviot perustuvat Phase6-sovelluksen todelliseen datavirtaan.

---

## 1. CREATE (Luo uusi resurssi)
Luominen tapahtuu lähettämällä lomakkeen tiedot `POST`-metodilla.

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (form.js)
    participant B as Backend API (Express)
    participant DB as PostgreSQL
    participant L as logEvent()

    U->>F: Täyttää lomakkeen ja painaa "Create"
    F->>B: POST /api/resources (JSON payload)
    
    alt Validointi epäonnistuu (!errors.isEmpty())
        B-->>F: 400 Bad Request { errors: [...] }
        F-->>U: Näytä kenttäkohtaiset virheet
    else Nimi on jo varattu (code: '23505')
        B->>DB: INSERT INTO resources (...)
        DB-->>B: Postgres Error 23505
        B->>L: logEvent({ message: 'Duplicate resource blocked...' })
        B-->>F: 409 Conflict { error: "Duplicate resource name" }
        F-->>U: Näytä virhe: Nimi on jo käytössä
    else Luonti onnistuu
        B->>DB: INSERT INTO resources (...)
        DB-->>B: Palauttaa luodun rivin tiedot (RETURNING *)
        B->>L: logEvent({ message: 'Resource created...' })
        B-->>F: 201 Created { ok: true, data: rows[0] }
        F->>F: window.onResourceActionSuccess({action: "create"})
        F->>F: clearResourceForm() & loadResources()
        F-->>U: Näytä onnistumisviesti ja päivitä lista
    end
```

---

## 2. READ (Lue resursseja)
Sovellus lataa kaikki resurssit kerralla sivun latautuessa ja tallentaa ne frontendin välimuistiin (`resourcesCache`). Yksittäisen resurssin tiedot luetaan suoraan tästä välimuistista.

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (resources.js)
    participant B as Backend API (Express)
    participant DB as PostgreSQL

    U->>F: Avaa sivun / Lataus käynnistyy
    F->>F: loadResources()
    F->>B: GET /api/resources
    
    alt Haku epäonnistuu (!res.ok)
        B-->>F: 500 Internal Server Error (esim. tietokantavirhe)
        F->>F: console.error() & renderResourceList([])
        F-->>U: Näyttää tyhjän resurssilistan
    else Haku onnistuu
        B->>DB: SELECT * FROM resources ORDER BY created_at DESC
        DB-->>B: Palauttaa taulukon resursseista
        B-->>F: 200 OK { ok: true, data: [...] }
        F->>F: Tallentaa datan resourcesCache-muuttujaan
        F->>F: renderResourceList(resourcesCache)
        F-->>U: Piirtää resurssit näkyviin selaimeen
    end
    
    U->>F: Klikkaa yksittäistä resurssia listasta
    F->>F: Etsii resurssin resourcesCachesta (id:n perusteella)
    F->>F: selectResource(resource)
    F-->>U: Täyttää lomakkeen tiedoilla ja vaihtaa muokkaustilaan ("edit")
```

---

## 3. UPDATE (Päivitä resurssia)
Päivitys käyttää `PUT`-metodia yksittäiseen resurssiin kohdistetussa osoitteessa.

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (resources.js / form.js)
    participant B as Backend API (Express)
    participant DB as PostgreSQL
    participant L as logEvent()

    U->>F: Muokkaa lomaketta (esim. nimeä) ja painaa "Update"
    F->>B: PUT /api/resources/:id (JSON payload)
    
    alt Validointi epäonnistuu backendissä
        B-->>F: 400 Bad Request { errors: [...] }
        F-->>U: Näyttää virheilmoituksen lomakkeella
    else Nimi on jo varattu (code: '23505')
        B->>DB: UPDATE resources SET ... WHERE id = $6
        DB-->>B: Postgres Error 23505 (Unique violation)
        B-->>F: 409 Conflict { error: "Duplicate resource name" }
        F-->>U: Näyttää virheilmoituksen
    else Resurssia ei löydy (rows.length === 0)
        B->>DB: UPDATE resources ...
        DB-->>B: 0 riviä päivitetty
        B-->>F: 404 Not Found
        F-->>U: Näyttää virheilmoituksen
    else Päivitys onnistuu
        B->>DB: UPDATE resources SET ... WHERE id = $6
        DB-->>B: 1 rivi päivitetty (RETURNING *)
        B->>L: logEvent({ message: 'Resource updated...' })
        B-->>F: 200 OK { ok: true, data: rows[0] }
        F->>F: window.onResourceActionSuccess({action: "update"})
        F->>F: clearResourceForm() & loadResources()
        F-->>U: Tyhjentää lomakkeen ja päivittää listan
    end
```

---

## 4. DELETE (Poista resurssi)
Poistaminen tehdään `DELETE`-metodilla ja onnistunut poisto palauttaa statuskoodin 204.

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (resources.js / form.js)
    participant B as Backend API (Express)
    participant DB as PostgreSQL
    participant L as logEvent()

    U->>F: Painaa "Delete" -painiketta
    F->>F: Vahvista poisto
    F->>B: DELETE /api/resources/:id
    
    alt ID ei ole numero
        B-->>F: 400 Bad Request { error: "Invalid ID" }
        F-->>U: Näyttää virheilmoituksen
    else Resurssia ei löydy (rowCount === 0)
        B->>DB: DELETE FROM resources WHERE id = $1
        DB-->>B: rowCount = 0
        B-->>F: 404 Not Found { error: "Resource not found" }
        F-->>U: Näyttää "Resurssia ei löytynyt" -virheen
    else Poisto onnistuu
        B->>DB: DELETE FROM resources WHERE id = $1
        DB-->>B: rowCount = 1
        B->>L: logEvent({ message: 'Resource deleted...' })
        B-->>F: 204 No Content
        F->>F: window.onResourceActionSuccess({action: "delete"})
        F->>F: clearResourceForm() & loadResources()
        F-->>U: Tyhjentää lomakkeen ja poistaa kohteen listalta
    end
```