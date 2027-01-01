# Claude

## Project

### Description

[description...]

### Technical details

Backend project:

- Java XX
- Spring Boot X.X
- [...]

## Rules

### Null checking

Nulls should be checked with the `java.util.Objects` class.

Example 1: `if (Objects.isNull(value)) { ... }`

Example 2: `if (Objects.nonNull(value)) { ... }`

### String blank checking

Nulls should be checked with the `org.apache.commons.lang3.StringUtils` class.

These methods both check for nullable and empty strings.

Example 1: `if (StringUtils.isBlank(value)) { ... }`

Example 2: `if (StringUtils.isNotBlank(value)) { ... }`

### Var

`var` utilization is prohibited. If a variable is declared it cannot be declared using `var` it must be used the correct class.

Example 1: `Transaction t = transactionRepository.findByid(id)`

Example 2: `Integer value = request.getValue()`

### Mapping

Mapping and objects creation should be done through factories, there should be one per entity.

Methods should be named `to[classTo]` if they are mappings, creating methods should be called `create[classCreated]`.

Example:

```java
@Component
public class TransactionFactory {

    public Transaction toTransaction(TransactionDto dto) {
        return Transaction.builder()
                [...]
                .build();
    }

    public Transaction toTransaction(TransactionDto dto, Integer value) {
        return Transaction.builder()
                [...]
                .build();
    }

    public TransactionDto toTransactionDto(Transaction transaction) {
        return Transaction.builder()
                [...]
                .build();
    }

    public createTransaction() {
        // Default transaction
        return Transaction.builder()
                [...]
                .build();
    }
}
```

### Service

Services should be divided into `*Service` and `*ServiceImpl`. There first should be a interface defining the methods and then the actual service with the business logic that implements the service.

If a method throws exception these should be specified in the interface

Example:

```java

public interface TransactionService {

    Integer doSomething() throws Exception;

}

@Component
@RequiredArgsConstructor
public class TransactionServiceImpl implements TransactionService {

    private final TransactionRepository transactionRepository;
    private final TransactionFactory transactionFactory;

    @Override
    public Integer doSomething() throws Exception {
        [...]
    }

}


```

### Dependency injection

Dependency injection should be strictly done by costructor injection, never use `Inject` or `Autowired` annotations.

Needed beans should be declared as attributes with the `private final` keywords and `RequiredArgsCostructor` lombok annotation should be used.

Example:

```java
@Component
@RequiredArgsConstructor
public class TransactionServiceImpl implementes TransactionService {

    private final TransactionRepository transactionRepository;
    private final TransactionFactory transactionFactory;

}
```

### Unit testing

Unit testing should test the actual logic of the methods, if a method is supposed to move the money from a budget to another one, the testing should check the money is no more in the old budget and test it's in the new budget.

Testing classes should be annotated with `@ExtendWith(MockitoExtension.class)`.

Mocked beans should be injected with the `Mock` annotation and the class that needs to be tested needs to have the `InjectMocks` annotation (Mockito).

The tests should follow the given/when/then principle.

Example:

```java
@ExtendWith(MockitoExtension.class)
class TransactionTest {

    @Mock
    TransactionFactory transactionFactory;

    @Mock
    TransactionRepository transactionRepository;

    @InjectMocks
    TransactionServiceImpl transactionService;

    @Test
    void testSomething() {
        [...]
    }

}

```

### Git

The following git commands are prohibited:

- `git add [...]`
- `git commit [...]`
- `git push [...]`

The only permitted git operations are read operations.
