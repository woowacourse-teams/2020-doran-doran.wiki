Comment 작성 *(CRUD 중 C)* API를 구현하던 참이었다.

<br/>

Post에 Comment를 추가하고, 잘 추가되었는지 확인하는 로직을 테스트하기 위해,

아래와 같은 테스트 코드를 추가했고,

![image](https://user-images.githubusercontent.com/19922698/88458327-41be6800-cec8-11ea-87fa-cd9918d79573.png)

이런 예외가 발생했다.

![image](https://user-images.githubusercontent.com/19922698/88458006-bba12200-cec5-11ea-8157-901e5b34e297.png)

<br/>

could not initialize proxy...? no Session...? 🤯

열심히 구글링을 하고 팀원들과 머리를 맞대본 결과, **해당 테스트 메소드에 트랜잭션이 열려 있지 않은 데다가 + lazy loading으로 값을 불러오려고 했기 때문에 발생한 문제**임을 깨달았다!

찬찬히 살펴보자.

우선, 테스트 메소드에 `@Transactional` 등과 같은 별다른 트랜잭션 설정이 걸려 있지 않으므로, 52번 줄의 commentService 메소드를 호출하는 부분 외에는 트랜잭션이 열려 있지 않다. (CommentService.createComment 메소드에는 `@Transactional`이 걸려 있다.)

문제가 되는 포인트는 다음 지점이다.

![image](https://user-images.githubusercontent.com/19922698/88459367-e09a9280-cecf-11ea-9308-b23d1997720f.png)

<br/>

`Post-Comment` 관계는 `1:N` 관계이기 때문에 디폴트로 lazy loading이 잡힌다.

즉, PostRepository를 통해 Post를 가져오는 시점에 Post와 Comment를 **JOIN하지 않고**, 먼저 Post만 가져온다. 

그리고 Post가 들고 있는 List\<Comment\>를 **실제 사용하는 시점에 Comment 테이블을 찔러** Comment에 대한 정보를 가져온다. 

❗️ **그리고 이렇게 Comment 테이블을 찌르는 과정에서 트랜잭션이 필요하다.**

테스트 메소드 55번 줄인 assertThat 내부의 persistPost.getComments()하는 부분은 List\<Comment\>를 실제 사용하는 시점이다. 그런데 DB에 접근할 트랜잭션이 열려 있지 않다!

<br/>

---

우리는 여러가지 해결 방법을 찾을 수 있었고, 마지막 해결 방법을 적용하기로 했다.

<br/>

### 해결 방법 1. Post 내부의 List\<Comment\> 옵션을 fetch = FetchType.EAGER로 변경하기

![image](https://user-images.githubusercontent.com/19922698/88463481-09ca1b80-ceee-11ea-857d-ef1825501db6.png)

**비추천.** Post를 조회할 때마다 매번 JOIN 쿼리를 날려서 Comment 정보까지 가져와야 하므로 매우 비효율적이다.

<br/>

### 해결 방법 2. 테스트 메소드에 @Transactional 붙이기

**비추천.** 테스트는 통과할지 몰라도, 트랜잭션이 보장되지 않는 상황에서 해당 메소드(`CommentService.createComment`)를 사용한다면, 자칫 테스트 코드는 통과하는데 프로덕션 코드는 의도한대로 동작하지 않는 상황이 발생할 수 있다.

➕ 한 가지 장점*?*이라면, 테스트 메소드에 @Transactional을 붙이면, 해당 테스트에서 건드린 영역에 대한 롤백을 자동으로 지원한다. (xxxRepository.deleteAll과 같은 수동적인 롤백 과정이 필요 없다.)


<br/>

### 해결 방법 3. 테스트 대상 변경하기

Post와 Comment를 분리해서 생각하는 것인데, Comment 생성에 관한 테스트이므로, 단순히 Comment가 생성되었는지만 확인하는 방법이다.

![image](https://user-images.githubusercontent.com/19922698/88464167-8d3a3b80-cef3-11ea-8a98-bd134c4f60fb.png)

<br/>

### 해결 방법 4. JOIN FETCH로 테스트하기

Post와 Comment를 한 번에 조회하는 것이 관건이므로, PostRepository에 아래와 같은 JOIN FETCH 쿼리를 추가해서 테스트를 통과시킬 수 있다.

![image](https://user-images.githubusercontent.com/19922698/88464208-d8544e80-cef3-11ea-8d9a-c30fd15afb24.png)

![image](https://user-images.githubusercontent.com/19922698/88464083-d3db6600-cef2-11ea-8881-d5fc526cc941.png)

단점은 테스트를 위한 쿼리문을 추가로 작성해야 한다는 점이다! *하지만 개인적으로 이 정도 비용은 감수해도 된다고 생각한다. 추후에 프로덕션 코드에서도 적용할 일이 있다면 더더욱!*

이상이다!