This version of the services API is still under active development and is subject to change.

**Multi Micro-Synteny Tracks**
----
Takes a set of focus gene identifiers and the number of neighbors to display on either side of each gene.
Returns the set of tracks centered about the given focus genes.
GCV assumes each returned track's genes are in the order they occur on the track's chromosome.

* **URL**

  /v1_1/micro-synteny-multi/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
  None

* **Data Params**

  `genes=[gene_id, ...]` <br />
  `neighbors=Integer`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
  ```javascript
  {
    "families": [{
      "id": String,
      "name": String
    }, ...],
    "groups": [{
      "chromosome_name": String,
      "chromosome_id": String,
      "genus": String,
      "species": String,
      "species_id": String,
      "genes": [{
        "id": String,
        "name": String,
        "fmin": Integer,
        "fmax": Integer,
        "strand": 0 | -1 | 1,
        "family": String
      }]
    }, ...]
  }
  ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1_1/micro-synteny-multi/",
      dataType: "json",
      data: {
        genes: ["lotja.Lj0g3v0166889", "Ccicar.Ca_05015_gene"],
        neighbors: 10
      },
      type: "POST",
      success: function (r) {
        console.log(r);
      }
    });
  ```


**Search Micro-Synteny Tracks**
----
Takes a query track, that is, an ordered list of gene family identifiers and search parameters: minimum number of matched families and maximum number of non-matched families between any two matched families.
Returns all micro-synteny contexts (tracks) in the database that meet the given parameter constraints.
GCV assumes each returned track's genes are in the order they occur on the track's chromosome.

* **URL**

  /v1_1/micro-synteny-search/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
  None

* **Data Params**

  `query=[family_id, ...]` <br />
  `matched=Integer` <br />
  `intermediate=Integer`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
  ```javascript
  {
    "families": [{
      "id": String,
      "name": String
    }, ...],
    "groups": [{
      "chromosome_name": String,
      "chromosome_id": String,
      "genus": String,
      "species": String,
      "species_id": String,
      "genes": [{
        "id": String,
        "name": String,
        "fmin": Integer,
        "fmax": Integer,
        "strand": 0 | -1 | 1,
        "family": String
      }]
    }, ...]
  }
  ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1_1/micro-synteny-search/",
      dataType: "json",
      data: {
        query: ["phytozome_10_2.59177331", "phytozome_10_2.59249630", "phytozome_10_2.59166071"],
        matched: 6,
        intermediate: 3
      },
      type: "POST",
      success: function (r) {
        console.log(r);
      }
    });
  ```


**Gene to Query**
----
Takes a focus gene identifier and the number of neighbors as input and passes them to the **multi micro-synteny tracks** service.
Returns the resulting multi track.
GCV assumes the returned track's genes are in the order they occur on the focus gene's chromosome.

* **URL**

  /v1_1/gene-to-query-track/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
  None

* **Data Params**

  `gene=gene_id` <br />
  `neighbors=Integer`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
  ```javascript
  {
    "chromosome_name": String,
    "chromosome_id": String,
    "genus": String,
    "species": String,
    "species_id": String,
    "genes": [{
      "id": String,
      "name": String,
      "fmin": Integer,
      "fmax": Integer,
      "strand": 0 | -1 | 1,
      "family": String
    }, ...]
  }
  ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1_1/gene-to-query-track/",
      dataType: "json",
      data: {
        gene: "glyma.Glyma.06G088000",
        neighbors: 7
      },
      type: "POST",
      success: function (r) {
        console.log(r);
      }
    });
  ```


**Macro-Synteny Tracks**
----
Takes a reference chromosome and a set of aligned chromosomes.
Returns the synteny blocks of the aligned chromosomes with positions relative to the reference chromosome.

* **URL**

  /v1_1/macro-synteny/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
  None

* **Data Params**

  `chromosome=chromosome_id` <br />
  `results=[chromosome_id, ...]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
  ```javascript
  {
    "chromosome": String,
    "length": Integer,
    "tracks": [{
      "genus": String,
      "species": String,
      "chromosome": String,
      "blocks": [{
        "start": Integer,
        "stop": Integer,
        "orientation": "-" | "+"
      }, ...]
    }, ...]
  }
  ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1_1/macro-synteny/",
      dataType: "json",
      data: {
        chromosome: "glyma.Chr06",
        results: ["aradu.Aradu.A08", "cicar.Ca4"]
      },
      type: "POST",
      success: function (r) {
        console.log(r);
      }
    });
  ```


**Nearest Gene**
----
Takes a chromosome and a position on the chromosome.
Returns the gene nearest to that position on the chromosome.

* **URL**

  /v1_1/nearest-gene/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
  None

* **Data Params**

  `chromosome=chromosome_id` <br />
  `position=Integer`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
  ```javascript
  {
    "id": String,
    "name": String,
    "fmin": Integer,
    "fmax": Integer,
    "strand": 0 | -1 | 1,
    "family": String
  }
  ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1_1/nearest-gene/",
      dataType: "json",
      data: {
        chromosome: "glyma.Chr06",
        position: 15427
      },
      type: "POST",
      success: function (r) {
        console.log(r);
      }
    });
  ```


**Global Plot**
----
Takes a set of gene families and a chromosome as input and returns all the genes on the given chromosome that are members of the given gene families.

* **URL**

  /v1_1/global-plot/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
  None

* **Data Params**

  `chromosome=chromosome_id` <br />
  `query=[family_id, ...]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
  ```javascript
  [{
    "id": String,
    "name": String,
    "fmin": Integer,
    "fmax": Integer,
    "strand": 0 | -1 | 1,
    "family": String
  }, ...]
  ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1_1/global-plot/",
      dataType: "json",
      data: {
        chromosome: "glyma.Chr06",
        query: ["phytozome_10_2.59311269", "phytozome_10_2.59048794", "phytozome_10_2.59311269"]
      },
      type: "POST",
      success: function (r) {
        console.log(r);
      }
    });
  ```


**Span to Context**
----
Takes a chromosome identifier and a genomic interval on that chromosome.
Returns a context - focus gene and number of flanking genes, or _neighbors_ - that best represents the interval on the chromosome.

* **URL**

  /v1_1/span-to-context/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
  None

* **Data Params**

  `chromosome=chromosome_id` <br />
  `begin=Integer` <br />
  `end=Integer`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
  ```javascript
  {
    "gene": String,
    "neighbors": Integer,
  }
  ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1_1/span-to-context/",
      dataType: "json",
      data: {
        chromosome: "phavu.Chr02",
        begin: 13142457,
        end: 13496658,
      },
      type: "POST",
      success: function (r) {
        console.log(r);
      }
    });
  ```