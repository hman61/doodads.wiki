# Install
- git clone https://github.com/hman61/doodads.git
- npm install
- npm start

# Getting Started
- Hello World
[CodePen](https://codepen.io/hman61/pen/VwwJQrG)
- Simple Table Example
[CodePen](https://codepen.io/hman61/pen/zYrEKRw)

## Define Component Class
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
    <doo-[class] template="[template pointer]"></doo-[class]>
    <doo-hello template="#t1"></doo-hello>


# doo-ui - built in web component
- doo-ui is a generic web component that can be effectivly used in conjunction with a generic doodad template without having to define custom doo-* components

### doo-bind - data element
- The doo-bind element is used to declare global data sets for your application
- All components that bind to the name will automatically be reactive and refresh when the data changes

### doodads - generic templates
* The doo.ui framwork ships with several generic template
  * bar
  * circle
  * grid
  * nav
  * table
#### Example
    <doo-bind>
        <data name="cars" data-fetch="http://myjson.com/cars.json" />
        <data name="sample" data-fetch="http://myjson.com/cars.json" />
    </doo-bind>
    <doo-ui
        bind="cars"
        template="/doodads/grid/grid.html"
        data-map="Make|Model|Category"
        flex="1|1|1"
    </doo-ui>


# doo-* component attributes
#### required attributes
* **bind**="myDataSetName"
    * references to a named dataset
    * declared by components data object
    * declared by name in a data element of doo-bind element
    * declared as a const, let or var
* **template**="./mygrid.html"
    - template file within your project
    - "#myTemplate" uning a template element that exists in the page and with the id attribute &lt;template id="**myTemplate**" ....
#### optional attributes
8* **context**="shadow|document" 
    * defaults to shadow
    * The resulting renderered component is eiher encapsulted in a shadow document fragment or in the dom document.
* **data-src**="http | doo-bind/data | const | let | var" 
    * local to the component instance. If the reference is to a global doo-bind, the data set is cloned and any add or deletes will not mutate the global instance.
    * The data-src can also be a simple "**|**" delimite array or json string (ex: data-src="Home|About|Download")
* **data-map**="field1|field2|field**n**.." 
    * the fields in the template are then referenced by ${1},${2}${**n**}
    
* Computed Functions
The Doo class has several static built in function that can be executed during rendering time. The argument is a DataItem object and it has the following properties
 
#### String function 
* toUpperCase()
* toLowerCase()
* substring(start, length)
* lorem()
* nbsp()

#### Aggregated function
* length()
* found()
* count()
* pluralize()
* i()
* n()
* row()
* ts()
* zeroOne()

The render passes a DataItem Object that includes:
* item
* i
* dataset reference
* [arg1,arg2,arg3] optional
 
#### Example how to use  in a template
  


Completed list and interactive sample coming soon ...

#### User Defined Computed Functions
You can implement your own methods in our defined component class.
Computed functions need to be devlared static. 

#### Syntax
    <template id="t1">
        <section>
            <ul bind="sample" >
                <li> {{ row() }} | {{  getName() }}</li>
            </ul>
        </section>  
    </template> 

#### User Defiend static computed function ex.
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



# TODOO
Documention of the following Doo features & syntax coming soon ...
- data-fetch , http, json, js, var, const, window or inline "|" delimited array
- computed functions
- template pre-processing
- explain self, soon to be ${this}
- init
- afterRender
- ${css}
- ${flex}
- ${class}
- How to encapsulate css frameworks
- How to configure infinite scrolling
- loader template/slot
- none found template/slot
- Prefered application structure
- dev webserver & deployment
- Doo.DAO datastore
- Nested components
- SPA example
- "1..4" range attribute
- Doo.reflect How to leverage reflection
- Calling netlify remote data store functions

