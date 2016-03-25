# Front-End
## Bootstrap
We used Bootstrap, a HTML, CSS, and JavaScript framework, to build the GUI of the website. The navigation bar and panels and their responsive behaviors were implemented using example components provided on Bootstrap's own website. Much of the layout of the website was customized using Bootstrap's grid system and provided CSS classes.

## AngularJS
AngularJS is the JavaScript framework used to create some of the dynamic functionality of the website. For Phase I, AngularJS was used to implement attribute sorting and page linking on our model tables.



# Back-End
## Flask
Flask is, as described on its website, "a microframework for Python based on Werkzeug, Jinja 2 and good intentions." A combination of Python and Flask was used to create our actual web application. Flask primarily handled the website's page routing and page rendering. 

###Jinja2
Pages were rendered based on HTML templates with Jinja2, a templating language for Python. Jinja2 allowed for the execution of control statements and loops for automated rendering of pages and links using data stored in Python loops. Jinja2 also allowed for template inheritance, allowing for easy reuse of webpage components, namely the navigation bar.

## SQLAlchemy
All data models were made with SQLAlchemy, a SQL toolkit and Object Relational Mapper for Python. SQLAlchemy allowed for the quick set up of models for our database without any of the hassle of having to use SQL syntax. It also allows for efficient and high-performing database access. For example, querying our database is as easy as:
     
    db.session.query(Currencies).filter_by(id=1).first()

Defining a model is simple as defining a Python class and naming the attributes you want the table to have:

    class SubRegions(Base):
        __tablename__ = 'SubRegions'
        
        id = Column(Integer, primary_key=True)
        name = Column(String(255))

# Embedding Media Services
## Google Maps
We included the flask-googlemaps module to integrate customized maps from Google Maps into our countries, regions, and subregions pages based on latitude and longitudinal data. These maps are fully interactive, allowing for zooming and view repositioning.

## Resources to Eventually Incorporate
Flags API for flag images to put on the country pages.
http://www.geognos.com/geo/en/world-countries-API.html
