# Java Generics
## A Comprehensive Guide from Fundamentals to Production-Grade Applications

---

## Introduction to Java Generics

**What Are Java Generics?**

Java Generics introduce parameterized types to the Java programming language, enabling classes, interfaces, and methods to operate on objects of various types while providing compile-time type safety.

**Key Definition:** Generics allow you to abstract over types, creating flexible and reusable code that works with different data types without sacrificing type safety.

---

## The Why – Business Case for Generics

**Why Generics Matter in Enterprise Systems:**

- **Type Safety at Compile Time:** Catch type errors during compilation rather than at runtime when they're expensive to fix
- **Elimination of Type Casting:** Reduce boilerplate code and potential casting errors
- **Code Reusability:** Write once, use with multiple types across the entire application
- **Enhanced Code Clarity:** Self-documenting code that explicitly shows what types are expected
- **Reduced Runtime Errors:** In production systems handling millions of transactions, preventing ClassCastException is critical

**Real-World Impact:** In a financial services application processing thousands of transactions per second, a single runtime type error can cascade into system-wide failures. Generics prevent these scenarios.

---

## The Problem Without Generics

**Before Java 5 (Pre-Generics Era):**

```java
// Without Generics - Prone to errors
List customerList = new ArrayList();
customerList.add(new Customer("John"));
customerList.add("Invalid Data"); // Compiles but wrong!

// Runtime error waiting to happen
Customer customer = (Customer) customerList.get(1); 
// ClassCastException at runtime!
```

**Issues:**
- No compile-time type checking
- Mandatory type casting
- Runtime exceptions in production
- Difficult to maintain in large codebases

---

## The Solution With Generics

**With Generics – Type-Safe and Clean:**

```java
// With Generics - Compile-time safety
List<Customer> customerList = new ArrayList<>();
customerList.add(new Customer("John"));
// customerList.add("Invalid Data"); // Compilation error!

// No casting needed, type-safe
Customer customer = customerList.get(0);
```

**Benefits:**
- Compile-time error detection
- No type casting required
- Self-documenting code
- IDE auto-completion support

---

## Generic Classes – Foundation

**Syntax and Structure:**

```java
public class Container<T> {
    private T item;
    
    public void set(T item) {
        this.item = item;
    }
    
    public T get() {
        return item;
    }
}

// Usage
Container<String> stringContainer = new Container<>();
stringContainer.set("Hello");
String value = stringContainer.get(); // No casting!

Container<Integer> intContainer = new Container<>();
intContainer.set(100);
Integer number = intContainer.get();
```

**Key Points:**
- `T` is a type parameter (placeholder for actual type)
- Convention: Use single uppercase letters (T, E, K, V)
- Type parameter specified at object creation

---

## Generic Classes – Enterprise Example

**Real-World: Generic Response Wrapper**

```java
public class ApiResponse<T> {
    private T data;
    private String message;
    private int statusCode;
    private long timestamp;
    
    public ApiResponse(T data, String message, int statusCode) {
        this.data = data;
        this.message = message;
        this.statusCode = statusCode;
        this.timestamp = System.currentTimeMillis();
    }
    
    // Getters and setters
    public T getData() { return data; }
    public String getMessage() { return message; }
    public int getStatusCode() { return statusCode; }
}

// Usage across different services
ApiResponse<Customer> customerResponse = 
    new ApiResponse<>(customer, "Success", 200);
    
ApiResponse<List<Order>> ordersResponse = 
    new ApiResponse<>(orders, "Success", 200);
```

**Enterprise Value:** One response wrapper serves all REST endpoints, reducing code duplication across 100+ API endpoints.

---

## Generic Methods – Basics

**Creating Reusable Generic Methods:**

```java
public class ArrayUtils {
    
    // Generic method to print any array
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println();
    }
    
    // Generic method to swap elements
    public static <T> void swap(T[] array, int i, int j) {
        T temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
}

// Usage
Integer[] intArray = {1, 2, 3, 4, 5};
String[] strArray = {"A", "B", "C"};

ArrayUtils.printArray(intArray);  // Works with Integer
ArrayUtils.printArray(strArray);  // Works with String
ArrayUtils.swap(intArray, 0, 4);  // Type-safe swap
```

