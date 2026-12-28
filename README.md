# Exercism-Solutions

A collection of Exercism programming exercise solutions organized by language track, exercise name, and iteration number.

## Tech Stack

- **Language:** Java
- **Dependencies / Build Tools:** None present in the repository on `main`

## Project Structure

```text
solutions/
└── java/
    ├── hello-world/
    │   └── 1/
    │       └── src/
    │           └── main/
    │               └── java/
    │                   └── Greeter.java
    └── lasagna/
        └── 3/
            └── src/
                └── main/
                    └── java/
                        └── Lasagna.java
```

## Exercises Included

- **`hello-world` (iteration `1`)** — [`solutions/java/hello-world/1/src/main/java/Greeter.java`](solutions/java/hello-world/1/src/main/java/Greeter.java)
  - Class `Greeter` with `getGreeting()`, which returns `"Hello, World!"`.
- **`lasagna` (iteration `3`)** — [`solutions/java/lasagna/3/src/main/java/Lasagna.java`](solutions/java/lasagna/3/src/main/java/Lasagna.java)
  - Class `Lasagna` implementing cooking-time helpers with an expected oven time of `40` minutes and `2` minutes per preparation layer:
    - `expectedMinutesInOven()`
    - `remainingMinutesInOven(int time)`
    - `preparationTimeInMinutes(int layers)`
    - `totalTimeInMinutes(int layers, int time)`

## Notes

The files currently on `main` are standalone Java classes without a `main` entry point, test files, or build scripts.
