# Student Management System — Enterprise Java Lab (Experiments 1–9)

A Spring Boot RESTful API (`Java 21`, `Spring Boot 3.3.5`) developed for the **Enterprise Java** lab. Across **Experiments 1 to 9**, the project progresses from initial Spring Boot setup to a persistent, relational Student & Course Management API with input validation, centralized exception handling, automated JUnit/`MockMvc` tests, and HTTP Basic security. *(Experiments 10–11 on Docker/deployment are outside course scope.)*

## File Structure

```text
student-management/
├── pom.xml
├── mvnw / mvnw.cmd
├── README.md
└── src/
    ├── main/
    │   ├── java/com/example/ucs067/studentmanagement/
    │   │   ├── StudentManagementApplication.java
    │   │   ├── Student.java
    │   │   ├── Course.java
    │   │   ├── config/SecurityConfig.java
    │   │   ├── controller/HelloController.java
    │   │   ├── exception/GlobalExceptionHandler.java
    │   │   └── repository/
    │   │       ├── StudentRepository.java
    │   │       └── CourseRepository.java
    │   └── resources/application.properties
    └── test/
        ├── java/com/example/ucs067/studentmanagement/StudentManagementApplicationTests.java
        └── resources/application.properties
```

## How to Run the Application

1. **Prerequisites:** Install **JDK 21** (`JAVA_HOME` pointing to JDK 21).
2. **Start the Server (port `8081`):**
   - **IntelliJ IDEA:** Run `StudentManagementApplication.java`.
   - **Command Prompt (CMD):** `mvnw.cmd spring-boot:run`
3. **Run Automated Tests:** `mvnw.cmd test` (uses isolated in-memory H2 via `src/test/resources/application.properties`).
4. **Quick API Test (`cURL`):**
   ```cmd
   curl -i http://localhost:8081/hello
   curl -i -u admin:admin123 http://localhost:8081/students
   ```
5. **Database:** Configured with persistent file-backed H2 (`./data/studentdb`, H2 Console at `http://localhost:8081/h2-console` using Basic auth `admin`/`admin123`, DB user `sa`, empty password). `mysql-connector-j` is also included in `pom.xml` for MySQL environments.

---

## Implementation Steps & Results

### Experiments 1 & 2: Setup & Spring Boot Basics
- **What it is:** Installing JDK 21, IntelliJ IDEA, Maven Wrapper, and creating the initial Spring Boot Web application.
- **What we did & Result:** Initialized `com.example.ucs067:student-management` on port `8081` and created `GET /hello`, returning `200 OK` with `"Hello, Spring Boot!"`.

### Experiment 3: REST API CRUD Operations
- **What it is:** Building Create, Read, Update, and Delete REST endpoints with JSON payloads.
- **What we did:** Added constructors and getters/setters to `Student.java`, and implemented `GET /students`, `GET /students/{id}`, `POST /students`, `PUT /students/{id}`, and `DELETE /students/{id}` in `HelloController.java` (initially using an in-memory `ArrayList`, later backed by JPA).
- **Tested & Results:** `cURL` CRUD tests (adapted to Exp 8 auto-ID and Exp 9 auth) returned `200 OK` for `POST`, `GET`, `PUT`, and `DELETE` (`"Student deleted successfully"`), and `404 Not Found` on `GET` after deletion.

### Experiment 4: Database Persistence with Spring Data JPA
- **What it is:** Replacing in-memory storage with relational database persistence via JPA.
- **What we did:** Annotated `Student` with `@Entity` and `@Table(name = "students")`, created `StudentRepository extends JpaRepository<Student, Integer>`, and wired it into `HelloController`. Configured persistent file-backed H2 (`ddl-auto=update`).
- **Tested & Results:** Hibernate automatically created the `students` table on startup; `POST /students` persisted records, `GET /students` retrieved them (`200 OK`), and records survived stopping and restarting the server.

### Experiment 5: Derived Queries, Pagination, and Sorting
- **What it is:** Querying, paginating, and sorting records without writing SQL manually.
- **What we did:** Added `findByName`, `findByNameContaining`, and `findByEmail` to `StudentRepository`, and exposed `/students/search/name/{name}`, `/students/search/name/contains/{keyword}`, `/students/search/email/{email}`, `/students/page` (`Pageable`), and `/students/sort/name` (`Sort.by("name")`).
- **Tested & Results:** Live `cURL` returned `200 OK` for exact name (`/Rahul`), partial name (`/Am`), email (`/amit@example.com`), 2 records per page on `page=0&size=2` and `page=1&size=2`, and alphabetically sorted names (`Amit`, `Karan Sharma`, `Neha Sharma`, `Rahul`).

