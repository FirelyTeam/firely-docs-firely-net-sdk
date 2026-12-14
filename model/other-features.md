# Other Features of the POCOs

## Fluent Initializers

The SDK provides additional initialization methods for several data types. These methods are designed to simplify object construction using fluent notation. Visual Studio's IntelliSense can guide you through the available options as you type. Alternatively, you can explore the `Hl7.Fhir.Model` namespace in the Object Browser to review the methods and their attributes.

For example, the `HumanName` data type includes methods that allow you to construct a name in a single statement:

```csharp
pat.Name.Add(new HumanName().WithGiven("Christopher").WithGiven("C.H.").AndFamily("Parks"));
```

If you need to populate fields beyond `Given` and `Family`, you can first create a `HumanName` instance using this approach and then add additional details later. Alternatively, you can skip the fluent notation and populate all fields as described in other sections.

## Annotations

All POCOs in the SDK support annotations, which allow you to attach arbitrary data to a POCO instance without modifying its class definition. This feature is particularly useful for storing metadata or other information relevant to the instance or its processing, but not part of the FHIR specification:

```csharp
var patient = new Patient();
patient.AddAnnotation(new MyCustomMetadata { ProcessedBy = "SystemX", Timestamp = DateTime.UtcNow });

if (patient.TryGetAnnotation<MyCustomMetadata>(out var metadata))
{
        Console.WriteLine($"Patient processed by {metadata.ProcessedBy} at {metadata.Timestamp}");
}
```

## The `IIdentifiable<T>` Interface

FHIR resources with an `Identifier` element have corresponding POCOs that implement the `IIdentifiable<T>` interface, where `T` represents the type of the `Identifier` property. In practice, `T` is either `Identifier` or `List<Identifier>`. The `IIdentifiable<T>` interface inherits from the marker interface `IIdentifiable`.

Extension methods such as `GetIdentifier()` and `TryGetIdentifier()` are available to quickly retrieve an identifier by its system from a POCO implementing `IIdentifiable`.

## The `ICode<T>` Interface
```{note}
This is an advanced feature that is mostly used for model binding within the CQL engine, but can also be useful in other scenarios.
```

The `ICode<T>` interface is used to represent the "primary code" element of a resource, as defined by the FHIR model for Clinical Quality Language (CQL). While this element is often named "Code," it may have a different name depending on the POCO design. The SDK uses the CQL binding to identify these elements.

Resources with a primary code implement `ICode<T>`, where `T` can be one of the following types:

- `Code`
- `CodeableConcept`
- `List<CodeableConcept>`
- `FhirString`
- `DataType`

The `DataType` type (an abstract class) is used when the coded property is a choice, such as elements related to Medication that can be either `Coding` or `Reference`. Although the current set of types is limited, future changes to the CQL binding may expand this list. Implementers should be prepared to handle all coded types (`Code`, `Coding`, `CodeableConcept`, `Quantity`) and data types (`string`, `uri`).

The `ICode<T>` interface extends the `ICode` interface, which includes a single method, `ToCodings()`. This method returns the coded contents as a list of `Coding` instances. The conversion of coded types to `Coding` follows the guidelines outlined in the [FHIR Terminologies documentation](https://hl7.org/fhir/terminologies.html#4.1).

## The `IConformanceResource` and `IVersionableConformanceResource` Interfaces

FHIR canonical resources are the conformance, terminology and knowledge resources that are identified by a canonical url, such as `StructureDefinition`, `ValueSet`, `Questionnaire`, `Library` and `Measure`. Their POCOs implement `IConformanceResource`, and those that also have a business version implement `IVersionableConformanceResource`. Both interfaces are defined in `Hl7.Fhir.Base`, so code that uses them works the same way for every FHIR version.

`IConformanceResource` gives access to the metadata that canonical resources share: `Url`, `Name`, `Status`, `Experimental`, `Date`, `Publisher`, `Contact`, `Description`, `UseContext` and `Purpose`, each primitive also as an `...Element` property (such as `UrlElement`). `IVersionableConformanceResource` extends it with `Version` and `VersionElement`.

Use a type check to find out what a resource supports:

| Question | Check |
|---|---|
| Is this a canonical resource? | `resource is IConformanceResource`, or `ModelInfo.IsConformanceResource(type)` |
| Does it have a business version? | `resource is IVersionableConformanceResource` |

For example, to stamp a package version on every canonical resource that has a version:

```csharp
foreach (var resource in resources)
{
    if (resource is IVersionableConformanceResource versionable)
        versionable.Version = packageVersion;
}
```

A type implements `IVersionableConformanceResource` only if it has a single string `version` element, so `Version` can always be set through this interface. Some canonical resources do not have every member of `IConformanceResource`. For example, R4 `ChargeItemDefinition` has no `name`, and R5 `EvidenceReport` has neither `name` nor `version`. For such members the getter returns `null` (or an empty list) and the setter throws a `NotImplementedException`. If you need to know whether a member is backed by a real element, check the class mapping (see [Model metadata](model-metadata)).

The SDK also relies on these interfaces when it resolves canonical urls: `InMemoryResourceResolver` and the summary-based sources such as `DirectorySource` index resources by canonical url (and version) through them. A canonical resource that implements these interfaces can therefore be resolved by its canonical url.

A few things differ between FHIR versions:

- **NamingSystem** has no `url` element before R5. In STU3, R4 and R4B its `Url` returns the preferred `uniqueId` (or the first one), and setting it throws. From R5 on it has a real `url` and `version` and is versionable.
- **MedicationKnowledge** in R5 and later is a canonical resource according to the specification, but has neither `url` nor `version`. It implements `IConformanceResource`, but not `IVersionableConformanceResource`, and setting `Url` throws.
- **R5 and later** also have the generated `ICanonicalResource` and `IMetadataResource` interfaces, which follow the specification's CanonicalResource and MetadataResource definitions and expose more members, such as `Title`, `Jurisdiction` and `Copyright`. `ICanonicalResource` derives from `IConformanceResource`. `StructureDefinition`, `ValueSet`, `CodeSystem` and `CapabilityStatement` are shared between R4 and later in the `Hl7.Fhir.Conformance` assembly, so they implement `IVersionableConformanceResource` but not the version-specific `ICanonicalResource`. Use `IConformanceResource` and `IVersionableConformanceResource` if your code should cover all canonical resources, or more than one FHIR version.