**Note:** Type parameter `<T>` before return type indicates generic method.

---

## Generic Methods – Enterprise Pattern

**Service Layer Generic Pagination:**

```java
public class DataService<T> {
    
    public <R> List<R> transformAndPage(
            List<T> data, 
            Function<T, R> transformer,
            int pageNumber, 
            int pageSize) {
        
        return data.stream()
            .skip((long) pageNumber * pageSize)
            .limit(pageSize)
            .map(transformer)
            .collect(Collectors.toList());
    }
}

// Usage in Customer Service
DataService<Customer> customerService = new DataService<>();
List<CustomerDTO> dtoList = customerService.transformAndPage(
    customers,
    customer -> new CustomerDTO(customer),
    0,  // page 0
    20  // 20 items per page
);
```

**Real-World Value:** Reusable pagination across 50+ entity types in the system.

---

##  Generic Interfaces

**Defining Generic Contracts:**

```java
public interface Repository<T, ID> {
    T findById(ID id);
    List<T> findAll();
    T save(T entity);
    void delete(ID id);
    boolean exists(ID id);
}

// Implementation for Customer
public class CustomerRepository implements Repository<Customer, Long> {
    
    @Override
    public Customer findById(Long id) {
        // Database logic
        return customerDao.getById(id);
    }
    
    @Override
    public List<Customer> findAll() {
        return customerDao.getAllCustomers();
    }
    
    @Override
    public Customer save(Customer entity) {
        return customerDao.persist(entity);
    }
    
    @Override
    public void delete(Long id) {
        customerDao.remove(id);
    }
    
    @Override
    public boolean exists(Long id) {
        return customerDao.existsById(id);
    }
}
```

---

##  Generic Interfaces – DAO Pattern

**Enterprise Data Access Layer:**

```java
// Generic DAO interface
public interface GenericDao<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
    T save(T entity);
    void delete(T entity);
    void deleteById(ID id);
    long count();
}

// Abstract implementation with common logic
public abstract class AbstractJpaDao<T, ID> 
        implements GenericDao<T, ID> {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    private Class<T> entityClass;
    
    public AbstractJpaDao(Class<T> entityClass) {
        this.entityClass = entityClass;
    }
    
    @Override
    public Optional<T> findById(ID id) {
        T entity = entityManager.find(entityClass, id);
        return Optional.ofNullable(entity);
    }
    
    @Override
    public List<T> findAll() {
        CriteriaQuery<T> query = 
            entityManager.getCriteriaBuilder()
                .createQuery(entityClass);
        return entityManager.createQuery(query).getResultList();
    }
    
    // Other common implementations...
}

// Concrete DAO
public class OrderDao extends AbstractJpaDao<Order, Long> {
    public OrderDao() {
        super(Order.class);
    }
    
    // Order-specific methods
    public List<Order> findByCustomerId(Long customerId) {
        // Custom query
    }
}
```

**Impact:** Eliminates 80% of boilerplate CRUD code across 40+ entity types.

---

## Collections and Generics

**Type-Safe Collections:**

```java
// List with Generics
List<Customer> customers = new ArrayList<>();
customers.add(new Customer("Alice", "alice@example.com"));
// customers.add("String"); // Compilation error!

// Map with Generics
Map<String, Customer> customerMap = new HashMap<>();
customerMap.put("CUST001", new Customer("Bob", "bob@example.com"));
Customer bob = customerMap.get("CUST001"); // No casting!

// Set with Generics
Set<String> uniqueEmails = new HashSet<>();
uniqueEmails.add("user@example.com");
uniqueEmails.add("admin@example.com");
```

**Key Benefits:**
- Type safety prevents mixing incompatible types
- No runtime ClassCastException
- Clear intent and self-documenting code
- Better IDE support and refactoring

---

