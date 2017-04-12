
<img src="seedinv.png" alt="seedinv table" align="right" />

Inventory's export to `.sql` feature assumes the existence of a table named `seedinv` described by the [entity-relationship](https://en.wikipedia.org/wiki/Entity–relationship_model) diagram to the right.

This export feature produces a file similar to the following:
<br clear="right" />

    DELETE FROM seedinv WHERE seedinv.box_id in ('','A');
    INSERT INTO seedinv(`box_id`,`seed_id`,`inventory_date`,`inventory_person`,`weight_gram`)
    VALUES('A','23','2017-04-05-11-12-41','Peter_Rosario',null),
    ('A','25','2017-04-05-11-13-00','Peter_Rosario','1.23'),
    ('A','27','2017-04-05-11-13-05','Peter_Rosario',null);
