## Documentation

### Getting Started
- Hello World
[CodePen](https://codepen.io/hman61/pen/VwwJQrG)
- Simple Table Example
[CodePen](https://codepen.io/hman61/pen/VwwJQrG)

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

## doo-bind - data element
- The doo-bind element is used to declare global data sets for your application
- All components that bind to the name in the data element will automatically be reactive

## How to use doo-bind and doo-ui
- doo-ui is a generic web component that can be effectivly used in conjunction with a generic doodad template

## Data binding - Example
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

## TODO
Coming soon, documention of the following Doo features & syntax
- install
- context="shadow|document"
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

