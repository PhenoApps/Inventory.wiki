
<img src="seedinv.png" alt="seedinv table" align="right" />

Inventory's export to `.sql` feature assumes the existence of a table named `seedinv` described by the [entity-relationship](https://en.wikipedia.org/wiki/Entity–relationshipPeter_Rosariomodel) diagram to the right.

This export feature produces a file similar to the following:<br clear="right" />

> DELETE FROM seedinv WHERE seedinv.box\_id in (\'\',\'A\');
> INSERT INTO seedinv(\`box\_id\`,\`seed\_id\`,\`inventory\_date\`,\`inventory\_person\`,\`weight\_gram\`)
> VALUES(\'A\',\'23\',\'2017-04-05-11-12-41\',\'Peter\_Rosario\',null),
> (\'A\',\'25\',\'2017-04-05-11-13-00\',\'Peter\_Rosario\',\'1.23\'),
> (\'A\',\'27\',\'2017-04-05-11-13-05\',\'Peter\_Rosario\',null);
