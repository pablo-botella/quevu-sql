---
mkskill:
  pos: 10
  in: readme
---

# quevu-sql

Keeps a log in a SQL database (SQLite, MySQL) and reads it back.

SQL stores for [quevu](https://github.com/pablo-botella/quevu): a log kept
in a database and given back by position.

One repository, one module, a package per database. Go links only what is
imported, so an application gets only the driver it uses.

| Package | Import path | What it is | State |
|---|---|---|---|
| `qsql` | `github.com/pablo-botella/quevu-sql` | What every store has in common. No driver | Tested |
| `qsqlitec` | `.../quevu-sql/sqlitec` | SQLite, with the SQLite library itself, in C: the one to take. Needs cgo | Tested |
| `qsqlite` | `.../quevu-sql/sqlite` | SQLite, with a driver written in Go: for a program that must build with Go alone | Tested. Does not work on Android x86_64 |
| `qmysql` | `.../quevu-sql/mysql` | MySQL | Tested against MySQL 8.0 |
| `qpostgres` | `.../quevu-sql/postgres` | PostgreSQL | Not written yet |

```go
import qsqlitec "github.com/pablo-botella/quevu-sql/sqlitec"

store, _ := qsqlitec.Open("app.db", qsqlitec.Options{Table: "mailer"})
mail, _ := qkernel.NewQHub("mailer", qkernel.WithWriter(store), qkernel.WithWriterOptions(screen, qkernel.WriterOptions{OnFull: qkernel.Skip}))

// Storing a log does not mean reading it back: that takes a provider.
reader, _ := qsqlitec.NewReader("app.db", "mailer")
src := qkernel.Join(screen, qkernel.Roles{Immediate: reader})
```
