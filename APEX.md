######  APEX Basics

```
/* List is an ordered collection, allows duplicates */

// One of defining a list and getting the values
LIST<String> pos = new LIST<String>{'First','Second','Third'};
system.debug('1st:'+pos.get(0));
system.debug('2nd:'+pos[1]);
system.debug('3rd:'+pos.get(2));

pos.remove(1); // to remove a element
pos.set(0,'White'); // to set a element at position 0

// Second way of defining a list and getting values using for loop
LIST<String> colors = new LIST<String>();
colors.add('Green');
colors.add('Orange');
colors.add('Blue');
for(String s:colors)
{
    system.debug(s);
}
```

```
/* Set is an unordered collection, do not allow duplicates */

// One way of defining set and checking the values. There is not get method in Set class
Set<String> teams = new Set<String>{'A Team','B Team','C Team'};
system.debug(teams.contains('A Team'));
system.debug(teams.contains('B Team'));
system.debug(teams.contains('C Team'));

// One way of defining set and adding values. Use for loop to check the values.

Set<String> players = new Set<String>();
for (Integer i = 0;i<5;i++)
{
    players.add('Player '+i);
}
system.debug('Size'+players.size());