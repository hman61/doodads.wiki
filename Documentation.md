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
            <h3 data-src="this.data" data-set="greeting">Hello {{say}}!</h3>
        </section>
    </template>

## Web Component
 `<doo-[class] template="[template pointer]"></doo-[class]>`

 `<doo-hello template="#t1"></doo-hello>`

## <doo-bind></doo-bind>
To declare global data sets for your app simply just create the following html structure
 `<doo-bind>`

 `    <data name="cars" data-fetch="http://myjson.com/cars.json" />`

 `    <data name="sample" data-fetch="http://myjson.com/cars.json" />`

 `</doo-bind>`

## Generic Web Component, leveraging doodads templates
 `<doo-ui


## TODO
