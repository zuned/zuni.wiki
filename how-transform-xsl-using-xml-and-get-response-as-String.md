> try {<br/>
>     StringReader reader = new StringReader("lt&;xmlgt&;blablalt&;/xmlgt&;");<br/>
>     StringWriter writer = new StringWriter();<br/>
>     TransformerFactory tFactory = TransformerFactory.newInstance();<br/>
>     Transformer transformer = tFactory.newTransformer(<br/>
>             new javax.xml.transform.stream.StreamSource("styler.xsl"));<br/>
<br/>
>     transformer.transform(
>             new javax.xml.transform.stream.StreamSource(reader), 
>             new javax.xml.transform.stream.StreamResult(writer));<br/>
<br/>
>     String result = writer.toString();<br/>
> } catch (Exception e) {<br/>
>     e.printStackTrace();<br/>
> }<br/>