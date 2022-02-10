## Query 어노테이션을 이용하여 JPQL 및 기본 SQL 사용 방법 익히기
> @Query 어노테이션은 @NamedQuery 어노테이션이나 orm.xml 파일에 정의된 쿼리보다 우선순위가 높음 

  * JPQL
    ```
    @Query("SELECT u FROM User u WHERE u.status = 1")
    Collection<User> findAllActiveUsers();
    ```
  * Native
    ```
    @Query(
    value = "SELECT * FROM USERS u WHERE u.status = 1", nativeQuery = true)
    Collection<User> findAllActiveUsersNative();
    ```

### 순서 정의 
> Sort 타입의 추가 매개변수를 사용하면 ORDER BY 절로 변환됨
  * JPA
    ```
    userRepository.findAll(Sort.by(Sort.Direction.ASC, "name"));
    ```
    ```
    userRepository.findAll(Sort.by("LENGTH(name)"));
    # ERROR : org.springframework.data.mapping.PropertyReferenceException
    # name 속성의 길이를 기준으로 정렬하려면..!? > JPQL 사용
    ```
  * JPQL
    ```
    @Query(value = "SELECT u FROM User u")
    List<User> findAllUsers(Sort sort);
    
    # Sort 매개변수 전달 
    userRepository.findAllUsers(Sort.by("name"));

    # @Query 어노테이션을 통해 name 속성의 길이 기준으로 정렬 가능
    userRepository.findAllUsers(JpaSort.unsafe("LENGTH(name)"));
    # 주의 : Sort.by("LENGTH(name)")를 사용하면 동일한 에러 메시지 발생
    # JpaSort.unsafe()를 사용하는 것이 중요!
    ```
  * Native

    @Query 어노테이션을 native SQL로 사용한다면, Sort 기능을 사용할 수 없음 
    > org.springframework.data.jpa.repository.query.InvalidJpaQueryMethodException
    > : Cannot use native queries with dynamic sorting and/or pagination

### 페이지네이션 