## Collections – Real-World Example

**Enterprise Customer Processing System:**

```java
public class CustomerProcessor {
    
    private Map<String, Customer> customerCache = 
        new ConcurrentHashMap<>();
    
    private List<CustomerValidator> validators = 
        new ArrayList<>();
    
    public void processCustomerBatch(List<Customer> customers) {
        for (Customer customer : customers) {
            // Validate
            boolean isValid = validators.stream()
                .allMatch(validator -> validator.validate(customer));
            
            if (isValid) {
                // Cache for quick access
                customerCache.put(customer.getId(), customer);
                
                // Process
                processCustomer(customer);
            }
        }
    }
    
    public Optional<Customer> getCustomerFromCache(String id) {
        return Optional.ofNullable(customerCache.get(id));
    }
    
    private void processCustomer(Customer customer) {
        // Business logic
    }
}
```

**Real System:** Processes 100,000 customer records daily with zero type-related errors.

---

## Wildcards – Introduction

**What Are Wildcards?**

Wildcards (`?`) represent an unknown type in generic code, providing flexibility when you don't need to know or use the specific type.

**Three Types of Wildcards:**

1. **Unbounded:** `<?>`
2. **Upper Bounded:** `<? extends Type>`
3. **Lower Bounded:** `<? super Type>`

**When to Use:**
- When writing methods that work with collections of unknown types
- When you need flexibility in accepting subtypes or supertypes
- In APIs where type parameters vary

---

##  Upper-Bounded Wildcards

**Syntax: `<? extends T>`**

Accepts T or any subclass of T (covariance).

```java
// Method accepts List of Number or any subclass
public static double sumOfList(List<? extends Number> list) {
    double sum = 0.0;
    for (Number num : list) {
        sum += num.doubleValue();
    }
    return sum;
}

// Usage
List<Integer> integers = Arrays.asList(1, 2, 3);
List<Double> doubles = Arrays.asList(1.5, 2.5, 3.5);
List<Long> longs = Arrays.asList(100L, 200L, 300L);

double sum1 = sumOfList(integers); // Works!
double sum2 = sumOfList(doubles);  // Works!
double sum3 = sumOfList(longs);    // Works!
```

**Key Rule:** You can READ from upper-bounded wildcard collections but cannot ADD (except null).

```java
List<? extends Number> list = new ArrayList<Integer>();
Number num = list.get(0); // OK - Reading
// list.add(10); // Compilation error - Cannot add
```

---

## Lower-Bounded Wildcards

**Syntax: `<? super T>`**

Accepts T or any superclass of T (contravariance).

```java
// Method accepts List of Integer or any superclass
public static void addIntegers(List<? super Integer> list) {
    for (int i = 1; i <= 10; i++) {
        list.add(i); // OK - Can add Integers
    }
}

// Usage
List<Integer> integers = new ArrayList<>();
List<Number> numbers = new ArrayList<>();
List<Object> objects = new ArrayList<>();

addIntegers(integers); // Works!
addIntegers(numbers);  // Works!
addIntegers(objects);  // Works!
```

**Key Rule:** You can WRITE to lower-bounded wildcard collections but can only READ as Object.

```java
List<? super Integer> list = new ArrayList<Number>();
list.add(10); // OK - Writing
Object obj = list.get(0); // Can only read as Object
```

---

## Wildcards – PECS Principle

**PECS: Producer Extends, Consumer Super**

**Mnemonic to remember when to use which wildcard:**

- **Producer Extends:** If you're only getting values OUT (producing), use `<? extends T>`
- **Consumer Super:** If you're only putting values IN (consuming), use `<? super T>`

```java
public class Collections {
    
    // Producer - Reading from source
    public static <T> void copy(
            List<? super T> dest,      // Consumer - writing TO
            List<? extends T> src) {   // Producer - reading FROM
        
        for (T item : src) {           // Reading from producer
            dest.add(item);            // Writing to consumer
        }
    }
}

// Usage
List<Number> numbers = new ArrayList<>();
List<Integer> integers = Arrays.asList(1, 2, 3, 4, 5);

Collections.copy(numbers, integers); // Works perfectly!
```

