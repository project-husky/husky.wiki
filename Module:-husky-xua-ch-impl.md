# Module: husky-xua-ch-impl

## CH:XUA validator

Do not use, it's still in development!

It requires an [OpenSAML 4 Assertion](https://shibboleth.net/sites/release/java-opensaml/4.2.0/apidocs/org/opensaml/saml/saml2/core/Assertion.html) object (which wraps a DOM). If you need to parse the XML, you should use the [OpenSAML ParserPool](https://shibboleth.atlassian.net/wiki/spaces/OS30/pages/1712521446/Secure+XML+Processing+Requirements):
```java
// Always initialize the OpenSAML library
InitializationService.initialize();
// Initialize the unmarshaller
Unmarshaller unmarshaller = XMLObjectSupport.getUnmarshaller(Assertion.TYPE_NAME);
// Runtime parsing
Document doc = XMLObjectProviderRegistrySupport.getParserPool().parse(assertionInputStream);
// And object creation
Assertion assertion = (Assertion) unmarshaller.unmarshall(element);
```

