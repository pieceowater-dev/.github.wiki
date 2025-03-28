# Template Project Overview

Welcome to the **Template Project**! This project provides a robust foundation for building scalable and maintainable Go applications. It includes a module generator, **Gossiper**, to help you structure your code efficiently.

Below, you'll find detailed instructions on the project structure, setup, and extensibility.

---

## Project Structure

The project is organized as follows:

```
app/
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── core/
│   │   ├── cfg/          # Configuration handling
│   │   ├── utils/        # Core utilities
│   └── pkg/
│       ├── mymodule/
│       │   ├── ctrl/     # Controllers for the module
│       │       └── mymodule_ctrl.go
│       │   ├── svc/      # Services for the module
│       │       └── mymodule_svc.go
│       │   └── mymodule_module.go
│       └── router.go     # Application routing
│── go.mod                # Go module definition
└── Makefile              # Development commands
```

### Directory Breakdown

- **`cmd/`**  
  Contains entry points for the application. For example, `main.go` initializes and starts the server.

- **`internal/`**  
  Houses the core utilities, configuration handling, and modular packages:
  - **`core/`**: Includes configuration (`cfg/`) and utility functions (`utils/`).
  - **`pkg/`**: Contains feature-specific modules, each with:
    - **`ctrl/`**: Controllers for handling HTTP requests.
    - **`svc/`**: Services for business logic.
    - **`mymodule_module.go`**: Module initialization logic.
  - **`router.go`**: Defines application-wide routing.

- **`go.mod`**  
  The Go module file, which manages dependencies.

- **`Makefile`**  
  A collection of commands to simplify development tasks, such as building, testing, and running the application.

---

## Key Features

- **Modular Design**: Encourages separation of concerns and scalability.
- **Ease of Development**: Includes a `Makefile` and **Gossiper** for streamlined workflows.

---

## Getting Started

1. **Clone the Repository**  
   ```bash
   git clone <repository-url>
   cd <repository-name>
   ```

2. **Install Dependencies**  
   ```bash
   go mod tidy
   ```

3. **Run the Application**  
   ```bash
   make run
   ```

4. **Generate a New Module**  
   Use **Gossiper** to create a new feature module:

   - Install **Gossiper** globally:
     ```bash
     go install github.com/pieceowater-dev/lotof.lib.gossiper/v2/cmd/gossiper@latest
     ```

   - Generate a module:
     ```bash
     gossiper gen -m <module-name>
     ```

   - Alternatively, for local testing without installation:
     ```bash
     go run cmd/gossiper/main.go gen -m <module-name>
     ```

   For more details, visit the [Gossiper repository](https://github.com/pieceowater-dev/lotof.lib.gossiper).

---

## Extending the Project

To add a new feature:

1. Use **Gossiper** to create a new module under `internal/pkg/`:
   ```bash
   gossiper gen -m <module-name>
   ```

2. Define controllers (`ctrl/`) and services (`svc/`) for the module.
3. Register the module in `router.go`.

---

This template is designed to help you kickstart your Go projects with a clean and maintainable structure. Happy coding!
