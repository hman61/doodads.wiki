# DooHTML - Major Refactor - March 2023
We are currently going through a major refactor of DooHTML. 
As soon as we release the first beta to npm, this documentation Wiki will be updated accordingly. The initial refactored version is currently being tested on the JS benchmark site and is showing promising performance metrics.
> https://krausest.github.io/js-framework-benchmark/current.html
- NOTE: DooHTML is planning to primarily become a high performing Web Component rendering library (not a JS framework) that can be leveraged in the major JavaScript frameworks (like React, Vue.js and Angular)

# Open Source Opportunities
We are currently looking for individuals that have interest in becoming a contributor that have some of the following skill sets:
- Understanding the value of "Less is More", leveraging "AI" to keep the source code to a minimum by leveraging reflection and other building blocks that are able to make good reliable "AI" decision within the DooHTML library/framework.
- CSS experts that understands the value of minimal CSS and has the understanding that when used correctly a lot of the layout "heavy lifting" can be managed by correctly structured HTML. Preferable experienced using milligram.css. We are looking for developers that can make tiny elegant theme based additions to the [milligram.io](https://milligram.io/). We are planning to name them something like nanoo.css or picoo.css   
- Unit test authors that can think beyond what the established Unit test frameworks are offering
- E2E test authors, preferable Cypress.io, but anything better than Cypress would be great as well
- Interest in "Data First Web Components" - where the data decides what component and template to use, not the developer or content author.

If you are interested, send me an email to henrik@doohtml.com
 

  


# Install
- git clone https://github.com/hman61/doodads.git
- npm install
- npm start

# Concept
This framework simplifies the task of connecting dynamic datasets, HTML templates and CSS frameworks. It's goal is to use less attributes in components and to avoid "attribute driven programming" as much as possible. The framework relies heavily on reflection and has the system make "common sense decision" for common features like infinite scrolling,natural sorting and flex layout. It can also be used with popular templating system (like html5up) where you can effortless build responsive pages as well as mixing and matching with various CSS frameworks without conflicts. The framework also offers smooth integration with Google sheets where you can store some or all of your datasets to be used in your application.

# Speed
The DooHTML rendering engine is blazingly fast and because of it speed, it rather "destroy and rebuilds" subsets of any reactive data set. The subsets can individually be controlled by a page_size attribute, which defaults to 100 items. This design pattern makes the DOM less "chatty", and requires far less mutation observers. Rendering 100 items generally takes less the 5ms. 
[Example TodoMVC Benchmark (Beta)](https://doo-benchmark.netlify.app)

# Getting Started
- Hello World
[CodePen](https://codepen.io/hman61/pen/VwwJQrG)
- Simple Table Example
[CodePen](https://codepen.io/hman61/pen/zYrEKRw)

## Define a Doo Component Class
    Doo.define(
        class Hello extends Doo {
            constructor() {
                super()
                this.data = {
                    greeting: [{ say: 'World' }, { say: 'Doolio' }]
                }
            }
        }
    )

## Define Template
    <template id="t1">
        <section>
            <h3 bind="greeting">Hello {{say}}!</h3>
        </section>
    </template>

## Web Component - Syntax
&lt;doo-[class] template="[template pointer]"&gt;&lt;/doo-[class]&gt;
#### example:
    <doo-hello template="#t1"></doo-hello>

# Lifecycle
These methods are optional and are not required to be implemented in your component. 
* async init()
    * Called before the component is rendered 
* async dooAfterRender()
    * Called after the component is rendered
#### example:   
    Doo.define(
        class Hello extends Doo {
            constructor() {
                super()
            }
            async init() {
                console.log('Starting Up - ' + this.constructor.name)
            }
            async dooAfterRender() {
                console.log('Ready!')
            }
        }
    )


# &lt;doo-html /&gt; - built in web component
- doo-html is a generic web component that can be effectively used in conjunction with generic doodad templates without having to define custom doo-* components.

### doo-bind - data element
* The doo-bind element is used to declare global data sets for your application.
* All components that bind to the name will automatically be reactive and refresh when the data changes.

### doodads - generic templates
* The DooHTML framework ships with several generic template.
  * bar
  * circle
  * grid
  * nav
  * pill
  * table
#### example:
    <doo-bind>
        <data name="cars" data-fetch="http://myjson.com/cars.json" />
        <data name="sample" data-fetch="http://myjson.com/cars.json" />
    </doo-bind>
    <doo-html
        bind="cars"
        template="/doodads/grid/grid.html"
        data-map="Make|Model|Category"
        flex="1|1|1"
    </doo-html>

# doo-* component attributes
#### required attributes (if used with the generic doo-html )
* **bind**="myDataSetName"
    * references to a named dataset
        * declared by components data object    
        * declared by name in a data element of doo-bind element    
        * declared as a const, let or var
* **template**="./mygrid.html | #myTemplate "
    * file within your project
    * template id reference to a template element &lt;template id="**myTemplate**" ....
#### optional attributes
* **context**="shadow|document" 
    * defaults to shadow
    * The resulting rendered component is either encapsulated in a shadow document fragment or in the dom document.
* **data-src**="http | doo-bind/data | const | let | var" 
    * local to the component instance. If the reference is to a global doo-bind, the data set is cloned and any add or deletes will not mutate the global instance.
    * The data-src can also be a simple "**|**" delimited array or json string (ex: data-src="Home|About|Download")
* **data-map**="field1|field2|field**n**.." 
    * the fields in the template are then referenced by ${1},${2}${**n**}
    
# Computed Functions
The Doo class has several static built in function that can be executed during rendering time.
* {{ fnName() }} 
 
#### String function 
* [field].toUpperCase()
* [field].toLowerCase()
* [field].substring(start, length)
* lorem()
* nbsp()

#### Numeric functions
* i()
* n()
* zeroOne()  

#### Date functions
* ts()  - timestamp

#### Aggregate functions
* length()
* found()
* count()
* pluralize()
* sum(fieldName) //coming soon
* avg(fieldName) //coming soon

Internally when used in a template, the render passes a DataItem Object to the static function, only a few of the built in computed functions require parameters:
* item (array item)
* i (index)
* array reference
* [arg1,arg2,arg3] optional
 

A Completed list of all built in computed functions and an interactive sample is coming soon ...

#### User Defined Computed Functions
You can implement your own methods in our defined component class.
Computed functions need to be declared static. 

#### Syntax
    <template id="t1">
        <section>
            <ul bind="sample" >
                <li> {{ n() }} | {{  getName() }}</li>
            </ul>
        </section>  
    </template> 

#### User Defined static computed function ex.
    Doo.define(
        class Funcsample extends Doo {
            constructor() {
                super()
                this.data = {
                    'sample':[
                        {first: 'Kimberly', last: 'Doe'}, 
                        {first: 'Robert', last: 'Smith'}
                    ]	
                }
            }
        
            static getName(args) {
                return args.item.last +  ", "  + args.item.first
            }
        } 
    ) 

# Template Pre-Processing
Attributes declared in a component tag or in the doo-html component can be injected to in the template prior to rendering by simply using the **${myProp}** syntax anywhere in the template.

Reserved Attributes:
* template 
* data-src
* data-map
* data-map-label

#### example:
    <template id="t1">
    <section class="${class}">
        <link href="/assets/css/${link}" rel="stylesheet" />
        <ul  class="flex flex-wrap justify-between">
            <li bind="${bind}">
                <a  class="border ${rounded} ${bg} ${text}"
                 href="#">{{ label }}</a>
            </li>
        </ul>
        <doo-html
            class="p-2 bg-gray-400"
            link="styles.css" 
            bind="cars"
            template="/doodads/bar/bar.html"
            rounded="rounded-full"
            bg="bg-pink-500"
            text="text-white"
    ></doo-html>

# Generic Grid Doodad 
#### Flex shorthand
To control column sizes in grid templates, in this example the 2nd and 3d column grows 3 times faster and the 5th column grows 4 times faster. The 1st column is centered using alignment shorthand, and the 4th column is right justified  
* flex=":1:|3|3|:2|4"
 
#### Column label override
* data-map="Year|Make|Model|Category:**Body Style**|Price"
 * The 4th column is using Body Style as it's label instead of the field name. 

#### example: 
    <doo-html
        class="mt-1 p-4 rounded justify-evenly flex"
        link="styles.css"
        bind="cars" 
        template="/doodads/grid/grid.html"
        data-map="Year|Make|Model|Category:Body Style|Price"
        flex=":1:|3|3|:2|4"
    ></doo-html>
#### Doo.reflect 
You can use reflection to produce the data-map, which will display all root level properties from the bound json dataset.

#### example:
		<doo-html
			class="mt-1 p-4 rounded justify-evenly flex"
			link="styles.css"
			bind="cars" 
			template="/doodads/grid/grid.html"
			data-map="Year|Make|Model|Category:Body Style"
			flex=":2:|3|3|4"
		></doo-html>


# TODOO
Documentation of the following Doo features & syntax coming soon ...

- Shorthand
    - "1..4" range attribute
- CSS
    - How to encapsulate css frameworks
    - How to run multiple major css frameworks
-infinite
    - How to configure infinite scrolling
- Alternate templates (slots maybe)
    - loader template
    - none found template
    - empty
    - error
 
- Preferred application structure
    - dev webserver & deployment
    - Doo.DAO datastore
    - Nested components
    - SPA example
- Remote functions
    - Calling netlify remote functions
- needs improvement
    - data-fetch , http, json, js, var, const, window or inline "|" delimited array (needs more detail)
    - explain how "self" is used in templates, (needs to be changed to be ${this})