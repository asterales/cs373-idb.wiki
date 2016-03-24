# Design

[[images/UML.png]]

All models and relationships were created using SQLAlchemy, a Python SQL toolkit and object relational mapper. SQLAlchemy allows the developer to easily manipulate and access the database, which will be built on MySQL, without having to deal with MySQL syntax.    

We want to provide as much relevant information about countries as we can to our users. To do this, we are representing the data we scrape from our APIs into 5 models: countries, languages, currencies, regions, subregions, and borders. This also allows us to keep track of our data effectively and provides a way to link them all together so that we can navigate from one piece of information to another on our website.

# Countries
### Attributes:
  * id [Unique id for the country, primary key]
  * name [Name of the country]
  * capital [Capital of the country]
  * lat [Latitude that the country is located at]
  * lng [Longitude that the country is located at]
  * region_id [Id for the region that the country is in, foreign key into the Regions model]
  * subregion_id [Id for the subregion that the country is in, foreign key into the Subregions model]
  * area [Area of the country in square kilometers]
  * population [Population of the country]

### Relationships:
  * One-to-Many:    
    * Regions
    * Subregions

  * Many-to-many:
    * Languages
    * Currencies
    * Borders

The three many-to-many relationships each make use of a corresponding association table (country_language, country_currency, country_border) to keep track of all of the different pairings. We set up these many-to-many relationships since several countries can share any or all of these categories and inversely, each of these categories can belong to many countries.

The Countries model acts as the base of all of the information. Everything stems from this model and can be linked back to it. 

# Languages
### Attributes:
  * id [Unique id for the language, primary key]
  * name [Name of the language]
  * iso_code [The ISO 639-1 Code for the language]

### Relationships:
  * Many-to-Many:
    * Countries [using association table: country_language]


This model is to store all of the languages we find in the API we are using.

# Currencies
### Attributes:
  * id [Unique id for the currency, primary key]
  * name [Name of the currency]
  * code [The currency code]

### Relationships:
  * Many-to-Many:
    * Countries [using association table: country_currency]

This model is used to keep track of the different types of currencies used world wide, also gotten from the API we are using.

# Borders
### Attributes:
  * id [Unique id for the bordering country, primary key]
  * name [Name of the bordering country]

### Relationships:
  * Many-to-Many:
    * Countries [using association table: country_border]

This model keeps track of all of the countries that could be bordering other countries.

# Regions
### Attributes:
  * id [Unique id for the region, primary key]
  * name [Name of the region]

### Relationships:
  * One-to-Many:
    * Countries

This model is used to store all of the regions that countries are apart of.

# Subregions
### Attributes:
  * id [Unique id for the subregion, primary key]
  * name [Name of the subregion]

### Relationships:
  * One-to-Many:
    * Countries

This model is used to store all of the subregions that make up a region. As of right now don't have a relationship between regions and subregions because you can already find that relationship through the relationship that both have with the country, but it might be something we add in at a later phase.

# Association Tables:
###Attributes:
  * Foreign keys to the country id and the language, currency, or border id

Association tables used to show the relationship between countries and their 
respective languages, currencies, and borders    

    country_language = Table('country_language', Base.metadata,    
        Column('id', Integer, primary_key=True),     
        Column('country_id', Integer, ForeignKey('Countries.id')),     
        Column('language_id', Integer, ForeignKey('Languages.id'))    
    )    

    country_currency = Table('country_currency', Base.metadata,    
        Column('id', Integer, primary_key=True),    
        Column('country_id', Integer, ForeignKey('Countries.id')),    
        Column('currency_id', Integer, ForeignKey('Currencies.id'))    
    )    

    country_border = Table('country_border', Base.metadata,     
        Column('id', Integer, primary_key=True),     
        Column('country_id', Integer, ForeignKey('Countries.id')),      
        Column('border_id', Integer, ForeignKey('Borders.id'))     
    )     