**Enterprise Example:**

```java
public class EventProcessor {
    
    // Consumers - methods that consume events
    public void processEvents(List<? super Event> handlers) {
        handlers.add(new UserLoginEvent());
        handlers.add(new OrderPlacedEvent());
    }
    
    // Producers - methods that produce events
    public void logEvents(List<? extends Event> events) {
        for (Event event : events) {
            logger.info(event.toString());
        }
    }
}
```

---

## Bounded Type Parameters

**Restricting Generic Types:**

```java
// T must be a Number or subclass of Number
public class MathUtils<T extends Number> {
    
    private T value;
    
    public MathUtils(T value) {
        this.value = value;
    }
    
    public double getDoubleValue() {
        return value.doubleValue(); // Can call Number methods
    }
    
    public boolean isPositive() {
        return value.doubleValue() > 0;
    }
}

// Usage
MathUtils<Integer> intMath = new MathUtils<>(42);
MathUtils<Double> doubleMath = new MathUtils<>(3.14);
// MathUtils<String> stringMath = new MathUtils<>("test"); 
// Compilation error - String is not a Number!
```

**Multiple Bounds:**

```java
// T must implement both Comparable and Serializable
public class SortableData<T extends Comparable<T> & Serializable> {
    
    public void sort(List<T> list) {
        Collections.sort(list); // Can use compareTo()
    }
    
    public void persist(T data) {
        // Can serialize because T is Serializable
    }
}
```

---

## Bounded Types – Enterprise Example

**Generic Statistical Processor:**

```java
public class StatisticsCalculator<T extends Number> {
    
    public double calculateAverage(List<T> numbers) {
        if (numbers.isEmpty()) {
            return 0.0;
        }
        
        double sum = 0.0;
        for (T num : numbers) {
            sum += num.doubleValue();
        }
        
        return sum / numbers.size();
    }
    
    public T findMax(List<T> numbers) {
        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("List cannot be empty");
        }
        
        T max = numbers.get(0);
        for (T num : numbers) {
            if (num.doubleValue() > max.doubleValue()) {
                max = num;
            }
        }
        
        return max;
    }
    
    public double calculateStandardDeviation(List<T> numbers) {
        double mean = calculateAverage(numbers);
        double sumSquaredDiff = 0.0;
        
        for (T num : numbers) {
            double diff = num.doubleValue() - mean;
            sumSquaredDiff += diff * diff;
        }
        
        return Math.sqrt(sumSquaredDiff / numbers.size());
    }
}

// Usage in Financial Analysis Service
StatisticsCalculator<Double> priceAnalyzer = 
    new StatisticsCalculator<>();
    
List<Double> stockPrices = getStockPrices();
double avgPrice = priceAnalyzer.calculateAverage(stockPrices);
double volatility = priceAnalyzer.calculateStandardDeviation(stockPrices);
```

**Business Value:** Single calculator handles Integer, Double, Long, BigDecimal across all financial metrics.

---

## Type Erasure – The Reality

**What Happens at Runtime:**

Java implements Generics through type erasure - generic type information is removed during compilation.

```java
// Source Code
public class Box<T> {
    private T item;
    public void set(T item) { this.item = item; }
    public T get() { return item; }
}

// After Type Erasure (bytecode equivalent)
public class Box {
    private Object item;
    public void set(Object item) { this.item = item; }
    public Object get() { return item; }
}
```

**With Bounded Types:**

```java
// Source Code
public class NumberBox<T extends Number> {
    private T value;
    public T getValue() { return value; }
}

// After Type Erasure
public class NumberBox {
    private Number value; // Erased to bound type
    public Number getValue() { return value; }
}
```

**Critical Implication:** Generic type information is NOT available at runtime.

---

## Type Erasure – Common Pitfalls

**What You CANNOT Do:**

