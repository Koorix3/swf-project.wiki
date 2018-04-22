# Test Scenario Framework

<table>
<tbody>
<tr>
<td><a href="#testscenarioentity">TestScenarioEntity</a></td>
<td><a href="#testscenariomemberattribute">TestScenarioMemberAttribute</a></td>
</tr>
<tr>
<td><a href="#iexporter">IExporter</a></td>
<td><a href="#inmemoryexporter">InMemoryExporter</a></td>
</tr>
<tr>
<td><a href="#jsonexporter">JsonExporter</a></td>
<td><a href="#randomdatagenerator">RandomDataGenerator</a></td>
</tr>
<tr>
<td><a href="#testscenario">TestScenario</a></td>
<td><a href="#testscenarioexception">TestScenarioException</a></td>
</tr>
</tbody>
</table>


## TestScenarioEntity

Specifies, that the type can be used as a testscenario entity.


## TestScenarioMemberAttribute

Specifies conditions for populating a testscenario entity field.

### Exclude

Excludes the field from random data generation.

### Max

Specifies the maximum value of a field.

### Min

Specifies the minimum value of a field.

### Multiplicity

Specifies the number of entries created for list types.


## IExporter

Defined the contract for implementing testscenario exporter classes.

### IsNew

Defines whether the exporter created new data or loaded an existing scenario.

### Load

Loads a testscenario.

### Pop\`\`1

Pops an object from the generated (or loaded) field data stack.

#### Type Parameters

- T - Object type

#### Returns

New instance or value

### Push\`\`1(o)

Pushes a new object on the generated field data stack.

#### Type Parameters

- T - Object type used for generation

| Name | Description |
| ---- | ----------- |
| o | *\`\`0*<br>Object to be pushed on the stack |

### Save

Persists a testscenario.

### Setup(filePath)

Specifies the file path used by exporters that use the file system.

| Name | Description |
| ---- | ----------- |
| filePath | *System.String*<br>File path of the persisted scenario file |


## InMemoryExporter

Persists test scenarios in memory (for testing purposes).

### IsNew

Specifies whether the exporter is newly initiated.

### Load

Loads a test scenario from memory.

### Pop\`\`1

Pops a new object from the stack.

#### Type Parameters

- T - Object type

#### Returns

New object instance or value

### Push\`\`1(obj)

Pushes a new value on the stack.

#### Type Parameters

- T - Object type

| Name | Description |
| ---- | ----------- |
| obj | *\`\`0*<br>Object instance or value |

### Save

Saves a test scenario in memory.

### Setup(filePath)

Specifies the key for retrieving in-memory data.

| Name | Description |
| ---- | ----------- |
| filePath | *System.String*<br>In-memory key for the generated data stack |


## JsonExporter

Persists test scenario data as JSON in the file system.

### IsNew

Specifies, whether the JSON file already exists in the file system.

### Load

Loads test scenario data from specified JSON-file.

### Pop\`\`1

Pops a generated/loaded field value from the data stack.

#### Type Parameters

- T - Object type

#### Returns

New object instance or value

### Push\`\`1(obj)

Pushes a new value on the data stack.

#### Type Parameters

- T - Object type

| Name | Description |
| ---- | ----------- |
| obj | *\`\`0*<br>Object instance or value |

### Save

Saves test scenario data to a JSON-file in the file system.

### Setup(filePath)

Sets up the file path for the JSON file.

| Name | Description |
| ---- | ----------- |
| filePath | *System.String*<br>File path for the generated JSON file |


## RandomDataGenerator

Default class for generating random data.

### Constructor

Initializes a new RandomDataGenerator instance.


## TestScenario

Manages test scenarios and mock data.

### Constructor(name, exporter)

Initializes a new TestScenario instance with a specified name and exporter.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name of the scenario and, when used, the persisted file |
| exporter | *TestScenarioFramework.Export.IExporter*<br>The exporter used when persisting scenarios |

### GetEntity(t, levelOfRecursion)

Recursive function to create new entites.

| Name | Description |
| ---- | ----------- |
| t | *System.Type*<br>Entity type |
| levelOfRecursion | *System.Int32*<br>Current numer of recursions |

#### Returns

A new instance of the specified type

### GetEntity(t)

Creates/loads entity of a certain type.

| Name | Description |
| ---- | ----------- |
| t | *System.Type*<br>Entity runtime type |

#### Returns

A new instance of the specified type

### GetEntity\`\`1

Creates/loads entity of a certain type.

#### Type Parameters

- T - Entity type

#### Returns

A new instance of the specified type

### Save

Tries to persist the scenario, using the specified IExporter.


## TestScenarioException

This exception is thrown when attributes are used incorrectly on entity classes.

### Constructor(message)

Initializes a new instance of the TestScenarioException class with a specified error message.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>The error message that explains the reason for the exception. |

### TestScenarioFramework.Utils.ReflectionUtility.InvokeGeneric(instance, genericType, methodName, parameters)

Invokes a generic method by using a type variable.

| Name | Description |
| ---- | ----------- |
| instance | *System.Object*<br>Instance of the type containing the generic method |
| genericType | *System.Type*<br>Generic type of the method |
| methodName | *System.String*<br>Method name |
| parameters | *System.Object[]*<br>Method parameters (optional) |

#### Returns


