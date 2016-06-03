Sol's support for embedding allows common fields to be extracted into their own struct types. The following example creates Serial and Timestamp types with methods that are re-usable:

```go
package main

import (
	"log"
	"time"

	"github.com/aodin/sol"
	"github.com/aodin/sol/postgres"
	"github.com/aodin/sol/types"
)

var Things = postgres.Table("things",
	sol.Column("id", postgres.Serial()),
	sol.Column("name", types.Varchar().Limit(32).NotNull()),
	sol.Column(
		"created_at", postgres.Timestamp().NotNull().Default(postgres.Now),
	),
	sol.Column("updated_at", postgres.Timestamp()),
	sol.PrimaryKey("id"),
)

type Serial struct {
	ID uint64 `db:",omitempty"`
}

func (serial Serial) Exists() bool {
	return serial.ID != 0
}

type Timestamp struct {
	CreatedAt time.Time  `db:",omitempty"`
	UpdatedAt *time.Time // nil when never updated
}

func (ts Timestamp) Age() time.Duration {
	return time.Since(ts.CreatedAt)
}

func (ts Timestamp) LastChange() time.Time {
	if ts.UpdatedAt != nil && (*ts.UpdatedAt).After(ts.CreatedAt) {
		return *ts.UpdatedAt
	}
	return ts.CreatedAt
}

// Thing embeds a Serial and Timestamp and gains their methods
type Thing struct {
	Serial
	Name string
	Timestamp
}

func (thing *Thing) Save(conn sol.Conn) {
	conn.Query(Things.Insert().Values(thing).Returning(), thing)
}

func NewThing(name string) (thing Thing) {
	thing.Name = name
	return
}

func main() {
	conn, err := sol.Open("postgres", <credentials>)
	if err != nil {
		log.Fatal(err)
	}

	conn.Must().Query(Things.Create().IfNotExists().Temporary())

	gopher := NewThing("Gopher")
	oneHourFromNow := (time.Now().UTC().Add(time.Hour)) // Fake a future update
	gopher.UpdatedAt = &oneHourFromNow
	gopher.Save(conn)

	log.Println(gopher.Name) // Gopher
	log.Println(gopher.Exists()) // true
	log.Println(gopher.Age()) // 722.536µs
	log.Println(gopher.LastChange()) // Fri, 03 Jun 2016 20:33:25 +0000
}
```