```java
public class GenericArray<T> {
    
    // ERROR: Cannot create generic array
    // private T[] array = new T[10];
    
    // ERROR: Cannot use instanceof with generic type
    public boolean check(Object obj) {
        // if (obj instanceof T) { // Compilation error
        //     return true;
        // }
        return false;
    }
    
    // ERROR: Cannot create instance of generic type
    public T createInstance() {
        // return new T(); // Compilation error
        return null;
    }
    
    // ERROR: Cannot have static field of generic type
    // private static T staticValue; // Compilation error
}
```

**Workarounds:**

```java
public class GenericArray<T> {
    private T[] array;
    
    // Pass Class object for runtime type information
    @SuppressWarnings("unchecked")
    public GenericArray(Class<T> clazz, int size) {
        array = (T[]) Array.newInstance(clazz, size);
    }
    
    public void set(int index, T value) {
        array[index] = value;
    }
    
    public T get(int index) {
        return array[index];
    }
}

// Usage
GenericArray<String> stringArray = 
    new GenericArray<>(String.class, 10);
stringArray.set(0, "Hello");
```

---

## Enterprise Architecture – Service Layer

**Generic Service Pattern:**

```java
public interface CrudService<T, ID> {
    T create(T entity);
    Optional<T> findById(ID id);
    List<T> findAll();
    T update(ID id, T entity);
    void delete(ID id);
}

public abstract class AbstractCrudService<T, ID> 
        implements CrudService<T, ID> {
    
    protected final GenericDao<T, ID> dao;
    protected final Validator<T> validator;
    protected final EventPublisher eventPublisher;
    
    public AbstractCrudService(GenericDao<T, ID> dao, 
                               Validator<T> validator,
                               EventPublisher eventPublisher) {
        this.dao = dao;
        this.validator = validator;
        this.eventPublisher = eventPublisher;
    }
    
    @Override
    @Transactional
    public T create(T entity) {
        validator.validate(entity);
        T saved = dao.save(entity);
        eventPublisher.publish(new EntityCreatedEvent<>(saved));
        return saved;
    }
    
    @Override
    public Optional<T> findById(ID id) {
        return dao.findById(id);
    }
    
    @Override
    public List<T> findAll() {
        return dao.findAll();
    }
    
    @Override
    @Transactional
    public T update(ID id, T entity) {
        Optional<T> existing = dao.findById(id);
        if (existing.isEmpty()) {
            throw new EntityNotFoundException();
        }
        validator.validate(entity);
        T updated = dao.save(entity);
        eventPublisher.publish(new EntityUpdatedEvent<>(updated));
        return updated;
    }
    
    @Override
    @Transactional
    public void delete(ID id) {
        dao.deleteById(id);
        eventPublisher.publish(new EntityDeletedEvent<>(id));
    }
}

// Concrete implementation
@Service
public class CustomerService 
        extends AbstractCrudService<Customer, Long> {
    
    public CustomerService(CustomerDao dao,
                          CustomerValidator validator,
                          EventPublisher eventPublisher) {
        super(dao, validator, eventPublisher);
    }
    
    // Customer-specific business logic
    public List<Customer> findByEmail(String email) {
        return ((CustomerDao) dao).findByEmail(email);
    }
}
```

**Impact:** 90% of CRUD code eliminated across 60+ services in the system.

---

## Code Reusability – Utility Classes

**Generic Utility for Data Transformation:**

