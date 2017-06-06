**Create new post**
----
  Creates new post in specified dataset. Post GUID is returned with response. 

* **URL**

  /:dataset-guid/

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `dataset-guid=[guid]`

* **Data Params** 

  Metadata JSON

* **Success Response:**
  
  Post will be returned if success.

  * **Code:** 200 <br />
    **Content:** 
    ```
    {
      "guid": "ab7915adbeec",
      "metadata": {
        "payload": "example"
      },
      "files": [
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/dca8f7b4d41da",
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/8569abc25d478",
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/ccb4d55f684a8"
      ]
    }
    ```
 
* **Error Response:**

  None

* **Example Call:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/",
      dataType: "json",
      type: "POST",
      body: {
        payload: "example"  
      },
      success : function(r) {
        console.log(r);
      }
    });
  ``` 

**Get post**
----
  Get information about existing post. Returns post UID and list of file URLs.

* **URL**

  /:dataset-guid/:post-uid

* **Method:**
  
  `GET`
  
*  **URL Params**

   **Required:**
 
   `dataset-guid=[guid]`
   
   `post-uid=[uid]`

* **Data Params** 

  None

* **Success Response:**
  
  Post will be returned if success.

  * **Code:** 200 <br />
    **Content:** 
    ```
    {
      "guid": "ab7915adbeec",
      "metadata": {
        "payload": "example"
      },
      "files": [
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/dca8f7b4d41da",
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/8569abc25d478",
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/ccb4d55f684a8"
      ]
    }
    ```
    
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Post ab7915adbeec does not exists" }`

* **Example Call:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
  
**Update post metadata**
----
  Updates post metadata. Post with new metadata will be returned. 

* **URL**

  /:dataset-guid/:post-uid

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `dataset-guid=[guid]`
   
   `post-uid=[uid]`

* **Data Params** 

  Metadata JSON

* **Success Response:**
  
  Post will be returned if success.

  * **Code:** 200 <br />
    **Content:** 
    ```
    {
      "guid": "ab7915adbeec",
      "metadata": {
        "key": "new payload",
        "data": [1, 2, 3]
      },
      "files": [
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/dca8f7b4d41da",
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/8569abc25d478",
        "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/ccb4d55f684a8"
      ]
    }
    ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Post ab7915adbeec does not exists" }`

* **Example Call:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/",
      dataType: "json",
      type: "POST",
      body: {
        key: "new payload",
        data: [1, 2, 3]
      },
      success : function(r) {
        console.log(r);
      }
    });
  ``` 

**Delete post**
----
  Delete existing post including meta and all files. Returns post UID.

* **URL**

  /:dataset-guid/:post-uid

* **Method:**
  
  `DELETE`
  
*  **URL Params**

   **Required:**
 
   `dataset-guid=[guid]`
   
   `post-uid=[uid]`

* **Data Params** 

  None

* **Success Response:**
  
  Post UID will be returned if success.

  * **Code:** 200 <br />
    **Content:** `{"guid":"ba951f4f-6e87-4d76-96bf-b6414161b2ed"}`
 
* **Error Response:**

  None
  
* **Example Call:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec",
      dataType: "json",
      type : "DELETE",
      success : function(r) {
        console.log(r);
      }
    });
  ```
 