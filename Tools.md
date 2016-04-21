# Front-End
## [Bootstrap](http://getbootstrap.com/)
We used Bootstrap, a HTML, CSS, and JavaScript framework, to build the GUI of the website. The navigation bar and panels and their responsive behaviors were implemented using example components provided on Bootstrap's own website. Much of the layout of the website was customized using Bootstrap's grid system and provided CSS classes.

## [AngularJS](https://angularjs.org/)
AngularJS is the JavaScript framework used to create some of the dynamic functionality of the website. For Phase I, AngularJS was used to implement attribute sorting and page linking on our model tables and adjust the dimensions of the page info panels to match the height of the map panels. AngularJS was also used to handle table pagination in Phase II. In Phase III we used it to display the search results, sort by whether or not it was suitable for the “and” query results, and then to sort by count of searches found.

#### [dirPagination](https://github.com/michaelbromley/angularUtils/tree/master/src/directives/pagination)
We used the AngularJS module dirPagination to implement pagination on our tables in Phase II. It conveniently splits up our table into pages while preserving our sorting functionality and provides a set of customizable, ready-to-use control buttons. It is easy to use and does not require the need to write extra controllers. 

# Back-End
## [Python] (https://www.python.org/)
Python is the high level, dynamic, interpreted language that we used to write most of our application. Python supports various programming paradigms - object oriented, imperative, functional, procedural - and utilizes a dynamic type system, automatic memory management, and a large library that can be extended with packages registered with [PyPI](https://pypi.python.org/pypi) (Python Package Index). Python was designed for readability and clarity and can be used for scripting purposes which can be used as an extension to programs written in other languages.

## [Flask](http://flask.pocoo.org/)
Flask is, as described on its website, "a microframework for Python based on Werkzeug, Jinja 2 and good intentions." A combination of Python and Flask was used to create our actual web application. Flask primarily handled the website's page routing and page rendering with the use of Python decorators that conveniently incorporated our page handling functions into the app itself. For example:

    @app.route("/")
    @app.route("/index")
    def index():
        return render_template("index.html")

and to handle dynamically generated pages:

    @app.route("/regions/<region>")
    def region_page(region):
        ...

where the argument is the last part of the url.

We also created our API using a Flask Blueprint object which similar to a Flask application object, for example from api.py:

    sweography_api = Blueprint('sweography_api', __name__, url_prefix='/api/v1')

    @sweography_api.route('/country', methods=['POST'])
    def createCountry():
        ...

but is not an application. Flask's Blueprint object, as the name suggests, blueprints various operations that can be added to an application to extend its functionality. All that needs to be done is register it as is done in app.py:

    app.register_blueprint(api.sweography_api)

###[Jinja2](http://jinja.pocoo.org/docs/dev/)
Pages were rendered based on HTML templates with Jinja2, a templating language for Python. Jinja2 allowed for the execution of control statements and loops for automated rendering of pages and links using data stored in Python loops. Jinja2 also allowed for template inheritance, allowing for easy reuse of webpage components, namely the navigation bar. Python variables and function calls would be contained in "{{...}}" brackets. For example, displaying the title of the page for individual countries:

    <h1 class="page-header"><strong>{{ country["name"] }}</strong></h1>

Jinja2 also allowed for control statements, which made listing information quick and easy with a Python containers:

    {% for lang in country["languages"] %}
         <li><a href = "{{ url_for('language_page', language=lang.id)}}">{{ lang.name }}</a></li>
    {% endfor %}

In addition to making a template for Python data, Jinja2 also allowed works with specifying html classes:

    <div class="panel {{ panel_styles["languages"] }}">


## [SQLAlchemy](http://www.sqlalchemy.org/)
All data models were made with SQLAlchemy, a SQL toolkit and Object Relational Mapper for Python. SQLAlchemy allowed for the quick set up of models for our database without any of the hassle of having to use SQL syntax. It also allows for efficient and high-performing database access. For example, querying our database is as easy as:
     
    db.session.query(Regions).filter(Regions.name==data["region"]).first()

Defining a model is as simple as defining a Python class and naming the attributes you want the table to have:

    class SubRegions(Base):
        __tablename__ = 'SubRegions'
        
        id = Column(Integer, primary_key=True)
        name = Column(String(255))

# Embedding Media Services
## [Google Maps](https://github.com/rochacbruno/Flask-GoogleMaps)
We included the flask-googlemaps module to integrate customized maps from Google Maps into our individual pages. The customizable parts of these maps include the centering of the map, zoom level, the addition of markers and customization of the markers to different colors or include images. We centered our maps based on latitude and longitude data from a page's relevant countries. Relevant countries are also marked on the maps of our individual subregion, language, and currency pages. These maps are fully interactive, allowing for zooming and view repositioning. We constructed our maps directly in the Jinja2 HTML template using dictionary data passed from Flask, for example on our country pages:

    {{googlemap("country_map", lat=country["lat"], lng=country["lng"], zoom=3,   
      style="height:400px;width:100%;margin:0", 
      markers=[(country["lat"], country["lng"])])}}

## Resources to Eventually Incorporate
Flags API for flag images to put on the country pages.
http://www.geognos.com/geo/en/world-countries-API.html