```java
public class DataTransformer {
    
    // Transform a list from one type to another
    public static <S, T> List<T> transform(
            List<S> sourceList,
            Function<S, T> mapper) {
        
        return sourceList.stream()
            .map(mapper)
            .collect(Collectors.toList());
    }
    
    // Filter and transform
    public static <S, T> List<T> filterAndTransform(
            List<S> sourceList,
            Predicate<S> filter,
            Function<S, T> mapper) {
        
        return sourceList.stream()
            .filter(filter)
            .map(mapper)
            .collect(Collectors.toList());
    }
    
    // Batch process with error handling
    public static <T, R> List<R> batchProcess(
            List<T> items,
            Function<T, R> processor,
            Consumer<Exception> errorHandler) {
        
        List<R> results = new ArrayList<>();
        
        for (T item : items) {
            try {
                R result = processor.apply(item);
                results.add(result);
            } catch (Exception e) {
                errorHandler.accept(e);
            }
        }
        
        return results;
    }
}

// Usage examples
List<Customer> customers = customerDao.findAll();

// Transform to DTOs
List<CustomerDTO> dtos = DataTransformer.transform(
    customers,
    customer -> new CustomerDTO(customer)
);

// Filter active customers and get emails
List<String> activeEmails = DataTransformer.filterAndTransform(
    customers,
    Customer::isActive,
    Customer::getEmail
);

// Process orders with error logging
List<OrderResult> results = DataTransformer.batchProcess(
    orders,
    orderService::processOrder,
    exception -> logger.error("Processing failed", exception)
);
```

**Reuse:** These utilities serve 100+ use cases across the application.

---

## Best Practices in Enterprise Development

**DO:**

1. **Use Generics for Type Safety**
   ```java
   List<Customer> customers = new ArrayList<>(); // Good
   ```

2. **Prefer Interfaces Over Concrete Types**
   ```java
   List<String> list = new ArrayList<>(); // Good
   // ArrayList<String> list = new ArrayList<>(); // Less flexible
   ```

3. **Use Bounded Types When Appropriate**
   ```java
   public <T extends Comparable<T>> T max(List<T> list) { }
   ```

4. **Follow PECS for Wildcards**
   ```java
   public void process(List<? extends Item> input, 
                      List<? super Result> output) { }
   ```

5. **Provide Clear Type Parameters**
   ```java
   // Good naming
   class Map<K, V> { }  // Key, Value
   class Pair<F, S> { } // First, Second
   ```

**DON'T:**

1. **Don't Use Raw Types**
   ```java
   List list = new ArrayList(); // Bad - no type safety
   ```

2. **Don't Over-Genericize**
   ```java
   // Bad - unnecessary complexity
   public <T, U, V, W> W transform(T t, U u, V v) { }
   
   // Better - use concrete types when appropriate
   public Result transform(Input input, Config config) { }
   ```

3. **Don't Ignore Type Erasure Limitations**
   ```java
   // Won't work - type erasure issue
   public <T> boolean isInstance(Object obj) {
       return obj instanceof T; // Compilation error
   }
   ```

4. **Don't Use Generics for Primitive Types**
   ```java
   List<int> numbers; // Error - use List<Integer>
   ```

---

## Performance Considerations

**Myth vs Reality:**

**Myth:** "Generics have significant performance overhead"

**Reality:** Minimal to no runtime overhead due to type erasure

**What Actually Happens:**

```java
// Your code
List<String> list = new ArrayList<>();
list.add("hello");
String s = list.get(0);

// After compilation (type erasure)
List list = new ArrayList();
list.add("hello");
String s = (String) list.get(0); // Compiler adds cast
```

**Performance Facts:**

1. **Zero Runtime Overhead:** Type erasure means no additional runtime type checking
2. **Compilation Cost:** Slightly longer compile time (negligible in modern systems)
3. **Memory:** No additional memory per object
4. **Autoboxing Cost:** Watch out for primitive wrapper overhead

```java
// Autoboxing can be costly in tight loops
List<Integer> numbers = new ArrayList<>();
for (int i = 0; i < 1_000_000; i++) {
    numbers.add(i); // Each add creates Integer object
}

// Better for performance-critical code with primitives
int[] numbers = new int[1_000_000];
for (int i = 0; i < 1_000_000; i++) {
    numbers[i] = i; // No object creation
}

// Or use specialized collections
IntArrayList numbers = new IntArrayList(); // From libraries like fastutil
```

**Enterprise Consideration:** 
- Generics shine in business logic layers where type safety matters more than raw speed
- For high-performance scenarios (HFT, real-time processing), consider primitive-specialized collections
- In most enterprise applications, Generics improve maintainability with zero performance impact

