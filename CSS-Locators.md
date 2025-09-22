    <span class="input-group-addon" id="demo_username_label"><span class="glyphicon glyphicon-user" aria-hidden="true"></span></span>
    <input type="text" class="form-control" placeholder="Username" aria-describedby="demo_username_label" value="John Doe" readonly="">

    <span class="input-group-addon" id="demo_password_label"><span class="glyphicon glyphicon-lock" aria-hidden="true"></span></span>
    <input type="text" class="form-control" placeholder="Password" aria-describedby="demo_password_label" value="ThisIsNotAPassword" readonly="">
***
## ID
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| ID  # | #value | #demo_username_label |
| ID  # | tag#value | span#demo_username_label |
| ID  # | tag[id = 'id_value'] | span[id='demo_username_label'] |
***
## Class
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| CLASS . | .value | .glyphicon-user |
| CLASS . | tag.value | span.glyphicon-user |
| CLASS . | tag[class = 'class_value/values'] | span[class='glyphicon glyphicon-user'] |
***
## Attribute
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Attribute  | tag[attribute='value/values'] | input[name='username'] |
***
## Contains/WildCard
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Starts with ^ | tag[attribute^='value/values'] | input[aria-describedby^='demo_username'] |
| Ends with $ | tag[attribute$='value/values'] | input[value$='Password'] |
| Contains * | tag[attribute*='value/values'] | input[aria-describedby*='demo']  |
***
## Sibling
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Sibling (id) + immediate sibling | #id_value + following-sibling tag | #demo_password_label + input |
| Sibling (class) + immediate sibling | .class_value + following-sibling tag | .demo_password_label + input |
| Sibling (attribute) + immediate sibling | attribute_value + following-sibling tag |span[name='username'] + input |
| Sibling (id) ~  all sibling  | #id_value ~ following-sibling tags | #demo_password_label ~ input|
| Sibling (class) ~  all sibling  | .class_value ~ following-sibling tags | .demo_password_label ~ input|
| Sibling (attribute) ~ all sibling | attribute_value ~ following-sibling tag |span[name='username'] ~ input |
***
## Child
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Child (id) > | #id_value > child tag | #demo_password_label > input  |
| Child (class) > | .class_value > child tag | .demo_password_label > input  |
| Child (attribute) > | tag[attribute='value/values'] > child tag | span[name='username'] > input  |
***
