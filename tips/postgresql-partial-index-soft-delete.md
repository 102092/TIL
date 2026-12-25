# soft delete에서 활성 행만 유일하게 유지하기

행을 실제로 지우지 않고 `deleted_at`만 채우는 방식을 soft delete라고 한다. 이런 테이블에서는 이메일에 일반 유일 인덱스를 걸기 어렵다. 탈퇴한 사용자의 이메일이 남아 있어 같은 이메일로 다시 가입할 수 없기 때문이다.

PostgreSQL의 부분 인덱스(partial index)를 쓰면 조건에 맞는 행만 인덱스에 넣을 수 있다.

```sql
CREATE UNIQUE INDEX idx_unique_active_email ON users (email)
WHERE deleted_at IS NULL;
```

- 활성 사용자끼리는 이메일이 겹칠 수 없다.
- 삭제된 사용자의 이메일은 다시 쓸 수 있다.
- 삭제된 행은 인덱스에 들어가지 않아 인덱스가 작아진다.

## 주의할 점

- **조회:** 이 인덱스를 쓰려면 쿼리의 `WHERE`에도 `deleted_at IS NULL`이 있어야 한다. 있어도 PostgreSQL이 다른 방법을 고를 수 있으니 `EXPLAIN`으로 확인한다. 중복 방지는 쿼리와 관계없이 항상 적용된다.
- **삭제 취소:** 같은 이메일로 다시 가입한 사용자가 있으면, 예전 행의 `deleted_at`을 `NULL`로 되돌릴 때 중복 오류가 난다.
- **upsert:** `ON CONFLICT`에 열을 지정할 때는 인덱스의 조건도 적어야 한다. `ON CONFLICT (email) WHERE deleted_at IS NULL`
- **Hibernate:** 조건을 빠뜨리지 않으려면 엔티티에 `@SQLRestriction("deleted_at IS NULL")`을 붙이는 방법이 있다. 예전에 쓰던 `@Where`는 Hibernate 6.3에서 deprecated됐고 7.0에서 없어졌다.

글을 고치면서 공식 문서로 확인했고, 예제를 PostgreSQL에서 실행하지는 않았다.

## 참고

- [PostgreSQL: Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [PostgreSQL: INSERT의 ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT)
- [Hibernate 7.0 마이그레이션 안내](https://github.com/hibernate/hibernate-orm/blob/7.0/migration-guide.adoc)
