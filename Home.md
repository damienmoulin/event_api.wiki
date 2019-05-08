### 
* [GET] /Event/ 
  * [params required]
    *  id 

* [POST] /Event/ 
  * [params required]
    *  title 
    *  start **(format: 'Y-m-d H:i:s')**
    *  end **(format: 'Y-m-d H:i:s')**
    *  limit 

* [PUT] /Event/ 
  * [params required]
    *  id
    *  title 
    *  start **(format: 'Y-m-d H:i:s')**
    *  end **(format: 'Y-m-d H:i:s')**
    *  limit 

* [DELETE] /Event/ 
  * [params required]
    *  id 

* [POST] /Entry/ 
  * [params required]
    *  firstname
    *  lastname 
    *  email
    *  event_id
    *  phone 
