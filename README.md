# Java Department Collections

A small Java exercise (ESPRIT, 2025) on the Collections framework: managing company departments in a `HashSet`.

## What it shows

- A generic interface, `IDepartement<T>`, separated from its implementation `DepartementHashSet`
- `equals` and `hashCode` written together, so that the set rejects duplicate departments
- Sorting with streams and comparators: by id, then by name and number of employees

## Run

Requires a JDK (checked with Java 17). From the repository root:

```powershell
javac -encoding UTF-8 -d out src/Departement.java src/IDepartement.java src/DepartementHashSet.java src/Main.java
java -cp out Main
```

The program prints the list, a search, both sorts and a duplicate check.

## Structure

| File | Role |
|---|---|
| `Departement.java` | Entity with `equals`, `hashCode` and `toString` |
| `IDepartement.java` | Generic contract |
| `DepartementHashSet.java` | `HashSet` implementation |
| `Main.java` | Demonstration |

## Limits

This is a learning exercise: data is kept in memory and there are no automated tests.

## License

[MIT](LICENSE)
