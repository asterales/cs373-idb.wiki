# Design

[[images/UML.png]]

All models and relationships were created using SQLAlchemy, a Python SQL toolkit and object relational mapper. SQLAlchemy allows the developer to easily manipulate and access the database, which will be built on MySQL, without having to deal with MySQL syntax.    

We want to provide as much relevant information about countries as we can to our users. To do this, we are representing the data we scrape from our APIs into 5 models: country, language, currency, region, subregion, and borders. This also allows us to keep track of our data effectively and provides a way to link them all together so that we can navigate from one piece of information to another on our website.

# Country
### Attributes:
  * id [Unique id for the country]
  * name [Name of the country]
  * capital [Capital of the country]
  * lat [Latitude that the country is located at]
  * lng [Longitude that the country is located at]
  * region_id [Id for the region that the country is in, foreign key into the Region model]
  * subregion_id [Id for the subregion that the country is in, foreign key into the Subregion model]
  * area [Area of the country in square kilometers]
  * population [Population of the country]

### Relationships:
  * One-to-many:    
    * Region
    * Subregion

  * Many-to-many:
    * Language
    * Currency
    * Border

The three many-to-many relationships each make use of a corresponding association table (country_language, country_currency, country_border) to keep track of all of the different pairings. We set up these many-to-many relationships since several countries can share any or all of these categories and inversely, each of these categories can belong to many countries.

The Country model acts as the base of all of the information. Everything stems from this model and can be linked back to it. 

# Language
### Attributes:
  * id [Unique id for the language, primary key]
  * name [Name of the language]
  * iso_code [The ISO 639-1 Code for the language]

### Relationships:
  * Many-to-Many:
    * Country

This model is to store all of the languages we find in the API we are using.

# Currency
### Attributes:
  * id [Unique id for the currency, primary key]
  * name [Name of the currency]
  * code [The currency code]

### Relationships:
  * Many-to-Many:
    * Country

This model is to keep track of the different types of currencies used world wide, also gotten from the API we are using.

# Region

# Subregion

# Border