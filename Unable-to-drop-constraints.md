By default, constraints have no name attached to them, and they can't be dropped because of that.

This issue can be fixed by adding metadata, that defines a custom constraint naming convention:

```python
from flask_sqlalchemy import SQLAlchemy
from sqlalchemy import MetaData

db_metadata = MetaData(
    naming_convention={
        "ix": "ix_%(column_0_label)s",
        "uq": "uq_%(table_name)s_%(column_0_name)s",
        "ck": "ck_%(table_name)s_%(constraint_name)s",
        "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
        "pk": "pk_%(table_name)s",
    }
)

db = SQLAlchemy(metadata=db_metadata)
```

## Source

Flask-SQLAlchemy docs: [link](https://flask-sqlalchemy.palletsprojects.com/en/2.x/config/#using-custom-metadata-and-naming-conventions)