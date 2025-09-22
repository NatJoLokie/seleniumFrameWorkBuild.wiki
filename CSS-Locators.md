    <span class="input-group-addon" id="demo_username_label"><span class="glyphicon glyphicon-user" aria-hidden="true"></span></span>
    <input type="text" class="form-control" placeholder="Username" aria-describedby="demo_username_label" value="John Doe" readonly="">

    <span class="input-group-addon" id="demo_password_label"><span class="glyphicon glyphicon-lock" aria-hidden="true"></span></span>
    <input type="text" class="form-control" placeholder="Password" aria-describedby="demo_password_label" value="ThisIsNotAPassword" readonly="">
***
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| ID  | #value | #demo_username_label |
| ID  | tag#value | span#demo_username_label |
| ID  | tag[id = 'id_value'] | span[id='demo_username_label'] |
***
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| CLASS  | .value | .glyphicon-user |
| CLASS  | tag.value | span.glyphicon-user |
| CLASS  | tag[class = 'class_value/values'] | span[class='glyphicon glyphicon-user'] |
***
|  `**Topic **` | `**Syntax**` | `**Example**` |
|--- |---|---|
| Attribute  | tag[attribute='value/values'] | input[name='username'] |
