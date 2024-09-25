# Embedded objects

```    
@Embedded
private final Characteristics characteristics;
```

```
@Data
@Embeddable
@NoArgsConstructor(access = AccessLevel.PUBLIC, force = true)
@RequiredArgsConstructor
public class DeprecatedSalary {

    @Column(name = "salary_from")
    private final Double from;
    @Column(name = "salary_to")
    private final Double to;
    @Column(name = "salary_currency")
    private final String currency;
    @Column(name = "salary_employment_type")
    private final String employmentType;
}

```