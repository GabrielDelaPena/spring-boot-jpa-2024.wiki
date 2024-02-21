### Data relation.

Relation between Student and StudentProfile is @OneToOne relation. A Student has one StudentProfile and a StudentProfile has one Student.
Relation between Student and School is @ManyToOne or @OneToMany(School POV). A Student has one School and a School has 0 or many Student(s).

<image src="https://github.com/GabrielDelaPena/spring-boot-jpa-2024/assets/89069807/2001af54-f0e7-4a17-a901-127116c43557" width="600">

### @JsonManagedReference

Parent class is where we have the list. School is the parent of the Student. The problem is when fetching the student list, JPA will serialise the parent class(School) also and we get a infinite loop. @JsonManagedReference is used to tell Jackson that the parent class(School) is in charge of serialising the child class and prevent the child class to serialise the parent class.

```java
public class School {
    @Id
    @GeneratedValue
    private Integer id;
    private String name;
    @OneToMany(
            mappedBy = "school"
    )
    @JsonManagedReference
    private List<Student> students;
}
```
### @JsonBackReferenc

In the child class @JsonBackReferenc is used to tell Jackson not to serialise the parent class.

```java
public class Student {
    @Id
    @GeneratedValue
    private Integer id;
    private String firstname;
    private String lastname;
    @Column(unique = true)
    private String email;
    private Integer age;
    @OneToOne(
            mappedBy = "student",
            cascade = CascadeType.ALL
    )
    private StudentProfile studentProfile;
    @ManyToOne
    @JoinColumn(
            name = "school_id"
    )
    @JsonBackReference
    private School school;
}
```
### Stream

This is a way to transform data type to desired type.

* findAll() will return the list of school.
* Transform the list of school to Stream of School.
* Map each School on the Stream and call toSchoolDto() to transfer each School to SchoolDto and return the Stream of SchoolDto. (this => current Class)
* Transform the Stream of SchoolDto to a list and return it.


```java
    public List<SchoolDto> findAllSchool() {
        return schoolRepository.findAll()
                .stream()
                .map(schoolMapper::toSchoolDto)
                .collect(Collectors.toList()
                );
    }
```

Another is where we return Optional and transform the type of the Optional to desired type.

```java
    public StudentResponseDto findStudentById(Integer studentId) {
        return studentRepository.findById(studentId)
                .map(studentMapper::toStudentResponseDto)
                .orElse(null);
    }
```

### @ExceptionHandler

This below code is a example of adding and self customising exception. Whenever MethodArgumentNotValidException is being thrown, this method will be invoked.

```java
    public ResponseEntity<?> handleMethodArgumentNotValidException(
            MethodArgumentNotValidException exp
    ) {
        var errors = new HashMap<String, String>();
        exp.getBindingResult().getAllErrors()
                .forEach(error -> {
                    var fieldName = ((FieldError) error).getField();
                    var errorMessage = error.getDefaultMessage();
                    errors.put(fieldName, errorMessage);
                });
        return new ResponseEntity<>(errors, HttpStatus.BAD_REQUEST);
    }
```