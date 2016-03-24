# Design

[[images/UML.png]]

We want to provide as much relevant information about countries as we can to our users. To do this, we are representing the data we scrape from out APIs into 5 models, as shown below, with the Country model being what ties everything together. All models and relationships were created using SQLAlchemy, a Python SQL toolkit and object relational mapper. SQLAlchemy allows the developer to easily manipulate and access the database, which will be built on MySQL, without having to deal with the usual MySQL syntax.

# Country

# Language

# Currency

# Region

# Subregion