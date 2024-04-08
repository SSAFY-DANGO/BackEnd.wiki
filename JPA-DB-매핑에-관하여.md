DB와 자바 객체 매핑이 디폴트로 어떻게 동작하는지 검색하였습니다.

## @Entity에 @Table이 없는 경우, 필드에 @column이 없는 경우

- ImplicitStrategy 구현에 따라 유추하여 매핑함.

- 따로 커스텀하여 등록한 클래스가 없으면 스프링부트 기준 SpringImplicitNamingStrategy가 동작함

## @Table, @column에 직접 이름을 준 경우

- PhysicalStrategy 구현에 따라 직접 매핑함.

- 따로 커스텀하여 등록한 클래스가 없으면 스프링부트 기준 CamelCaseToUnderscoresNamingStrategy가 동작함 <br>
application.yml에 쳐보니 상속 가능한 클래스들이 뜨네요. <br>
spring.jpa.hibernate.implicit-strategy: <br>
spring.jpa.hibernate.physical-strategy: <br>

## 결론
class User -> user 테이블에 매핑됨 <br>
class IngredientInformation -> ingredient_information <br>
필드 <br>
userId -> user_id <br>
userName -> user_name <br>