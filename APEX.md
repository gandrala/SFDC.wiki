######  APEX Basics

```
/* List is an ordered collection, allows duplicates */

// One of defining a list and getting the values
LIST<String> pos = new LIST<String>{'First','Second','Third'};
system.debug('1st:'+pos.get(0));
system.debug('2nd:'+pos[1]);
system.debug('3rd:'+pos.get(2));

pos.remove(1); // to remove a element
post.set(0,'White'); // to set a element at position 0

// Second way of defining a list and getting values using for loop
LIST<String> colors = new LIST<String>();
colors.add('Green');
colors.add('Orange');
colors.add('Blue');
for(String s:colors)
{
    system.debug(s);
}
