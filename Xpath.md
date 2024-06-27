|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Simple XPath | /tagName[@Attribute='Value'] | //input[@id='input-email'] |
| Xpath using Logical operator AND | //tagname[@attribute1='value1' and @attribute2='value2']  | //input[@type='submit' and @value='login']  |
| Xpath using Logical Operator OR | //tag[@attribute1='value1' or @attribute2='value2']  | //input[@placeholder='E-Mail Address' or @name='Email'] |
| Xpath using contains() function | //tag[contains(@attribute, 'value')] | 1.//input[contains(@id, 'Email')]  2.//input[contains(@placeholder,'E-Mail')] |
| contains() with Multiple Attributes | - | 1.//input[contains(@id,'Email') and contains(@name, 'Email')]  2.//input[contains(@id,'Email') and (@placeholder,'E-Mail') and contains(@name,'email')]  |
| Xpath- One Attribute with contains() method and Other attribute without contains() | - | 1. //input[contains(@id,'Email') and @type='text']  2. //input[contains(@placeholder,'E-Mail') and @name='email'] |