Example `SELECT` with ordering:

```go
Users.Select().OrderBy(
	Users.C("email").Desc(),
	Users.C("id"),
)
```

```sql
SELECT "users"."id", "users"."email", "users"."password" FROM "users" ORDER BY "users"."email" DESC, "users"."id"
```