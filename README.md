# ZARA Interpreter IDE

A browser IDE for ZARA, a small scripting language: write code, run it on a Spring Boot backend, and inspect the output, final variables and parsed AST.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)

**Live demo:** https://zara-interpreter-ide-zbaf.onrender.com (free Render instance, so the first load after a quiet period can take a while)

![ZARA IDE screenshot](attached_assets/screenshots/b703daf5-6976-402a-950b-ea2fb0109f41-00-gqx7krnmrn3f_pike_replit_dev.png)

<sub>Screenshot from an earlier build. The current toolbar has Run, Examples and Clear.</sub>

## Overview

ZARA started as a command-line interpreter written in plain Java for the Advanced OOP in Java course at Sitare University; that original engine lives in [ZARA-Interpreter-Engine](https://github.com/ISHANT57/ZARA-Interpreter-Engine). This repository puts an extended copy of the engine behind a Spring Boot REST API and adds a React + TypeScript front end. The page sends your code to `/api/execute`, and the server returns the program output, the variables left at the end of the run and a short description of the parsed program.

## Features

**Editor**
- Code editor with line numbers, a line/column and character count status bar, and the last run's execution time
- `Ctrl+Enter` (or `Cmd+Enter`) to run; `Tab` inserts four spaces
- Examples panel with eight sample programs (hello world, variables, arithmetic, `when`/`otherwise`, while loops, string concatenation, comments)

**Results**
- **Output** tab: lines printed by `show`, or the error message if the run fails
- **Variables** tab: every variable and its final value
- **AST** tab: one line per top-level statement, e.g. `ASSIGN i = 1.0`, `WHILE (i <= 2.0)`

**Backend**
- REST API for running code and reading per-session run history (kept in memory, cleared on restart)
- Each request's output is captured per thread, so concurrent runs don't mix
- Serves the built React app as static files, so the whole IDE ships as one JAR

## The language in this IDE

The engine copy in `springboot/src/main/java/com/zara/interpreter/core` goes further than the CLI engine. Compared with [ZARA-Interpreter-Engine](https://github.com/ISHANT57/ZARA-Interpreter-Engine), it adds:

- **Indented blocks.** Bodies of `when` and `loop` are the indented lines under them (indent with spaces), so bodies can hold several statements and loops can nest.
- **`otherwise`** as the else branch, and chained `when` blocks for else-if. (`else` is not a keyword here.)
- **`loop while <condition>`**, stopped with an error after 100,000 iterations.
- **`loop <n> times`** and **`loop <variable>`** as well as `loop <n>`.
- **`>=`, `<=`, `!=`** and unary minus (`set y = -x`).
- **`#` comments**, on their own line or after code.
- Colons after `when`, `otherwise` and `loop` headers are optional.

```zara
# grade and count
set score = 85
when score >= 90:
    show "Grade: A"
when score >= 80:
    show "Grade: B"
otherwise:
    show "Grade: C"

set i = 1
loop while i <= 3
    show i * i
    set i = i + 1
```

Output:

```
Grade: B
1
4
9
```

Quirks and gaps worth knowing:

- A `when` that directly follows another `when` block is treated as else-if, not as a separate check.
- Comparison operators share precedence with `+` and `-`, so use parentheses when you mix them.
- Joining a number to a string prints the raw double (`"n = " + 1` gives `n = 1.0`); `show` on a number alone prints `1`.
- If a run fails, the API returns only the error, not the output printed before it.
- No functions, arrays or `//` comments.

## Tech stack

- **Backend:** Java 17, Spring Boot 3.2 (spring-boot-starter-web), Maven
- **Frontend:** React 18, TypeScript, Vite 5, pnpm
- **Deployment:** Docker (multi-stage build), Render (`render.yaml`)

## How it works

```mermaid
flowchart LR
    UI["React app<br/>(editor + result tabs)"] -->|"POST /api/execute { code }"| C["InterpreterController"]
    C --> S["InterpreterService"]
    S --> T["Tokenizer<br/>(INDENT / DEDENT)"] --> P["Parser<br/>(AST)"] --> X["Instructions execute<br/>against Environment"]
    X --> O["OutputCapture<br/>(ThreadLocal)"]
    S -->|"output, variables, ast,<br/>executionTimeMs"| UI
```

`InterpreterService` runs the code, collects the lines written by `show`, converts the final `Environment` into a variable map, parses the code again to build the AST summary, and stores the run in an in-memory history keyed by session ID.

### API

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/execute` | Run code. Body: `{ "code": "...", "sessionId": "optional" }` |
| `GET` | `/api/history/{sessionId}` | Runs recorded for a session |
| `DELETE` | `/api/history/{sessionId}` | Clear a session's history |
| `GET` | `/api/execution/{executionId}` | One recorded run |
| `GET` | `/api/health` | Health check (used by Render) |
| `GET` | `/api/stats` | Number of sessions with history |

```bash
curl -X POST http://localhost:8080/api/execute \
  -H "Content-Type: application/json" \
  -d '{"code": "set x = 10\nshow x * 2"}'
```

```json
{
  "success" : true,
  "output" : [ "20" ],
  "executionTimeMs" : 1,
  "executionId" : "…",
  "variables" : { "x" : 10 },
  "ast" : [ "ASSIGN x = 10.0", "PRINT (x * 2.0)" ]
}
```

If `sessionId` is omitted the server makes up a new one for that request; the web UI does not send one.

## Getting started

**Prerequisites:** JDK 17 and Maven 3.9+. For front-end work you also need Node.js 20 and pnpm. Alternatively, just Docker.

```bash
git clone https://github.com/ISHANT57/Zara-Interpreter-IDE.git
cd Zara-Interpreter-IDE
```

**Option 1: Docker**

```bash
docker build -t zara-ide .
docker run -p 8080:8080 zara-ide
```

Open http://localhost:8080.

**Option 2: full build (front end + JAR)**

```bash
./build.sh   # pnpm build, copies frontend/dist into springboot static/, then mvn package
java -jar springboot/target/zara-interpreter-1.0.0.jar
```

**Option 3: backend only.** A built copy of the front end is already committed under `springboot/src/main/resources/static`, so this is enough to get a working IDE:

```bash
cd springboot
mvn package -DskipTests
java -jar target/zara-interpreter-1.0.0.jar
```

**Front-end development.** With the backend running on port 8080:

```bash
cd frontend
pnpm install
pnpm dev     # http://localhost:5000, proxies /api to localhost:8080
```

### Configuration

The only setting you usually need is `PORT` (defaults to `8080`; Render sets it). `.env.example` also lists `JAVA_OPTS`, `LOGGING_LEVEL_ROOT`, `LOGGING_LEVEL_COM_ZARA_INTERPRETER`, `SPRING_PROFILES_ACTIVE`, `ZARA_MAX_EXECUTION_TIME_MS` and `ZARA_MAX_OUTPUT_LINES`. The two `ZARA_MAX_*` values are defined in `application.properties` but no code reads them yet.

## Project structure

```
Zara-Interpreter-IDE/
├── frontend/                 # React + TypeScript + Vite app
│   └── src/                  #   App.tsx, api.ts, examples.ts, components/
├── springboot/               # Spring Boot application
│   └── src/main/
│       ├── java/com/zara/interpreter/
│       │   ├── controller/   #   REST API + SPA forwarding
│       │   ├── service/      #   runs code, builds variables/AST, keeps history
│       │   ├── model/        #   request/response DTOs
│       │   └── core/         #   the extended ZARA engine
│       └── resources/static/ #   built front end served by Spring
├── src/                      # older standalone copy of the CLI engine (no IDE additions)
├── examples/                 # sample .zara programs
├── Dockerfile, render.yaml, build.sh
└── ZARA_SYNTAX.md            # short syntax reference (CLI-era)
```
