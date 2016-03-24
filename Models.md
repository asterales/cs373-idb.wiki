# Design

[[images/UML.png]]

We want to provide as much relevant information about countries as we can to our users. To do this, we are representing the data we scrape from our APIs into 5 models, as shown below, with the Country model being what ties everything together. All models and relationships were created using SQLAlchemy, a Python SQL toolkit and object relational mapper. SQLAlchemy allows the developer to easily manipulate and access the database, which will be built on MySQL, without having to deal with MySQL syntax.    

There are three many-to-many relationships in our database: country-language, country_currency, country_border

# Country

# Language

# Currency

# Region

# Subregion

# Border