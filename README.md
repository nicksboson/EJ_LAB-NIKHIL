# Student Management System (Experiments 3–9)

A Spring Boot RESTful API (`Java 21`, `Spring Boot 3.3.5`) built for the **Enterprise Java** lab. Across **Experiments 3 to 9**, the project grows step by step from basic CRUD endpoints to database persistence with Spring Data JPA, a One-to-Many `Student`–`Course` relationship, request validation, centralized error handling, automated JUnit/`MockMvc` testing, and Spring Security HTTP Basic authentication. *(Experiments 1–2 covered initial setup; Experiments 10–11 on deployment are excluded per course scope.)*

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

---

## Experiment 3: REST API CRUD Operations
- **What it is:** Building full Create, Read, Update, and Delete REST endpoints using JSON payloads.
- **What we did:** Added default/parameterized constructors and getters/setters to `Student.java`, and implemented `GET /students`, `GET /students/{id}`, `POST /students`, `PUT /students/{id}`, and `DELETE /students/{id}` in `HelloController.java` (originally using an in-memory `ArrayList`, later backed by JPA).
- **Tested & Results:** Tested all CRUD operations via `cURL` (adapted to Exp 8 auto-ID and Exp 9 auth): `POST`, `GET`, `PUT`, and `DELETE` (`"Student deleted successfully"`) returned `200 OK`, and `GET` after deletion returned `404 Not Found`.

## Experiment 4: Database Persistence with Spring Data JPA
- **What it is:** Replacing in-memory storage with a relational database using JPA and Spring Data.
- **What we did:** Converted `Student` into a `@Entity` (`@Table(name = "students")`), created `StudentRepository extends JpaRepository<Student, Integer>`, and injected it into `HelloController`. Configured persistent file-backed H2 (`./data/studentdb`) in `application.properties` (`mysql-connector-j` is also included in `pom.xml` for MySQL).
- **Tested & Results:** Hibernate automatically created the `students` table on startup; `POST /students` persisted records, `GET /students` retrieved them (`200 OK`), and records survived stopping and restarting the server.

## Experiment 5: Derived Queries, Pagination, and Sorting
- **What it is:** Searching, paginating, and sorting database records without writing SQL.
- **What we did:** Added `findByName`, `findByNameContaining`, and `findByEmail` to `StudentRepository`, and exposed `/students/search/name/{name}`, `/students/search/name/contains/{keyword}`, `/students/search/email/{email}`, `/students/page` (`Pageable`), and `/students/sort/name` (`Sort.by("name")`) in `HelloController`.
- **Tested & Results:** Live `cURL` requests returned `200 OK` with matching records for exact name (`/Rahul`), partial name (`/Am`), email (`/amit@example.com`), 2 items per page on both `page=0&size=2` and `page=1&size=2`, and alphabetically sorted names (`Amit`, `Karan Sharma`, `Neha Sharma`, `Rahul`).

## Experiment 6: One-to-Many Relationship (`Student` ↔ `Course`)
- **What it is:** Linking one `Student` to multiple `Course` entities using foreign keys.
- **What we did:** Created `Course.java` and `CourseRepository.java`. Added `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` with `@JsonManagedReference` in `Student`, and `@ManyToOne` with `@JsonBackReference` in `Course`. Added `GET /courses` and `POST /students/{studentId}/courses`.
- **Tested & Results:** Enrolling `Enterprise Java` (4 credits) and `Database Management Systems` (3 credits) returned `200 OK` (without `student` field on `Course`, preventing infinite JSON recursion), and `GET /students/{id}` displayed both courses nested under the student.

## Experiment 7: Validation & Centralized Exception Handling
- **What it is:** Blocking invalid input and returning clean JSON error responses instead of stack traces.
- **What we did:** Added `spring-boot-starter-validation`, annotated `Student` fields with `@NotBlank` and `@Email`, added `@Valid` to `POST /students` and `PUT /students/{id}`, and created `GlobalExceptionHandler` (`@RestControllerAdvice`) handling `MethodArgumentNotValidException` with `400 Bad Request`.
- **Tested & Results:** Invalid `POST /students` and `PUT /students/10` (`name=""`, invalid email) both returned `400 Bad Request` with `{"name":"Student name is required","email":"Please provide a valid email address"}`, and `GET /students/10` confirmed `Neha Sharma` remained unchanged.

## Experiment 8: cURL API Testing & Automated JUnit Testing
- **What it is:** Refining auto-generated student IDs and verifying endpoints via `cURL` and JUnit/`MockMvc`.
- **What we did:** Updated `Student.id` to `Integer` with `@GeneratedValue(strategy = GenerationType.IDENTITY)`, updated `Student(name, email)` and `HelloController.getStudent()`, and implemented `contextLoads`, `helloEndpointReturnsMessage`, and `invalidStudentDataReturnsBadRequest` in `StudentManagementApplicationTests.java`.
- **Tested & Results:** Full `cURL` CRUD lifecycle (`POST` `Karan Verma` → `GET` → `PUT` `Karan Sharma` → `GET` → `DELETE` → `GET 404`) passed; `mvnw.cmd test` passed **`3/3` tests (`0` failures, `0` errors)**.

## Experiment 9: Spring Security (HTTP Basic Authentication)
- **What it is:** Protecting REST endpoints with username/password authentication.
- **What we did:** Added `spring-boot-starter-security`, configured `admin` / `admin123` in `application.properties`, and created `SecurityConfig.java` (`SecurityFilterChain`) with CSRF disabled, `GET /hello` permitted publicly, and all other routes secured with `.httpBasic()`.
- **Tested & Results:** Live `cURL` confirmed `GET /hello` (no auth) → `200 OK`, `GET /students` (no auth) → `401 Unauthorized`, `GET /students` (`-u admin:admin123`) → `200 OK`, and `GET /students` (`-u admin:wrong123`) → `401 Unauthorized`.

---

## Conclusion
Over Experiments 3 to 9, a complete Spring Boot Student & Course Management REST API was built with relational JPA persistence, derived queries, pagination, sorting, One-to-Many relationship mapping, input validation, centralized error handling, automated `MockMvc` tests, and HTTP Basic security. All automated JUnit tests (`3/3`) and live `cURL` checks across Experiments 3–9 produced the expected HTTP status codes and payloads, confirming that all experiments are completed successfully.
