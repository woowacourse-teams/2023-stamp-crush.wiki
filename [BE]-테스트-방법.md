### Domain(Entity) 테스트

- 자바 코드로 작성
- 단위테스트 촘촘히

### Repository 테스트

- `@DataJpaTest`
- 기본으로 주어지는 메서드들은 작성할 필요 없다

### Controller 테스트 (Slice)

- `@WebMvcTest`

### Service 테스트 (Slice)

- 레포지토리 Mocking

### 인수 테스트(E2E Test)

- `@SpringBootTest`
- Mocking X
- API 조회를 통해서 얻어온 객체를 실제 데이터베이스와 비교