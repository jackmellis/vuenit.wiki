The component function creates an instance of a specified component. Plugin values such as $router can be injected in before the component is initialised, and props can also be passed in as if they were real values.  

__vuenit__ will also handle converting `template`s into `render` functions if the component hasn't already been compiled at some point.

*The component method can also be aliased as mockComponent or mount:*
```js
import {component, mockComponent, mount} from 'vuenit';
component(c);
mockComponent(c);
mount(c);
```  

The function takes two parameters: `Component` and `Options`:  

### component  
This can either be a string (the name of a pre-registered component) or a component definition object.
```javascript
import component from 'components/myComponent.vue';
vuenit.component(component);

vuenit.component('my-globally-registered-component');
```  

### options  
Options should be an object with the following properties, all of which are optional:  

### props  
`{ props : { foo : 'foo', bah : true } }`  

Specify props that should be passed into the component, these should match up to the props used by your component.  

Props are passed in through an intermediary component. All this means is that if you update a prop's value, you will need to wait for Vue's next render cycle before the value is passed into your component:
```javascript
var vm = vuenit.component(component, options);

vm.propsData.myProp = 'changed';

vm.myProp !== 'changed';

vm.$nextTick(() => {
  vm.myProp === 'changed';
});
```  
The component instance has a `propsData` property that allow you to change the prop value.


### inject  
`{ inject : { $router : {}, someService : {} } }`  