---

## Unit Testing with Generics

**Testing Generic Classes:**

```java
public class GenericStack<T> {
    private List<T> elements = new ArrayList<>();
    
    public void push(T item) {
        elements.add(item);
    }
    
    public T pop() {
        if (elements.isEmpty()) {
            throw new EmptyStackException();
        }
        return elements.remove(elements.size() - 1);
    }
    
    public boolean isEmpty() {
        return elements.isEmpty();
    }
}

// JUnit 5 Test
class GenericStackTest {
    
    @Test
    void testStringStack() {
        GenericStack<String> stack = new GenericStack<>();
        stack.push("first");
        stack.push("second");
        
        assertEquals("second", stack.pop());
        assertEquals("first", stack.pop());
        assertTrue(stack.isEmpty());
    }
    
    @Test
    void testIntegerStack() {
        GenericStack<Integer> stack = new GenericStack<>();
        stack.push(1);
        stack.push(2);
        
        assertEquals(2, stack.pop());
        assertEquals(1, stack.pop());
    }
    
    @Test
    void testEmptyStackException() {
        GenericStack<String> stack = new GenericStack<>();
        assertThrows(EmptyStackException.class, () -> stack.pop());
    }
    
    @Test
    void testComplexObjects() {
        GenericStack<Customer> stack = new GenericStack<>();
        Customer c1 = new Customer("Alice");
        Customer c2 = new Customer("Bob");
        
        stack.push(c1);
        stack.push(c2);
        
        assertEquals(c2, stack.pop());
        assertEquals(c1, stack.pop());
    }
}
```

**Testing Generic Methods:**

```java
public class SortUtils {
    public static <T extends Comparable<T>> List<T> sort(List<T> list) {
        List<T> sorted = new ArrayList<>(list);
        Collections.sort(sorted);
        return sorted;
    }
}

@Test
void testGenericSort() {
    // Test with Integers
    List<Integer> numbers = Arrays.asList(3, 1, 4, 1, 5, 9);
    List<Integer> sorted = SortUtils.sort(numbers);
    assertEquals(Arrays.asList(1, 1, 3, 4, 5, 9), sorted);
    
    // Test with Strings
    List<String> words = Arrays.asList("zebra", "apple", "mango");
    List<String> sortedWords = SortUtils.sort(words);
    assertEquals(Arrays.asList("apple", "mango", "zebra"), sortedWords);
}
```

**Mocking Generic Dependencies:**

```java
@ExtendWith(MockitoExtension.class)
class CustomerServiceTest {
    
    @Mock
    private GenericDao<Customer, Long> customerDao;
    
    @Mock
    private Validator<Customer> validator;
    
    @InjectMocks
    private CustomerService customerService;
    
    @Test
    void testCreateCustomer() {
        Customer customer = new Customer("John", "john@test.com");
        
        when(customerDao.save(any(Customer.class)))
            .thenReturn(customer);
        
        Customer result = customerService.create(customer);
        
        assertNotNull(result);
        verify(validator).validate(customer);
        verify(customerDao).save(customer);
    }
}
```

---

## Hands-On Challenge – Generic Cache

**Build an Enterprise-Grade Generic Cache:**

