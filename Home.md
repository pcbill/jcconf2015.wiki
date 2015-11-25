### Outlines

1. History/Motivation
  - How to integrate Python into a Scala stack to build realtime predictive models (PyCon APAC 2014)   https://www.youtube.com/watch?v=eFoPCxpQaxc&index=8&list=PLqtzN042QpfchDXDABJb9yM53OJ_1A0Yk
  - KKTIX

1. Introduce RESTful -> advance -> HATEOAS
  - Adopting HAL(Hypermedia Application Language) will make your API explorable
2. Micro Service
3. Spring Boot
  - auto deployment
4. Demo
  1. disable
    ```java
    @RepositoryRestResource
interface MyEntityRepository extends MongoRepository<MyEntity, String> {

    @Override
    @RestResource(exported = false)
    public MyEntity save(MyEntity s);

    @Override
    @RestResource(exported = false)
    public void delete(String id);

    @Override
    @RestResource(exported = false)
    public void delete(MyEntity t);
}
    ```
  2. Oauth

### Demo

http://start.spring.io/

select 3 items:

1. Rest Repositories
2. JPA
3. HSQLDB