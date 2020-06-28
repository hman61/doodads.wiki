## Documentation

### Getting Started
- Hello World
[CodePen](https://codepen.io/hman61/pen/VwwJQrG)
- Doodads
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

## Web Component
`<doo-[class] template="[template pointer]"></doo-[class]>`

`<doo-hello template="#t1"></doo-hello>`

## <doo-bind></doo-bind>
To declare global data sets for your application simply just create the following html structure
` <doo-bind>`

      `<data name="cars" data-fetch="http://myjson.com/cars.json" />`

      `<data name="sample" data-fetch="http://myjson.com/cars.json" />`

 `</doo-bind>`

## Generic Web Component doo-ui, leveraging doodads templates
` <doo-ui`
    `bind="cars"`
    `template="/doodads/grid/grid.html"`
    `data-map="Doo.reflect"`
    `flex="2|1|:1"`
  `></doo-ui>`


## TODO
