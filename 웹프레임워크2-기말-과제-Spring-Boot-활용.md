 [1. DB이름과 Table이름]
### ※ DB 이름 : helloproductdb-1592024, 테이블 이름 : product_table
![mysqldb](https://user-images.githubusercontent.com/65883720/85770769-39063500-b756-11ea-8daa-a543bb512a6f.PNG)
----------
[2. data.sql을 통한 10개 product 생성]
![data](https://user-images.githubusercontent.com/65883720/85770964-6ce15a80-b756-11ea-9277-5e5f72272426.PNG)
----------
[2.1 workbench 확인]
![workbench](https://user-images.githubusercontent.com/65883720/85772583-f2b1d580-b757-11ea-8b19-1d8711ce514e.PNG)

----------
[3. Main URL ]
### ※ 톰캣 서버를 구동한 후, Main화면을 정상적으로 출력
![1)](https://user-images.githubusercontent.com/65883720/85768529-17a44980-b754-11ea-900d-ae38408f1d38.PNG)

----------
[4. API method]
<<1. create new product>>
![2-1](https://user-images.githubusercontent.com/65883720/85768564-1ffc8480-b754-11ea-86d9-bb2352fd4978.PNG)
※ POST로 11번째 product를 추가하는 모습입니다. Status : 201 Created
----------
<<2. Get full list of products>>
![2-2](https://user-images.githubusercontent.com/65883720/85768585-24c13880-b754-11ea-9a5a-6792e665b027.PNG)
※ GET 메소드를 이용하여 전체 product들을 출력하는 모습입니다.  Status:200 OK
*너무 길어서 캡쳐하기 힘들어, Preview 모드로 캡쳐했습니다.
----------
<<3. Get details of products with id>>
![2-3](https://user-images.githubusercontent.com/65883720/85768593-27bc2900-b754-11ea-8fd0-700f22188d12.PNG)
※ 추가했던 11번째 물품을 detail하게 조회하는 모습입니다. Status:200 OK
----------
<<4. Fetch all products of a category>>
![2-4](https://user-images.githubusercontent.com/65883720/85768604-2a1e8300-b754-11ea-92fa-574c6be76f6d.PNG)
※ 특정 카테고리만을 따로 조회하는 모습입니다. Status:200 OK
*이 부분에서 원래 카테고리를 한글로 (전자, 가전, 의류, 잡화) 설정했었습니다. 하지만, Postman에서 http://localhost:9090/api/v1/products/category/전자 이런 식으로 url을 받아들이지 못해서 오류가 생겨서 상당히 애를 먹었습니다. 결국 해결을 하긴 했지만, 다음 그림과 같이 http://localhost:9090/api/v1/products/category/%EC%A0%84%EC%9E%90 
이런 식으로 url을 보냈어야 했기 때문에 보기에 좋지 않아서 결국 제가 카테고리를 영어로 바꿔서 저장하게 되었습니다.
![example](https://user-images.githubusercontent.com/65883720/85769850-58509280-b755-11ea-9675-a082b38e841d.png)
----------
<<5. modify values of product with id>>
![2-5](https://user-images.githubusercontent.com/65883720/85768609-2be84680-b754-11ea-8478-f24d410a0abb.PNG)
※ PUT메서드를 이용하여 11번째 물건의 설명을 무선 마우스 -> 블루투스 마우스로 변경하는 모습입니다. Status : 200 OK
----------
<<6. delete product with id>>
![2-6](https://user-images.githubusercontent.com/65883720/85771777-35bf7900-b757-11ea-9b12-0c5a625ad82a.PNG)
※  좌측 히스토리를 보시면 DELETE메서드를 이용하여 11번째 물건을 삭제하고, 다시 GET메서드를 이용하여 전체 조회를 한 모습입니다.
----------

3) Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐해서 보여라.
![3-1](https://user-images.githubusercontent.com/65883720/85768690-3f93ad00-b754-11ea-8cc4-e7dce68b19f8.PNG)
![3-2](https://user-images.githubusercontent.com/65883720/85768701-41f60700-b754-11ea-85dc-be0192b5fc45.PNG)
![3-3](https://user-images.githubusercontent.com/65883720/85768709-43273400-b754-11ea-9ee7-01bbf778d209.PNG)
![3-4](https://user-images.githubusercontent.com/65883720/85768713-44f0f780-b754-11ea-8ccf-d2a14b597974.PNG)
![3-5](https://user-images.githubusercontent.com/65883720/85768717-46222480-b754-11ea-8f91-5b1c63d8b96a.PNG)
