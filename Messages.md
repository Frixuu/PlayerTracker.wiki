## Templates

As the name suggests, ```templateFound``` is used when the compass can find a person matching the configured criteria.  
```TemplateMissing``` on the other hand is used when no player can be found.

In ```templateFound``` case, the resulting message has the following placeholders replaced:
- ```{{name}}``` becomes the name of the matched player,
- ```{{distance}}``` becomes the distance to that person,
- ```{{distanceft}}``` also becomes the distance, but in the freedom units.

## Display Method

There are two possible choices: ```ITEM_NAME``` and ```ACTION_BAR``` which do exactly what they say.  
Most people prefer to change the compass' name, but if you reaaaally dislike the constant withdrawing animation when holding your compass, you may want to try putting the label in the action bar instead.