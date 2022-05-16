# Module: husky-xua-ch-impl

## CH:XUA validator

Do not use, it's still in development!

It requires an OpenSAML 4 assertion object (which wraps a DOM). If you need to parse the XML, you should use the [OpenSAML ParserPool](https://shibboleth.atlassian.net/wiki/spaces/OS30/pages/1712521446/Secure+XML+Processing+Requirements):
```java
// One-time instantiation and init for the entire application.
BasicParserPool pp = new BasicParserPool();
pp.initialize();
 
// Runtime parsing
Document doc = XMLObjectProviderRegistrySupport.getParserPool().parse(inputStream);


```