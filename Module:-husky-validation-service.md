# Module: husky-validation-service

## XML Schema validation

In the `org.husky.validation.service.schema` package is implemented an XML Schema validator that is initialized with an XML Schema Definition file (_xsd_) and can then validate any XML file.

```java
final var validator = new XmlSchemaValidator(new File("schema.xsd"));
final var result = validator.validate(new File("file.xml"));
result.getWarnings();
if (!result.isValid()) {
  result.getErrors();
  result.getFatalErrors();
}
 
```