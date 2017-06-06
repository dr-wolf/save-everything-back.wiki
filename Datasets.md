**Create new dataset**
----
  Creates new dataset on server. Dataset GUID is returned with response. Keep it in secret and make sure you saved it or you will be not able to interact with your dataset.

* **URL**

  /

* **Method:**
  
  `POST`
  
*  **URL Params**

   None

* **Data Params** 

  None

* **Success Response:**
  
  Dataset will be returned if success.

  * **Code:** 200 <br />
    **Content:** `{"guid":"ba951f4f-6e87-4d76-96bf-b6414161b2ed","posts":[]}`
 
* **Error Response:**

  None

* **Example Call:**

  ```javascript
    $.ajax({
      url: "/",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ``` 

**Get dataset**
----
  Get information about existing dataset. Returns Dataset GUID and list of post GUIDs.

* **URL**

  /:dataset-guid

* **Method:**
  
  `GET`
  
*  **URL Params**

   **Required:**
 
   `dataset-guid=[guid]`

* **Data Params** 

  None

* **Success Response:**
  
  Dataset will be returned if success.

  * **Code:** 200 <br />
    **Content:** `{"guid":"ba951f4f-6e87-4d76-96bf-b6414161b2ed","posts":[]}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Dataset ba951f4f-6e87-4d76-96bf-b6414161b2ed does not exists" }`

* **Example Call:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Delete dataset**
----
  Delete existing dataset. Returns Dataset GUID.

* **URL**

  /:dataset-guid

* **Method:**
  
  `DELETE`
  
*  **URL Params**

   **Required:**
 
   `dataset-guid=[guid]`

* **Data Params** 

  None

* **Success Response:**
  
  Dataset GUID will be returned if success.

  * **Code:** 200 <br />
    **Content:** `{"guid":"ba951f4f-6e87-4d76-96bf-b6414161b2ed"}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Dataset ba951f4f-6e87-4d76-96bf-b6414161b2ed  does not exists" }`

* **Example Call:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed",
      dataType: "json",
      type : "DELETE",
      success : function(r) {
        console.log(r);
      }
    });
  ```
 