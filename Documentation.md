## Documentation

### Getting Started
- Hello World
[CodePen](https://codepen.io/hman61/pen/VwwJQrG)

## Define Component Class
        Doo.define(
            class Hello extends Doo {
                constructor() {
                    super()
                    this.data = {
                        greeting: [{ say: 'World' }, { say: 'USA' }]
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

## TODO
- data-src 
- data-node
- data-set
- data-render
-data-for
-for-each
this.parent.data. or ".."