### Experiment 6: One-to-Many Relationship (`Student` ↔ `Course`)
- **What it is:** Modeling a `1 : N` parent-child relationship with foreign keys.
- **What we did:** Created `Course.java` and `CourseRepository.java`. Added `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` with `@JsonManagedReference` in `Student`, and `@ManyToOne` with `@JsonBackReference` in `Course`. Added `GET /courses` and `POST /students/{studentId}/courses`.
- **Tested & Results:** Enrolling `Enterprise Java` (4 credits) and `Database Management Systems` (3 credits) returned `200 OK` without `student` on `Course` (breaking JSON recursion), and `GET /students/{id}` returned both courses nested under the student.

### Experiment 7: Input Validation & Centralized Exception Handling
- **What it is:** Rejecting invalid student payloads and returning clean `400` error maps instead of stack traces.
- **What we did:** Added `spring-boot-starter-validation`, `@NotBlank` / `@Email` constraints on `Student`, `@Valid` on `POST /students` and `PUT /students/{id}`, and `GlobalExceptionHandler` (`@RestControllerAdvice`) catching `MethodArgumentNotValidException`.
- **Tested & Results:** Invalid `POST /students` and `PUT /students/10` (`name=""`, invalid email) returned `400 Bad Request` with `{"name":"Student name is required","email":"Please provide a valid email address"}`, leaving `Neha Sharma` unchanged.

### Experiment 8: cURL API Testing & Automated JUnit Testing
- **What it is:** Enabling auto-generated IDs and verifying endpoints via `cURL` and JUnit/`MockMvc`.
- **What we did:** Updated `Student.id` to `Integer` with `@GeneratedValue(strategy = GenerationType.IDENTITY)`, updated `Student(name, email)` and `HelloController.getStudent()`, and wrote `contextLoads`, `helloEndpointReturnsMessage`, and `invalidStudentDataReturnsBadRequest` in `StudentManagementApplicationTests.java`.
- **Tested & Results:** Full `cURL` CRUD lifecycle (`POST` `Karan Verma` → `GET` → `PUT` `Karan Sharma` → `GET` → `DELETE` → `GET 404`) passed; `mvnw.cmd test` passed **`3/3` tests (`0` failures, `0` errors)**.

### Experiment 9: Spring Security (HTTP Basic Authentication)
- **What it is:** Protecting API endpoints using username/password authentication.
- **What we did:** Added `spring-boot-starter-security`, configured `admin` / `admin123` in `application.properties`, and created `SecurityConfig.java` (`SecurityFilterChain`) with CSRF disabled, `GET /hello` public, and all other routes authenticated via `.httpBasic()`.
- **Tested & Results:** Live `cURL` verified `GET /hello` (no auth) → `200 OK`, `GET /students` (no auth) → `401 Unauthorized`, `GET /students` (`-u admin:admin123`) → `200 OK`, and `GET /students` (`-u admin:wrong123`) → `401 Unauthorized`.

---

## Key Concepts & Learning Outcomes

- **RESTful Web Services:** Designing controller endpoints (`@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`), request binding (`@PathVariable`, `@RequestBody`), and HTTP status codes (`200`, `400`, `401`, `404`).
- **ORM & Spring Data JPA:** Mapping entities (`@Entity`, `@Table`, `@Id`, `@GeneratedValue`), performing SQL-free CRUD via `JpaRepository`, derived query methods, `Pageable`, and `Sort`.
- **Entity Relationships & JSON Serialization:** Managing inverse (`@OneToMany`) vs. foreign-key owning (`@ManyToOne`) sides, cascade/orphan removal, and preventing cyclic JSON output via `@JsonManagedReference` / `@JsonBackReference`.
- **Validation & Global Error Handling:** Enforcing bean constraints (`@Valid`, `@NotBlank`, `@Email`) and centralizing error formatting with `@RestControllerAdvice` and `@ExceptionHandler`.
- **API Testing & Security:** Verifying APIs with `cURL` and JUnit 5 `MockMvc`, and securing endpoints with Spring Security's `SecurityFilterChain` and HTTP Basic authentication.

---

## Conclusion

Across Experiments 1 to 9, a complete Spring Boot Student & Course Management REST API was built, persisted, validated, secured, and verified. All automated JUnit/`MockMvc` tests (`3/3`) and live `cURL` checks matched the expected outputs and status codes, confirming successful completion of the coursework.
