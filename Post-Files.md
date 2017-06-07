**Get file**
----
  Files can be downloaded via file URL, this request is served by a web server, not PHP.

* **URL**

  /:dataset-guid/:post-uid/:filename

* **Method:**

  `GET`

*  **URL Params**

   **Required:**

   `dataset-guid=[guid]`

   `post-uid=[uid]`

   `filename=[string]`

* **Data Params**

  None

* **Success Response:**

  Returns a file.

  * **Code:** 200 <br />
    **Content:** `file`

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "File file1.txt does not exists in post ab7915adbeec" }`

* **Example:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/file1.txt",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
  
**Upload single file**
----
  Uploads a file. File will be created if bot exists or replaced if file with such name is uploaded already.

* **URL**

  /:dataset-guid/:post-uid/:filename

* **Method:**

  `PUT`

*  **URL Params**

   **Required:**

   `dataset-guid=[guid]`

   `post-uid=[uid]`

   `filename=[string]`

* **Data Params**

  File content.

* **Success Response:**

  Returns a post.

  * **Code:** 200 <br />
    **Content:** 
    ```
    {
      "uid": "ab7915adbeec",
      "metadata": {
        "name": "Test post"
      },
      "files":[
        "/c8c8358c-02c2-4b2c-a6c9-92e094dddc3e/ab7915adbeec/file.txt",
        "/c8c8358c-02c2-4b2c-a6c9-92e094dddc3e/ab7915adbeec/file2.txt"
       ]
    }
    ```

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Filename metadata.json is reserved" }`

* **Example:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/file1.txt",
      type : "PUT",
      dataType: "application/octet-stream",
      data: file_content,
      success : function(r) {
        console.log(r);
      }
    });
  ```
  
**Upload multiple files**

  TBD

**Update file info**

  TBD
  
**Delete file**
----
  Delete file.

* **URL**

  /:dataset-guid/:post-uid/:filename

* **Method:**

  `DELETE`

*  **URL Params**

   **Required:**

   `dataset-guid=[guid]`

   `post-uid=[uid]`

   `filename=[string]`

* **Data Params**

  None.

* **Success Response:**

  Returns a post.

  * **Code:** 200 <br />
    **Content:** 
  ```
    {
      "uid": "ab7915adbeec",
      "metadata": {
        "name": "Test post"
      },
      "files":[
        "/c8c8358c-02c2-4b2c-a6c9-92e094dddc3e/ab7915adbeec/file.txt"
      ]
    }
  ```

* **Error Response:**

  None

* **Example:**

  ```javascript
    $.ajax({
      url: "/ba951f4f-6e87-4d76-96bf-b6414161b2ed/ab7915adbeec/file.txt",
      type : "DELETE",
      success : function(r) {
        console.log(r);
      }
    });
  ```