```java
/**
 * Thread-safe generic cache with TTL and size limits
 */
public class GenericCache<K, V> {
    
    private final Map<K, CacheEntry<V>> cache;
    private final int maxSize;
    private final long defaultTtlMillis;
    
    private static class CacheEntry<V> {
        final V value;
        final long expiryTime;
        
        CacheEntry(V value, long ttlMillis) {
            this.value = value;
            this.expiryTime = System.currentTimeMillis() + ttlMillis;
        }
        
        boolean isExpired() {
            return System.currentTimeMillis() > expiryTime;
        }
    }
    
    public GenericCache(int maxSize, long defaultTtlMillis) {
        this.cache = new ConcurrentHashMap<>();
        this.maxSize = maxSize;
        this.defaultTtlMillis = defaultTtlMillis;
    }
    
    public void put(K key, V value) {
        put(key, value, defaultTtlMillis);
    }
    
    public void put(K key, V value, long ttlMillis) {
        if (cache.size() >= maxSize && !cache.containsKey(key)) {
            evictOldest();
        }
        cache.put(key, new CacheEntry<>(value, ttlMillis));
    }
    
    public Optional<V> get(K key) {
        CacheEntry<V> entry = cache.get(key);
        
        if (entry == null) {
            return Optional.empty();
        }
        
        if (entry.isExpired()) {
            cache.remove(key);
            return Optional.empty();
        }
        
        return Optional.of(entry.value);
    }
    
    public void remove(K key) {
        cache.remove(key);
    }
    
    public void clear() {
        cache.clear();
    }
    
    public int size() {
        return cache.size();
    }
    
    private void evictOldest() {
        // Simple eviction - remove first expired entry found
        cache.entrySet().removeIf(entry -> entry.getValue().isExpired());
        
        // If still at capacity, remove first entry (FIFO)
        if (cache.size() >= maxSize) {
            K firstKey = cache.keySet().iterator().next();
            cache.remove(firstKey);
        }
    }
    
    // Cleanup expired entries
    public void cleanup() {
        cache.entrySet().removeIf(entry -> entry.getValue().isExpired());
    }
}

// Usage Example
GenericCache<String, Customer> customerCache = 
    new GenericCache<>(1000, 60000); // 1000 items, 60 second TTL

customerCache.put("CUST001", new Customer("Alice"));
Optional<Customer> customer = customerCache.get("CUST001");

GenericCache<Long, OrderSummary> orderCache = 
    new GenericCache<>(5000, 300000); // 5000 items, 5 minute TTL
```

**Your Challenge:**
- Add a method to get cache statistics (hits, misses, size)
- Implement an LRU eviction policy
- Add support for loading values from a data source if not in cache
- Make it work with weak references for memory-sensitive applications

---

## Key Takeaways & Next Steps

**Core Concepts Mastered Today:**

✅ **Type Safety:** Generics catch errors at compile-time, not in production  
✅ **Code Reusability:** Write once, use with any type  
✅ **Wildcards:** Flexible APIs with bounded and unbounded wildcards  
✅ **PECS Principle:** Producer Extends, Consumer Super  
✅ **Type Erasure:** Understanding runtime behavior and limitations  
✅ **Enterprise Patterns:** DAO, Service Layer, Repository patterns with Generics  
✅ **Best Practices:** When to use (and not use) Generics

**Real-World Impact:**
- ✨ Reduce code duplication by 60-80%
- ✨ Eliminate entire classes of runtime errors
- ✨ Improve code maintainability and readability
- ✨ Enable building flexible, scalable enterprise architectures

**Action Items for This Week:**

1. **Refactor Existing Code:** Find one class using raw types and convert it to use Generics
2. **Build Something:** Create a generic utility class for your current project
3. **Code Review:** Look for opportunities to apply PECS in method signatures
4. **Deep Dive:** Read the Java Generics specification sections you found most challenging

**Recommended Resources:**
- "Effective Java" by Joshua Bloch (Chapter on Generics)
- Java Generics and Collections by Naftalin and Wadler
- Oracle's Java Generics Tutorial
- OpenJDK source code (study Collections framework)

**Remember:**
> "Good programmers write code that works. Great programmers write code that others can understand, maintain, and extend. Generics are a powerful tool in your arsenal for achieving this."

**Questions? Discussion Topics:**
- How can we apply Generics to our current project?
- What patterns have you seen in our codebase that could benefit from Generics?
- When would you choose NOT to use Generics?

---

## Additional Resources

**Practice Projects:**
1. Build a generic event bus system
2. Implement a type-safe builder pattern
3. Create a generic data validation framework
4. Design a generic REST API response handler

**Common Interview Questions:**
- Explain type erasure and its implications
- When would you use `<? extends T>` vs `<? super T>`?
- What are the limitations of Java Generics?
- How do you test generic code effectively?

