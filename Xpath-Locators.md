## Simple
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Simple XPath | /tagName[@Attribute='Value'] | //input[@id='input-email'] |
***
## Operators
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Xpath using Logical operator AND | //tagname[@attribute1='value1' and @attribute2='value2']  | //input[@type='submit' and @value='login']  |
| Xpath using Logical Operator OR | //tag[@attribute1='value1' or @attribute2='value2']  | //input[@placeholder='E-Mail Address' or @name='Email'] |
***
## Text
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| text() function usage in Xpath |  //tag[text()="value"] | /a[text()="My Account"] |
| text() and @attr together in Xpath | //tag[text()="value" and @attribute='value'] | //a[text()='Address Book' and @class='list-group-item'] |
***
## Contains
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Xpath using contains() function | //tag[contains(@attribute, 'value')] | 1.//input[contains(@id, 'Email')]  2.//input[contains(@placeholder,'E-Mail')] |
| contains() with Multiple Attributes | - | 1.//input[contains(@id,'Email') and contains(@name, 'Email')]  2.//input[contains(@id,'Email') and (@placeholder,'E-Mail') and contains(@name,'email')]  |
| Xpath- One Attribute with contains() method and Other attribute without contains() | - | 1. //input[contains(@id,'Email') and @type='text']  2. //input[contains(@placeholder,'E-Mail') and @name='email'] |
| contains() with text() | //tag[contains(text(),'value')] | //span[contains(text(),'internationally')] |
| Multiple contains() with text() in Xpath | /tag[contains(text(),'value') and contains(@attribute,'value')] | //a[contains(text(),'Gift') and contains(@href,'gift-cards')] |
| Xpath using starts-with() | //tag[starts-with(text(),'value')] | //a[starts-with(text(),'Registry')] |
| Xpath using starts-with()- and attribute value | //tag[starts-with(@attribute, 'value')] | 1. //input[starts-with(@class,'form-')] 2. //input[starts-with(@id,'Email')] |
*** 
## Index
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Indexing/Positioning in Xpath | (X-path)[i] | (//input[@class='form-control'])[2] |
| position() function in Xpath | (X-path)[position()=i | (//input[@class='form-control'])[position()=2] |
| last() function in Xpath | (X-path)[last()] (X-path)[last()-1] | ((//div[@class='navFooterLinkCol navAccessibility'])[last()]//a)[last()] | 
***
# Axes