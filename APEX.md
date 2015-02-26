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

// One way of defining set and checking the values.
//There is not get method in Set class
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
```

```
/* Maps are key value pairs where each unique key is mapped to a value */

Map<Integer,String> StudentMap = new Map<Integer,String>();
studentMap.put(1,'First');
studentMap.put(2,'Second');
studentMap.put(3,'Three');
studentMap.put(4,'Fourth');
system.debug('List of key'+studentMap.keySet());
system.debug('List of values'+studentMap.values());

for (Integer i=1;i<=studentMap.size();i++)
{
    system.debug(studentMap.get(i));
}
```