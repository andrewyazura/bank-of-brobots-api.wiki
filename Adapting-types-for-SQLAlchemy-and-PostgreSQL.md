External Applications have an `ip_list` property that defines IPs that are allowed to make requests with the application's token.
When updating this property, in the validation schemas I wanted to use built-in marshmallow's [IPv4 field](https://marshmallow.readthedocs.io/en/stable/marshmallow.fields.html#marshmallow.fields.IPv4). But the problem was that the IPv4 field returns [`ipaddress.IPv4Address`](https://python.readthedocs.io/en/latest/library/ipaddress.html#ipaddress.IPv4Address) type and SQLAlchemy wasn't able to adapt the type to [`postgresql.INET`](https://docs.sqlalchemy.org/en/14/dialects/postgresql.html#sqlalchemy.dialects.postgresql.INET).

Solution:

```python
from ipaddress import IPv4Address

from psycopg2.extensions import AsIs, register_adapter

register_adapter(IPv4Address, lambda a: AsIs(repr(a.exploded)))
```

This code registers an adapter from `IPv4Address` to a string that contains the IP address.
The resulting string is later stored as `postgresql.INET` type.

### Source

Article on [gaganpreet.in](https://gaganpreet.in/posts/sqlalchemy-cant-adapt-type/)