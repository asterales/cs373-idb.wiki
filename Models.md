# Design

[[images/UML.png]]

All models and relationships were created using SQLAlchemy, a Python SQL toolkit and object relational mapper. SQLAlchemy allows the developer to easily manipulate and access the database, which will be built on MySQL, without having to deal with MySQL syntax.    

We want to provide as much relevant information about countries as we can to our users. To do this, we are representing the data we scrape from our APIs into 5 models: country, language, currency, region, subregion, and borders. This also allows us to keep track of our data effectively and provides a way to link them all together so that we can navigate from one piece of information to another on our website.

# Country
### Attributes:
    * id [Unique id for the country]

# Language

# Currency

# Region

# Subregion

# Border