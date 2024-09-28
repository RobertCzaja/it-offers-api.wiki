# Persistence Mapping 
* `orphanRemoval` - (_orphan_ - _sierota_) it's **NOT** correlated with `ON DELETE CASCADE`. It's ORM specific thing. When child entity has no longer referenced with parent entity - it's removed/ 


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
# EmbeddableId

```
@Data
@Embeddable
@NoArgsConstructor(access = AccessLevel.PUBLIC, force = true)
@RequiredArgsConstructor
public class SalaryId {
    private final UUID offerId;
    private final String currency;
}
```

```
@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED, force = true)
@RequiredArgsConstructor
public class Salary {
    @EmbeddedId
    private final SalaryId id;
    @Embedded
    private final SalaryAmount amount;
    private final String employmentType;
    private final Boolean isOriginal;
}

```