Properties to inject into the component. These will be attached to the component instance. This uses [vue-inject](https://www.npmjs.com/package/vue-inject) to resolve the injected values and attach them during the **beforeCreate** hook.  

If you pass a function as an injected property, **vuenit** will assume it is a factory function and will return the result of the function:

```javascript
{
  inject : {
    myFactory(){
      return {};
    }
  }
}
```  
This also means you can leverage *vue-inject*'s dependency injection:
```javascript
{
  inject : {
    myFactory($timeout, $log){
      return function(m){
        $timeout(() => $log(m), 250);
      };
    }
  }
}
```  
However, this feature also means that if you want to inject a function into your component, you must wrap it in another function, otherwise it will be invoked as a factory:
```javascript
{
  inject : {
    $http : $http, // if $http is a function, this will not work
    $http : () => $http // will work
  }
}
```  

### store  
`{ store : {} | true }`  

This is an option to set up a fake vuex-style store for the component. This is simply a convenience wrapper that uses the `vuenit.store()` function (see below) and adds it into the above *inject* option.  
```javascript
{
  store : {
    items : [
      { id : 1 }
    ]
  }
}
```  
...is the equivalent of...  
```javascript
{
  inject : {
    $store : vuenit.store({
      items : [
        { id : 1 }
      ]
    })
  }
}
```  

### http
`{ http : {} | true }`  

Injects an object as $http into the component instance. If set to `true`, it will create a http instance using `vuenit.http()`.
```javascript
{
  http : true
}
```  
...is the equivalent of...
```javascript
{
  inject : {
    $http : () => vuenit.http()
  }
}
```  

### router
`{ router : {} | [] | true }`

Injects a fake `$route` and `$router` object into the component using the mock [router](#router-1).
```js
{
  router : true
}
```
...is the equivalent of...
```js
{
  inject : vuenit.router()
}
```

### slots
`{ slots : 'default slot' | { slotName : 'html', default : 'default slot' } }`  

Allows you to insert slot content into the component.
```js
{
  slots : {
    header : '<h1>Header</h1>',
    default : '<div>Body</div>'
  }
}
```  
..is equivalent to..
```js
{
  innerHTML : '<h1 slot="header">Header</h1><div>Body</div>'
}
```  

### innerHTML  
`{ innerHTML : '' }`  

Set the inner html of the component. This is useful if you want to test a component that has slots in it:  
```javascript
{
  innerHTML : '<span slot="component-slot>xxx</span>"'
}
```  

### name  
`{ name : 'my-component' }`  

The name of the component. Vuenit requires components to be named. If your component definition does not a have a name property, you can provide one here.  

The `props`, `inject`, and `store` options all become reactive after creating the component, meaning that you can update their values directly and the component instance will update as expected:  

```javascript
var vm = vuenit.component(myComponent, options);
vm.computedFromFoo // 'foo'
options.store.state.foo = 'bah';
vm.computedFromFoo // 'bah'
```  

### install
`{ install(Vue, injector){} }`  

The component is built using an extended Vue (i.e. with `Vue.extend()`) and an isolated inject (i.e. `injector.spawn()`). The `install` method allows you to configure them both before creating the component.
```javascript
vuenit.component(myComponent, {
  install(Vue, injector){
    Vue.use(somePlugin);
    injector.service('myService', /*...*/);
  }
});
```  

### components  
`{ components : { myComponent : '<div/>' } }`  

Allows you to replace child components. The components themselves can either be component definitions, or just a string template.
```javascript
vuenit.component(c, {
  components : {
    componentA : '<div>string template</div>',
    componentB : {
      template : '<div>component object</div>'
    },
    componentC : true
  }
});

vuenit.component(c, {
  components : ['componentA', 'componentB', 'componentC']
});
```  
If you don't provide a string or object, it will default to a `<div></div>` template.

### stubComponents
`{ stubComponents : true | '<div/>' | {} }`  

If true, it will automatically stub all known components. You can specify a template or component definition and this will be used for stubbing components.

### filters
`{ filters : { myFilter : v => v } }`  

Allows you to replace filters with stubbed values. If set to true, the filter will just return the original value.
```js
vuenit.component(c, {
  filters : {
    myFilter(v){
      return v.split('').reverse().join('');
    },
    bypassThisFilter : true
  }
});

vuenit.component(c, ['myFilter', 'dateFilter']); // will stub both filters
```  

### stubFilters
`{ stubFilters : true | v => v }`  

If true, it will bypass all known filters and just return the original string. Alternatively, you can set a default filter function.

### on
`{ on : { eventName : () => {} } }`  

Allows you to register event listeners on the component.
```js
var vm = vuenit.component(c, {
  on : {
    'custom-event' : function(){}
  }
});
// it is easy enough to add more listeners later:
vm.$on('some-other-event', function(){});
// and just as easy to emit component events:
vm.$emit('custom-event');
```  

### config
`vuenit.component.config = { /*...*/ }`  

All of the above options can be set as default options by setting the `config` property on `vuenit.component`.

## vm
The return value is the component instance, so all data, props, computed values, methods, etc. can be accessible directly:
```js
const vm = vuenit.component(c);
c.myProp;
c.computedValue;
c.myMethod();
c.myInjectedObject;
// Any internal vue variables can also be accessed:
c.$el.querySelector('div');
```  

The instance is also given a number of additional properties and methods to help testing:
### $name
Returns the name of the component.
```js
vm.$name === 'MyComponent';
```  

### $html
Returns the html of the component. This is the equivalent of accessing the component's `$el.outerHTML` property. The property will always return the *current* state of the instance.
```js
vm.$html === '<div/>'
```  

### propsData
The props that are being passed into the component instance. This essentially exposes the component's parent data and allows you to update prop values on the fly. Vue handles prop changes asynchronously which means that if you change a prop, you must wait until the next render cycle before your component is updated with the new value.
```js
vm.propsData.foo = 'bah';
await vm.$nextTick();
vm.computedFromFoo === 'bah';
```  

### $find
`vm.$find('componentName' | componentDefinition | '.css-selector')`  

Searches the component instance and returns an array of either matching components or matching elements.  

To find a component, you can either pass the component name as a string, or a component definition object. The component must have a name property, otherwise it will not be able to find it. Vuenit will automatically set the name property for locally-registered components and stubbed components set with the `components` option. However, it will not do this for nested components.  
The returned components will all have these augmented properties on them.
```js
let child = vm.$find('childComponent')[0];
let grandchild = child.$find(componentDefinitionObject)[0];
```  

To find an element, pass in any valid css selector. It will return an array of matching elements. The returned elements are just plain DOM objects with no *magical* properties applied:
```js
let divs = vm.$find('div');
let content = divs.map(d => d.innerHTML).join('\n');
```  

### $findOne
`vm.$findOne('componentName' | componentDefinition | '.css-selector')`  

Works just like `$find` except it returns on the first matching object.
```js
let child = vm.$findOne('childComponent');
```  

### $contains
`vm.$contains('componentName' | componentDefinition | '.css-selector')`  

Returns `true` or `false` depending on whether the specified matcher exists within the component.

### $create
`vm.$create()`  

Returns a new instance of the component using the same options used to create the current instance.