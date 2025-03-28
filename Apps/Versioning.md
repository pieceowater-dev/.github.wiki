# API Versioning

API versioning is a critical aspect of software development, especially when maintaining compatibility between clients (e.g., frontend or mobile apps) and backend services. This article explores strategies for API versioning, how to implement them in Go, and best practices for deprecating old versions.

## Why Versioning Matters

When an API evolves, changes can break existing clients that depend on older versions. Versioning allows developers to introduce new features or fixes without disrupting existing users. It also provides a clear path for clients to migrate to newer versions.

## Strategies for API Versioning

### 1. Module-Level Versioning
This approach involves creating separate modules for each API version. It is suitable for significant updates that require substantial changes to the API structure. Each module encapsulates its controllers, services, and routing logic, adhering to clean architecture principles.

#### Example:
A module can be structured as follows:
- **`ctrl/`**: Contains controllers for handling HTTP requests.
- **`svc/`**: Contains services for business logic.
- **`<module_name>_module.go`**: Initializes the module and provides metadata like name and version.

The module exposes its version and name through methods like `Version()` and `Name()`. It also initializes its controllers and services internally, ensuring a clean separation of concerns.

**Example URL Endpoints:**
- `/api/v1/users` - Fetch users using version 1 of the module.
- `/api/v2/users` - Fetch users using version 2 of the module.

### 2. Controller-Level Versioning
For smaller updates, you can version APIs at the controller level by using a facade pattern. A facade class acts as a single entry point for different versions of the API, delegating requests to the appropriate version-specific controllers.

#### Example:
- **Facade Class**: The facade class contains references to version-specific controllers and routes requests based on the requested version.
- **Version-Specific Controllers**: Each controller implements the logic for a specific version of the API.

This approach allows you to manage multiple versions within the same module while keeping the logic for each version isolated.

**Example URL Endpoints:**
- `/api/users?v=1` - Fetch users using version 1 of the controller.
- `/api/users?v=2` - Fetch users using version 2 of the controller.

## Compatibility and Deprecation Policies

### Compatibility
- **Backward Compatibility**: Ensure that new versions do not break existing clients. For example, adding optional fields instead of removing or renaming existing ones.
- **Documentation**: Clearly document changes and provide migration guides for clients.

### Deprecation
- **Deprecation Notices**: Announce the deprecation of old versions well in advance.
- **Grace Period**: Provide a reasonable timeframe for clients to migrate to newer versions.
- **Sunsetting**: After the grace period, remove support for deprecated versions to reduce maintenance overhead.

#### Example Deprecation Policy:
1. Announce deprecation of `v1` on January 1, 2024.
2. Continue supporting `v1` until June 30, 2024.
3. Remove `v1` on July 1, 2024.

## Conclusion

API versioning is essential for maintaining compatibility and ensuring a smooth user experience. By choosing the right versioning strategy—whether module-level or controller-level—and adhering to clear deprecation policies, developers can manage API evolution effectively. Modular architecture and facade patterns in Go provide robust solutions for implementing these strategies.
