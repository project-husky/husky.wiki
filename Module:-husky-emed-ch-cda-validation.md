# Module: husky-emed-ch-cda-validation

This project offers three different validators for CDA-CH-EMED documents:

1. The XML Schema validator ensures the structure of the document is valid.
2. The Schematron validator further ensures the structure and part of the content (e.g. codes, systems) is valid.
3. The PDF validator ensures that if a PDF is embedded in the document, it is a valid PDF/A document.

In Husky the CDA validation is implemented in the `husky-cda-validation` module, more precisely in class [CdaValidator](javadoc/org/husky/cda/validation/api/CdaValidator.html). An example for CDA validation can be found in the tests of husky cda validation module. The class is called [ValidationTest](javadoc/org/husky/cda/validation/ValidationTest.html).

It wraps the validators implemented in the [husky-validation-service module]() in a single class, `org.husky.emed.ch.cda.validation.CdaChEmedValidator`.

The usage is straightforward:
```java
final var validator = new CdaChEmedValidator();
final var cda = new File("mtp.xml"); // It can also be a String or an InputStream
final var type = CceDocumentType.MTP;
try {
  validator.validate(cda, type);
} catch (final Exception e) {
  log.error("The document is invalid", e);
}
```